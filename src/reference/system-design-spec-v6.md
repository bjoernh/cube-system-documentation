# Cube 2.0 — System Design Specification

**Status:** Draft v6 — for review
**Author:** Björn Hauffe (v6 revision drafted in design dialogue with Claude)
**Date:** 2026-06-10
**Target:** Complete rewrite; no protocol/process compatibility with Cube 1.x. Source-level app API (`MatrixApplication` / `CubeApplication` surface) is partially preserved so apps port with minimal changes.
**Implementation state:** Phases 1 and 2 are landed; Phase 3 (remote rendering) per v5. The v6 additions — resident apps, focus lifecycle events, extended blanking — are specified ahead of implementation and accompany the `cubekit — Rust SDK Specification v1`.

---

## 0. Changelog — v5 → v6

v6 reshapes the app lifecycle, the display-power surface, and the app network capability — and nothing else. The local frame path, control protocol transports/framing/error vocabulary, parameters, presets, persistence, input routing, audio, MIDI, brightness, the remote frame-stream wire format, and the DRM driver are **unchanged from v5**. All changes are confined to:

- how apps survive losing focus (resident, paused processes instead of being stopped),
- how `cubed` tells apps about focus transitions,
- when idle blanking applies, and how blanking can be requested explicitly,
- which apps may open network sockets (a declared manifest capability instead of a blanket denial; the sandbox default remains AF_UNIX-only).

### Summary of changes

| Area | v5 | v6 |
|---|---|---|
| Foreground model | Single foreground app; `launch(new)` implicitly stops the previous app | Single **focused** app; previously focused app becomes **paused** (resident). Resident count capped by `[apps] max_resident` (default **1**, which reproduces v5 eviction behaviour). |
| `launch` of a running app | `EEXIST` | Equivalent to `focus` — resumes the resident instance. |
| Home key / `focus launcher` | App left "active but unfocused" (under-specified) | App is formally **paused**; stays resident subject to the cap. |
| Reserved `keep_previous` launch flag | Reserved, unimplemented | **Retired.** Subsumed by the residency model — no per-call flag. |
| Focus notification to apps | None (apps inferred focus loss from `buffer.release {reason:"focus_lost"}`) | New reliable events `focus.lost {reason}` / `focus.gained` on the app's own connection. |
| Resume visuals | n/a (apps did not survive focus loss) | `cubed` retains each resident app's last displayed frame (48 KiB each) and re-commits it on `focus.gained`, so resume is visually instant. |
| Idle blanking scope | Launcher-focused only | Launcher **or a focused app that opts in** via manifest `[power] idle_blank = true`. |
| Blank/wake control | Implicit only (idle timer, input wake) | New admin commands `power.blank` / `power.wake`; `cubectl blank` / `cubectl wake`. Policy (night hours, presence) stays **outside** `cubed`. |
| `present.dropped` reasons (remote) | `too_late`, `fragmented` | Adds `focus_lost` (frames from an unfocused remote app). |
| Remote `frame_stream_idle` teardown (30 s without UDP datagrams) | Unconditional while the admin connection is open | Runs only while the session is focused or starting; **suspended while paused** (a paused app is expected to stop rendering), re-armed on `focus.gained`. Paused liveness = the control connection (§6.2). |
| `cubectl ls` / `status` | running/not running | Per-app `state ∈ starting · focused · paused · stopping`, `last_focused`, resident count. |
| System config | — | New `[apps] max_resident = 1`. |
| App manifest | — | New optional `[power] idle_blank = false`. |
| App network access | Denied for every app: `RestrictAddressFamilies=AF_UNIX` on all `cube-app@.service` instances | Declared capability: manifest `[requires] network = true` → the app package ships a per-instance systemd drop-in widening the unit to `AF_UNIX AF_INET AF_INET6` (§5.2, §7.2). Default unchanged (no network). |
| Manifest `[requires]` SDK field | `libcube = ">= 2.0"` only | `libcube` **or** `cubekit` — alternative SDK-compatibility fields; an app declares exactly one, matching the SDK it links (§7.2). |

### Why these changes

The reasoning was reached through a design dialogue accompanying the `cubekit — Rust SDK Specification v1`. Briefly:

- **cubekit's lifecycle needs pause/resume to be real.** cubekit defines a five-hook app lifecycle: `init → frame* → on_pause / on_resume → on_stop`. Under v5's strict single-foreground model, `on_pause` / `on_resume` had nothing real to fire on: `launch(new)` *stopped* the previous app outright, and idle blanking existed only while the launcher was focused. v6 closes that gap by making focus loss a pause rather than a stop, for apps that are allowed to remain resident.
- **The dashboard/info app class wants idle blanking.** Apps such as dashboards and information panels render mostly-static content and want "no input for N minutes" to mean "blank the display", just as the launcher does. v5 confined idle blanking to the launcher; v6 lets such apps opt in via their manifest without changing the policy for animations and games, which continue to render (and stay lit) by design.
- **v5's Home-key behaviour was under-specified.** v5 left a running app in a half-specified "active but unfocused" limbo when the user pressed Home. v6 specifies this precisely: the app is paused, remains resident subject to the residency cap, and is evicted via the normal stop sequence only if a later launch needs the slot.

### What does **not** change

- **Frame paths, local and remote (§5.1, §6.2).** Buffer registration, the buffer state machine, `present` / `present.displayed` / `buffer.release`, and the UDP remote frame-stream wire format are unchanged. The remote path's only v6 changes are session-lifecycle ones: the `focus_lost` drop reason and the paused-session suspension of the `frame_stream_idle` teardown (§6.2).
- **Control protocol transports, framing, and error vocabulary (§5.3, §6.1).** `/run/cube/ctl` (SEQPACKET) and `/run/cube/admin` (STREAM), JSON object framing, the 64 KiB message limit, the `hello`/`register` handshake, and the errno-style error codes are unchanged.
- **Parameter, preset, and persistence systems (§5.4–§5.6).** Schema declaration, atomic snapshots, preset file formats, validation, and the `flock()`-based concurrency model are unchanged.
- **Input routing mechanics (§5.7, §5.7.1).** `cubed` remains the sole owner of the system controller; reserved-key handling, controller discovery, and the `input.event` / `input.snapshot` / `input.device_state` schema are unchanged.
- **Audio, MIDI, and brightness (§5.8–§5.10).** Unchanged.
- **The DRM driver (§4.4).** Unchanged.
- **The security model (§5.2, §5.3).** Peer authentication, PolicyKit scoping, and app-name validation are unchanged.
- **Phases 1–3 acceptance criteria (§10, §12).** Already landed or in progress; v6 does not retroactively alter them.

### Implementation impact

- Resident-set bookkeeping lives in `app_registry` / `focus_manager`; the retained last-frame copies live beside the existing per-session scratch in `frame_pipeline`, bounded by `max_resident × 48 KiB`.
- Eviction reuses the existing stop sequence verbatim (§5.2 stop steps 2–6).
- `focus.lost` / `focus.gained` are emitted at points where `cubed` already performs internal focus transitions; v6 adds the app-directed events at those existing points.
- `power.blank` / `power.wake` reuse the §5.12 blank/wake paths; the only new state is the `blank source` annotation surfaced in `status`.
- The §5.2 launch sequence changes in exactly one step: step 3 ("stops it first") becomes "pauses it (and evicts the LRU paused app if the cap is exceeded)".
- The network capability needs **no `cubed` code** — enforcement is systemd's (`RestrictAddressFamilies` plus the per-instance vendor drop-in). `cubed` only parses the new manifest fields; `cubectl doctor` gains a manifest-↔-drop-in consistency check (§11.1).

The v4 → v5 changelog is preserved in the v5 edition of this document.

---

## 1. Context

The current LED Cube system (`matrixserver` + `libmatrixapplication` + the various example apps) has accumulated structural problems that cannot be fixed incrementally:

- **App switching is unreliable.** MainMenu launches peers with `nohup <path> &` via `system()` and has no authority over them. Stuck apps require manual `sudo killall -9` to release the display. The current "global quit" path (joystick button 7 → server sends an `appKill` message → app is expected to exit cooperatively) fails when the app is wedged.
- **App parameters work in the simulator but are unreliable on the Pi.** Updates are fire-and-forget over the same protobuf channel that carries frames; under real network jitter, messages get lost or applied mid-frame.
- **Sensor data is bundled into the rendering protocol.** IMU, audio, and joystick traffic share the protobuf connection used for frames, coupling unrelated concerns and preventing apps from running cleanly outside the Pi.
- **The display path is bespoke.** `matrixserver` reimplements buffer management, framerate regulation, backend abstraction, and compositing — all of which Linux already provides through DRM/KMS.
- **Adding capabilities is expensive.** Transition animations, settings overlays, presets, MIDI control, and headless dev all require non-trivial new server code today.

Cube 2.0 is a ground-up redesign with one organising principle: **borrow from Linux's standard subsystems instead of reinventing them**, and connect the cube-specific pieces with small daemons speaking simple, well-defined protocols over sockets.

The user's existing Mac-based development workflow (write code on macOS, render on a Pi over the network) must continue to work.

---

## 2. Design Principles

1. **Unix decomposition.** Each daemon does one thing. State on disk in plain files. Communication over sockets with self-describing text protocols where the data rate allows; binary streams where it does not.
2. **Stand on Linux subsystems.** DRM/KMS for display. systemd for process supervision and logging. IIO for sensor data. ALSA for audio and MIDI. evdev (read by `cubed`, routed to apps over the control plane) for input. sysfs backlight for brightness.
3. **App-owned domain knowledge, fully declarative schemas.** Apps own their parameter values and presets at runtime. Schemas are declarative TOML that `cubed` can validate against without running app code.
4. **Single display authority.** Exactly one process owns DRM/KMS at any time. Apps never page-flip directly.
5. **Transport-agnostic protocols.** The same JSON control protocol speaks over Unix SEQPACKET (one object per packet, with `SCM_RIGHTS`) and Unix STREAM (JSON Lines, newline-delimited, no fd passing) without semantic changes. Frames travel on dedicated channels — never inside JSON.
6. **No custom protocol where a kernel interface exists.** Sensors leave the rendering path entirely.
7. **Reliability through authority, not cooperation.** `cubed` is the only DRM client and the only process that can permit pixels to reach the cube; stuck apps cannot trap the system.
8. **Conservative defaults.** Network surfaces bind to loopback unless explicitly opened. Trust models are documented, not assumed. Remote control reaches `cubed` only through SSH-forwarded Unix sockets in the documented workflow.
9. **Cross-platform where it costs nothing.** macOS development is a first-class workflow, achieved by abstracting the bottom layer of the rendering library.
10. **Boring v1, optimisation later.** v1 prefers a slow-but-obviously-correct path (copy-based frames) over a fast-but-fragile one (zero-copy dma-buf). Optimisations are added on measurements, not on intuition.
11. **No backward compatibility with Cube 1.x protocols.** Source-level app API is partially preserved so app code ports easily, but the wire protocols and process model are new.
12. **Remote rendering is a developer feature.** It targets a switched LAN with the Pi and the developer's machine on the same broadcast domain. Production deployments use the local SCM_RIGHTS frame path exclusively.

---

## 3. System Overview

```
   ┌──────────────────────────────  KERNEL  ──────────────────────────────────┐
   │                                                                          │
   │   cube-fpga-rpispi.ko    vkms (dev)                                      │
   │   ──────┬─────────────   ──┬────                                         │
   │         │                  │                                             │
   │         └────── DRM / KMS core ────┐                                     │
   │                                    │       IIO ── /dev/iio:device0       │
   │                                    │             (MPU6050 etc.)          │
   │                                    │       ALSA ─ /dev/snd/* + seq       │
   │                                    │             (audio + MIDI)          │
   │                                    │       evdev ─ /dev/input/event*     │
   │                                    │       backlight ─ /sys/class/...    │
   └────────────────────────────────────┼─────────────────────────────────────┘
                                        │
   ┌────────────────  USERSPACE  ───────┼─────────────────────────────────────┐
   │                                    ▼                                     │
   │                              /dev/dri/cardN                              │
   │                                    ▲                                     │
   │                                    │ (sole DRM client; atomic commits)   │
   │                                    │                                     │
   │   ┌──────────────┐         ┌───────┴───────┐                             │
   │   │              │ present │               │── sd-bus ──▶ systemd        │
   │   │  Apps (user  │ ───────▶│  cubed (user  │      ▶ cube-app@<n>.service │
   │   │   cube-app)  │   ctrl  │  cube-daemon) │◀── evdev ── controller      │
   │   │              │ ──────▶ │ (system mgr)  │    (read & route to focus)  │
   │   │  (use libcube;◀───────│               │                             │
   │   │   open IIO             └───────┬───────┘                             │
   │   │   directly)                    │                                     │
   │   └──────────────┘                 │                                     │
   │                            /run/cube/ctl    (AF_UNIX SOCK_SEQPACKET —    │
   │                                              local apps, SCM_RIGHTS)    │
   │                            /run/cube/admin  (AF_UNIX SOCK_STREAM —      │
   │                                              cubectl + remote, JSON L.) │
   │                            udp/127.0.0.1:2017 (binary frame stream —    │
   │                                                 datagram = frame)        │
   │                                    ▲                                     │
   │           ┌──────────────┬─────────┴────┬───────────────┐                │
   │      cubectl      AppLauncher-stub  midi-bridge      overlay UI          │
   │       (CLI)         (minimal v1)     (helper)        (post-v1)           │
   │                                                                          │
   └──────────────────────────────────────────────────────────────────────────┘
```

| Layer | Artifact | Role |
|---|---|---|
| Kernel | `cube-fpga-rpispi.ko` | DRM driver for the production hardware |
| Kernel | `vkms` (mainline) | Virtual DRM device for dev / CI |
| System service | `cubed` | Sole DRM client; session manager; control-plane router; system-input owner. Runs as system user `cube-daemon`. |
| System service template | `cube-app@<name>.service` | Per-app systemd unit; runs the app under system user `cube-app` (no DRM/input/backlight access). |
| Userspace library | `libcube` | Rendering API (2D / 3D), sensor wrappers, control + present client |
| Userspace tool | `cubectl` | CLI client of the control plane |
| Userspace helper | `cube-midi-bridge` | MIDI → control-plane translator |

systemd is the process supervisor; the journal is the log destination for everything.

---

## 4. Components

### 4.1 `cubed` — sole DRM client and session manager

`cubed` is the **one and only** process that opens the cube's DRM device. It runs as a **system** service under a dedicated unprivileged user `cube-daemon`. Apps run under a different system user (`cube-app`) with no DRM, input, or backlight access. Its responsibilities:

- **DRM ownership.** Selects its DRM device by `drm_driver` name and `connector` (see §6.4 `[display]`), holds master for its entire lifetime, and performs every atomic commit. Apps never have a DRM file descriptor and do not link `libdrm`.
- **Frame ingestion (local).** Apps connect to `/run/cube/ctl` over `AF_UNIX SOCK_SEQPACKET` and register one or more output buffers once via the control plane; the buffers are sealed POSIX shared memory passed via `SCM_RIGHTS` ancillary data (seal verification described in §5.1, §6.1). Per frame, the app sends `present {buffer_id, seq}` and `cubed` `memcpy`s the buffer's pixels into a `cubed`-owned DRM framebuffer, then schedules an atomic commit. At 384×64 RGB565 that is 48 KiB × 60 fps ≈ 2.8 MiB/s of `memcpy` on Pi — negligible. `buffer_id`s are per connection, not global.
- **Frame ingestion (remote, dev only).** Apps reach `cubed` from another machine via an SSH-forwarded Unix socket onto `/run/cube/admin` for control, and a UDP socket on port 2017 for frames. The binary frame **is** the present (no separate JSON `present`, no `buffer_id`). Each UDP datagram is one frame. The matched control connection on `/run/cube/admin` carries handshake, ack events, lifecycle, and parameters. Session binding between the two transports is established by a one-shot `session_token` echoed in the first UDP datagram (see §6.2).
- **Composition.** v1: hard cuts only between apps. The architecture admits CPU-blended crossfades and overlay planes later, performed inside `cubed`, never inside apps.
- **App lifecycle.** Translates `launch` / `stop` / `focus` into `systemctl start/stop cube-app@<name>.service` via sd-bus (not by shelling out). Detects app exit via control-connection disconnect. Emits lifecycle events.
- **Immediate focus revocation.** On stop, `cubed` marks the app as stopping, ignores all future `present`s from it, and queues the launcher frame immediately — before systemd's stop transaction has resolved.
- **Control-plane routing.** Accepts client connections on both Unix sockets (`/run/cube/ctl` SEQPACKET for local apps with SCM_RIGHTS, `/run/cube/admin` STREAM for cubectl and remote dev clients), accepts app registrations, forwards control requests to the correct app's registered connection, fans out events to subscribers.
- **Input ownership and routing.** Owns the configured system controller (discovered via udev + name pattern; see §5.7.1), consumes reserved keys (Back/Home/Power), and forwards every non-reserved event to the focused app as a JSON `input.event` over the control plane. Apps never open `/dev/input/event*`. No uinput virtual device.
- **Offline app introspection.** Reads `/usr/share/cube/apps/<app>/` at startup to enumerate installed apps; serves `list` / `describe` / `preset.list` / `preset.export` from disk for apps that are not running. Offline `preset.import` / `preset.delete` validate against the on-disk schema and write to user preset directories. `preset.save` requires the app to be running (see §5.3).

`cubed` never carries sensor data and never carries audio. It carries pixels for the brief moment between `present` and `drmModeAtomicCommit`, and that is the only data path between an app and the display.

### 4.2 `cubectl` — CLI client

A thin client of the control plane. Translates friendly commands into JSON Lines, prints responses in a human-readable form (or pipes raw JSON with `--json`).

Standard subcommands:

- Lifecycle: `launch`, `stop`, `ls`, `focus`, `status`, `restart`
- Parameters: `get`, `set`, `describe`, `watch`
- Presets: `preset ls/load/save/rm/export/import`
- Diagnostics: `journal` (wraps `journalctl -u cube-app@<name>`), `doctor`

`cubectl` connects to `/run/cube/admin` by default (the SOCK_STREAM admin socket). A remote `cubectl` reaches a different cube via `$CUBE_HOST` / `--host` pointing at a **Unix socket path** that the user has populated, typically by SSH-forwarding the remote `/run/cube/admin` to a local path (see §9). It works against `cubed` even when no app is running, because the app registry is on disk.

`cubectl status` exposes the diagnostic fields enumerated in §11. `cubectl doctor` runs the environmental checks enumerated there.

### 4.3 `libcube` — rendering library

The successor to `libmatrixapplication`. Same surface API to applications so app code ports with minimal changes; different backend underneath.

**Public API (preserved from Cube 1.x, source-level only — not wire-compatible):**

- `CubeApplication` — 3D-oriented base class. `setPixel3D`, `drawLine3D`, `setPixelSmooth3D`, `isOnSurface`, `getScreenNumber`, etc.
- `MatrixApplication` — 2D-oriented base class. Per-face screens (front / right / back / left / top / bottom), `drawText`, `drawLine2D`, `drawCircle2D`, etc.
- `setFps`, `pause`, `resume`, `start`, `stop`, virtual `loop()`.

**`setBrightness` is removed.** In Cube 1.x it was only called by MainMenu's settings screen to control a global renderer value, never by apps for creative purposes. Brightness is now a global system setting owned by `cubed` / the settings UI via the standard Linux backlight interface (see §5.10).

**Internal additions:**

- A `Framebuffer` abstraction that allocates output buffers in POSIX shared memory at startup, registers them with `cubed` once (one `SCM_RIGHTS` exchange per buffer), and per frame submits a `present {buffer_id, seq}` over the control socket.
- Remote backend (Mac dev path): a UDP frame sender — one `sendto()` per frame, the kernel handles IP fragmentation. No socket tuning, no partial-frame state machine.
- Atomic parameter snapshot read at the top of every `loop()` iteration.
- Control-plane client (registers the app, handles param/preset commands and `input.event`s on a dedicated thread, drains a lock-free event queue into the snapshot).
- `videoLatency()` accessor exposing rolling present→displayed stats for audio-sync use (§5.11).
- Sensor / I/O wrappers: `Imu` (reads IIO directly), `Microphone` / `Speaker` (SDL2), `Joystick` (consumes `input.event`s from the control plane, not evdev), `Midi`.

**Apps do not open `/dev/dri/cardN`, do not link `libdrm`, do not call GBM, and do not page-flip.** `libcube` handles all rendering output via `cubed`.

The 3D API is a pure CPU rasterizer that writes onto the single 384×64 face framebuffer. The cube is not volumetric in hardware; voxel coordinates inside the body are virtual scaffolding for app logic and produce no pixels.

### 4.4 `cube-fpga-rpispi.ko` — kernel DRM driver

A minimal DRM/KMS driver, structurally similar to drivers in `drivers/gpu/drm/tiny/`.

**Hardware-facing.**
- Wire format to FPGA: **RGB565**, 2 bytes/pixel, matching the existing `FPGARendererRPISPI` packing (R5:G6:B5 in little-endian). Confirmed in current code at `matrixserver/renderer/FPGASPIRenderer/FPGARendererRPISPI.cpp:324`.
- Transport: SPI, default 35 MHz (matches current code at `FPGARendererRPISPI.cpp:18`).
- Bitstream version: the driver issues a read query at probe time and exposes the discovered version as a DRM device property `BITSTREAM_VERSION`. The driver advertises a closed compatibility range `[BITSTREAM_MIN_VERSION, BITSTREAM_MAX_VERSION]`. Any reported version outside that range causes the driver to refuse probe; `cubed` then fails to start and `cubectl doctor` reports the mismatch. Predictable boot-time failure; every bitstream bump requires a coordinated driver release.

**Userspace-facing.**
- Single CRTC, single connector, fixed mode: 384×64.
- v1 supports only `DRM_FORMAT_RGB565` natively. `DRM_FORMAT_XRGB8888` is rejected in v1; apps and `cubed` use RGB565 internally. (Kernel-side conversion was specified in v2 but is unnecessary for v1 and adds CPU cost on the wrong side of the boundary.)
- Primary plane only in v1. Overlay plane deferred (see §11).
- Atomic commit returns immediately. Scanout proceeds asynchronously over SPI.
- **Page-flip event semantics (committed).** `DRM_MODE_PAGE_FLIP_EVENT` is delivered to `cubed` when the SPI DMA-out for that frame has completed and the LEDs are latched. The event carries a monotonic-clock timestamp captured at DMA-out completion. `cubed`'s `present.displayed` is keyed on this event, so it accurately represents "this frame is on the cube". Userspace-observable behaviour:
  - At most one SPI transfer is inflight at a time. If `cubed` commits a new frame while a transfer is in progress, the driver **replaces the queued frame** (driver-side latest-frame-wins). The standard `DRM_MODE_PAGE_FLIP_EVENT` does not carry custom status fields; instead, the driver exposes a per-frame DRM property `CUBE_LAST_FRAME_REPLACED` (boolean) that `cubed` reads after each page-flip event to determine whether the frame that fired the event was a replacement. If set, `cubed` translates this to `buffer.release {reason: "replaced"}` for the superseded frame on the local path.
  - On SPI bus error, the page-flip event fires (so the buffer can be reused) and the driver increments the `CUBE_SPI_ERROR_COUNT` DRM property. `cubed` reads this property after each page-flip event and surfaces the delta in `cubectl status`.
- vblank: synthesized via hrtimer at the configured refresh rate (default 60 Hz). The driver caps presented frame rate to this regardless of how fast `cubed` commits.

**No blending in hardware.** Crossfades, alpha overlays, and similar effects must be performed in software by `cubed` before submitting a final framebuffer to the driver. The driver is a dumb scan-out engine.

**No imported dma-bufs in v1.** Phase 4 may revisit this; doing PRIME import properly requires solving cache sync, pinning, scatter-gather, and lifetime concerns that v1 deliberately avoids.

### 4.5 `vkms` — dev simulator

Linux mainline's Virtual Kernel Mode Setting driver, used unmodified. Configured to expose a 384×64 mode.

**Format conversion (precise).** Apps and `libcube` always render and submit RGB565. Where the conversion happens depends on the DRM device underneath:

- **Production driver (`cube-fpga-rpispi.ko`):** `cubed` writes RGB565 directly into its DRM framebuffer; no conversion.
- **`vkms` (dev path):** `vkms` does not expose RGB565, so `cubed` expands RGB565 → XRGB8888 during its per-frame copy into the `vkms` DRM framebuffer. The expansion runs alongside the existing memcpy and adds a negligible amount of CPU on the dev host.

A small companion tool grabs `vkms` writeback output and renders it to an SDL window for visual inspection.

**Phase-1 risk.** `vkms`'s mode and writeback flexibility varies by kernel version. Confirming that stock `vkms` can expose a clean 384×64 mode with writeback was the Phase-1 entry gate (§12). Fallbacks, in order of preference: (1) a small userspace DRM test backend, (2) a tiny custom virtual driver, (3) accept a larger `vkms` mode and treat a 384×64 region as the cube. The choice is made on measurement, not assumed.

### 4.6 `cube-midi-bridge` — MIDI → control-plane translator

A small systemd-managed daemon (separate from `cubed`) that:

- Reads `/etc/cube/midi.toml` for device + CC/note/PC mappings.
- Subscribes to ALSA seq events (or CoreMIDI on macOS for the dev box).
- Translates each event into a `cubectl set` (or `preset.load`) over the control plane.

It is one process, knows nothing about specific apps, and is restartable independently. See §5.9 for the mapping file.

---

## 5. Subsystems

### 5.1 Display ownership model

This is the load-bearing decision of the architecture. Stated explicitly:

> **`cubed` is the sole DRM client. It holds DRM master from boot to shutdown. Apps render into shared-memory buffers in their own address space, register those buffers with `cubed` once, and per-frame submit a `present {buffer_id, seq}`. `cubed` copies the buffer into its own DRM framebuffer and performs every atomic commit.**

Rationale: DRM leasing across multiple cooperating processes is fragile in exactly the failure modes Cube 1.x already exhibits. With one DRM client, focus changes, transitions, and stuck-app recovery are local decisions inside one process — no inter-process atomicity to manage.

**Buffer flow (local app):**

1. App's `libcube` allocates 3 output buffers at process start as POSIX shared memory (`memfd_create(name, MFD_ALLOW_SEALING)` + `ftruncate` + `mmap`), each large enough for one frame in RGB565 at 384×64 = 48 KiB. Used as a triple-buffered ring.
2. After sizing, `libcube` applies `F_ADD_SEALS = F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL`. **`F_SEAL_WRITE` is deliberately not applied** — the app still needs to render into the mapping. The seals prevent a buggy or hostile app from `ftruncate()`-ing after registration and `SIGBUS`-ing `cubed` on the next read.
3. App calls `buffer.register` once per buffer; the memfd is sent via `SCM_RIGHTS` on the `AF_UNIX SOCK_SEQPACKET` control socket. `cubed` calls `F_GET_SEALS` to verify the required seals are present (missing seals → `EBADREQ`), `mmap`s the buffer read-only, and caches the mapping for future `memcpy` operations.
4. App's render loop writes pixels into a free back buffer.
5. App sends `present {buffer_id, seq, damage?}` over the control socket. No fd attached per frame.
6. `cubed` `memcpy`s from the registered shm into a `cubed`-owned scratch DRM framebuffer and queues an atomic commit. (The copy is ≈2.8 MiB/s at 60 fps and uncontended on the CPU.)
7. On page-flip completion (SPI DMA-out finished; see §4.4), `cubed` emits `present.displayed {seq}` to the app and `buffer.release {buffer_id, seq, reason: "displayed"}` so the buffer can be reused.

**Buffer state machine.** Each registered buffer is in exactly one state at a time:

```
free → submitted → queued → displayed | replaced | dropped → released → free
```

Rules:

- `present` on a buffer that is not `free` returns `EBUSY`.
- Every accepted `present` produces exactly one `buffer.release` event (eventually). Not every release implies a `present.displayed` (e.g. `dropped`, `replaced`, `focus_lost`, `blanked`).
- `buffer_id`s are scoped to the connection that registered them — they are not global, and a re-registration after reconnect starts a fresh namespace.
- On control-connection disconnect, all the connection's registered buffers are unmapped by `cubed` and forgotten; no `buffer.release` event is emitted (there is no one to receive it).
- On focus loss with frames inflight, `cubed` releases each with `reason: "focus_lost"`.

**Buffer flow (remote app on Mac):**

For remote apps the binary frame **is** the present. There is no `buffer_id`, no `buffer.register`, and no per-frame JSON `present`. The Mac never sends fds. Acks come back over the control connection as `present.displayed {seq}` and `present.dropped {seq, reason}`. `cubed` holds a single scratch frame on its side. Full protocol in §6.2.

**Compositing.** v1 performs hard cuts only — when focus changes, `cubed` queues a single atomic commit with the new app's framebuffer. Crossfades, dissolves, overlays are out of scope for v1 and will be added inside `cubed` later by allocating a `cubed`-owned scratch framebuffer, CPU-blending the outgoing and incoming app framebuffers, and committing the scratch buffer.

**Frame ack semantics (replaces v2's single `present.complete`):**

- `present.displayed {seq, buffer_id?}` — emitted when the frame actually reached the cube (page-flip event delivered — SPI DMA-out completed and LEDs latched per §4.4). For remote apps `buffer_id` is omitted.
- `buffer.release {buffer_id, seq, reason}` — emitted when the app may reuse the buffer. `reason ∈ "displayed" | "dropped" | "replaced" | "focus_lost" | "blanked"`. Every accepted `present` has exactly one corresponding release event; not every released frame has a `displayed` event (e.g. dropped under latest-frame-wins, stopped before display, or dropped while the launcher is blanked).

Apps that only care about buffer recycling subscribe to `buffer.release`. Apps that care about latency / FPS accuracy subscribe to `present.displayed` as well.

**Stuck-app recovery.** When `cubed` decides an app is gone (control connection EOF, systemctl-stop, or launch-registration timeout), it stops accepting `present` from that app and queues the next app's frame. Because no app ever held DRM resources, there is nothing to revoke or wait for. Released buffers are unmapped by `cubed`.

### 5.2 App lifecycle and systemd model

**Service model.** `cubed` runs as a **system** service, not a user service. This matches appliance semantics (boots into a working state without a human-logged-in user) and avoids the lingering / `XDG_RUNTIME_DIR` complications of user services.

**Two system users and the `cube` group.** The package creates two dedicated unprivileged system users and one shared group at install time:

- `cube-daemon` — runs `cubed`. Owns DRM, evdev for the system controller, sysfs backlight access. Member of `video` and `render` (for DRM), and `cube`. **Not** in `input` — per-device ACLs are used (see §5.7.1).
- `cube-app` — runs every `cube-app@*.service` instance. **No** DRM, **no** evdev, **no** backlight access. Member of `audio` (for ALSA) and `cube`. Used solely as a process boundary; apps reach `cubed` through `/run/cube/ctl` and never touch raw devices.
- `cube` (group) — shared group used for socket-connect rights. Contains `cube-daemon`, `cube-app`, and any admin user added at install time (or later by the local admin). This is the group used on `/run/cube/ctl` and `/run/cube/admin` and on `/run/cube/` itself so that all three principals can traverse into the socket directory.

Ownership of system paths:

| Path | Owner | Mode | Purpose |
|---|---|---|---|
| `/etc/cube/` | `root:root` | `0755` | System config. **Read-only** for `cube-daemon` and `cube-app`. Root-owned so that an in-process compromise cannot persist policy changes. |
| `/etc/cube/system.toml` | `root:root` | `0644` | System config file. |
| `/etc/cube/midi.toml` | `root:root` | `0644` | MIDI mapping. |
| `/run/cube/` | `cube-daemon:cube` | `0750` | systemd `RuntimeDirectory=cube`. Sockets only; tmpfs. Group `cube` (execute bit) allows `cube-app` and admin users to traverse into the directory and reach `/run/cube/ctl`, `/run/cube/admin`, and `/run/cube/apps/<app>/`. |
| `/run/cube/ctl` | `cube-daemon:cube` | `0660` | `AF_UNIX SOCK_SEQPACKET` control socket. Members of group `cube` (`cube-daemon`, `cube-app`, admin users) have connect rights. Local SCM_RIGHTS-capable transport. |
| `/run/cube/admin` | `cube-daemon:cube` | `0660` | `AF_UNIX SOCK_STREAM` control socket. JSON Lines. Used by `cubectl` and by remote dev clients reaching it through an SSH-forwarded Unix socket. No SCM_RIGHTS, no `buffer.register`. |
| `/run/cube/apps/<app>/` | `cube-app:cube-app` | `0700` | Per-app scratch (tmpfs). Created by systemd via `RuntimeDirectory=cube/apps/%i`. Accessible by `cube-app` because `/run/cube/` is now traversable by group `cube`. |
| `/var/lib/cube/` | `cube-daemon:cube-daemon` | `0755` | Persisted state root. World-traversable so that `cube-app` can reach its per-app subdirectory; individual app dirs carry their own ownership. |
| `/var/lib/cube/apps/<app>/` | `cube-app:cube-daemon` | `0770` | App config + presets. `cube-app` writes its own state; `cubed` (running as `cube-daemon` user with primary group `cube-daemon`) reads/writes presets via flock-protected operations (§5.6). Created by systemd `StateDirectory=` with `Group=cube-daemon` in the service unit (see App units below). |

The package udev rule (generated at install time — see §5.7.1, §7.1) grants the `cube-daemon` user ACL access to the cube's DRM device and to the configured physical controller device(s). The `cube-app` user is granted no device access. Systemd hardening on `cube-app@.service` blocks raw device access at the kernel level via `DevicePolicy=closed` plus a narrow `DeviceAllow=` list (PTY, /dev/null, /dev/urandom, audio).

**App units.** Applications are launched as system-service template instances:

```
/usr/lib/systemd/system/cube-app@.service     (template, vendor-installed)
cube-app@snake.service                        (instance, started by cubed)
```

Vendor-installed units live under `/usr/lib/systemd/system/`. `/etc/systemd/system/` is reserved for local admin overrides.

Per-unit settings:

- `User=cube-app`, `Group=cube-daemon` (primary group `cube-daemon` so that systemd-created `StateDirectory` entries are owned `cube-app:cube-daemon 0770`, matching the table above)
- `SupplementaryGroups=audio cube` (audio for ALSA; cube for socket-connect rights to `/run/cube/ctl`)
- `Requires=cubed.service`, `After=cubed.service`
- `ExecStart=/usr/libexec/cube/apps/%i`
- `KillSignal=SIGTERM`, `TimeoutStopSec=1`, then `SIGKILL`
- `Restart=no`
- `RuntimeDirectory=cube/apps/%i` → `/run/cube/apps/<name>/` (scratch only, not promised to persist)
- `StateDirectory=cube/apps/%i` → `/var/lib/cube/apps/<name>/`
- `Environment=SDL_AUDIODRIVER=alsa` (so SDL2 audio works without a user session — see §5.8)
- `Environment=XDG_RUNTIME_DIR=/run/cube/apps/%i` (so libraries that rely on it find a writable directory)
- Standard output to journal
- **Device access (hardening):**
  - `DevicePolicy=closed`
  - `DeviceAllow=/dev/null rw`, `DeviceAllow=/dev/zero rw`, `DeviceAllow=/dev/urandom r`, `DeviceAllow=/dev/random r`, `DeviceAllow=/dev/snd/* rw`, `DeviceAllow=char-pts rw`, `DeviceAllow=/dev/iio:* rw` (IIO subsystem for IMU and ADC sensors accessed directly by apps — see §5.7)
  - No `/dev/dri/*`, no `/dev/input/*`, no `/dev/uinput`, no backlight access.
- **Other hardening:** `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `ProtectKernelTunables=yes`, `ProtectKernelModules=yes`, `ProtectControlGroups=yes`, `RestrictAddressFamilies=AF_UNIX` in the base template (no app needs `AF_INET` for cube traffic — there is no TCP transport to probe, and the remote-render path uses `AF_INET` only on the developer's machine, not on cubed-supervised app units).
- **Network capability (declared, per-app).** Apps whose function requires outbound network access (dashboards, Home Assistant panels, weather/energy monitors) declare `network = true` in their manifest `[requires]` table (§7.2). The app **package** then ships a vendor drop-in, generated at package build time from the same source as the manifest (cubekit's metadata emitter produces it; libcube apps write it by hand):

  ```
  /usr/lib/systemd/system/cube-app@<name>.service.d/50-network.conf

      [Service]
      RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
  ```

  systemd applies per-instance drop-in directories to that instance only, so the widening is scoped to the declaring app; every other app keeps the AF_UNIX-only default. No inbound port is implied, and no firewalling or egress filtering is provided (§11.2). DNS resolution works through the standard NSS paths. Threat model: a network-enabled app can reach the LAN; the capability is declared in the manifest and surfaced by `cubectl ls` / `describe`, so it is auditable before install and at runtime. `cubectl doctor` verifies that the manifest flag and the drop-in agree (§11.1). The capability field lives in the manifest — not in v5's "admin drop-in" territory — because it is a requirement of the app in the same class as `inputs` and `sensors`, not a tuning knob; the admin can still override either way under `/etc/systemd/system/`. The sandbox applies to supervised units on the Pi; dev processes on the developer's own machine were never restricted.
- **Resource limits (generous defaults):**
  - `MemoryMax=256M` — soft enough for any reasonable cube app (the framebuffer is 48 KiB; the rest is code + assets). A runaway leak hits this ceiling instead of OOM-killing `cubed`.
  - `CPUQuota=200%` — two cores of CPU max. Lets a Pi 4 app fully use a couple of cores for rasterising but prevents a busy-loop bug from starving `cubed` and the kernel.
  - `TasksMax=64` — fork bombs are contained.
  - `LimitNOFILE=1024` — well above any sane app's needs; well below "I'm leaking fds at 60 fps".
  - Apps that legitimately need more override via a systemd drop-in at `/etc/systemd/system/cube-app@<name>.service.d/override.conf` (admin opt-in, not a manifest declaration — keeps the manifest pure metadata).

**App-name validation.** Instance names appear in `cube-app@<name>.service`. Validation: `name` must match `^[a-zA-Z0-9._-]+$`, must not be equal to `.` or `..`, and must equal an existing `/usr/share/cube/apps/<name>/manifest.toml`. `cubed` additionally uses the systemd unit-escape APIs when constructing unit names; raw concatenation is forbidden.

**PolicyKit.** The `cube-daemon` system user is granted permission to invoke `org.freedesktop.systemd1.manage-units` (start / stop / restart) on units matching `cube-app@*.service` only, via a polkit rule shipped in the package:

```
/usr/share/polkit-1/rules.d/50-cube.rules
```

Other systemd actions remain root-only. **Polkit behaviour varies enough across distributions that this rule is treated as an early implementation risk** (see §12 Phase-1 prototype): the authority/security prototype validates that `cubed → sd-bus → systemd` actually works on the target Pi OS before the protocol surface hardens around it.

**Single-focused, N-resident model.**

Each non-launcher app session is in exactly one state:

```
            launch
              │
              ▼
          starting ── register + first present ──▶ focused
                                                    │  ▲
                                       focus.lost   │  │  focus.gained
                                                    ▼  │
                                                   paused
                                                    │
                       stop / eviction / crash      │      (also from focused)
                                                    ▼
                                                 stopping ──▶ stopped
```

- **focused** — receives display submissions and input. At most one non-launcher app is focused at a time (unchanged).
- **paused** — process running and connected, but: `present`s are released immediately with `buffer.release {reason:"focus_lost"}` (local) or dropped with `present.dropped {reason:"focus_lost"}` (remote); no `input.event`s are delivered; parameter commands (`set`, `set-many`, `preset.load`) **are still accepted and applied** — tweaking a paused app (e.g. via MIDI) before switching to it is a supported use case.
- The **launcher is special**: always resident, never paused in the resident-cap sense, never evicted, not counted against `max_resident`.

**Pause is soft.** A paused app keeps running under its unchanged systemd unit: no `SIGSTOP`, no cgroup freezer, no resource-limit changes. A paused app that wants to save CPU stops rendering voluntarily (cubekit does this by default); its background work (data fetching, network subscriptions) continues so that resume is instant and fresh. Per-state resource throttling (e.g. lowering `CPUQuota=` while paused) is future work.

**Residency cap and eviction.**

```toml
# /etc/cube/system.toml
[apps]
max_resident = 1     # maximum concurrently running non-launcher apps (focused + paused)
```

- `max_resident` counts **all running non-launcher app sessions**, focused and paused. Default **1**.
- When a `launch` would exceed the cap, `cubed` evicts the **least-recently-focused paused app** using the normal stop sequence (focus is not touched; the evicted app gets `focus.lost {reason:"stopping"}` only if it was somehow focused, otherwise just the stop path). Eviction is ordered **before** the new unit starts, so the cap is never exceeded.
- With the default `max_resident = 1`, `launch(B)` while `A` is focused works out to: pause `A` → `A` is now the LRU paused app and the cap is exceeded → stop `A` → start `B`. Net effect identical to v5's implicit stop. **The default configuration reproduces v5 behaviour**; residency is opt-in.
- `launch` of an app that is already resident does **not** return `EEXIST` anymore; it behaves exactly like `focus <app>` (resume). `EEXIST` remains the answer only for a `launch` racing a `starting` instance of the same name. Multi-instance remains unsupported (unchanged).
- `stop <app>` works on paused apps too and removes them from the resident set.
- Crash of a paused app (control-connection EOF) follows the v5 crash path: `StopUnit` (idempotent), `app.stopped`, removed from the resident set. Focus is unaffected (it wasn't focused).

**Focus transitions.**

Triggers for a focus change: `launch`, `focus`, `switch`, the Home reserved key (focus launcher), the Back reserved key (stop focused app → launcher), app exit.

On **focus loss** (app remains resident):

1. `cubed` synthesises release events for held keys/buttons and stops forwarding input (existing §5.7.1 behaviour, unchanged).
2. `cubed` emits **`focus.lost {reason}`** on the app's control connection. `reason ∈ "app_switch" | "home" | "stopping"`. `"stopping"` is emitted on the stop path so that the ordering guarantee *pause-before-stop* holds for app-side SDKs.
3. In-flight `present`s are released with `reason:"focus_lost"` (existing).
4. `cubed` retains a copy of the app's **last displayed frame** (48 KiB per resident app, bounded by `max_resident`).

On **focus gain** (resumed resident app):

1. `cubed` re-commits the retained last frame — the user sees the app instantly, before its render loop produces a fresh frame.
2. `cubed` emits **`focus.gained`** followed by an `input.snapshot` of current controller state (existing §5.7.1 behaviour).
3. The app's next `present` resumes the normal flow.

Both `focus.lost` and `focus.gained` are **reliable-tier** events (§5.3 classification): dropping them would desynchronise the app's lifecycle, so a non-reading app trips the existing fail-loud disconnect policy.

`cubectl switch <app> [transition]` means: *focus* the resident instance if one exists, else *launch*; apply the configured transition to the focus change. Hard cut remains the only v1 transition mode.

**Launch sequence:**

1. Client sends `launch <app>` to `cubed`.
2. `cubed` validates `<app>` against the regex and the on-disk manifest.
3. If another app is currently focused, `cubed` pauses it (and evicts the least-recently-focused paused app first if the residency cap would otherwise be exceeded — see "Residency cap and eviction" above).
4. `cubed` invokes `StartUnit("cube-app@<app>.service")` via sd-bus.
5. App process starts; `libcube` connects to `/run/cube/ctl`, sends `hello` + `register`.
6. `cubed` waits up to a configurable timeout (default 3 s) for registration; on success returns `ok` to the launcher client and emits `app.started`.
7. The app's first `present` triggers a focus transition (atomic commit replaces the previous primary framebuffer).

**Stop sequence:**

1. Trigger: client `stop`, system Back button, or `launch` of a different app.
2. `cubed` immediately marks the app as `stopping`: future `present`s from it are dropped on the floor, registered buffers are flagged `released(reason="focus_lost")`.
3. `cubed` immediately queues the launcher's last frame for atomic commit. The user sees the launcher within one vblank, regardless of what the app does next.
4. In parallel, `cubed` calls `StopUnit("cube-app@<app>.service")` via sd-bus. systemd sends SIGTERM.
5. If the app does not exit within `TimeoutStopSec=1`, systemd sends SIGKILL. Process cleanup is bounded to ≤1 s.
6. `cubed` observes control-connection EOF, emits `app.stopped`.

**Crash handling.** Identical to stop except triggered by unsolicited EOF on the registration connection. `cubed` calls `StopUnit` (idempotent if already exited), updates state, returns focus.

**Self-launched apps (dev workflow).** A developer running `./snake` from a terminal can register with `cubed` in dev mode — but only if the process runs as the `cube-app` user, because §5.3's peer-credential check rejects `register` from any other UID on the SEQPACKET socket (admin-login users may only issue `cubectl`-style commands, not register as apps). In practice this means: `sudo -u cube-app ./snake`, or starting via `systemd-run --unit=... --uid=cube-app ./snake`. `cubed` accepts the registration with `mode: "dev"` and lifecycle-tracks it without owning its supervision. Stop semantics for dev-mode apps:

- `cubed` sends `app.stop` as a control event/request to the app.
- If the app does not exit within a short grace period, `cubed` revokes focus anyway and closes its control/present connections.
- `cubed` does **not** promise to kill the remote process; that is the developer's problem. The display is recovered regardless, because no dev app ever owned DRM.

Residency semantics apply to `mode:"remote"` and `mode:"dev"` sessions unchanged — they are sessions like any other. A paused remote app's UDP frames are counted and reported via `present.dropped {seq, reason:"focus_lost"}` on its control connection; the sender keeps its loop gated on acks as before, so a paused remote app naturally throttles itself if it keeps rendering. A paused remote session is also **exempt from the §6.2 `frame_stream_idle` teardown**: the 30 s UDP idle timer runs only while the session is focused or starting and re-arms from zero on `focus.gained` — a paused remote app that stops rendering (the expected behaviour; cubekit's default) must not be torn down for going quiet. While paused, session liveness is judged by the admin control connection alone.

### 5.3 Control plane

A single connection-oriented JSON protocol carries every non-pixel interaction. **No pixel data ever travels on this channel.** Frames are carried out-of-band:

- Local apps: pixels live in shared memory registered once; per-frame `present` over the SEQPACKET control socket carries only `{buffer_id, seq, damage?}`.
- Remote apps (dev only): pixels travel on a separate UDP frame stream (§6.2).

**Transport.** `cubed` listens on two AF_UNIX sockets in `/run/cube/`. There is no TCP transport.

- **`/run/cube/ctl` — `AF_UNIX SOCK_SEQPACKET`** (mode `0660`, group `cube`). One JSON object per packet. `SCM_RIGHTS` ancillary data binds unambiguously to the packet that carries it — required for `buffer.register`. SOCK_SEQPACKET is chosen over SOCK_STREAM because the v3 SOCK_STREAM + JSON-Lines + SCM_RIGHTS combination has subtle fd-to-message-association bugs (`recvmsg` sees ancillary data on whichever segment the kernel happens to deliver it with, not on whichever line carries the JSON). This is the socket local supervised apps connect to.
- **`/run/cube/admin` — `AF_UNIX SOCK_STREAM`** (mode `0660`, group `cube`). JSON Lines, newline-delimited. **Does not carry SCM_RIGHTS**; `buffer.register` is rejected here. This is the socket `cubectl` connects to, and the socket a remote dev client reaches via SSH-forwarded Unix socket. It is functionally what v4 specified as the TCP control transport, moved onto a Unix socket so SSH socket-forwarding can land on it directly with no in-band TCP listener.

Both sockets are bound by `cubed` at startup as `cube-daemon:cube 0660`. SSH socket forwarding (`ssh -L /tmp/cube-admin.sock:/run/cube/admin`) creates a local Unix socket on the developer's machine that proxies bytes to `/run/cube/admin` on the Pi.

**Peer authentication.** On every accepted Unix-socket connection `cubed` reads `SO_PEERCRED` and classifies the peer:

| Socket | UID | Capabilities |
|---|---|---|
| `/run/cube/ctl` (SEQPACKET) | `cube-app` | App connection; may `register` an app (subject to PID-vs-MainPID match for supervised instances), `buffer.register`, `present`, `set` its own params. |
| `/run/cube/ctl` (SEQPACKET) | `cube-daemon` | Reserved (internal helpers). |
| `/run/cube/ctl` (SEQPACKET) | login user in `cube` group | Admin connection; may issue `cubectl` commands but may not `register` as an app. |
| `/run/cube/admin` (STREAM) | any UID in `cube` group (typically login user or `cube-app` on remote forwarded session) | May issue `cubectl` commands. May `register` as a **remote** app — `mode:"remote"` only; the PID-vs-MainPID check does not apply (no supervised unit exists for a remote app). May not `buffer.register` (no SCM_RIGHTS). |
| Either socket | any other UID | Rejected at `hello` with `EBADREQ`. |

This is what makes the "apps cannot impersonate `cubectl`" claim true (it was only structurally true in v3 because the same UID ran everything).

**App-instance identity.** All supervised apps share the same UID (`cube-app`), so UID alone cannot distinguish which instance sent a `register` for app name `X` on the SEQPACKET socket. To prevent one app from impersonating another at the control-plane level, `cubed` matches the connecting PID (from `SO_PEERCRED`) against the PID of the unit it launched: after calling `StartUnit("cube-app@<X>.service")` via sd-bus, `cubed` queries the unit's `MainPID` property and records it. A `register` request with `name: "X"` is accepted only if `SO_PEERCRED.pid` matches the recorded `MainPID` for that unit. For dev-mode apps (launched externally as `cube-app`), no `MainPID` constraint applies — `cubed` accepts the first `register` with `mode:"dev"` from any `cube-app` process whose name has not already been claimed by a supervised instance. For remote-mode apps on `/run/cube/admin`, no PID constraint applies (the connection came from another machine through SSH).

**Trust model on `/run/cube/admin`.** Any user in the `cube` group can connect locally; remote callers must first authenticate to SSH and be authorised by sshd to forward the Unix socket. v1 does not add a second auth layer at the cubed protocol level for the admin socket; the trust model is "if you reached this socket, you are trusted." TLS or pre-shared-token auth at the protocol level is out of scope (and unnecessary now that all remote traffic crosses an SSH channel).

**Protocol.** JSON objects. On `/run/cube/ctl` one object per `SOCK_SEQPACKET` packet, with optional `SCM_RIGHTS` ancillary data bound to that packet. On `/run/cube/admin` one object per newline-delimited line (`\n`). Three message kinds: request (`id`, `cmd`), response (`id`, `ok`, `result` or `error`), event (`event`, no `id`).

**Maximum message size 64 KiB.** Comfortable now that frames are out-of-band; the largest single message is a schema dump or a preset export blob. Messages exceeding the limit return `EBADREQ`.

**Connection handshake.** Every connection's first request is `hello` carrying protocol version. Mismatched majors are rejected with `EVERSION`. Apps follow `hello` immediately with `register`.

**Command catalog (summary):**

| Category | Commands |
|---|---|
| Session | `hello`, `register` |
| Lifecycle | `list`, `status`, `launch`, `stop`, `focus`, `restart` |
| Buffers | `buffer.register` (apps on `/run/cube/ctl` only, with `SCM_RIGHTS`), `buffer.release` (event from `cubed` → app) |
| Frames | `present` (apps on `/run/cube/ctl` only), `present.displayed` (event from `cubed` → app), `present.dropped` (event from `cubed` → app, remote-rendering frames dropped before display) |
| Input | `input.event`, `input.snapshot`, `input.device_state`, `input.dropped` (events from `cubed` → focused app) |
| Stats | `client.stats` (event from app → `cubed`, carries app-side remote-sender drop counters / last_seq; surfaced by `cubed` in `cubectl status`) |
| Power | `power.state` (event from `cubed` → all subscribers; `state ∈ "active" | "blanked"`, see §5.12) |
| Power (admin) | `power.blank`, `power.wake` (admin peers only; see §5.12) |
| Parameters | `get`, `get-all`, `set`, `set-many`, `describe`, `subscribe`, `unsubscribe` |
| Presets | `preset.list`, `preset.load`, `preset.save`, `preset.delete`, `preset.current`, `preset.export`, `preset.import` |
| Diagnostics | `doctor.report` (machine-readable form of `cubectl doctor` output) |

**Errors.** Short errno-style codes: `EBADREQ`, `EUNKNOWN`, `ENOAPP`, `ENOKEY`, `ETYPE`, `ERANGE`, `EENUM`, `EREADONLY`, `EEXIST`, `ENOENT`, `EVERSION`, `ETIMEOUT`, `EBUSY`, `ENOTRUNNING`.

**Event reliability classification.** Events are classified into two tiers so a slow consumer cannot deadlock a well-behaved app by losing a critical message.

**Reliable** — never silently dropped:

- All request responses.
- `buffer.release` (dropping it would deadlock an app waiting to reuse a buffer).
- `present.displayed` (apps use it for latency / FPS measurement).
- Lifecycle: `app.started`, `app.stopped`, focus transitions.
- `focus.lost`, `focus.gained` (dropping them would desynchronise the app's lifecycle).
- `power.state` (active / blanked).
- `input.event` and `input.snapshot` (input affects local app state).

If a reliable event cannot be delivered because the subscriber is not reading, `cubed` disconnects the connection, revokes focus if it was the focused app, releases its registered buffers (`reason: "focus_lost"`), and returns to launcher. This is a fail-loud policy: a stuck consumer becomes a stopped app, not a hung system.

**Lossy / resyncable** — may be coalesced or dropped:

- `param.changed`, `params.changed`
- `remote.frames_dropped`, `client.stats`
- Any status-style update

When `cubed` drops lossy events on a slow consumer, it emits a single `events.dropped {since_seq}` summary; the subscriber resyncs via `get-all`.

**Input-specific resync.** Input is reliable but has its own resync path because dropping individual key events leaves app-local key state wrong. Each `input.event` carries `input_seq` (monotonic per connection). If `cubed` ever has to drop input events on an app that is somehow not reading them quickly enough, it emits:

```json
{"event":"input.dropped", "since_seq":120}
{"event":"input.snapshot", "input_seq":140,
 "keys": {"BTN_A":0, "BTN_B":0}, "abs": {"ABS_X":16384, "ABS_Y":16384}}
```

The snapshot's `input_seq` is the next event the app should expect.

**Offline behaviour.** Commands are split by whether they need the app's live snapshot.

- **Always offline-capable** (answered from disk against the declarative schema, no app launch): `list`, `describe`, `preset.list`, `preset.export`, `preset.delete`, `preset.import`.
- **Requires app running** (returns `ENOTRUNNING` otherwise): `set`, `set-many`, `preset.load`, `subscribe`.
- **`preset.save`:** if the app is running, `cubed` routes the request to the app to snapshot its current parameter values, then writes the preset file. If the app is not running, `preset.save` is rejected with `ENOTRUNNING` — there is no "current snapshot" to save.

All offline operations write through the same `flock()`-protected critical section as online operations (§5.6).

### 5.4 Parameter system

Each app owns its parameter values, current snapshot, and persistence. **Schema is fully declarative**, so `cubed` can validate offline without running app code.

**Schema declaration.** Each app ships a `schema.toml` at a fixed path (see §7). Schema is also exported in-band via `describe`. Schema-level field (top of file, not per-parameter): `schema_version` (integer; incremented when the parameter set changes in a backward-incompatible way). Per-parameter fields:

- `key`, `type` (`bool | int | float | string | enum | color | vec2 | vec3`)
- `default`
- optional `min`, `max`, `step`, `unit`
- `enum`'s `values`
- `required` (true | false)
- `readonly` (true | false; user-settable presets cannot override)
- `shareable` (captured in presets, portable between cubes)
- UI metadata (`group`, `label`, `description`)

There is no custom validation logic in apps. Cross-field constraints expressible declaratively (e.g. "max ≥ min") are added to the schema language only if needed; until then they are out of scope. There is also **no declarative migration mechanism** — see §5.5 for preset version-mismatch handling.

**Atomic snapshot.** Inside the app, parameter values live in an in-memory snapshot that the render loop reads atomically at the top of each `loop()` invocation. A separate control thread receives `set` commands, validates, publishes a new snapshot atomically. The render thread sees a consistent set for a whole frame; mid-frame tearing is impossible by construction.

**Monotonic seq.** Every state-changing command produces a new per-app sequence number. `seq` appears in responses to `set` / `set-many` / `preset.load`, in every `param.changed` / `params.changed` / `preset.loaded` event, and in the result of `get-all` and `preset.current`. Subscribers detect dropped events by `seq` gaps and resync via `get-all`.

### 5.5 Preset system

A preset is a named subset of an app's parameter values (`shareable=true` only), persisted as a TOML file. Presets can be loaded, saved, deleted, exported, and imported, and shared between cubes via plain file transfer.

**Preset name validation.** Preset names must match `^[a-zA-Z0-9._-]+$` and must not be equal to `.` or `..`. Any name containing `/`, control characters, or equal to the single-component path references `.` or `..` is rejected with `EBADREQ` before any file is touched. App names are validated identically (same regex, same explicit rejection of `.` and `..`).

**File locations:**

- Built-in: `/usr/share/cube/apps/<app>/presets/<name>.toml` (read-only)
- User: `/var/lib/cube/apps/<app>/presets/<name>.toml` (read-write)
- Merge order: user shadows built-in
- Tombstone: `<name>.deleted` in the user dir suppresses a built-in

**Format.** Self-describing TOML: `[meta]` (app, schema_version, preset_name, optional author/description/created/version) + `[params]` (key=value, only `shareable=true` keys).

**Import validation.** `cubed` validates against the on-disk schema:

- Reject on `meta.app` mismatch with `ENOAPP`.
- Reject on `meta.schema_version` mismatch with `EVERSION`. v1 deliberately has no migration mechanism: if the preset was written against an older schema, the user re-saves from current app defaults. The error message names both versions so the user knows what happened.
- Drop unknown keys with a structured warning entry.
- Clamp out-of-range values with a structured warning entry.
- Reject type mismatch with `ETYPE`.

Because all validation is declarative, this works without launching the app.

**Import warnings are machine-readable.** The `preset.import` response includes a `warnings[]` array of structured entries — UIs and `cubectl` can decide how to display them; no string-scraping required:

```json
{
  "id": 42,
  "ok": true,
  "result": {
    "warnings": [
      {"key":"speed",     "code":"CLAMPED",        "from":999, "to":10},
      {"key":"old_param", "code":"UNKNOWN_DROPPED"}
    ]
  }
}
```

Defined codes: `UNKNOWN_DROPPED`, `CLAMPED` (with `from`/`to`), `READONLY_DROPPED`, `NON_SHAREABLE_DROPPED`.

**Why no migrations in v1?** A migration mechanism is an irreversible commitment — once apps rely on it, removing or changing it breaks every saved preset. Until there's a real schema_version bump to design against, the migration primitives would be speculative. The cost of rejecting a preset and re-saving is low; the cost of getting the migration design wrong is permanent.

**Atomic load.** `preset.load` produces a single snapshot (defaults overlaid with preset values) and atomically publishes it. The render loop sees old values for the last frame and new values for the next.

### 5.6 Persistence

Single tier. Hot/cold distinction from v2 is removed.

| What | Location | When written | Durability |
|---|---|---|---|
| App runtime state (last-used values) | `/var/lib/cube/apps/<app>/config.toml` | Debounced (5-min idle after last change) and on SIGTERM | Page cache, no `fsync` |
| Explicit preset save / import / delete | `/var/lib/cube/apps/<app>/presets/<name>.toml` | Immediately on user request | write-temp-rename + `fsync` file + `fsync` parent dir |
| Scratch / IPC | `/run/cube/apps/<app>/` | Whenever | tmpfs; **not promised to persist across crash or reboot** |

Debounced runtime writes skip `fsync` (acceptable to lose the last few minutes of un-checkpointed changes on power loss). Explicit user actions (`preset.save`, `preset.import`, `preset.delete`) call `fsync` on the file and on the parent directory, because the user expects them to survive an immediate power cycle.

**Concurrency / file locking.** Both `cubed` (handling all preset operations — `preset.save`, `preset.import`, `preset.delete`, offline `preset.list` / `preset.export`) and the app process (writing `config.toml` debounce writes) may touch the same directory tree. `cubed` is the sole writer of preset files; the app process only writes `config.toml`. Atomic write-temp-rename guarantees crash atomicity for individual files but does not coordinate concurrent operations. v4 added a per-app advisory lock, kept in v5:

```
/var/lib/cube/apps/<app>/.lock
```

Both parties acquire an exclusive `flock()` on this file around:

- app process writes to `config.toml`,
- `cubed` operations: `preset.save`, `preset.import`, `preset.delete`, tombstone creation,
- `cubed` `preset.list` / `preset.export` when consistency across multiple files is required (best-effort otherwise).

The lock is released as soon as the atomic-rename completes. Holders must not retain the lock across IPC or sleeps. The lock is purely advisory between `cubed` and the well-behaved app; it is not a security boundary.

**Boot flow.** On startup, the app reads `config.toml` from disk, falls back to schema defaults for missing keys, publishes the initial snapshot, then opens the control connection. The app does **not** read anything from `/run/cube/apps/<app>/`; that directory is volatile by design.

### 5.7 Sensors and input

Most sensor data is **not** carried by `cubed`'s protocols. Continuous-stream sensors are opened directly by the app via the standard Linux interface for that device class. **The exception is the joystick / controller, which `cubed` owns and forwards over the control plane** — see §5.7.1.

| Sensor | Linux subsystem | `libcube` wrapper | Source for the app | Mac dev backend |
|---|---|---|---|---|
| IMU (MPU6050) | IIO (`/dev/iio:deviceN`) | `Imu` | Direct (app opens IIO) | Null / synthetic |
| Joystick / controller | evdev — **owned by `cubed`** | `Joystick` | Control plane `input.event` | SDL2 / HID — **handled locally in `libcube`** on the Mac; not forwarded to `cubed` (see §5.7.1) |
| GPIO buttons | evdev via `gpio-keys` — **owned by `cubed`** | `Joystick` (same surface) | Control plane `input.event` | n/a |
| ADC | IIO | (low-level access) | Direct (app opens IIO) | n/a |

The orientation correction logic (`Mpu6050::applyOrientation()`) from Cube 1.x is preserved, moved into the `Imu` wrapper, and continues to read its parameters from configuration (now `/etc/cube/system.toml`).

#### 5.7.1 Input routing through `cubed`

**All controller input flows through `cubed`.** `cubed` is the only process that opens the physical controller's evdev node; it reads events, applies focus, separates reserved keys from app keys, and forwards the rest to the focused app **over the control-plane Unix socket as JSON object events** (one JSON object per `SOCK_SEQPACKET` packet on `/run/cube/ctl`; one JSON object per newline on `/run/cube/admin`). Apps never open `/dev/input/event*`. There is no uinput virtual device.

The mental model: just as `cubed` is a Wayland-lite compositor for pixels, it is also a Wayland-lite input router for the controller. The app-side `Joystick` wrapper in `libcube` consumes input events from the control connection instead of reading evdev directly.

**Reserved keys (handled inside `cubed`, never delivered to apps):**

- **Back / Quit** — sends `stop` to the focused app via the same code path as a control-plane `stop` from a client.
- **Home / Launcher** — focus the launcher app.
- **Power** — initiates orderly shutdown via systemd.

**Non-reserved events** become `input.event` messages on the focused app's control connection (see §6.1 for the schema).

**Controller discovery.** Many cubes use a Bluetooth controller that pairs/connects at runtime, so a fixed `by-id` device path cannot work. `cubed` instead:

- Reads `system_controller_name_pattern` from `/etc/cube/system.toml` (e.g. `"8BitDo SN30*"`).
- Monitors udev for evdev `add` and `remove` events.
- On `add`, if the device's `NAME` matches the pattern and no controller is currently owned, `cubed` opens it, calls `EVIOCGRAB` to grab exclusive access, and begins reading.
- On `remove` (or the device disconnecting), `cubed` releases the slot, emits `input.device_state {connected: false}` to the focused app, and goes back to waiting.
- On re-connect, `cubed` emits `input.device_state {connected: true}` followed by an `input.snapshot` of the current button/axis state.

The runtime pattern matches what `cubed` will *grab*; the kernel ACL that lets `cubed` open the device is set by udev independently (see "Permissions" below).

**Stable per-device identity (`hw_id`).** Each discovered controller also carries an optional **`hw_id`** — a stable, per-*device* identifier distinct from `vid_pid` (which only names the *model*). It is sourced from the evdev `uniq` attribute (udev `UNIQ`), which for Bluetooth pads is typically the controller's HW (Bluetooth) address; when `uniq` is empty — common for wired pads — `cubed` falls back to the udev `ID_PATH` (the stable topological bus path), and finally to the evdev `phys` string. `hw_id` lets a client tell two connected controllers of the *identical* model (same `vid_pid`) apart. It is **optional and additive** on the wire (`Option<String>`, `#[serde(default)]`); clients that do not know the field ignore it and lose nothing. The controller-roster and per-player wire shapes that surface `hw_id` (the roster/binding events on the §5.13 subscription stream) are detailed in the [gamepad chapter](../cube-gamepad.md).

If the controller is absent, reserved keys are inaccessible from the cube hardware, but `cubectl` and the optional GPIO `gpio-keys` device (also routed through `cubed`) can still drive Back/Home/Power.

**Focus and non-focused apps.** Only the focused app receives forwarded `input.event`s. Non-focused apps see nothing. On focus change, `cubed` synthesises release events for any keys/buttons currently pressed on the outgoing app's session so it does not see a stuck key, and emits a fresh `input.snapshot` on the incoming app's session so it starts from a known state.

**Why this beats a uinput virtual device** (which v2 specified):

- One IPC mechanism (the control plane) for all app-bound traffic; nothing to permission or discover separately.
- Focus is enforced trivially — `cubed` just does not write events on a non-focused connection. No race window where a non-focused app could read from the virtual evdev device.
- Works identically over the admin (remote dev) control plane — Mac dev apps receive controller input the same way Pi apps do, with no platform-specific code in `libcube`'s consumer side.
- Apps do not need evdev / SDL joystick code paths on the Pi at all; the `Joystick` wrapper in `libcube` is the only consumer.
- No `/dev/uinput` permission, no virtual-device naming, no udev rules for the synthetic device.

**Permissions.** Static udev rules cannot read a runtime TOML pattern, so the package installs a **generated** udev rule at install time:

```
/usr/lib/udev/rules.d/90-cube.rules        # vendor-installed, generated at install
```

The generator reads the default `system_controller_name_pattern` from the package's default `/etc/cube/system.toml` and emits a rule that grants ACL `rw` to user `cube-daemon` for any evdev device whose `ATTRS{name}` matches the pattern, and for `gpio-keys` devices. An admin override can be placed at:

```
/etc/udev/rules.d/91-cube-input.rules      # local override
```

If `system_controller_name_pattern` changes at runtime (admin edits `/etc/cube/system.toml`), `cubed` will still discover and `EVIOCGRAB` devices matching the new pattern as long as the kernel ACL grants access. For Bluetooth pads that match the install-time pattern, ACL access is automatic; for devices outside the pattern, the admin updates the udev override and re-triggers udev. The `cube-daemon` user is **not** added to the `input` group, which would expose every input device on the system. `/dev/uinput` is no longer used anywhere. The `cube-app` user has no input-device access at all.

**Mac dev mode (clarification).**

- **Physical cube controller (Pi):** `cubed` reads evdev, applies focus, forwards via `input.event`. Apps consume from `libcube`'s `Joystick` wrapper over the control plane. Unchanged.
- **Mac-local SDL joystick (remote dev mode):** `libcube` on the Mac reads SDL2 / HID directly and feeds the `Joystick` wrapper locally — the events do **not** travel to `cubed`. This keeps the dev-loop fast (no network round-trip on input) and avoids a second source of "system controller" inputs on `cubed`'s side. The reserved keys (Back / Home / Power) still go through `cubed` from the Pi's own controller or via `cubectl`.

### 5.8 Audio (full duplex)

Audio I/O is end-to-end an app-local concern. Apps open audio devices via SDL2 (which uses ALSA on Linux and CoreAudio on macOS) for both capture and playback.

- **Capture (mic):** Audio-reactive apps capture the local microphone via SDL2.
- **Playback (output):** Apps play sound effects, game audio, or music directly via SDL2 audio output.

**`SDL_AUDIODRIVER=alsa` is set in `cube-app@.service`** via `Environment=`. Without this, SDL2 inside a headless system service tries PulseAudio/PipeWire first and fails because there is no user session or `XDG_RUNTIME_DIR` populated with a Pulse/Pipe socket. ALSA goes directly to `/dev/snd/*` and works under a system service.

Audio devices are never routed through `cubed`. Volume control is the OS's responsibility, exposed via `amixer` (ALSA mixer) on the appliance.

### 5.9 MIDI

MIDI input is a first-class control surface, intended primarily for live parameter tweaking.

- Linux subsystem: ALSA sequencer plus rawmidi.
- Cross-platform library: RtMidi (CoreMIDI on macOS).
- Bridge daemon: `cube-midi-bridge` (systemd-managed). Reads `/etc/cube/midi.toml`, subscribes to MIDI events, translates them into `cubectl set` / `preset.load` calls.

**Mapping format** (TOML):

```toml
[[map]]
device = "nanoKONTROL2"      # substring match on MIDI client name
type = "cc"                  # cc | note | pc
channel = 1
cc = 7
target_app = "pixelflow3"
target_key = "bass_gain"
range = [0.0, 4.0]           # remap 0..127 → this range
```

`type = "pc"` (program change) targets `preset.load`. MIDI clock distribution is out of scope for v1.

### 5.10 Brightness

Brightness is a **global system setting**, not an app-level concern. In Cube 1.x the only caller of `setBrightness` was MainMenu's settings screen, which set a single global value on the `matrixserver` renderer. v2 reflects that: the API is removed from `libcube`. Apps cannot read or write brightness.

The backend is the standard Linux backlight interface. The kernel DRM driver registers a backlight device, and brightness is controlled by writing to `/sys/class/backlight/<name>/brightness`. The kernel clamps to `max_brightness`. Persistence across reboots is handled by `systemd-backlight.service` (saved at shutdown, restored at boot) — no Cube-specific persistence code.

Who is allowed to write:

- **`cubed`** — the sole sysfs writer. Sysfs ACL is granted to the `cube-daemon` user only. `cubed` rate-limits writes to ≤20/sec to avoid SPI/I²C bus contention from slider drags.
- **`cubectl brightness <value>`** as a thin convenience wrapper that sends the request to `cubed` over the control plane; `cubed` performs the actual sysfs write.
- **The launcher / settings UI** (whichever process implements the settings screen — in v1 that is the launcher stub) adjusts brightness by sending a command to `cubed` over the control plane, **not** by writing sysfs directly. The launcher runs as `cube-app`, which has no backlight access.

The `cube-app` user has no backlight access — apps and the launcher cannot read or write `/sys/class/backlight/` directly. All brightness changes go through `cubed`.

### 5.11 Audio / visual synchronisation

The two output paths have very different latency profiles:

- **Audio** goes app → SDL2 → ALSA → DAC. End-to-end latency is the SDL2 buffer length (typically ~10–20 ms, app-controllable).
- **Video** goes app → `libcube` → control socket → `cubed` → memcpy into DRM FB → atomic commit → wait for vblank → SPI DMA-out → display. End-to-end latency is socket IPC + vblank quantisation + SPI transfer time, on the order of one full frame at the configured `refresh_hz` plus a few milliseconds.

For rhythm games and audio-reactive visualisations a frame or two of skew between sound and light is audibly wrong. The app needs to know the current end-to-end video latency so it can delay the audio path to match.

**`libcube` measures and exposes the present→displayed latency** by timestamping every `present` and every matching `present.displayed`. The rolling stats are accessible from the app via:

```cpp
struct VideoLatency {
    std::chrono::microseconds mean;
    std::chrono::microseconds p95;
    std::chrono::microseconds min;
    std::chrono::microseconds max;
    uint32_t window_frames;   // size of the rolling window
};
VideoLatency libcube::videoLatency();
```

The window is a configurable rolling count (default 120 frames ≈ 2 s at 60 fps). An app doing tight audio sync reads `mean` (or `p95` if it prefers headroom over freshness) and uses it as the delay applied to its SDL2 audio submission — typical pattern: schedule audio events `mean` ahead of their visual counterpart, or push audio frames into the SDL buffer with a matching latency target.

**Only the client (`libcube`) measures latency.** `cubed` cannot know the app-side `present` submit timestamp without the app sending it. The two quantities are subtly different — `libcube` measures `(present.displayed received by app) − (present submitted by app)`, which is what audio compensation actually needs; `cubed` could at best measure `(page-flip event) − (cubed receive time)`, which omits the IPC leg and (remotely) the network. v4/v5 keep a single source of truth: `libcube`.

For remote apps, the client-observed value naturally includes the network leg in both directions: the outgoing UDP frame transit and the incoming control-socket ack. That is exactly what the Mac-side audio path needs. It is an *upper bound* on the visible-pixel latency rather than a pure one-way display latency; this is documented to apps so they do not double-compensate.

**Apps opt in to publishing the stat to `cubectl status`.** If an app wants its videoLatency to appear in `cubectl status`, it emits the value periodically as part of the same `client.stats` event used for remote drop counters (§6.2):

```json
{"event":"client.stats",
 "remote_sender_dropped":0, "last_seq":420,
 "video_latency_us": {"mean":18250, "p95":21300,
                      "min":16100, "max":23500, "window":120}}
```

`cubed` does not compute or push these numbers on its own; it only forwards what the app reports. This is a measurement-and-expose feature, not a closed-loop compensator.

### 5.12 Power management

Blanking is **display off, system on** — a single black framebuffer committed by `cubed`, no process state changes, focus unchanged.

**Idle blanking.** The idle timer runs when the focused entity is:

- the **launcher**, or
- an app whose manifest declares **`[power] idle_blank = true`** (§7.2).

For all other focused apps the timer is inert — animations and games render continuously by design and are never idle-blanked. The intended opt-in audience is the dashboard/info app class, where "no input for N minutes" reliably means "nobody is watching".

Behaviour:

- The timer resets on every raw input event observed by `cubed` from the system controller (including events for reserved keys, which are consumed by `cubed` and never delivered to apps as `input.event`) and on every `cubectl` command that touches focus or parameters.
- On blank, `cubed` queues a single atomic commit of an all-zero framebuffer and emits a `power.state` event with `state: "blanked"`. The focused entity (launcher or opted-in app) continues to run; its `present`s are dropped with `buffer.release {reason: "blanked"}` until wake.
- On wake, `cubed` re-commits the focused entity's last submitted framebuffer and emits `power.state {state: "active"}`. The next `present` from the focused entity resumes normal flow.
- **Wake-on-input is wake-only.** The first input event after `power.state = "blanked"` is consumed by `cubed` to wake the display; it is **not** forwarded to the focused app as an `input.event`. This avoids accidental selection on the launcher (or focused app) when the user pokes a button just to see the cube light up. Subsequent input events are delivered normally. A `cubectl` command that touches focus or parameters also wakes; in that case the command itself is the wake action.
- `idle_blank_after_sec = 0` disables the idle timer entirely. This is the default — opt-in, not opt-out, to avoid surprising existing user expectations.

**Explicit blank/wake (mechanism in `cubed`, policy outside).** Two commands are valid on admin connections (`/run/cube/admin`, or local admin peers on `/run/cube/ctl`):

| Command | Effect |
|---|---|
| `power.blank` | Immediately blank the display (idempotent). Emits `power.state {state:"blanked"}`. |
| `power.wake` | Immediately wake (idempotent). Re-commits the focused session's last frame, emits `power.state {state:"active"}`. |

`cubectl blank` / `cubectl wake` are thin wrappers around these commands.

Apps **cannot** call `power.blank` or `power.wake` (rejected with `EBADREQ` on app connections). Schedules ("blank 23:00–07:00"), presence-based policies, and similar automation are deliberately **not** implemented inside `cubed`; they are external clients of these commands (Home Assistant, cron + `cubectl`). This keeps `cubed` free of scheduling code and lets policy evolve without daemon releases. App-initiated blanking is out of scope: an app that wants the display off exposes a parameter and lets external policy act on it.

A `power.blank`-initiated blank obeys the same wake rules as an idle blank, **plus** `power.wake`. There is exactly one blanked state, regardless of which trigger (idle timer or explicit command) caused it.

**Relationship to app lifecycle.** Blanking still does not change focus. The focused app keeps its focus while blanked; its presents are dropped with `reason:"blanked"`. App-side SDKs are expected (cubekit does this) to treat `power.state {state:"blanked"}` as a pause trigger — stop rendering, keep background work — and `power.state {state:"active"}` as resume. From `cubed`'s perspective this is purely advisory: a focused app that keeps presenting while blanked is merely wasting its own CPU.

Brightness (§5.10) is unaffected by blanking and remains a separate, non-binary control.

Out of scope: CPU/SoC sleep, suspend-to-RAM, PSU off, wake-on-USB, RTC wake. These are noted in §13.

Config in `/etc/cube/system.toml`:

```toml
[power]
idle_blank_after_sec = 0     # 0 = disabled; e.g. 600 = blank after 10 min idle on the
                              # launcher, or on a focused app with [power] idle_blank = true
```

Future-launcher implementations that prefer to show a screensaver instead of a hard blank can subscribe to `power.state` and render their own dim frame; v1 simply blanks.

---

## 6. Protocols and formats

### 6.1 Control plane

**Framing.** UTF-8 JSON objects. On `/run/cube/ctl` (SEQPACKET) each object is one packet; on `/run/cube/admin` (STREAM) each object is newline-delimited (`\n`). Maximum message size 64 KiB. **No pixel data is ever sent in this channel** — see §6.2.

**`buffer.register` (`/run/cube/ctl` only).** Registers a sealed shared-memory buffer with `cubed` so subsequent `present` calls can refer to it by `buffer_id`. The shared-memory fd is attached via `SCM_RIGHTS` ancillary data on the same packet. Rejected on `/run/cube/admin` with `EBADREQ` (no fd passing on stream transports).

```json
{"id":10, "cmd":"buffer.register", "buffer_id":0,
 "format":"RGB565", "width":384, "height":64, "stride":768,
 "size":49152}
```

Before accepting, `cubed` performs:

- `recvmsg` on the SEQPACKET — JSON and fd belong to the same packet, no association ambiguity.
- `F_GET_SEALS` on the received fd. Required seals: `F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL`. Missing any → `EBADREQ`.
- `fstat` on the fd; the file size must equal `size` from the request, which must equal `width * stride` and match the declared `format`'s bytes-per-pixel.
- `mmap(PROT_READ, MAP_SHARED)` and cache the mapping for `memcpy` use during `present`.

`buffer_id` is the application's choice and is scoped to this connection only — `cubed` does not synthesize global IDs.

Response: `{"id":10,"ok":true}`. Re-registering an in-use `buffer_id` returns `EEXIST`; `buffer_id` outside `[0, max_buffers)` returns `EBADREQ`.

**`present`.** Per frame, after registration:

```json
{"id":11, "cmd":"present", "seq":100, "buffer_id":0,
 "damage":[0,0,384,64]}
```

`damage` is optional; if absent the full buffer is considered damaged.

Response: `{"id":11,"ok":true}` once queued. `present` on a `buffer_id` that is not in state `free` returns `EBUSY`. Unsolicited events follow (subject to the buffer state machine in §5.1):

- `{"event":"present.displayed", "seq":100, "buffer_id":0}` — fires on page-flip completion (SPI DMA-out completed; LEDs latched — see §4.4). Omitted on drop/replace/focus-loss/blanked.
- `{"event":"buffer.release", "buffer_id":0, "seq":100, "reason":"displayed"}` — fires when the app may reuse the buffer. `reason ∈ "displayed" | "dropped" | "replaced" | "focus_lost" | "blanked"`. Every accepted `present` produces exactly one `buffer.release`.

**Input events (from `cubed` to the focused app, see §5.7.1).** Codes mirror Linux evdev (`KEY_*`, `BTN_*`, `ABS_*`) so the schema is independent of the physical controller.

```json
{"event":"input.event", "input_seq": 120, "t_us": 1234567890,
 "type":"key", "code":"BTN_A", "value":1}

{"event":"input.event", "input_seq": 121, "t_us": 1234567891,
 "type":"abs", "code":"ABS_X", "value":17234}

{"event":"input.snapshot", "input_seq": 140, "device":"8BitDo SN30 Pro",
 "keys": {"BTN_A": 0, "BTN_B": 0, "BTN_START": 0},
 "abs":  {"ABS_X": 16384, "ABS_Y": 16384}}

{"event":"input.device_state",
 "device":"8BitDo SN30 Pro", "connected": true}

{"event":"input.dropped", "since_seq": 120}
```

`input.snapshot` is emitted on focus gain (with the currently-held state), on controller (re)connect, and immediately after `input.dropped` to resync the app's local key state. `input.event`s carry monotonic-clock timestamps (`t_us`, microseconds since boot) and a per-connection `input_seq` so apps can detect gaps and correlate input latency.

**Focus lifecycle events (from `cubed` to the app on its own connection, see §5.2).** Reliable tier (§5.3):

```json
{"event":"focus.lost",  "reason":"app_switch"}   // reason ∈ app_switch | home | stopping
{"event":"focus.gained"}
```

Ordering guarantees:

- `focus.lost {reason:"stopping"}` is emitted before the stop sequence proceeds (best-effort before SIGTERM; an app must still tolerate bare SIGTERM without it, e.g. on `cubed` restart).
- `focus.gained` is always followed by `input.snapshot` before any `input.event`.

`launch` of an already-resident app behaves as `focus` (resume) and does not return `EEXIST` (§5.2).

**Power commands (admin peers only, see §5.12).**

```json
{"id":20, "cmd":"power.blank"}
{"id":21, "cmd":"power.wake"}
```

Both are idempotent and rejected with `EBADREQ` on app connections.

**Remote register on `/run/cube/admin`.** A remote dev app — reaching `/run/cube/admin` through an SSH-forwarded Unix socket — registers with `mode:"remote"` and a `session_token`:

```json
{"id":1, "cmd":"register", "name":"snake", "mode":"remote",
 "session_token":"a7f2c8b13e0f4a9c8b7e1d2f3a4c5b6e"}
```

The `session_token` is an opaque ≥16-byte value chosen by the app. `cubed` records `(session_token → admin_connection)` and waits for the first UDP frame datagram (§6.2) carrying the same token to bind the frame source `(peer_ip, peer_port)` to this control connection.

### 6.2 Remote rendering (binary frame stream, UDP)

> Remote rendering is a **developer-only feature.** Production apps run locally on the Pi via `/run/cube/ctl` and shared memory (§5.1). The remote path targets the developer's Mac on the same switched LAN as the Pi and assumes no hostile actors on the broadcast domain.

**Transport.** UDP on port 2017 in `cubed`. The listener binds `127.0.0.1` by default; LAN binding requires an explicit `remote_render_bind` in `/etc/cube/system.toml` and a loud `WARN` in the journal. There is no equivalent TCP listener — UDP is the only frame transport.

**Topology.** A remote dev session consists of:

- A control connection from the Mac to `/run/cube/admin` on the Pi via SSH-forwarded Unix socket (`ssh -L /tmp/cube-admin.sock:/run/cube/admin pi`).
- A UDP socket from the Mac to `cubed:2017` over the LAN directly (UDP does not tunnel through `ssh -L`).

This is asymmetric and intentional. The control plane gets SSH's encryption, authentication, and connection semantics. The frame plane gets UDP's bare-metal simplicity. Loss of one transport disconnects the session (see "Disconnection" below).

**Session binding.** The handshake binds the UDP `(peer_ip, peer_port)` to a control-plane connection via a shared `session_token`:

1. The Mac opens the admin connection through the SSH-forwarded Unix socket, sends `hello` and then `register {name, mode:"remote", session_token}`. `cubed` records the token and registers a 5 s timeout.
2. The Mac sends a **handshake datagram** to `cubed:2017` over UDP. The datagram payload is exactly:

   ```
   [4 bytes magic = 0x43554248 ("CUBH")]
   [4 bytes flags = 0]
   [16 bytes session_token (raw bytes)]
   [4 bytes format tag = 1 (RGB565)]
   [2 bytes width  = 384]
   [2 bytes height = 64]
   [4 bytes expected_payload_bytes = 49152]
   ```

   = 36 bytes total. Fits trivially in a single UDP datagram at any MTU.

3. `cubed` receives the handshake, looks up the `session_token` in its open-session table, and verifies the token matches a `register` issued within the 5 s window. On success it calls `connect(2)` on the UDP socket with the source `(peer_ip, peer_port)` of the handshake datagram. The kernel will thereafter only deliver datagrams from that peer on this socket; spoofed datagrams from other sources are dropped at the kernel.
4. `cubed` replies on the **control connection** (not on UDP) with:

   ```json
   {"event":"frame_stream.bound", "max_inflight":1,
    "policy":"latest-frame-wins",
    "expected_payload_bytes":49152,
    "mtu_hint":"jumbo_recommended"}
   ```

5. After binding, **only frame datagrams** (format below) flow over the UDP socket. The next datagram from the Mac is the first frame.

If the handshake datagram never arrives within the 5 s timeout, `cubed` emits `app.stopped {reason:"frame_handshake_timeout"}` on the admin connection and tears down the registration. If the `session_token` does not match, the UDP datagram is silently dropped — there is no reply path before the socket is `connect()`-ed.

**The binary frame is the present.** For remote apps there is no JSON `present` and no `buffer_id`. Each frame datagram carries the `seq`, and ack events come back over the admin connection:

```json
{"event":"present.displayed", "seq":100}
{"event":"present.dropped",   "seq":99, "reason":"too_late"}
```

`buffer.release` is **not** emitted on the remote path — the Mac never holds a `cubed`-side buffer.

**Frame datagram format.** One UDP datagram per frame. Header is exactly 16 bytes, little-endian:

| Offset | Field | Size | Value |
|---|---|---|---|
| 0 | magic | 4 | `0x43554246` ("CUBF") |
| 4 | seq | 4 | monotonic, app-assigned |
| 8 | reserved | 4 | 0 |
| 12 | reserved | 4 | 0 |

Followed immediately by `expected_payload_bytes` bytes of pixel data, packed row-major, no padding, stride = `width × bytes_per_pixel`.

`size` is not in the header — the UDP datagram's length carries that information. `cubed` validates `len(datagram) == 16 + expected_payload_bytes` per frame.

The `reserved` words are kept for header-layout stability — a future protocol revision can repurpose them without altering the header size.

**Strict datagram validation.** `cubed` silently drops (counting in `remote.frames_dropped`) any datagram where:

- `magic != 0x43554246`,
- `len(datagram) != 16 + expected_payload_bytes` (the frame size for RGB565 at 384×64 is **49,168 bytes** total: 16 header + 49,152 payload),
- `reserved[0] != 0 || reserved[1] != 0`,
- `seq` is less than or equal to the most recently displayed `seq` for this session (rejected with `present.dropped {reason:"too_late"}` on the control connection).

Validation failures **do not** kill the session — a malformed datagram is just discarded. The session is torn down only by control-connection disconnect, by an unrecoverable session-state violation (e.g. handshake replay during an active session), or by the kernel reporting a permanent UDP socket error.

Partial-frame protocols are not supported in v1; an explicit version bump would be required.

**Backpressure — latest-frame-wins, both sides:**

- **Receiver (`cubed`):** `SO_RCVBUF` is sized to ~`2 * (16 + expected_payload_bytes)` = ~96 KiB. The UDP socket is added to the reactor's epoll set. When readable, `cubed` drains in a tight loop: `while (recvmsg(MSG_DONTWAIT) > 0) latest = msg;` and after the drain submits the highest-`seq` datagram (if any) for DRM commit. Intermediate datagrams that were drained but not submitted fire `present.dropped {seq, reason:"too_late"}` on the control connection. The kernel's own overflow policy (drop newest-on-full) only matters under extreme stalls; on a healthy reactor, `cubed` keeps the socket drained on every epoll wakeup.
- **Sender (`libcube` remote backend):** one `sendto()` per frame. There is no user-space queue, no `TCP_NODELAY`, no partial-frame state machine. If `sendto()` returns `EAGAIN` / `ENOBUFS` (e.g. the UDP send queue is full), the sender drops the frame, increments a local counter, and moves on — the next frame is sent fresh. The app's render loop is gated by `present.displayed` events on the control connection, not by the UDP socket's writability, so a buggy app cannot saturate the link by sending faster than the cube can display.

**MTU and IP fragmentation.** A full frame is 49,168 bytes — much larger than any link-layer MTU. The datagram is IP-fragmented end-to-end:

- **Jumbo frames (9000 MTU) recommended.** With 9000-MTU end to end (Mac, switch, Pi), a frame fragments into **6 IP fragments**. Per-frame loss probability on a quiet switched LAN is very low.
- **Standard 1500 MTU supported, with caveats.** Without jumbo frames a frame fragments into 34 IP fragments. Loss of any one fragment within `net.ipv4.ipfrag_time` (default 30 s) silently drops the whole datagram and the next frame's `seq` carries the gap; `cubed` reports it as `present.dropped {reason:"fragmented"}` once it sees a forward seq jump. On the design's known-good LAN (Pi 100 Mbit and Mac 1 Gbit on the same switch), this is rare in practice but not impossible.

The Mac sender sets `IP_PMTUDISC_DONT` (or the platform equivalent) so the kernel performs IP fragmentation transparently instead of returning `EMSGSIZE` on every send. `cubed` does not need any equivalent option on the receive side — Linux reassembles fragments before the datagram becomes readable.

**Spoofing and peer auth.** Before `connect()` (i.e. during the brief window between admin `register` and handshake datagram), the UDP socket accepts datagrams from anywhere on the LAN; a wrong-token datagram is silently dropped. After `connect()`, the kernel filters out any datagram not from the bound peer. v1 does not add a per-datagram MAC or sequence-token rotation: the threat model (developer's LAN, behind their NAT/firewall, ssh-authenticated control plane) does not justify it.

**`present.dropped` reasons.** `reason ∈ "too_late" | "fragmented" | "focus_lost"`:

- `"too_late"` — `seq` behind a displayed frame, or drained-but-not-submitted under latest-frame-wins.
- `"fragmented"` — kernel reassembly timed out or failed (a forward `seq` jump was observed).
- `"focus_lost"` — frames from an unfocused (paused) remote app (§5.2). The sender naturally throttles itself since its loop gates on acks.

**Diagnostics.** `cubed` emits its own drop event over the admin connection:

```json
{"event":"remote.frames_dropped","client":"snake@dev-laptop",
 "dropped":12,"since_seq":42,
 "by_reason":{"too_late":11,"fragmented":1}}
```

And the app emits its sender-side counters back to `cubed`:

```json
{"event":"client.stats",
 "remote_sender_dropped":7, "last_seq":420}
```

`cubed` surfaces both numbers in `cubectl status`.

**Disconnection.**

- Admin connection EOF or error → `cubed` emits `app.stopped {reason:"control_lost"}`, closes the UDP socket (which un-`connect()`s, but the socket is destroyed regardless).
- UDP socket reports a permanent error (e.g. `EHOSTUNREACH` reported asynchronously) → `cubed` emits `app.stopped {reason:"frame_stream_lost"}` on the admin connection and tears down.
- 30 s of no UDP datagrams with the admin connection still open, **while the session is focused or starting** → `cubed` emits `app.stopped {reason:"frame_stream_idle"}` and tears down. (A live focused remote app should be producing at least one frame per second; a longer gap means the Mac side is wedged or the network has gone away.) The timer is **suspended while the session is paused** — a paused app is expected to stop sending frames (§5.2), so UDP silence carries no liveness signal there; the open admin connection is the liveness check while paused. The timer re-arms from zero on `focus.gained`.

### 6.3 Schema, preset, and state TOML

- **Schema** (`/usr/share/cube/apps/<app>/schema.toml`): per-app, declares parameters (see §5.4). No migration mechanism in v1 — mismatched preset `schema_version` is rejected (§5.5).
- **Preset** (`<presets_dir>/<name>.toml`): self-describing snapshot of shareable params (see §5.5).
- **State** (`/var/lib/cube/apps/<app>/config.toml`): live persisted values + session state (see §5.6).

### 6.4 System configuration

Cross-cutting config at `/etc/cube/system.toml` (root-owned, mode `0644`):

```toml
[display]
# DRM device selection. /dev/dri/cardN numbering is not stable on Pi
# (VC4 HDMI + cube driver + vkms + render nodes can re-order across boots).
# cubed enumerates DRM devices and picks the one whose driver name matches
# `drm_driver` and that exposes a connector matching `connector`.
drm_driver  = "cube-fpga-rpispi"   # for dev: "vkms"
connector   = "Cube-1"             # for dev: "Writeback-1" or similar
mode        = "384x64@60"          # parsed and verified against modes the driver exposes

refresh_hz   = 60
spi_clock_hz = 35_000_000
# bitstream compatibility range is compiled into the driver, not configurable here;
# shown for documentation. The driver refuses probe on any version outside [min, max].
# bitstream_min_version = 1
# bitstream_max_version = 1

[remote_render]
# Developer-only UDP frame stream. Disabled-by-LAN-default: the listener
# binds 127.0.0.1, and a loud WARN fires if `bind` is set to anything else.
# The control plane has no TCP/UDP listener — remote control reaches /run/cube/admin
# through SSH-forwarded Unix sockets (ssh -L /tmp/cube-admin.sock:/run/cube/admin).
enabled = true
bind    = "127.0.0.1"   # default — loopback only. LAN binding requires an explicit IP.
port    = 2017
# Recommended MTU on the LAN end-to-end. cubed only uses this to phrase the
# `mtu_hint` it returns in `frame_stream.bound`; it does not configure interfaces.
mtu_hint = "jumbo_recommended"

[input]
# Pattern matched against evdev device NAME via udev monitor.
# Wildcards: shell-style globs.
system_controller_name_pattern = "8BitDo*"
key_back   = "BTN_SELECT"
key_home   = "BTN_START"
key_power  = "BTN_MODE"

[imu]
xy_rotation_deg = 0.0
xz_rotation_deg = 45.0
yz_rotation_deg = 0.0

[transitions]
mode = "hard_cut"                 # v1: hard_cut only

[power]
idle_blank_after_sec = 0          # 0 = disabled. Applies while the launcher is focused,
                                   # or while a focused app with [power] idle_blank = true
                                   # is focused (§5.12).

[apps]
max_resident = 1          # ≥1. Running non-launcher apps (focused + paused). 1 = launch evicts the previous app.
```

There are **no per-user overrides** for system config — `cubed` and `cube-app` are system services without user home directories. Local admins override settings by editing `/etc/cube/system.toml` directly (the file is root-owned, `0644`).

**`remote_render.bind = "127.0.0.1"` is the default.** Reaching the UDP listener from the Mac then requires either (a) running the Mac and Pi on the same loopback (i.e., dev on the Pi itself, which is the local frame path anyway), or (b) flipping `bind` to a LAN address. Because UDP cannot be tunneled by `ssh -L`, exposing remote rendering to the LAN is the documented dev path; a `WARN` is logged at startup and once per minute thereafter when `bind != "127.0.0.1"`.

---

## 7. Filesystem and packaging layout

### 7.1 Files on disk

```
   /etc/cube/                                          # root:root 0755
   /etc/cube/system.toml                               # root:root 0644
   /usr/lib/systemd/system/cubed.service               (vendor unit)
   /usr/lib/systemd/system/cube-app@.service           (vendor unit template)
   /usr/lib/systemd/system/cube-midi-bridge.service    (vendor unit)
   /usr/lib/udev/rules.d/90-cube.rules                 (vendor udev rules)
   /usr/share/polkit-1/rules.d/50-cube.rules           (vendor polkit rule)

   /usr/libexec/cube/apps/<app>                        # app binary
   /usr/share/cube/apps/<app>/manifest.toml            # display name, icon, version, requires
   /usr/share/cube/apps/<app>/schema.toml              # parameter schema (declarative)
   /usr/share/cube/apps/<app>/icon.png                 # 64×64 launcher icon
   /usr/share/cube/apps/<app>/presets/<name>.toml      # built-in presets

   /run/cube/ctl                                       # AF_UNIX SOCK_SEQPACKET control socket
                                                       # (mode 0660, group cube — local apps,
                                                       #  SCM_RIGHTS-capable)
   /run/cube/admin                                     # AF_UNIX SOCK_STREAM control socket
                                                       # (mode 0660, group cube — cubectl +
                                                       #  remote via SSH-forwarded Unix socket,
                                                       #  no SCM_RIGHTS, no buffer.register)
   /run/cube/apps/<app>/                               # tmpfs scratch (volatile, cube-app-owned)

   /var/lib/cube/apps/<app>/config.toml                # persisted runtime state (flock-protected)
   /var/lib/cube/apps/<app>/presets/<name>.toml        # user presets
   /var/lib/cube/apps/<app>/presets/<name>.deleted     # tombstone over a built-in preset
   /var/lib/cube/apps/<app>/.lock                      # advisory flock between cubed and the app

   /etc/cube/midi.toml                                 # MIDI bridge mapping (root:root 0644)

   /dev/dri/<picked-by-drm_driver>                     # DRM device (cube driver or vkms) — cube-daemon only
   /dev/input/event*                                   # physical controller (cube-daemon-owned via EVIOCGRAB)
   /sys/class/backlight/<name>/brightness              # brightness control (cube-daemon only)
```

Notes:
- `/etc/cube/` is **root-owned**. `cubed` reads `/etc/cube/system.toml` but does not own it.
- `/etc/systemd/system/` is reserved for local admin overrides; vendor units live under `/usr/lib/systemd/system/`.
- `/run/cube/apps/<app>/` is tmpfs and explicitly not promised to persist across an app crash or reboot.
- v1 uses `/run/cube/ctl` for local control + local present commands, and `/run/cube/admin` for `cubectl` and remote dev clients arriving through SSH.
- `/dev/uinput` is **not used by Cube 2.0** anywhere. All input routing is via control-plane `input.event` (§5.7.1).
- The `cube-app` user has **no** ACL on DRM, evdev, or backlight devices.
- No TCP listening port exists in `cubed`. The only network surface is the UDP frame port (default loopback-bound).

### 7.2 App registry (`manifest.toml`)

Each installed app has a `manifest.toml` that `cubed` reads at startup to enumerate apps without launching them:

```toml
[app]
name = "snake"
display_name = "Snake"
version = "2.0.0"
category = "game"
icon = "icon.png"

[requires]
libcube = ">= 2.0"        # OR cubekit = ">= 1.0" — alternative SDK-compatibility
                          # fields; an app declares exactly one, matching the SDK
                          # it links.
inputs = ["joystick"]
sensors = []
network = false           # optional, default false. true = the app package ships
                          # the systemd network drop-in described in §5.2.

[power]
idle_blank = false        # optional, default false. true = the system idle-blank
                           # timer also runs while this app is focused (§5.12).
```

The `[power]` table is optional. `cubed` treats a missing `[power]` table as `idle_blank = false`, and a missing `network` key as `false`. `libcube` and `cubekit` are alternative SDK-compatibility fields — an app declares exactly one. `cubectl doctor`'s manifest validation accepts the `[power]` table and the new `[requires]` fields.

This is also what `cubectl ls` returns to clients.

### 7.3 Debian package layout

A single Debian package `cube` ships `cubed`, `cubectl`, `libcube`, the kernel module (or DKMS source), `cube-midi-bridge`, the systemd units (under `/usr/lib/systemd/system/`), the udev rules (under `/usr/lib/udev/rules.d/`), the polkit rule, and the launcher stub. Apps are separate packages (`cube-app-picture`, `cube-app-cubetestapp`, etc.) that drop into `/usr/libexec/cube/apps/` and `/usr/share/cube/apps/<app>/`.

---

## 8. Timing budget

The FPGA-RPISPI hardware path constrains the achievable frame rate. Numbers based on the current renderer's measured behaviour and the parameters in `FPGARendererRPISPI.cpp`.

| Quantity | Value |
|---|---|
| Cube resolution | 384 × 64 pixels |
| Wire pixel format | RGB565 (2 bytes/pixel) |
| Frame bytes (RGB565) | 48 KiB |
| SPI clock | 35 MHz |
| Effective SPI throughput (after overhead, ~80 %) | ≈ 3.5 MB/s |
| Bytes/frame budget at 60 fps | 58 KiB |
| Bytes/frame budget at 40 fps | 87 KiB |
| Bytes/frame budget at 30 fps | 117 KiB |
| Per-frame `cubed` memcpy (copy-based v1 path) | 48 KiB ≈ 2.8 MiB/s @ 60 fps |
| Remote frame on the wire (header + payload) | 49,168 bytes per UDP datagram |
| Frame fragments at 9000 MTU | 6 |
| Frame fragments at 1500 MTU | 34 |
| Remote stream bitrate at 60 fps | ≈ 23.6 Mbit/s |

**Conclusions:**

- RGB565 at 60 fps fits comfortably (48 KiB ≪ 58 KiB budget). This is the v1 native target.
- XRGB8888 is rejected by the production kernel driver in v1 (the wire format is RGB565 only). Apps and `cubed` always produce and exchange RGB565. On the `vkms` dev path, `cubed` internally expands RGB565 → XRGB8888 when writing the `vkms` DRM framebuffer (§4.5); this is transparent to apps and does not change the app-facing format.
- The `cubed`-side memcpy required by the copy-based frame path costs ~2.8 MiB/s of memory bandwidth at 60 fps, well under 1 % of the Pi's available memory bandwidth. The copy is not a bottleneck; this is why zero-copy is deferred to Phase 4 (§11, §12).
- The remote stream at 60 fps is ~24 Mbit/s — roughly a quarter of a 100 Mbit Pi link. The Pi NIC is the gating link in the design's reference setup; the link is not saturated by a single remote app.
- Current example apps target 20–40 fps; all comfortably fit RGB565 with margin for command overhead and ack delays.

The `refresh_hz` setting in `system.toml` caps the synthesized vblank; apps may request a lower fps in `setFps()` and frames are dropped or duplicated accordingly inside `libcube`.

---

## 9. Cross-platform development (macOS)

The Mac development workflow is preserved:

| Mac scenario | `libcube` backend | What happens |
|---|---|---|
| No `$CUBE_HOST` set | SDL2 local window | 384×64 window on the Mac shows the unwrapped face strip |
| `$CUBE_HOST=/path/to/sock` (via SSH-forwarded admin socket) | Network — admin over forwarded Unix socket; frames over UDP to Pi's LAN IP | Control plane connects over the tunnel; frames go directly to the Pi over UDP |

**Recommended remote workflow.**

```bash
# 1. Forward the Pi's admin socket onto a local socket on the Mac.
ssh -L /tmp/cube-admin.sock:/run/cube/admin cube.local

# 2. Tell libcube where to find the admin socket and the UDP frame target.
#    CUBE_HOST is now a Unix socket path; CUBE_FRAME_HOST is the Pi's LAN address.
export CUBE_HOST=/tmp/cube-admin.sock
export CUBE_FRAME_HOST=cube.local:2017
./snake
```

The UDP frame port is **not** tunnelled by `ssh -L` (which is TCP-only). For the dev path, the developer either:

- Enables the LAN-bound UDP listener on the Pi (`remote_render.bind = "192.168.1.42"` or similar in `/etc/cube/system.toml`, accepting the `WARN` in the journal), and the Mac sends UDP frames directly to that address; or
- Runs the Mac side on the Pi itself (no network involved — at which point the local SCM_RIGHTS path is the better choice anyway).

UDP-over-SSH is technically possible via `ssh -w` (tun-mode) or sshuttle, but is out of scope for the documented v1 dev path.

On macOS, sensors are local:

- **Audio** via SDL2 (CoreAudio backend) — capture and playback both work.
- **MIDI** via RtMidi (CoreMIDI backend) — `cube-midi-bridge` runs on macOS and translates events into remote `cubectl set` calls (through the forwarded admin socket).
- **Joystick** via SDL2 (HID backend), **handled locally by `libcube`** and fed into the app's `Joystick` wrapper without going through `cubed`. The reasoning is in §5.7.1. Reserved keys (Back / Home / Power) still go through `cubed` when fired from the Pi's own controller or via `cubectl`.
- **IMU** unavailable — `Imu` wrapper returns null / synthetic. Acceptable per design.

`cubectl` on macOS connects to the forwarded admin socket (`CUBE_HOST=/tmp/cube-admin.sock`) and behaves identically to a local invocation.

For Linux dev hosts, `vkms` provides a fully functional virtual cube; no platform-specific code paths.

---

## 10. Validation milestones

Each milestone has two acceptance forms: **P*n*-vkms** (against the mainline `vkms` driver — gated by Phase 1) and **P*n*-hw** (against the cube's custom DRM driver — gated by Phase 2). The userspace acceptance criteria are identical; only the DRM device underneath changes.

### 10.1 Milestone P1 — Picture

- `Picture` is reimplemented atop `libcube`'s 2D path.
- Loading and displaying a 384×64 image renders via DRM with no Cube 1.x components in the chain — on `vkms` for P1-vkms, on the production cube for P1-hw.
- The control plane lets `cubectl` switch images, set animation speed, and load a preset.
- A second image dropped into the preset directory is picked up on the next `preset.list`.
- Killing the app process with `SIGKILL` directly leaves the system in a recoverable state and the launcher stub returns within 1 s.

Exercises: DRM submit path, copy-based present, control plane, parameters, presets, lifecycle, stuck-app recovery, file persistence, fsync-on-preset-save.

### 10.2 Milestone P2 — CubeTestApp

- `CubeTestApp` is reimplemented atop `libcube`'s 3D path.
- The full 3D API surface (`setPixel3D`, `drawLine3D`, `setPixelSmooth3D`, `isOnSurface`, `getScreenNumber`, `drawText` per face, `fade`, `clear`, `render`) produces output equivalent to Cube 1.x within rendering tolerance.
- Transition between Picture and CubeTestApp is a hard cut, atomic on a vblank.
- Pressing the system Back button while CubeTestApp is running returns to the launcher stub within 1 s even if CubeTestApp's main loop is artificially blocked.

Exercises: 3D rasterizer, face-specific 2D ops, hard-cut transitions, system-reserved input via the `cubed`-owned controller, control-plane `input.event` routing.

**Remote rendering acceptance is in Phase 3.** Phase 1 / Phase 2 acceptance does not require the UDP path. Once Phase 3 lands, P1-remote and P2-remote add "Mac → Pi (admin socket via SSH + UDP frames over LAN) produces output equivalent to local execution" on top of the unchanged Phase-1/Phase-2 acceptance criteria.

### 10.3 Launcher-stub requirement

A minimal v1 launcher must exist so that focus has somewhere to return to after `stop`. Acceptable forms (any one):

- A 30-line LVGL screen with a list of installed apps, navigated by joystick.
- A CLI-driven "blank screen, waiting for `cubectl launch`" placeholder app.
- A simple animated logo that listens for the system Home button.

The full AppLauncher (LVGL with overlays and rich UI) remains out of scope (§11). A stub is in scope.

### 10.4 Dev / CI milestone

- A `vkms`-backed simulator runs Picture and CubeTestApp inside a Linux VM or container, produces correct framebuffer output (captured via DRM writeback dump), and validates the rendering pipeline without FPGA hardware.

---

## 11. Out of scope for v1 / observability

### 11.1 Observability surface (in scope for v1)

`cubectl status` exposes:

```text
cubed:
  version
  uptime
  protocol version
  active app          # currently-running non-launcher app session (may be unfocused — see §14)
  focused app         # the app that receives display + input (active app, or launcher)
  launcher state
  resident apps       # current count vs [apps].max_resident

display:
  driver name
  DRM device path
  mode (resolution + refresh_hz)
  pixel format
  bitstream version
  last commit time
  frames displayed
  frames dropped (per reason)
  SPI errors
  blank source        # idle | command | none

per app:
  pid
  systemd unit
  connection state         # ctl / admin / remote
  state                     # starting | focused | paused | stopping
  last_focused              # monotonic timestamp; eviction order is by this value
  last present seq
  inflight buffers         # local apps only
  fps submitted
  fps displayed
  dropped frames (per reason)
  parameter seq
  input.events forwarded (counter)
  present→displayed latency (mean / p95)   # from client.stats (§5.11) — app-reported
  remote sender drops                       # from client.stats (§6.2) — remote apps only
  remote frame stream peer                  # ip:port — remote apps only
  remote drops by reason                    # too_late / fragmented / focus_lost — remote apps only
```

`cubed` logs every eviction (evicted app + trigger) to the journal, and logs `power.blank` / `power.wake` requests with the requesting peer.

`cubectl doctor` runs environmental checks:

- DRM device exists (selected by `drm_driver` / `connector` per §6.4), is openable by `cube-daemon`, bitstream version is in the driver's compatibility range.
- System controller name pattern matches a current evdev device (warns if absent) and `cubed` holds `EVIOCGRAB`.
- The udev ACL for the controller actually grants `cube-daemon` `rw`.
- Audio device openable (`SDL_AUDIODRIVER=alsa` and `aplay -l` finds a device).
- Every installed app's `manifest.toml` and `schema.toml` parse and validate, including the optional `[power]` table and the `[requires] network` / SDK-compatibility fields.
- For every installed app, manifest `requires.network` and the presence of the per-instance network drop-in (`cube-app@<name>.service.d/50-network.conf`, §5.2) agree; a mismatch in either direction is reported (missing drop-in = app will fail at runtime; orphaned drop-in = silent over-grant).
- Polkit rule present and active.
- systemd unit files are vendor-installed (not orphaned in `/etc/systemd/system/`).
- `/etc/cube/` is root-owned, mode `0755`; `/etc/cube/system.toml` is mode `0644`.
- `cube-daemon` and `cube-app` users exist; `cube-app` has no DRM/input/backlight access.
- `/run/cube/ctl` and `/run/cube/admin` exist with correct ownership and mode.
- If `remote_render.bind != "127.0.0.1"`: confirm the UDP socket is bound, and emit an advisory note about the LAN exposure.

`cubectl doctor` does not check `/dev/uinput` (not used) and does not check any TCP listener (not present).

### 11.2 Out of scope for v1 (architecture must not preclude)

- **Zero-copy frame path (dma-buf import).** v1 is copy-based (§5.1). Phase 4 work — only after measurements demonstrate the copy is a real bottleneck. Given the tiny framebuffer this may never be required.
- **Full LVGL AppLauncher** with overlays, settings UI, and rich navigation. A minimal stub is in scope (§10.3).
- **Crossfades and other non-cut transitions.** v1 is hard-cut only. The mechanism (CPU blend inside `cubed`) is reserved.
- **Settings overlay UI.** Implementable via a second app on the overlay plane once plane support is added.
- **MIDI clock distribution.** Bridge is in scope; broader beat-sync infrastructure is not.
- **FPGA-FTDI and RGB-matrix kernel drivers.** Architecturally identical to FPGA-RPISPI; deferred until needed.
- **Audio routing between apps.** PipeWire handles this if it becomes necessary; no cube-specific infrastructure.
- **Web / phone UI.** Possible via additional `cubed` clients connecting to `/run/cube/admin`; not designed in v1.
- **Multi-instance apps.** Not supported. `launch` of an already-resident app now resumes it (§5.2); `launch` of a brand-new instance name while another instance of the same app exists is not a thing apps can express — multi-instance itself remains unsupported.
- **Cross-cube federation / sync.**
- **Hot-reload of `cubed` itself.** Restarting `cubed` disconnects all apps. Because app units carry `Requires=cubed.service`, systemd stops them automatically when `cubed` stops — they do not reconnect on their own; re-launching apps after a `cubed` restart requires manual intervention or a wrapper restart policy. Graceful in-place upgrade of `cubed` is not designed.
- **Power management beyond idle-blanking and explicit blank/wake.** v1 ships the idle-blank policy from §5.12 (active while the launcher is focused, or while a focused app with `[power] idle_blank = true` is focused; disabled by default) plus the `power.blank` / `power.wake` commands. CPU/SoC sleep, suspend-to-RAM, wake-on-USB / RTC wake are not designed.
- **Hard pause and per-state resource throttling.** Pausing a resident app (§5.2) is soft — no cgroup freezer, no `SIGSTOP`, no resource-limit changes. Hard pause (cgroup freezer) and lowering resource limits for paused apps are noted as future work.
- **App-initiated blanking and blank schedules inside `cubed`.** An app cannot request `power.blank` / `power.wake` (§5.12). Schedules and presence-based policies live outside `cubed`, driven by external clients (Home Assistant, cron + `cubectl`) calling `power.blank` / `power.wake`.
- **Per-app firewalling / egress filtering.** The §5.2/§7.2 network capability is binary (AF_INET/AF_INET6 on or off per app); finer-grained network policy is not designed.
- **UDP-over-SSH tunneling for the frame stream.** The documented dev path binds the UDP listener to the LAN. `ssh -w`, sshuttle, or a userspace UDP-over-TCP forwarder are usable but out of scope for v1 documentation.
- **TLS / pre-shared-token auth on `/run/cube/admin`.** Removed from "deferred work" in v5: SSH already provides authentication and encryption for remote control; adding a second layer at the cubed protocol level has no concrete threat model in v1.

---

## 12. Migration approach / implementation phases

Reorganised into four explicit phases. The userspace stack is built and exercised entirely against mainline `vkms` first; the custom kernel driver enters the picture only in Phase 2. Optimisation comes only after the baseline is proven.

### Phase 1: reliable userspace architecture on `vkms` (no custom kernel work) — **landed**

Everything in this phase runs on a stock Linux kernel with the in-tree `vkms` module.

- `cubed` owns DRM (against `/dev/dri/cardN` provided by `vkms`) and runs the control plane (`/run/cube/ctl` SEQPACKET + `/run/cube/admin` STREAM).
- Apps render RGB565 into POSIX shared memory; one-time `buffer.register`; per-frame `present {buffer_id, seq}`.
- `cubed` memcpies into its own DRM framebuffer and atomic-commits.
- Hard cuts only.
- No dma-buf zero-copy.
- Strong lifecycle: immediate focus revocation on stop; PolicyKit-mediated `systemctl`; app-name validation; single-foreground.
- Robust parameter/preset protocol with fully declarative schema and fsync-on-explicit-save.
- udev + name-pattern Bluetooth controller discovery; input routing via control-plane `input.event`.
- `cubectl status` + `cubectl doctor`.

**Phase-1 prototypes (landed).**

1. Authority / security prototype.
2. Local frame path prototype (SEQPACKET + sealed memfds + triple buffer + present/release).
3. DRM / `vkms` prototype (mode + writeback confirmed).

### Phase 2: custom kernel DRM driver, first pixels on hardware — **landed**

- Initial driver implementation, structurally based on `drivers/gpu/drm/tiny/`.
- RGB565 only; fixed 384×64 mode; primary plane only.
- SPI scanout path (default 35 MHz).
- Bitstream version property + minimum-version refusal at probe.
- `DRM_MODE_PAGE_FLIP_EVENT` fires when SPI DMA-out completes.
- vblank synthesized via hrtimer at the configured `refresh_hz`.
- SPI error counters surfaced via DRM property and `cubectl status`.

Picture (P1) and CubeTestApp (P2) run on the real cube via the new driver, with no userspace changes from Phase 1.

### Phase 3: remote rendering — **in progress**

- **UDP** binary frame stream on port 2017 (datagram = frame). Default loopback bind; LAN bind opt-in with `WARN`.
- `/run/cube/admin` SOCK_STREAM control socket; remote dev clients reach it through SSH-forwarded Unix socket. **No TCP listener.**
- Drain-to-latest UDP receive loop on `cubed`; one `sendto()` per frame on `libcube`.
- `session_token`-bound UDP `(peer_ip, peer_port)`; kernel-level peer filtering via `connect()` after handshake.
- Drop statistics on both sides (`too_late`, `fragmented`, `focus_lost`; `remote_sender_dropped`).
- Documented SSH workflow for the Mac dev box.
- `cube-midi-bridge` ships in this phase too.

**Phase-3 prototype** (de-risk Phase 3 before broader implementation):

- Verify the handshake datagram + UDP `connect()` flow under spoofed-source datagrams (rejected silently after `connect()`).
- Verify jumbo-MTU end-to-end on the developer's reference setup (Pi NIC, switch, Mac NIC); fall back to 1500 MTU with measured fragment-loss rate documented.
- Verify drain-to-latest behaviour under simulated reactor stall (the kernel drops, `cubed` recovers to the freshest available datagram on the next epoll wakeup).
- Verify `frame_stream_idle` (including its suspension while the session is paused, §6.2) and `frame_handshake_timeout` lifecycle teardown.

**Deliverable:** Mac-rendered CubeTestApp matches the local hardware output via the v5 transport, with the dev workflow described in §9.

### Phase 4: zero-copy optimisation (optional, measurement-gated)

Only entered if Phase 1's memcpy is shown to be a real bottleneck on hardware. Given the 48 KiB frame, this may never happen. If entered:

- Decide allocator (`udmabuf`, GBM-on-render-node, or another concrete mechanism — not "one of three").
- Implement buffer registration via dma-buf import in the kernel driver (pinning, cache sync, lifetime).
- Validate `DMA_BUF_IOCTL_SYNC` semantics for CPU-render-then-SPI-DMA-out on the Pi.
- Benchmark before/after.

Cube 1.x stays operational alongside until Cube 2.0 reaches feature parity for the chosen first apps. Cube 1.x apps are not auto-ported; each is reimplemented against `libcube`'s preserved source-level API, which should require minimal application-logic changes.

---

## 13. Open questions

- **Overlay plane.** Whether the FPGA can expose a second hardware plane for true zero-copy overlay compositing, or whether all overlays are CPU-composited in `cubed`. Revisit post-v1 when the bitstream effort is scoped; the CPU-composite fallback is acceptable for the only known v1 use case (hard cuts).
- **Pi NIC jumbo-MTU coverage.** Pi 4 / Pi 5 with native gigabit MAC handle 9000 MTU cleanly. Pi 3 (USB-attached smsc95xx) does not. The reference dev setup runs the Pi at 100 Mbit; verifying that the chosen Pi model + switch + Mac path actually delivers 9000 MTU end-to-end is a Phase-3 prerequisite. The fallback (1500 MTU, 34-fragment datagrams) works in the design's controlled LAN; documenting measured fragment-loss rate is part of the Phase-3 prototype.

---

## 14. Glossary

| Term | Meaning |
|---|---|
| **`cubed`** | The Cube 2.0 session manager. Sole DRM client. Runs as a system service under user `cube-daemon`. |
| **`cube-daemon`** | The Unix user that runs `cubed`. Owns DRM, evdev for the system controller, and sysfs backlight access. |
| **`cube-app`** | The Unix user that every `cube-app@*.service` instance runs as. Has **no** DRM/input/backlight access by either kernel ACL or systemd hardening. |
| **Active app** | The currently-running non-launcher app session. Distinct from focused app: an app can be active but not focused — e.g. a **paused, resident** app (§5.2). Up to `[apps] max_resident` non-launcher apps may be active (resident) at once, focused or paused. |
| **Focused app** | The app that currently receives display submissions and input events. May be the launcher when no non-launcher app is focused, or while the display is blanked. At most one app is focused at a time; other resident apps are paused. The blanking state does not change focus; it only suppresses pixel output and consumes the first wake input. |
| **`cubectl`** | Command-line client of `cubed`. Connects to `/run/cube/admin` locally, or to an SSH-forwarded socket of the same. |
| **`libcube`** | The Cube 2.0 application library (successor to `libmatrixapplication`). |
| **`cube-fpga-rpispi.ko`** | Kernel DRM driver for FPGA-over-SPI on Raspberry Pi. |
| **`vkms`** | Linux mainline virtual KMS driver, used as dev simulator. |
| **`/run/cube/ctl`** | AF_UNIX SOCK_SEQPACKET control socket for local supervised apps. Carries `buffer.register` with SCM_RIGHTS. One JSON object per packet. |
| **`/run/cube/admin`** | AF_UNIX SOCK_STREAM control socket for `cubectl` and remote dev clients (reached via SSH-forwarded Unix socket). JSON Lines. No SCM_RIGHTS. |
| **`buffer.register`** | One-time control-plane command on `/run/cube/ctl` that hands a sealed shared-memory fd to `cubed` and assigns a `buffer_id`. |
| **`present`** | Per-frame control-plane command (local apps) referring to a registered buffer by `buffer_id`. No fd attached. |
| **`present.displayed`** | Event from `cubed` to the app: the named frame actually reached the cube. |
| **`buffer.release`** | Event from `cubed` to the app: the named buffer may be reused. `reason ∈ "displayed" | "dropped" | "replaced" | "focus_lost" | "blanked"`. |
| **`session_token`** | Opaque ≥16-byte value chosen by a remote app, supplied in `register` on the admin socket and echoed in the UDP handshake datagram (§6.2). Binds the UDP `(peer_ip, peer_port)` to the control connection during the 5 s handshake window. After binding, `cubed` `connect()`s the UDP socket to the peer and the token has no further role. |
| **Frame handshake datagram** | The first datagram sent on the UDP frame socket, carrying magic `CUBH`, the `session_token`, and the negotiated format/dimensions. Distinct from the per-frame datagrams (magic `CUBF`). |
| **Atomic snapshot** | A point-in-time consistent parameter set; the render thread reads exactly one per frame. |
| **Shareable parameter** | A parameter captured by presets and portable between cubes (creative intent, not device-local config). |
| **System controller** | The physical evdev device owned exclusively by `cubed` (via `EVIOCGRAB`); carries Back / Home / Power keys plus app input. Discovered via udev + name pattern. |
| **`input.event` / `input.snapshot` / `input.device_state`** | Control-plane events `cubed` emits to the focused app, carrying forwarded controller events. The mechanism by which apps receive input — there is no virtual evdev device. |
| **`videoLatency()`** | `libcube` API exposing rolling present→displayed latency stats so apps can offset their audio path to stay in sync with the display (§5.11). Sole source of truth for latency — `cubed` does not emit a `timing.report` event. |
| **`client.stats`** | Control-plane event from app to `cubed` carrying app-side remote-sender drop counters and (optionally) latency stats. `cubed` surfaces these in `cubectl status`. |
| **Latest-frame-wins** | Backpressure policy for the remote path. Sender: one `sendto()` per frame, no user-space queue, skip frames that cannot be sent in time. Receiver: drain the UDP socket on every epoll wakeup and submit the highest-`seq` datagram; the kernel handles overflow drops. v4's TCP-specific socket tuning (`TCP_NODELAY`, small `SO_SNDBUF`, nonblocking, partial-frame-completion) is removed in v5 — UDP makes it unnecessary. |
| **Declarative schema** | A schema with no behaviour — all validation reducible to type / range / enum / readonly / shareable rules `cubed` can evaluate without running app code. No migration mechanism in v1. |
| **SOCK_SEQPACKET** | The `AF_UNIX` socket type used for `/run/cube/ctl`. Connection-oriented, message-preserving — one JSON object per packet, with `SCM_RIGHTS` ancillary data bound unambiguously to that packet. |
| **memfd seals** | The `F_ADD_SEALS` mechanism applied to app-allocated shared-memory buffers before registration: `F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL` (no `F_SEAL_WRITE`). `cubed` verifies these via `F_GET_SEALS` before accepting a `buffer.register`. |
| **Resident app** | A non-launcher app session that `cubed` keeps running after it loses focus, in state `paused`, subject to `[apps] max_resident`. A resident app is either `focused` or `paused`. |
| **Paused app** | A resident, non-focused app. Its presents are released/dropped with `reason:"focus_lost"`, it receives no `input.event`s, but parameter commands (`set` / `set-many` / `preset.load`) are still accepted and applied. Pausing is soft — no `SIGSTOP`, no cgroup freezer, no resource-limit changes (§5.2). |
| **`focus.lost` / `focus.gained`** | Reliable-tier control-plane events `cubed` emits on an app's own connection on focus loss (`reason ∈ "app_switch" | "home" | "stopping"`) and focus gain. `focus.gained` is always followed by `input.snapshot` before any `input.event` (§5.2, §6.1). |
| **`power.blank` / `power.wake`** | Admin-only control-plane commands that immediately blank or wake the display, independent of the idle timer. Idempotent. Rejected with `EBADREQ` on app connections. `cubectl blank` / `cubectl wake` are thin wrappers (§5.12). |
| **`max_resident`** | `[apps] max_resident` in `/etc/cube/system.toml`. The maximum number of concurrently running non-launcher app sessions (focused + paused). Default 1, which reproduces v5's implicit-stop behaviour (§5.2). |
| **`idle_blank` (manifest)** | Optional `[power] idle_blank` key in an app's `manifest.toml`. When `true`, the system idle-blank timer also runs while this app is focused, in addition to the launcher (§5.12, §7.2). Default `false`. |
| **Network capability** | The per-app grant of `AF_INET`/`AF_INET6` socket access, declared via `[requires] network = true` in the app's `manifest.toml` and materialised as a vendor systemd drop-in `cube-app@<name>.service.d/50-network.conf` shipped by the app package (§5.2, §7.2). Default: no network (`RestrictAddressFamilies=AF_UNIX`). |

---

## 15. Document status

This specification represents the design consensus reached through the resident-apps / lifecycle design dialogue accompanying the `cubekit — Rust SDK Specification v1`. Subsequent documents (kernel driver design notes, `libcube` API reference, `cubed` internal architecture, app porting guide, and `cubekit` itself) will cite section numbers here. The internal architecture document `cubed and cubectl — Internal Architecture` will need a corresponding revision to reflect the v6 lifecycle changes in §5.2 (resident-set bookkeeping in `app_registry` / `focus_manager`, retained last-frame copies in `frame_pipeline`) and the §5.12 power-command additions.
