# cubego — Go SDK Specification

**Status:** Draft v1 — for review
**Author:** Björn Hauffe (drafted in design dialogue with Claude)
**Date:** 2026-07-11
**Reference:** *Cube 2.0 — System Design Specification v7* (2026-06-25) as amended by
*v7.1 errata* (2026-07-02). Where this document says "SDS", it means v7+v7.1.
**Tracking issue:** LEDCube/cube-system#7

---

## 1. Purpose and positioning

cubego is the **Go-native app SDK for LED Cube 2.0**: a pure-Go module that lets
Go developers write cube apps with the same lifecycle, rendering, input,
parameter, and packaging guarantees that cubekit gives Rust apps and ledcube-py
gives Python apps.

The defining architectural decision, and the reason this document exists rather
than a binding guide: **cubego is an independent implementation of the cubed
control protocol, not a wrapper around cubekit.** It contains no cgo, links no
Rust, and depends on nothing outside the Go module ecosystem
(`golang.org/x/sys` for the syscall surface).

### Why native, not a cubekit binding

ledcube-py wraps cubekit via PyO3 because Python is an *embeddable* C library:
Rust keeps owning the process, the loop, and the pacing, and calls into Python.
Go is the inverse case, and every property that made the PyO3 approach cheap
turns into a cost:

1. **Two runtimes in one process.** The Go runtime wants to own the process —
   scheduler, GC, signal handling. Embedding Go under a tokio-owned loop via
   `c-shared`/`c-archive` means cgo callback crossings every frame and every
   batched draw call, with goroutine-stack switching on each crossing.
2. **cubekit deliberately has no ABI.** cubekit-spec §11.2 makes it a
   source-only dependency — no shared object, no C header. A Go binding would
   require inventing and maintaining a new `cubekit-ffi` C layer against an API
   that is moving fast, creating exactly the ABI-stability obligation the
   cubekit design avoided.
3. **cgo destroys the Go developer experience.** `go get` + `GOARCH=arm64
   go build` is Go's superpower and matches the deploy-to-Pi flow perfectly.
   A cgo SDK needs a cross C toolchain and a prebuilt Rust staticlib per
   architecture just to compile an app.
4. **The protocol is designed for this.** `cube-proto`'s own documentation
   states that transport lives in the clients; libcube (C++) already proves
   independent implementations work; the `hello` version gate (SDS §5.3)
   protects independent clients from drift. cubego is the third implementation
   of a protocol built for exactly that.

What is genuinely re-implemented rather than reused — pacing, the parameter
machinery, input mapping, topology/noise helpers — would have needed a
Go-idiomatic facade in a binding anyway. The reused part (the transport) is the
part that is straightforward in pure Go.

### The headline consequence: the easiest cross-compile in the stack

A cubego app builds for the Pi from any machine with a Go toolchain:

```sh
GOOS=linux GOARCH=arm64 go build -o myapp .
```

No docker image, no cross toolchain, no qemu. The meta-repo's build container
is only needed for `.deb` packaging (§10), and even that is optional for the
dev loop.

### Non-goals

- **Not a port of cubekit's API.** cubego is Go-idiomatic: interfaces, struct
  tags, `image/draw` interop, channels — not a transliteration of Rust traits.
- **No fallback desktop window in v1.** cubekit's winit fallback backend is
  its largest non-protocol surface. cubego v1 ships **local** and **remote**
  backends only; the cube-less dev loop is the remote backend against a
  `vkms`-backed `cubed` on the dev host (or the real cube over LAN). A native
  fallback window may follow in a later revision (§13).
- **No audio in v1.** Go apps that need audio use any Go audio library
  directly (audio is app-local by design, SDS §5.8). cubego does not abstract
  it.
- **Not a client for `cubectl`-style admin operations.** cubego is an *app*
  SDK. Launch/stop/focus/overlay.text belong to admin tooling.

---

## 2. Design principles

1. **The SDS is the contract.** Every wire interaction implements SDS v7+v7.1
   verbatim; where cubekit-spec pins app-observable *semantics* above the wire
   (priming state, pause-cause model, pacing gates), cubego matches those
   semantics so all three SDKs behave identically against one `cubed`.
2. **Pure Go.** `golang.org/x/sys/unix` is the only permitted dependency for
   transport (seqpacket, `SCM_RIGHTS`, memfd, seals). Everything else is
   stdlib. Zero cgo, forever — this is a compatibility promise, not a v1
   convenience.
3. **Lenient decode, strict encode.** cubego encodes exactly the documented
   wire shapes, but decodes tolerantly: unknown JSON fields are ignored,
   unknown enum tokens (event reasons, change sources, transition kinds)
   degrade to a documented "other" value instead of failing. Rationale:
   the `source:"menu"` incident (LEDCube/cube-system#24)
   — old consumers that hard-failed on an additive enum token broke on a
   compatible daemon upgrade. cubego must never repeat that.
4. **The frame loop is a message pump first.** Control events are drained
   promptly whether or not the app is presentable — a paused app still
   processes params, lifecycle, and stop signals (mirrors cubekit §5.1).
5. **Errors are Go errors.** Startup returns `error` with wrapped causes;
   frame-time app logic renders its own failure states. No panics across the
   SDK boundary; a panic in app code crashes the process (systemd's crash path
   is the recovery, SDS §5.2).
6. **Declarative metadata, emitted not hand-written.** Manifest, parameter
   schema, and the network systemd drop-in are generated from the app's Go
   declarations (§9), never maintained by hand — same rule as cubekit §9.4.

---

## 3. Architecture

```
             ┌────────────────────────────────────────────────┐
             │ app package (developer code)                   │
             │   implements cubego.App, param struct w/ tags  │
             └───────────────┬────────────────────────────────┘
                             │ cubego.Run(info, newApp)
             ┌───────────────▼────────────────────────────────┐
             │ cubego (this module)                           │
             │  runtime: main-goroutine frame loop + pump     │
             │  params: reflect-derived schema + snapshots    │
             │  render: RGB565 strip, faces, text, 3D, topo   │
             │  input:  Joystick state machine, IMU (IIO)     │
             ├──────────────┬─────────────────────────────────┤
             │ backend: local           │ backend: remote     │
             │  /run/cube/ctl SEQPACKET │  admin sock (JSONL) │
             │  sealed memfds, SCM_RIGHTS│ + CUBF UDP frames  │
             └──────────────┴─────────────────────────────────┘
```

**Goroutine topology.** Three long-lived goroutines:

- **main** — the frame loop and the only goroutine that touches app state.
  `cubego.Run` is called from `main()` and does not return until shutdown, so
  the app owns no goroutine discipline of its own.
- **reader** — owns the control socket read side; decodes packets/lines into
  typed events on a buffered channel to main. Reliable-tier events are never
  dropped SDK-side; if the channel backs up, the reader blocks and `cubed`'s
  fail-loud disconnect policy (SDS §5.3) is the backstop — same stance as
  cubekit.
- **writer** — serialises all outbound requests (present, set, client.stats)
  so concurrent app goroutines can never interleave partial messages.

Request/response correlation is by `id` with a pending-call map; responses are
delivered to the caller's channel, events to main's pump. Apps may spawn any
goroutines they like; the documented rule is that only `frame`/hook callbacks
may touch the `Frame`/`Ctx` surfaces (enforced by a checked "loop goroutine
id" in debug builds, documented-only in release).

---

## 4. The Go API

### 4.1 App model

```go
package cubego

type App interface {
    // Frame is called once per frame while the app is running
    // (presentable ∧ power-active — the cubekit §3.2 two-axis model).
    Frame(f *Frame)
}

// Optional interfaces — implemented as needed, discovered by type assertion:
type Initializer interface{ Init(ctx *Ctx) error }
type Pausable    interface{ OnPause(ctx *Ctx, causes PauseCauses); OnResume(ctx *Ctx) }
type Stoppable   interface{ OnStop(ctx *Ctx) }

type PauseCauses struct{ FocusLost, Blanked bool }
```

Entry point:

```go
func main() {
    cubego.Run(cubego.AppInfo{
        Name:        "gosnake",
        DisplayName: "Go Snake",
        Version:     version, // ldflags-injected or const
        Category:    cubego.CategoryGame,
        Requires:    cubego.Requires{Inputs: []cubego.Input{cubego.InputJoystick}},
    }, func() cubego.App { return &Snake{} })
}
```

`AppInfo` mirrors `manifest.toml` field for field, including the v7.1 A1
catalog metadata (`Accent`, `Description`, `Preview`, `Players`), `[power]
idle_blank`, `[requires]` and `[overlay]`. cubego fills the SDK-compatibility
field (`cubego = "<module version>"`) itself. `Run` handles the
`-cubego-emit-*` flags (§9.4) before constructing any backend, then selects a
backend, brings up parameters, connects, registers, calls `Init`, and enters
the frame loop.

### 4.2 Lifecycle semantics

cubego adopts cubekit §3.2 wholesale — these are cross-SDK behavioural
invariants, not Rust details:

- **Two-axis run state**: `running = presentable ∧ power_active`,
  `presentable = starting ∨ focused`. The **priming state** is load-bearing:
  the SDS moves a launched session `starting → focused` only on register +
  first present (SDS §5.2), so cubego renders and presents from the first loop
  iteration after `Init`.
- `OnPause` fires on the first cause appearing, `OnResume` on the last cause
  clearing; cause changes while already paused update `ctx.PauseCauses()`
  without re-firing hooks. Hook ordering invariant:
  `Init → (Frame* | OnPause → OnResume)* → [OnPause →] OnStop`.
- **Shutdown budget** against `TimeoutStopSec=1`: SIGTERM → loop exits →
  `OnPause`/`OnStop` → persisted state flushed under the §5.6 flock → exit,
  target ≤ 500 ms. SIGTERM is caught via `signal.Notify` and delivered to the
  pump as a stop message.
- `focus.lost {reason:"stopping"}` synthesises the pause before stop if
  SIGTERM arrives without it.

### 4.3 Frame surface

```go
type Frame struct{ /* opaque */ }

func (f *Frame) Strip() *Surface              // the 384×64 RGB565 shadow buffer
func (f *Frame) Face(face Face) *Surface      // one 64×64 face view (shared pixels)
func (f *Frame) Clear(c color.Color)
func (f *Frame) Set(x, y int, c color.Color)  // strip coordinates
func (f *Frame) Text(face Face, s string, opts ...TextOpt)

// 3D world-space drawing onto the six faces (port of cubekit §6.3):
func (f *Frame) Set3(p Vec3, c color.Color)
func (f *Frame) Splat3(p Vec3, c color.Color, radius float32)
func (f *Frame) Line3(a, b Vec3, c color.Color)

func (f *Frame) Toast(text string, prio ToastPriority)

func (f *Frame) Joystick(seat int) *Joystick  // seat 0 = player 1
func (f *Frame) IMU() IMUSample               // snapshot taken once per frame
func (f *Frame) Params() any                  // frozen typed snapshot (§4.5)

func (f *Frame) DT() time.Duration            // clamped (cubekit §5.2 rule)
func (f *Frame) DTRaw() time.Duration
func (f *Frame) Elapsed() time.Duration
func (f *Frame) Index() uint64
func (f *Frame) SetDamage(r image.Rectangle)  // honoured on local; no-op remote
func (f *Frame) VideoLatency() VideoLatency   // SDS §5.11 rolling stats
```

`Surface` implements `draw.Image` over the RGB565 backing store (with a
color-model conversion on `Set`), so the entire `image/draw`,
`golang.org/x/image/font`, and any Go image library work against a face or the
strip out of the box. This is cubego's equivalent of cubekit's
embedded-graphics integration — interop with the ecosystem's standard drawing
abstraction rather than a bespoke one. Direct `[]byte` access
(`Surface.Pix565()`) is available for hot paths.

The shadow buffer is persistent across frames (nothing clears it), so decay
and trail effects work by construction — same contract as ledcube-py.

Face mapping, `topo` (surface-walking with edge rotation: `Face`, `FacePos`,
`ToWorld`, `ToStrip`, `Step`), `noise` (value/fBm over 3-vectors), and `Rng`
(SplitMix64) are ports of the cubekit modules with identical numeric
behaviour, verified by shared test vectors (§12).

### 4.4 Input

- `Joystick` exposes `Pressed/JustPressed/JustReleased(Button)`,
  `DPad() Direction`, `Axis(Axis) float32`, `Connected() bool` — the same
  state machine semantics as cubekit §8.1, fed from `input.event` /
  `input.snapshot` / `input.device_state` with `input_seq` gap detection and
  snapshot resync (SDS §6.1).
- `IMU()` reads IIO sysfs **once per frame** and returns a value-type sample
  (`Gravity Vec3`, `UpFace Face`, `Shake float32`, `Available bool`). The
  per-frame snapshot is mandatory SDK behaviour, not app discipline — the
  per-call sysfs read was a measured 90× slowdown trap in libcube-ported apps.
  Samples are rotated into the cube axes with `[imu]` from
  `/etc/cube/system.toml`, as in every SDK.
- Reserved keys never arrive (consumed by `cubed`, SDS §5.7.1).

### 4.5 Parameters, presets, persistence

The Go analog of `derive(Params)` is a **tagged struct + reflection**:

```go
type Params struct {
    Speed    float64 `cube:"min=0.1,max=10,default=1.0,unit=x,group=Motion"`
    Palette  string  `cube:"enum=fire|ocean|mono,default=fire"`
    Trails   bool    `cube:"default=true,shareable=false"`
    Accent   Color   `cube:"default=#22AAFF"`
}
```

- `cubego.Run` receives the zero value via `AppInfo.Params`; reflection builds
  the SDS §5.4 declarative schema (types `bool int float string enum color
  vec2 vec3`), validates tags at startup (a bad tag is a startup error, not a
  silent skip), and emits `schema.toml` byte-identically to what validation
  uses (§9.4).
- **Atomic snapshot**: the pump applies `set`/`set-many`/`preset.load` into a
  freshly built struct value and publishes it with `atomic.Pointer[T]`;
  `Frame.Params()` returns the same pointer for the whole frame. Typed access
  via generics: `cubego.P[Params](f)` returns `*Params`.
- Persistence follows SDS §5.6 verbatim: `config.toml` debounced writes under
  the per-app `flock`, schema defaults ⊕ persisted state at boot **before**
  the connection opens; presets are `cubed`-side and arrive as `preset.load`.
- `ChangeSource` decodes `"menu"` (param overlay menu, v7.1-era addition) and
  any future token leniently (principle 3).

### 4.6 Ctx (init and lifecycle hooks)

```go
func (c *Ctx) SetFPS(fps float32)               // default 30, ceiling refresh_hz
func (c *Ctx) Params() *ParamStore               // read/write live store (setup-time)
func (c *Ctx) PauseCauses() PauseCauses
func (c *Ctx) LoadBlob(name string) ([]byte, error)   // per-app persisted blobs
func (c *Ctx) SaveBlob(name string, data []byte) error // atomic, flock-protected
func (c *Ctx) Lifecycle() <-chan LifecycleEvent  // for app goroutines (watch-style)
```

---

## 5. Backends and selection

Selection follows the cubekit §4 table exactly, including the two deliberate
`ConfigError` rows (refuse-to-guess), minus the fallback rows:

| `CUBE_BACKEND` | `CUBE_HOST` | `CUBE_FRAME_HOST` | Backend |
|---|---|---|---|
| `local` | — | — | **Local** |
| `remote` | unix path | `host:port` | **Remote** |
| *(unset)* | unset | unset | **Local** if `/run/cube/ctl` exists, else startup error naming the remote env vars |
| *(unset)* | set | set | **Remote** |
| *(unset)* | one of the two set | | **ConfigError** — refuse to guess |

### 5.1 Local (production: on the Pi, supervised)

SDS §5.1/§6.1 verbatim, in pure Go:

- Connect `/run/cube/ctl`: `unix.Socket(AF_UNIX, SOCK_SEQPACKET, 0)` +
  `unix.Connect`. One JSON object per packet via `unix.Recvmsg`/`unix.Sendmsg`
  (64 KiB max, SDS §5.3).
- `hello` (version gate, §6 below) → `register`.
- Allocate **3 buffers** as sealed memfds: `unix.MemfdCreate(name,
  MFD_ALLOW_SEALING)` + `Ftruncate(49152)` + `Mmap`, then
  `F_ADD_SEALS = SHRINK|GROW|SEAL` (no `F_SEAL_WRITE`) via `unix.FcntlInt`.
- `buffer.register` each, fd attached as `SCM_RIGHTS` ancillary data on the
  same packet (`unix.UnixRights` + `Sendmsg` oob).
- Per frame: render into a free ring buffer, `present {buffer_id, seq,
  damage?}`; recycle on `buffer.release`; `EBUSY` is an SDK bug by
  construction (the ring never presents a non-free buffer).
- Dev-on-Pi unsupervised runs must execute as `cube-app` (SDS §5.3 peer
  credentials); cubego detects the `EBADREQ` rejection and prints the
  `sudo -u cube-app ./myapp` remedy, mirroring cubekit §4.1.

### 5.2 Remote (dev: another machine on the LAN)

SDS §6.2 verbatim:

- Control over the SSH-forwarded admin socket (`net.Dial("unix", CUBE_HOST)`),
  JSON Lines; `register {mode:"remote", session_token}` with a
  `crypto/rand` 16-byte token.
- `CUBH` handshake datagram (36 bytes, exact layout per SDS §6.2) to
  `CUBE_FRAME_HOST`; then one `CUBF` datagram per frame — 16-byte
  little-endian header + 49,152-byte RGB565 payload, one `WriteToUDP` per
  frame, drop-and-count on send-queue errors.
- Pacing gates on **terminal acks** (`present.displayed` ∪ `present.dropped`)
  from the control connection, never on UDP writability; only `displayed`
  feeds latency stats. `client.stats` (sender drops, `last_seq`,
  `video_latency_us`) every 2 s.
- Paused sessions stop rendering (default) — safe because the
  `frame_stream_idle` timer is suspended while paused (SDS §6.2).

The remote backend is also the **cube-less dev loop**: run `cubed` against
`vkms` on a Linux dev host and point `CUBE_HOST`/`CUBE_FRAME_HOST` at it.
This substitutes for cubekit's fallback window in v1 (§1 non-goals).

---

## 6. Protocol compatibility

cubego targets the **SDS v7 surface** on protocol major 1: `hello` sends
`protocol_version: "1.2"`; a major ≠ 1 answer (or `EVERSION`) is a startup
error with a precise message. From the `HelloResult` cubego reads:

- the daemon's advertised minor — features gated on `minor ≥ 2` (event
  subscription surface) degrade gracefully if absent;
- `capabilities.transition_kinds` and `capabilities.overlay` (v7.1 D8) —
  exposed to apps as `ctx.Capabilities()` so an app can degrade deliberately.

Overlay client surface (v7 §5.13/§6.1) is **in scope**: `ctx.AcquireOverlay(z
int, input InputMode) (*Overlay, error)` returns a layer handle with its own
ARGB8888 buffer ring (96 KiB per v7.1 D2, caps 4/connection per D2);
`Overlay.Frame()` presents into the layer; `overlay.dismissed` delivers as a
channel close plus callback. Transitions are carried on `launch`/`focus`,
which apps do not issue; cubego only decodes the related events.

---

## 7. The frame loop

Identical semantics to cubekit §5.1 — main is always a message pump, only
sometimes a frame producer:

```
wait: pump message                       (paused: the only wake-up)
      ∨ (fps tick ∧ free ring buffer)    (running: the frame trigger)
drain pump → main state (always):
  focus.* / power.state → run-state edges → OnPause / OnResume
  stop signal (SIGTERM / app.stop / disconnect) → exit loop → OnStop
  parameter snapshot swap; input events → Joystick; buffer.release +
  terminal acks → pacing, latency stats
if running:
  app.Frame(f) → composite toast queue → present (backend-specific)
```

Pacing: `SetFPS` target (default 30), ceiling `refresh_hz`; `time.Timer`-based
tick, never busy-waiting; `DT()` clamped to `max(2×period, 100ms)`.

---

## 8. What is deliberately absent

- **No async framework surface.** cubekit ships tokio primitives; Go needs
  none — `go func(){}` and channels are the platform. cubego adds only the
  lifecycle watch channel (§4.6) so background goroutines can pause work.
- **No admin-socket verbs** (launch/stop/focus/overlay.text) — app SDK only.
- **No audio, no fallback window, no MIDI** in v1 (§1 non-goals; §13).

---

## 9. Metadata emission and packaging integration

### 9.4-parity emission

`cubego.Run` intercepts, before any backend construction:

```
-cubego-emit-manifest   → manifest.toml   (from AppInfo, incl. v7.1 A1 fields)
-cubego-emit-schema     → schema.toml     (from the params struct tags)
-cubego-emit-unit-dropin→ 50-network.conf (iff Requires.Network)
```

Output is written to `-o <dir>` (default `.`). Because `AppInfo` is plain
data and the params struct is reflected without running app logic, emission is
target-independent — it runs on the build host during packaging, exactly like
cubekit's `--cubekit-emit-*` (cubekit §9.4). `cubectl doctor` validates the
results identically to any other app.

---

## 10. Packaging and deployment

- **Repository:** `LEDCube/cubego` on the project's git server; module path
  on that server. Apps pin the SDK in `go.mod` like any Go
  dependency (git tags; `GOPRIVATE` + the standard ssh insteadOf
  rewrite for the private host).
- **Pin discipline:** cubego follows the app-SDK model of the meta-repo scope
  decision (LEDCube/cube-system#13):
  the meta-repo pins cubego as an SDK component; apps pin their cubego version
  themselves and release independently.
- **App debs:** a cubego app packages like any other app — binary to
  `/usr/libexec/cube/apps/<name>`, emitted `manifest.toml`/`schema.toml` to
  `/usr/share/cube/apps/<name>/` (SDS §7). `debian/rules` runs
  `go build` + the emit flags; the meta-repo toolchain builds it via
  `scripts/build.sh --src <dir>`, but a plain
  `GOARCH=arm64 go build` on any host produces the same binary.
- **No runtime package.** Like cubekit, cubego ships no `.so` and no deb of
  its own; each app statically links its copy (Go's default).

---

## 11. Contract map (cubego ↔ SDS)

| cubego surface | SDS |
|---|---|
| local transport, sealed memfds, buffer ring | §5.1, §6.1 |
| hello/register, peer credentials, error codes | §5.3 |
| two-axis run state, priming, pause causes | §5.2, §5.12 (semantics per cubekit §3.2) |
| params snapshot, schema, seq | §5.4 |
| presets, persistence, flock | §5.5, §5.6 |
| Joystick over input.event/snapshot, seq resync | §5.7.1, §6.1 |
| IMU via IIO | §5.7 |
| remote backend (CUBH/CUBF, latest-frame-wins) | §6.2 |
| overlays (ARGB8888, caps, dismissed), capabilities | §5.13, §6.1, v7.1 D2/D7/D8 |
| manifest incl. catalog metadata, emission | §7.2, v7.1 A1–A3 |
| video latency, client.stats | §5.11 |

---

## 12. Validation milestones

- **M0 — protocol core.** Wire types + both transports against a live `cubed`
  (vkms): hello/register, buffer ring, present/release, param round-trip.
  Acceptance: a Go `paramspy` equivalent (journal-prints its live params)
  proves `cubectl set` propagation on-device — the established acceptance
  pattern from the catalog-metadata work.
- **M1 — render + input.** Surfaces, faces, text, 3D helpers, topo/noise/rng
  with **shared test vectors** exported from cubekit (golden files checked
  into both repos) so the ports are provably value-identical. `gosnake`
  example app playable via the remote backend.
- **M2 — lifecycle + params.** Pause/resume/stop edge cases against real
  `cubed` (focus switch, blank/wake, SIGTERM budget); schema/manifest
  emission validated by `cubectl doctor`.
- **M3 — local backend on hardware.** `gosnake` as a supervised `.deb` on the
  cube; HiL acceptance per the review-on-device flow (deploy, input-emulator
  drive, framebuffer capture).
- **M4 — overlays + polish.** Client overlay surface, capability degrade,
  docs chapter in the handbook.

Each milestone lands PR-gated in the cubego repo; the meta-repo pin and a
handbook packaging-chapter update follow M3.

---

## 13. Open questions

- **Fallback window.** Is a native cube-less window (e.g. ebiten- or
  gioui-based) worth its dependency weight, or does remote-against-vkms stay
  the permanent answer? Deferred until real friction is observed.
- **Generics vs `any` for the params snapshot.** `cubego.P[Params](f)` is
  type-safe but infects `Run`'s signature if pushed further; v1 keeps
  `AppInfo.Params any` + one generic accessor. Revisit if it grates.
- **Shared conformance suite.** M1's golden vectors cover the math ports; a
  cross-SDK *protocol* conformance harness (record/replay against a mock
  `cubed`) would benefit all three SDKs and belongs upstream in the core repo
  rather than in cubego. Tracked separately.
- **Minimum Go version.** Proposal: the current stable at M0 minus one
  (`go 1.24` directive), bumped freely while pre-1.0.
