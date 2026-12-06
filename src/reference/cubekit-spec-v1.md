# cubekit — Rust SDK Specification

**Status:** Draft v1 for review
**Author:** Björn Hauffe (drafted in design dialogue with Claude)
**Date:** 2026-06-10
**Governing documents:** SDS v5 + SDS v6 delta (resident apps, focus events, extended blanking)
**Relationship to libcube:** independent sibling, not a binding

---

## 1. Purpose and positioning

cubekit is the **Rust-native application SDK for Cube 2.0**. It is the second
client of the system contracts defined in the SDS — the control plane, the
buffer/present state machine, the declarative parameter schema, the systemd
lifecycle — and the first one designed *forward* instead of *backward*:

- **libcube (C++)** exists to port Cube 1.x apps. It preserves the
  `CubeApplication` / `MatrixApplication` source surface so old code moves
  cheaply. That is its scope, and it keeps it.
- **cubekit (Rust)** exists to make *new* apps easy and comfortable. It owes
  nothing to the 1.x API. Where a better mental model exists than the one
  libcube inherited, cubekit uses the better model. Its only hard constraints
  are the wire and filesystem contracts of the SDS, which are shared with
  libcube and `cubed` and are not renegotiated here.

cubekit serves three app archetypes, and its "commonly useful abstractions"
are chosen by what these three actually need:

| Archetype | Examples | What it leans on |
|---|---|---|
| **Animations** | flowing particles, fluids, generative art | 3D surface rasterizer, simulation `dt`, IMU gravity in cube frame, audio analysis, parameters as the artistic tuning surface |
| **Games** | Snake, Breakout reinterpreted on the cube's topology | face/edge topology layer, joystick state with edge detection, pause-on-focus-loss, presets as difficulty/level settings |
| **Info / dashboard apps** | Home Assistant panels, weather, energy monitor | embedded-graphics text/widgets, embedded tokio runtime (`Resource`, tasks, event drains), toasts, idle-blank opt-in, declared network capability (`requires.network`, SDS v6 §3), low-fps / damage-aware rendering |

cubekit **reuses the existing Rust protocol crates** from the cubed workspace
(`cube-proto` for control messages, frame headers, and the handshake datagram;
`cube-config` for manifest/schema types). It reimplements no wire format.

### Non-goals

- Source compatibility with libcube or Cube 1.x. Porting C++ apps is libcube's
  job.
- A compositor/overlay API. Until `cubed` grows overlay planes (SDS §11.2),
  the focused app owns the whole display; cubekit's render abstraction is
  nevertheless written against a *surface*, not "the display", so overlays can
  arrive later without an API break.
- A general game engine. cubekit is a frame loop with batteries, not an ECS.

---

## 2. Design principles

1. **The frame loop is synchronous and deterministic; the runtime owns all
   I/O.** App state lives on the main thread. Nothing in the render path
   awaits, locks across threads, or blocks on a socket.
2. **Ownership over locking.** Async tasks receive owned data and send owned
   results back over channels. App authors never write `Arc<Mutex<…>>`.
3. **Latest-value-wins, everywhere.** Parameters, async resources, input
   state, and frames all share one semantics: the frame reads a consistent
   snapshot taken at its start. This is the SDS §5.4 atomic-snapshot rule,
   generalised to everything that enters a frame.
4. **One code path, three backends.** Local, remote, and fallback are
   transport strategies behind one API. App code cannot tell them apart, and
   backend selection is explicit and table-driven — ambiguous configurations
   are a startup error, not a heuristic guess (lesson from deviation report
   A9).
5. **Declarative everything, from one source of truth.** The parameter schema,
   the app manifest, and the typed snapshot all derive from the same Rust
   items. Code and `schema.toml` cannot drift.
6. **Stand on the ecosystem.** embedded-graphics for 2D, tokio for I/O, cpal
   for audio, gilrs/winit for the dev window. Bespoke code is reserved for
   what nothing else provides: the cube topology, the 3D surface rasterizer,
   the protocol client.
7. **Respect the budgets.** `TimeoutStopSec=1` (SDS §5.2) is a contract:
   shutdown completes in ≤ 500 ms. `TasksMax=64`, `CPUQuota=200%`,
   `MemoryMax=256M` size the default thread and buffer choices.
8. **Fail loud at the edges, never in the loop.** Configuration, registration,
   and schema errors abort startup with precise messages. Inside the loop,
   degraded inputs (controller unplugged, stale resource, IMU absent) are
   visible states the app can render, not panics.

---

## 3. App model and lifecycle

### 3.1 The `App` trait

```rust
pub trait App: Sized {
    type Params: Params;                       // derived; see §9

    /// Once, before the first frame. Allocate state, spawn tasks, load assets.
    fn init(ctx: &mut Ctx<Self::Params>) -> anyhow::Result<Self>;

    /// Every frame while running (presentable ∧ power-active, §3.2).
    fn frame(&mut self, f: &mut Frame<Self::Params>);

    /// The app stopped running — the first pause cause appeared. Default: no-op.
    fn on_pause(&mut self, _ctx: &mut Ctx<Self::Params>, _causes: PauseCauses) {}

    /// The app is running again — the last pause cause cleared. Default: no-op.
    fn on_resume(&mut self, _ctx: &mut Ctx<Self::Params>) {}

    /// Shutdown initiated. Hard budget: milliseconds, no network goodbyes.
    fn on_stop(&mut self, _ctx: &mut Ctx<Self::Params>) {}
}

/// Why the app is not running. Causes are independent flags: both can hold at
/// once and they clear independently. Hooks fire on the running ⇄ paused edge
/// only (§3.2); cause changes while already paused update `ctx.pause_causes()`
/// without re-firing hooks.
pub struct PauseCauses { pub focus_lost: bool, pub blanked: bool }
```

Entry point:

```rust
#[cubekit::main(app = VoxelSand)]
const fn info() -> AppInfo {
    AppInfo {
        name: "voxel-sand",
        display_name: "Voxel Sand",
        version: env!("CARGO_PKG_VERSION"),
        category: Category::Animation,
        idle_blank: false,                  // manifest [power] idle_blank   (SDS v6 §2)
        requires: Requires {
            inputs: &[Input::Joystick],     // manifest [requires] inputs
            sensors: &[Sensor::Imu],        // manifest [requires] sensors
            network: false,                 // manifest [requires] network  (SDS v6 §3)
        },
        ..AppInfo::defaults()               // const fn; Default::default isn't const
    }
}
```

The `#[cubekit::main]` macro expands to the real `main`: it handles the
`--cubekit-emit-*` flags **before** constructing any backend, runtime, or app
state (§9.4), then calls `cubekit::run::<VoxelSand>(info())`. The macro
**requires `info()` to be a `const fn`** — app metadata must be
const-evaluable so that emission is target-independent (§9.4).

`AppInfo` mirrors `manifest.toml` field for field — `[app]` metadata, the
`[requires]` table (`inputs`, `sensors`, `network`), and the `[power]
idle_blank` flag; cubekit fills the `cubekit = "<crate version>"`
SDK-compatibility field automatically. The manifest file and the network
systemd drop-in are *emitted from* `AppInfo` (§9.4), never hand-maintained.

### 3.2 Lifecycle mapping and guarantees

**Two-axis run state.** Focus and display power are independent axes — the SDS
is explicit that blanking does not change focus, so `focus.*` and `power.state`
events interleave freely. cubekit derives one app-facing state from the pair:

```
running  =  presentable ∧ power_active        presentable  =  starting ∨ focused
```

The `starting` term is the **priming state**, and it is load-bearing: the SDS
moves a launched session `starting → focused` only on *register + first
present* (SDS §5.2 launch sequence), so a frame loop gated on `focused` alone
would wait for a focus that its own first present is supposed to trigger — a
startup deadlock. cubekit therefore renders and presents from the first loop
iteration after `init`; the first accepted present flips the session to
`focused`, which changes the *reason* `presentable` holds but not its value,
so no lifecycle hook fires on that transition. (A blanked display cannot hold
the priming state hostage either: launching touches focus, which wakes the
display per SDS §5.12, so `power_active` holds for a fresh launch.)

`on_pause` fires only on the `running → paused` edge (the *first* cause
appears); `on_resume` fires only on the `paused → running` edge (the *last*
cause clears). Cause changes while already paused — e.g. the display blanking
while the app is already unfocused — never re-fire hooks; they update the
`PauseCauses` flag set, queryable via `ctx.pause_causes()` and observable from
tasks via the lifecycle watch (§7.2).

| Hook | Fired by | Notes |
|---|---|---|
| `init` | startup phase 5 (§3.3) — after registration succeeded and the initial parameter snapshot is live | Runs before the first frame. `Err` is a post-registration startup failure (§3.4). |
| `frame` | each frame while **running** — including the priming state, where `presentable` holds via `starting` | Paced by fps target and buffer availability (§5). Never called while paused. |
| `on_pause` | first cause appears: `focus.lost` (SDS v6 §1.3) sets `focus_lost`; `power.state {blanked}` sets `blanked` | Receives the `PauseCauses` at the transition. Tokio tasks keep running. While paused: no `frame` calls, no presents — but the main loop keeps pumping control/runtime messages (§5.1). |
| `on_resume` | last cause clears: `focus.gained` / `power.state {active}` | A fresh parameter snapshot is applied **before** `on_resume`. If the resume includes `focus.gained`, the `input.snapshot` that follows it (SDS v6 §1.3) is applied first too; a **power-only wake carries no snapshot** — the app held focus throughout, so input state is already current, and the wake-triggering input event is consumed by `cubed` (SDS §5.12). The first `frame` after resume gets a clamped `dt` (§5.2). |
| `on_stop` | SIGTERM (supervised), `app.stop` event (dev mode), or reliable-event disconnect by `cubed` | Same path for all three. |

**Ordering invariants** (cubekit guarantees these regardless of backend):

```
init → ( frame* | on_pause → on_resume )* → [on_pause →] on_stop
```

- `on_pause` and `on_resume` strictly alternate **by construction**: they are
  the edges of the single derived `running` state, so any interleaving of
  focus and power events reduces to clean pause/resume pairs.
- `on_stop` is always preceded by `on_pause` if the app was running
  (pause-before-stop; `cubed` cooperates via `focus.lost {reason:"stopping"}`,
  and cubekit synthesises the pause if SIGTERM arrives without it).
- After `on_stop` returns, no hook runs again.

**Shutdown budget** (against `TimeoutStopSec=1`): signal → frame loop exits at
the next iteration → `on_pause`/`on_stop` on the main thread → persisted state
flushed (`config.toml` under the §5.6 flock; debounced writer forced) →
`runtime.shutdown_timeout(300 ms)` aborts stragglers → exit. Target ≤ 500 ms
end-to-end. Apps that exceed the budget are SIGKILLed by systemd — documented,
not defended against.

### 3.3 Startup phases

cubekit's boot order follows SDS §5.6 — parameters are app-owned and exist
*before* the daemon hears from the app:

```
1. argv handling        #[cubekit::main] handles --cubekit-emit-* and exits (§9.4);
                        backend selection per the §4 table
2. parameter bring-up   schema defaults ⊕ persisted config.toml → initial snapshot
                        published (no connection yet; SDS §5.6 boot flow)
3. control bring-up     connect → hello (version gate, §3.5) → register
4. transport bring-up   buffer registration (local) / CUBH frame handshake
                        (remote) / nothing (fallback)
5. App::init            app state, task spawning, asset loading
6. frame loop           starts in the priming state (§3.2): frames render and
                        present immediately; the first accepted present moves
                        the session starting → focused (SDS §5.2)
```

Failures in phases 1–3 are *pre-registration* errors: precise message on
stderr, non-zero exit; for supervised launches `cubed` reports its normal
registration timeout. Failures after a successful `register` are
*post-registration* startup failures: a phase 4 error is a **transport startup
failure** (buffer registration and remote frame binding happen *after*
registration — `cubed` already knows the app), and a phase 5 `init` error is
the app-level case (§3.4). Both log precisely and exit non-zero; `cubed`
observes the control-connection EOF and applies its normal crash path
(SDS §5.2).

### 3.4 Error model

- **`init` is the only fallible hook** (`anyhow::Result<Self>`). An `Err` is a
  **post-registration startup failure**: cubekit logs the error chain, exits
  non-zero, and `cubed` observes the control-connection EOF and applies its
  normal crash path (SDS §5.2). It is *not* a registration failure —
  registration already succeeded in phase 3 (§3.3).
- **`frame`, `on_pause`, `on_resume`, `on_stop` return `()`.** Fallible app
  logic inside the loop handles its own errors as renderable states
  (principle 8): a dashboard draws its "fetch failed" panel; it does not
  return an error to the SDK.
- **Panics are not caught.** cubekit does not wrap hooks in `catch_unwind`. A
  panic in any hook unwinds out of the frame loop and terminates the process
  with a non-zero exit, and **`on_stop` does not run after a panic** — app
  invariants may be broken, and running user code on broken state is worse
  than skipping it. cubekit installs a panic hook that logs the panic
  message, app name, and frame index to stderr (the journal) before the
  unwind proceeds.
- **Persistence under panic:** the debounced `config.toml` writer runs on the
  runtime thread with owned data and attempts a best-effort flush during
  teardown, but the SDS §5.6 durability contract (debounced writes may lose
  the last few minutes) is the only guarantee. Apps must not rely on
  `on_stop` for correctness.

### 3.5 Protocol compatibility: v6 only

cubekit targets SDS v6 **exclusively**. The `hello` handshake's protocol
version is checked in startup phase 3; a `cubed` that does not speak the v6
surface (`focus.lost` / `focus.gained`, residency semantics, the `[requires]
network` manifest field) is a startup error with a precise message — not a
degraded mode. Backward compatibility is explicitly not a cubekit goal (that
is libcube's scope), and no fallback behaviour exists to test or maintain.

---

## 4. Execution modes (backends)

One binary, three transports. Selection is explicit and ambiguity is fatal:

| `CUBE_BACKEND` | `CUBE_HOST` | `CUBE_FRAME_HOST` | Backend |
|---|---|---|---|
| `local` | — | — | **Local** (`/run/cube/ctl`) |
| `remote` | unix path (forwarded admin socket) | `host:port` | **Remote** |
| `fallback` | — | — | **Fallback** (window) |
| *(unset)* | unset | unset | **Local** if `/run/cube/ctl` exists, else **Fallback** |
| *(unset)* | set | set | **Remote** |
| *(unset)* | set | unset | **ConfigError** — refuse to guess |
| *(unset)* | unset | set | **ConfigError** |

(The two `ConfigError` rows are deliberate: deviation report A9 documented the
cost of a lenient heuristic here. cubekit prints the exact table row it
matched at startup, at `info` level.)

### 4.1 Local (production: on the Pi, supervised)

SDS §5.1/§6.1 verbatim: connect `/run/cube/ctl` (`SOCK_SEQPACKET`, via
`tokio-seqpacket`), `hello` + `register`; allocate **3 buffers** as sealed
memfds (`memfd_create` + `F_SEAL_SHRINK|GROW|SEAL`, no `F_SEAL_WRITE`);
`buffer.register` each with `SCM_RIGHTS`; per frame, render into a free ring
buffer and send `present {buffer_id, seq, damage?}`; recycle on
`buffer.release`. Dev-on-Pi note: an unsupervised run must execute as the
`cube-app` user (`sudo -u cube-app ./myapp`) per SDS §5.2 peer-credential
rules; cubekit detects the `EBADREQ` rejection and prints that exact remedy.

### 4.2 Remote (dev: another machine on the LAN)

SDS §6.2 verbatim: control over the SSH-forwarded admin socket
(`register {mode:"remote", session_token}`), frames as one `CUBF` UDP datagram
per frame to `CUBE_FRAME_HOST` after the `CUBH` handshake; one `sendto()` per
frame, drop-and-count on `EAGAIN`/`ENOBUFS`. Pacing is gated on **terminal
acks** from the control connection — every accepted frame eventually
terminates as `present.displayed` *or* `present.dropped` (`too_late`,
`fragmented`, `focus_lost`), and either unblocks the loop, so a dropped frame
can never stall pacing; the gate is never UDP writability. Only
`present.displayed` feeds the latency statistics (§5.3). cubekit emits
`client.stats` (sender drops, `last_seq`, `video_latency_us`) every 2 s.
A **paused** remote session is exempt from the §6.2 `frame_stream_idle`
teardown — the 30 s UDP idle timer is suspended while paused and re-armed on
`focus.gained` (SDS v6 §1.5) — so cubekit's default stop-rendering-while-paused
behaviour is safe for resident remote apps; liveness while paused is the open
control connection.
Wire types come from `cube-proto` (`frame_header`, `handshake_datagram`) —
already round-trip tested in the cubed workspace.

### 4.3 Fallback (dev: no cubed, no DRM, no Pi)

The mode that makes `git clone && cargo run` show pixels.

- **Window**: `winit` + `softbuffer` (pure Rust, no SDL dependency). Renders
  the unwrapped 384×64 strip at an integer scale (default 8×), with face
  boundaries and labels optionally overlaid (`F1` toggles). A cross-layout
  (unfolded cube) view is a stretch goal, not v1.
- **Frame clock**: simulated vblank at the configured fps; `present.displayed`
  latency is synthesised so `video_latency()` returns plausible values.
- **Input**: keyboard mapping (arrows/WASD → `ABS_X/ABS_Y`, `Z/X` → `BTN_A`/
  `BTN_B`, `Enter` → `BTN_START`, …) plus real gamepads via `gilrs`. The
  mapping feeds the same `Joystick` state machine the other backends use.
- **Lifecycle simulation**: `F2` toggles focus loss/gain, `F3` toggles
  blank/wake — `on_pause`/`on_resume` are testable without a cube.
- **Parameters**: fully functional via the **local admin socket** (§10);
  presets read/write under `$XDG_DATA_HOME/cubekit/<app>/presets/`, persisted
  state under `$XDG_DATA_HOME/cubekit/<app>/config.toml` — same formats, same
  flock discipline as the Pi paths.
- **Sensors**: IMU returns a configurable static gravity vector (default −Z);
  audio capture uses the host microphone via cpal if present, else silence.

(On a Linux dev host, running real `cubed` against `vkms` remains the
higher-fidelity option; fallback is for the zero-infrastructure loop.)

---

## 5. The frame loop

### 5.1 Anatomy of a loop iteration

The main loop is **always a message pump and only sometimes a frame
producer**. Draining is never gated on `running`: while paused there is no fps
tick and no buffer wait — the main thread parks on the runtime channel — but
`focus.*` / `power.state` events (which drive the §3.2 run-state edges and
hooks), parameter snapshots, stop signals, and task/`Resource`/event
deliveries are processed promptly, never deferred to a frame that, while
paused, will not come.

```
wait: runtime message                    (paused: the only wake-up)
      ∨ (fps tick ∧ free ring buffer)    (running: the frame trigger; the main
  │                                       thread sleeps here, nowhere else)
drain runtime → main-thread state:       (always — running or paused)
  • focus.* / power.state → run-state edges → on_pause / on_resume (§3.2)
  • stop signal → exit loop → on_stop path (§3.2 shutdown)
  • parameter snapshot swap (if changed)         (SDS §5.4 semantics)
  • input events → Joystick state machine
  • buffer.release + terminal present acks (displayed | dropped) → pacing, latency stats
  • Resource/Task/Event deliveries staged for the next frame
  │
if running:                              (else: back to wait)
  app.frame(&mut Frame)                  (synchronous; owns &mut App)
    │
  composite toast queue over the frame   (§6.5)
    │
  present (backend-specific: SEQPACKET present / UDP sendto / window blit)
```

### 5.2 Pacing

- `ctx.set_fps(f32)` — target frame rate; default 30. The effective ceiling is
  the system `refresh_hz` (SDS §8); cubekit never busy-waits.
- `Frame::dt(&self) -> Duration` — wall time since the previous frame,
  **clamped** to `max(2 × frame_period, 100 ms)` so a debugger pause or a long
  resume gap cannot explode a physics step. `Frame::dt_raw()` exposes the
  unclamped value for apps that want it.
- `Frame::elapsed()`, `Frame::frame_index()` — since `init`.
- Damage: `frame.set_damage(Rect)` opt-in for low-fps dashboards. Honoured on
  the **local** backend (`present {damage}`, SDS §6.1) and by the fallback
  window blit; on the **remote** backend it is a documented no-op in v1 — the
  `CUBF` datagram always carries the full payload (SDS §6.2), and a damage
  field would require a UDP header revision. Default is full-frame damage.

### 5.3 Latency and load accessors

First-class from day one (these were the gaps A2–A4 in the deviation report):

```rust
frame.video_latency() -> VideoLatency   // rolling present→displayed stats, SDS §5.11
frame.load() -> f32                     // fraction of frame budget used, rolling mean
```

`video_latency().mean` is the documented audio-delay value for music-reactive
apps (SDS §5.11 pattern). Run-state and power are deliberately **not** `Frame`
accessors: `frame` only executes while the app is running, so a power-state
getter there would almost always answer `Active`. The `powerState` analogue of
deviation A4 lives where paused-time code actually executes — `Ctx`:
`ctx.pause_causes()` for hooks, the lifecycle watch (§7.2) for tasks.

---

## 6. Rendering

### 6.1 Surfaces and embedded-graphics

The drawing substrate is **`embedded-graphics`** (`DrawTarget` with
`Color = Rgb565` — the native wire format, so drawing is zero-conversion):

```rust
let strip: &mut Strip = frame.strip();          // 384×64, DrawTarget<Color = Rgb565>
let face:  &mut FaceView = frame.face(Face::Top); // 64×64 view, correctly oriented
```

What this buys for free: primitives, `Text` with the eg font ecosystem
(`embedded-graphics` mono fonts, `u8g2-fonts`), `embedded-layout`, `tinybmp` /
`tinyqoi` image loading — the entire toolkit dashboards need, none of it
written or maintained by us.

`FaceView` applies the face's orientation transform, so `(0,0)` is each face's
own top-left as physically observed, regardless of where the face sits in the
strip. Raw access (`frame.pixels_mut() -> &mut [Rgb565]`) exists for bulk
effects and shader-style loops.

Surfaces are **views, not ownership claims** — the API never promises "you own
all 384×64 pixels", keeping the door open for compositor overlays (SDS §11.2)
without breaking apps.

### 6.2 Cube topology (the game layer)

Bespoke, because nothing on crates.io knows our cube. One module,
`cubekit::topo`, owns the geometry that every 1.x game hand-rolled:

```rust
pub enum Face { Front, Right, Back, Left, Top, Bottom }

/// A surface pixel. Always valid: coordinates are private, range 0..=63 each.
/// Invalid face positions are unrepresentable.
pub struct FacePos { /* face + checked x, y */ }

impl FacePos {
    pub const fn new(face: Face, x: u8, y: u8) -> Option<FacePos>; // None if x|y > 63
    pub fn face(&self) -> Face;   pub fn x(&self) -> u8;   pub fn y(&self) -> u8;
}

/// Step one pixel in `dir`; walking off an edge continues on the adjacent
/// face with position AND heading correctly rotated.
pub fn step(pos: FacePos, dir: Dir) -> (FacePos, Dir);

pub fn neighbor(face: Face, edge: Edge) -> (Face, Edge, Rotation);
pub fn to_strip(pos: FacePos) -> Point;          // face space → strip space
pub fn to_world(pos: FacePos) -> Vec3;           // face space → cube surface ℝ³
pub fn from_world(p: Vec3) -> Option<FacePos>;   // surface projection
```

`step` is the snake-crosses-an-edge primitive; `to_world`/`from_world` connect
the 2D game layer with the 3D animation layer and the IMU's gravity vector.
Because `FacePos` is checked at construction, the topology functions are
**total**: `step`, `to_strip`, and `to_world` never see — and never produce —
an out-of-range coordinate, and carry no panicking range checks downstream.
The strip↔face mapping and edge adjacency table are defined here **once**,
property-tested (every edge walk is reversible; four rotations compose to
identity), and used by `FaceView`, the rasterizer, and apps alike.

### 6.3 The 3D surface layer (the animation layer)

As in libcube, the cube is **not volumetric**: the 64³ voxel space is virtual
scaffolding, and only surface voxels produce pixels (SDS §4.3). cubekit's 3D
API is a pure CPU rasterizer over `topo`:

```rust
frame.set_pixel_3d(p: Vec3, color: Rgb565);          // nearest surface pixel
frame.splat_3d(p: Vec3, color: Rgb565, radius: f32); // anti-aliased, energy-preserving
frame.line_3d(a: Vec3, b: Vec3, color: Rgb565);
cubekit::topo::is_on_surface(p: Vec3) -> bool;
```

`splat_3d` is the particle-system workhorse (the `setPixelSmooth3D`
equivalent, renamed for what it does). A `cubekit::particles` helper (fixed
capacity, integrator with `dt`, per-particle color/age, gravity from a `Vec3`)
covers the standard flowing-particles shape so each animation doesn't rebuild
it; anything fancier is app code.

### 6.4 Color utilities

`Rgb565` is the working type end-to-end. Helpers: `hsv(h, s, v) -> Rgb565`,
gradient/palette types (`Palette` is also a parameter type, §9), `lerp`,
optional gamma-corrected blending behind a feature (measured before default-on
— Pi CPU budget rule).

### 6.5 Toasts (in-app notifications)

The agreed near-term notification model — the app shows notifications inside
its own owned screen:

```rust
frame.toast(Toast::banner("PV: 3.2 kW exporting").for_secs(5));
frame.toast(Toast::fullscreen(icon, "Doorbell").for_secs(3).priority(High));
```

SDK-managed queue, one visible at a time, priority-ordered, composited *after*
`frame()` returns so the app never repaints around it. Styles in v1: `banner`
(bottom strip of each face or of the front face) and `fullscreen`. When
`cubed` eventually grows real overlays, `toast` is the API that migrates —
app code unchanged.

---

## 7. Async model (embedded tokio)

### 7.1 Topology

- **Main thread** — owns the `App` struct, runs all hooks. Never awaits.
- **Runtime thread** — one dedicated OS thread running a `current_thread`
  tokio runtime (opt-in `multi_thread` via `AppInfo` for the rare async-CPU
  app). Default footprint: 2 threads + a blocking pool capped at 4 — sized
  against `TasksMax=64` / `CPUQuota=200%`.

The runtime is also the **SDK's I/O brain**: the control-plane client (either
socket type), the UDP frame sender, the fallback admin-socket server, signal
handling, `client.stats` emission, and the param/input/release decoding all
run there as tasks. Everything crosses to the main thread as owned messages,
drained by the §5.1 message pump — once per frame while running, promptly on
arrival while paused.

### 7.2 App-facing primitives

Three primitives for three data shapes:

```rust
// One-shot work. Poll the handle from a later frame. Drop = abort.
let task: Task<Image> = ctx.spawn(async move { load_image(path).await });
if let Some(img) = task.take() { … }

// Recurring fetch / subscription → latest-value snapshot. The dashboard workhorse.
let grid: Resource<GridStats> =
    ctx.resource(secs(10), move || fetch_grid(url.clone()));
if let Some(g) = grid.get() { … }          // &T of the latest success
grid.age();  grid.last_error();             // staleness/error UI without panics

// Events (things that happen), drained in order each frame.
let (tx, alerts): (EventSender<Alert>, EventDrain<Alert>) = ctx.events();
ctx.spawn(mqtt_loop(tx));
for alert in alerts.drain() { frame.toast(…); }
```

Plus `ctx.spawn_blocking` for CPU-heavy work, and `ctx.lifecycle_watch() ->
watch::Receiver<LifecycleState>` so long-lived tasks can adapt
(`LifecycleState` carries the derived `running` flag plus the current
`PauseCauses`, §3.2; a `Resource` takes an optional `paused_interval` and
stretches its poll automatically while the app is paused, whatever the cause).

`Resource` is `tokio::sync::watch` underneath: latest-value-wins, read once
per frame — deliberately the same semantics as the parameter snapshot and the
display path itself. `Resource::from_stream` adapts an async `Stream` (MQTT
subscription, websocket) with each item replacing the value.

Composition with parameters is first-class: a `Resource`'s interval or URL may
be read from the param snapshot, so `cubectl set dashboard poll_sec=5` retunes
a live fetch loop with no app code.

### 7.3 What is deliberately absent

No `async fn frame`. Render-path awaits are scheduling jitter, and moving app
state onto the runtime would force shared-state locking into app code —
violating principles 1–2. Apps that want concurrency express it as tasks
feeding the next frame.

---

## 8. Input

### 8.1 Joystick / controller

One state machine, fed per backend: **local** — control-plane `input.*`
events; **remote** — control-plane `input.*` events (a focused remote app
receives the Pi controller's forwarded input like any other focused app,
SDS §5.7.1/§9) *or* an optional dev-machine gamepad read locally via gilrs,
which never round-trips through `cubed`; **fallback** — gilrs + keyboard.

On the remote backend the two sources are **prioritised, not merged**: while a
dev-machine gamepad is connected it is the *sole* source — control-plane
input events are discarded, not interleaved — and when no local pad is
present, the forwarded Pi controller feeds the state machine. There is no
event-level merge of two live sources, so button/axis state, `connected()`,
and `events()` ordering are always those of exactly one device. Source
switches are clean by construction: on either handover (pad plugged in, pad
removed) cubekit synthesises release events for everything held on the
outgoing source before the incoming source's events apply — apps never see a
button stuck across the switch. During a remote dev session the Pi's own
controller and a gamepad on the desk therefore both work; the desk pad simply
wins while it is plugged in:

```rust
let j = frame.input();
j.pressed(Button::A);  j.just_pressed(Button::A);  j.just_released(Button::A);
j.axis(Axis::X) -> f32;            // −1.0..1.0, deadzone applied (configurable)
j.dpad() -> Option<Dir>;           // digital + analog-folded
j.connected() -> bool;             // input.device_state
for ev in j.events() { … }         // ordered, for apps that need event timing
```

Buttons/axes are named, not coded: `Button::A` maps from `BTN_A` (and from the
keyboard/gilrs tables in fallback). Reserved keys (Back/Home/Power) never
reach apps — by construction on the Pi, and the fallback backend reserves
matching keys for its lifecycle simulation. `input.snapshot` resync,
synthesized releases on focus change, and `input.dropped` recovery (SDS §5.3,
§5.7.1) are handled inside the SDK; apps only ever see consistent state.

### 8.2 IMU

Direct IIO access on the Pi (the `DeviceAllow=/dev/iio:*` path, SDS §5.2),
with the `[imu]` orientation correction from `/etc/cube/system.toml` applied —
the `applyOrientation` lineage from Cube 1.x. The surface is semantic:

```rust
let imu = frame.imu();
imu.available() -> bool;
imu.gravity() -> Vec3;          // unit vector, cube frame, orientation-corrected
imu.acceleration() -> Vec3;     // linear accel, gravity removed
imu.angular_velocity() -> Vec3;
imu.up_face() -> Face;          // dominant face — connects to topo / game logic
imu.shake() -> Option<ShakeEvent>;
```

`gravity()` in the cube frame is *the* animation primitive: particles flow
downhill when the physical cube tilts. Fallback returns the configured static
gravity with `available() == false` distinguishable from "flat on the table".

### 8.3 Audio

App-local end to end (SDS §5.8), via **cpal** (ALSA on the Pi — works headless
under the system service without the SDL env shim; CoreAudio on macOS).
Capture is opt-in with an analysis chain, because raw samples are not what
animation authors want:

```rust
ctx.audio_capture(AudioAnalysis {
    bands: 16,                  // log-spaced FFT bands
    beat_detection: true,
    ..Default::default()
})?;

let a = frame.audio();
a.rms();  a.peak();
a.bands() -> &[f32];            // smoothed, 0.0..1.0
a.beat() -> Option<Beat>;       // onset + estimated BPM confidence
```

Analysis (FFT via `rustfft`, smoothing, onset detection) runs on the runtime's
blocking pool; the frame reads the latest snapshot. Playback is not abstracted
in v1 — apps use `rodio`/cpal directly — but the documented audio-sync pattern
is `video_latency().mean` as the audio delay (SDS §5.11).

---

## 9. Parameters, presets, persistence

### 9.1 The derive

One struct is the schema, the snapshot type, and the typed accessor:

```rust
#[derive(Params)]
#[params(schema_version = 1)]
pub struct SandParams {
    /// Number of simulated grains.
    #[param(default = 4_000, min = 100, max = 20_000, step = 100, group = "simulation")]
    pub particles: u32,

    /// Gravity multiplier applied to the IMU vector.
    #[param(default = 1.0, min = 0.0, max = 4.0, shareable)]
    pub gravity_scale: f32,

    /// Color palette.
    #[param(default = Palette::Fire, shareable)]
    pub palette: Palette,          // fieldless enum with #[derive(ParamEnum)]

    #[param(readonly, default = env!("CARGO_PKG_VERSION"))]
    pub build: String,
}
```

- **Every field declares its default in the attribute** (`default = <literal
  or const expression>`); the derive *generates* the struct's `Default` impl
  from these. There is no fallback to a hand-written `Default` — defaults are
  part of the emitted schema and must be const-evaluable (§9.4).
- Doc comments become `description`; `group`/`label` metadata via attributes.
- Type mapping to the SDS §5.4 schema: `bool`→`bool`, integer types→`int`,
  `f32/f64`→`float`, `String`→`string`, `ParamEnum`→`enum`, `Rgb565`/`Color`→
  `color`, `Vec2`→`vec2`, `Vec3`→`vec3`. Anything else is a compile error —
  the schema language is the contract, not Rust.
- `shareable`, `readonly`, `required`, `min`/`max`/`step`/`unit` map 1:1 to
  schema fields. Validation/clamping is generated; there is no imperative
  validation hook (SDS §5.4: declarative only).

### 9.2 Runtime semantics

The generated code implements the SDS contract: the control side (runtime
thread) validates and publishes new snapshots (`arc-swap`); the frame loop
swaps in at most one snapshot per frame (`frame.params() -> &SandParams`);
`seq` numbering, `param.changed` emission (lossy tier), `get-all` resync, and
`preset.load` atomicity are SDK internals. Paused apps keep accepting
parameter changes (SDS v6 §1.1); the freshest snapshot is applied before
`on_resume`.

### 9.3 Persistence

The SDK owns the §5.6 contract: debounced `config.toml` writes (5-min idle,
forced on stop) under the per-app `flock`, schema-default fallback for missing
keys at boot, never reading from `/run/cube/apps/<app>/`. Fallback backend
uses the XDG paths (§4.3) with identical formats.

### 9.4 Schema, manifest, and unit-drop-in emission

The binary is the generator, and the **`#[cubekit::main]` macro owns the
emission entry point**: it expands to the real `main`, which handles these
flags before any backend, runtime, or app construction —

```
myapp --cubekit-emit-schema     # schema.toml on stdout, from #[derive(Params)]
myapp --cubekit-emit-manifest   # manifest.toml on stdout, from AppInfo
myapp --cubekit-emit-systemd    # per-instance unit drop-ins on stdout, from AppInfo
                                #   (v1: 50-network.conf when requires.network, SDS v6 §3)
```

A plain `cubekit::run` call in a hand-written `main` would execute *after*
arbitrary user code; the macro removes that fragility — emission cannot be
affected by app-side side effects and constructs nothing it does not need.

**Cross-builds.** The emitted metadata is target-independent **by enforcement,
not by convention**: the macro requires `info()` to be a `const fn`
(`AppInfo::defaults()` is `const` so struct-update syntax still works, §3.1),
and every parameter default is a literal or const expression in
`#[param(default = …)]` — the derive generates the struct's `Default` impl
*from* those attributes rather than reading an arbitrary hand-written one
(§9.1). All emitted metadata is therefore const-evaluable: it cannot depend on
runtime probing, environment, or I/O. The residual hole — `cfg`-conditional
metadata, which a const fn can still express — is documented as unsupported:
metadata must not vary by compilation target. Packaging therefore runs a
**host-compiled** build of the app for
emission while shipping the cross-compiled binary — the app template's
`debian/rules` builds the crate for the build host, invokes the
`--cubekit-emit-*` flags, then cross-builds the shipped binary. Executing the
target-arch binary (e.g. under qemu-user) is never required.

Outputs install to `/usr/share/cube/apps/<name>/` (schema, manifest) and
`/usr/lib/systemd/system/cube-app@<name>.service.d/` (drop-ins, SDS v6 §3).
Consequence: `schema.toml`, `manifest.toml`, and the network drop-in are build
artifacts — hand-editing them is a packaging bug, and code↔metadata drift is
structurally impossible. `cube-config`'s types are used for serialization so
cubekit and `cubed` agree by construction.

---

## 10. The fallback admin socket

In fallback mode there is no `cubed`, but the parameter tooling must still
work — otherwise the dev loop lies. The fallback backend hosts a **real admin
endpoint**: a `SOCK_STREAM` Unix socket speaking JSON Lines at

```
$XDG_RUNTIME_DIR/cubekit/<app>.sock      (path printed at startup)
```

Implemented subset: `hello`, `describe`, `get`, `get-all`, `set`, `set-many`,
`subscribe`/`unsubscribe`, `preset.*` (against the XDG preset dir, including
tombstones), and a minimal `status`. Unsupported commands return `EUNKNOWN`
exactly as `cubed` would.

Result: `CUBE_HOST=$XDG_RUNTIME_DIR/cubekit/myapp.sock cubectl set myapp
gravity_scale=2.0` works against a windowed dev app, and so does the MIDI
bridge — live-tweaking an animation with a nanoKONTROL on a laptop, no Pi
involved. The implementation is small because the protocol codec
(`cube-proto`) and the parameter store (§9.2) already exist; the server is
glue.

---

## 11. Crate layout, dependencies, packaging

### 11.1 Crates

```
cubekit            facade: App, Ctx, Frame, run(); re-exports embedded_graphics
cubekit-macros     #[derive(Params)], #[derive(ParamEnum)]
```

Internal modules (not separate crates until size forces it): `topo`,
`render` (strip/face/3D/toasts), `input`, `imu`, `audio`, `params`,
`backend::{local, remote, fallback}`, `adminsock`.

Feature flags:

| Feature | Default | Pulls in |
|---|---|---|
| `local` | on | tokio-seqpacket, memfd |
| `remote` | on | (UDP is std/tokio) |
| `fallback` | on | winit, softbuffer, gilrs |
| `audio` | on | cpal, rustfft |
| — | | tokio, arc-swap, serde/toml, embedded-graphics, cube-proto, cube-config are unconditional |

All four are ordinary default features — none is unconditional, so any subset
can be selected with `--no-default-features`.

Pi release builds may use `--no-default-features --features local,audio` to
shave the window stack; the runtime backend table (§4) is unaffected — a
missing compiled backend that the table selects is a startup error naming the
feature.

### 11.2 Source dependency, not a runtime package

cubekit ships as a **source dependency**: apps declare it in `Cargo.toml`
(git URL + pinned rev/tag against the project repo), and each app statically
links its own copy. There is **no `libcubekit.deb`** and no shared-object ABI.

Consequences, stated explicitly:

- App `.deb`s are self-contained; two apps may ship different cubekit
  versions during a migration window.
- A cubekit fix reaches the cube only through app rebuilds — the meta-repo's
  pin-bump + `build-all.sh` flow, unchanged.
- The meta-repo gains a `cubekit` component in `manifest.toml` (role: SDK)
  with **no `debian/` directory**; `build-all.sh` already skips non-packaged
  components. Its pin documents which cubekit rev the app set was built
  against.
- Protocol compatibility is governed by the `hello` version handshake at
  runtime, exactly as for libcube — static linking changes nothing about the
  wire contract. cubekit's handshake gate is v6-only (§3.5).

### 11.3 Repository

New repository `LEDCube/cubekit`, pinned as a component
in the cube-system meta-repo per the standard workflow.

---

## 12. Contract map (cubekit ↔ SDS)

| cubekit feature | SDS section |
|---|---|
| Local buffer ring, seals, `present`/`buffer.release` | §5.1, §6.1 |
| Remote handshake, UDP frames, terminal acks, `client.stats`, sender drops, paused idle-timeout exemption | §6.2 (+ v6 §1.5) |
| Lifecycle hooks (two-axis run state) ↔ `focus.*`, `power.state`, stop path | v6 §1.3, §2.3; §5.2 |
| Pause semantics (soft, params accepted) | v6 §1.1 |
| `ctx.pause_causes()` / run state, blank behaviour | §5.12 + v6 §2 |
| Network capability (`requires.network` → vendor drop-in) | v6 §3; §5.2, §7.2 |
| Protocol version gate (v6-only `hello`) | §5.3 handshake / `EVERSION` |
| Joystick events/snapshot/resync | §5.7.1, §6.1 |
| IMU direct IIO + orientation config | §5.7, §6.4 `[imu]` |
| Audio app-local | §5.8 |
| `video_latency()` and audio sync | §5.11 |
| Params snapshot, schema language, seq | §5.4 |
| Presets, warnings, tombstones | §5.5 |
| `config.toml` debounce + flock | §5.6 |
| Schema/manifest/drop-in emission targets | §6.3, §7.1, §7.2 (+ v6 §3, §5) |
| Shutdown budget | §5.2 (`TimeoutStopSec=1`) |
| `AppInfo.idle_blank` | v6 §2.1 |

---

## 13. Validation milestones

- **K1 — fallback loop.** Window backend + params derive + admin socket +
  embedded-graphics. Acceptance: the example dashboard runs on a dev laptop;
  `cubectl` (pointed at the fallback socket) lists, describes, sets, and
  saves/loads presets; `F2`/`F3` exercise the two-axis pause/resume model,
  including both causes held at once.
- **K2 — local on vkms/Pi.** Buffer ring + present/release against real
  `cubed`. Acceptance: a cubekit port of Picture meets the P1 criteria
  (SDS §10.1) unchanged; SIGKILL of the app leaves the system recoverable.
- **K3 — remote.** Mac/Linux dev box → Pi via admin socket + UDP. Acceptance:
  output equivalent to local execution; drop counters and
  `video_latency()` visible in `cubectl status` (SDS §10.2 remote
  criteria); induced `too_late` drops do not stall pacing (terminal-ack
  gating verified).
- **K4 — lifecycle against cubed v6.** Resident pause/resume with two apps;
  `on_pause`/`on_resume` fire on focus switches and on blank/wake; resume
  shows the retained frame instantly.
- **Example apps** (one per archetype, living in the cubekit repo as
  templates): `sand-rs` (particles + IMU gravity + audio bands),
  `snake-rs` (topology `step`, joystick, presets), `ha-board` (Resources +
  toasts + idle-blank opt-in + network capability).

## 14. Open questions

1. **Window stack**: winit+softbuffer assumed; verify Wayland/X11/macOS
   behaviour for a tiny fixed-size scaled window, else fall back to SDL2
   bindings (adds a C dependency to the `fallback` feature only).
2. **Beat detection**: spectral-flux onset with adaptive threshold is the
   working plan; validate against real cube use before freezing the `Beat`
   API surface.
3. **`splat_3d` filtering**: bilinear energy-preserving splat vs. the libcube
   `setPixelSmooth3D` kernel — compare visually on hardware before freezing.
4. **Gamma**: linear-light blending is more correct and more CPU; measure on
   the Pi before deciding the default.
5. **Param hot-reload in fallback**: file-watch of a params TOML as a
   *third* tweak path (besides admin socket and MIDI) — cheap, but possibly
   redundant; decide during K1.
