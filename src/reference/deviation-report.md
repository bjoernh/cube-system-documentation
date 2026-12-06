# Cube 2.0 — Implementation ↔ Specification Deviation Report

**Date:** 2026-06-06
**Author:** automated alignment audit
**Scope:** Compares the current implementation against the three governing specifications:

| Spec | File | Implementation audited |
|---|---|---|
| libcube Spec v4 | `redesign-docs/Cube 2.0 — libcube Specification-v4.md` | `libcube/` (C++) |
| cubed/cubectl Internal Architecture v1 | `cube/docs/cubed and cubectl — Internal Architecture-v1.md` | `cube/` (Rust workspace) |
| System Design Spec v5 | `redesign-docs/Cube 2.0 — System Design Specification-v5.md` | whole system |

**Severity legend:**
- **H** (High) — observable behavioural/contract divergence or missing spec'd feature that affects apps, other components, or users.
- **M** (Medium) — API-shape/naming divergence that compiles & runs but breaks the spec contract (porting, signatures, headers).
- **L** (Low) — cosmetic, documentation, or harmless local-heuristic differences.

---

## A. libcube ↔ libcube Spec v4

### A1. [H] `cube::players::selectMenu` replaced by `cube::GameStartMenu` class
- **Spec:** §3.10 + §3 header list — umbrella exposes `<cube/Players.h>`, namespace `cube::players`, a **free function** `SelectResult selectMenu(CubeApp& app, int min=1, int max=4, Color highlight=Color::white())` returning `struct SelectResult { int count; bool cancelled; }`.
- **Impl:** `libcube/include/cube/GameStartMenu.h` — a **stateful class** `cube::GameStartMenu(int minPlayers, int maxPlayers, bool aiAvailable)` with `tick(CubeApp&)`, `active()`, `playerCount()`, `cancelled()`, `aiFill()`, `setHighlight()`. Umbrella header includes `GameStartMenu.h`; there is no `Players.h` and no `cube::players` namespace or `selectMenu` symbol anywhere.
- **Notes:** Impl additionally introduces an `aiAvailable`/`aiFill` concept absent from the spec. The class shape is arguably nicer (no hidden inner loop), but it is a wholesale divergence from the named API; any app written to the spec will not compile.
- **Action:** Either (a) update the spec §3.10 to bless the `GameStartMenu` class shape (recommended — it's the cleaner design and matches "it is just a loop() mode"), or (b) add a `cube::players::selectMenu` thin wrapper + `<cube/Players.h>`.
- **DECISION:** update the spec §3.10 to bless the `GameStartMenu` class shape

### A2. [H] `CubeApp::getLoad()` missing
- **Spec:** §3.1 — `float getLoad() const; // 0..1, fraction of the frame budget used`.
- **Impl:** Not present on `CubeApp` (`libcube/include/cube/CubeApp.h`); no symbol found.
- **Action:** Implement, or drop from spec if frame-load reporting is deferred.
- **DECISION:** Give me more context about the reason this was specified

### A3. [H] `CubeApp::videoLatency()` / `VideoLatency` struct missing from app surface
- **Spec:** §3.1 — `struct VideoLatency { microseconds mean,p95,min,max; uint32_t window_frames; }; VideoLatency videoLatency() const;`.
- **Impl:** No `videoLatency()` accessor or `VideoLatency` struct on `CubeApp`. The *wire* concept exists (`video_latency_us` in `src/control/Codec.*`, emitted via `client.stats`), but apps cannot read it back.
- **Action:** Expose the accessor, or note in spec that latency is observability-only (surfaced via `cubectl status`) and remove the app accessor.
- **DECISION:** Expose the accessor

### A4. [H] `CubeApp::powerState()` / `PowerState` enum missing from app surface
- **Spec:** §3.1 — `enum class PowerState { active, blanked }; PowerState powerState() const;` fed by `power.state` events.
- **Impl:** No `powerState()` / `PowerState` on `CubeApp`. The protocol layer *does* decode the event (`EvPowerState` in `src/control/Messages.h`, `src/control/Codec.cpp:110`), but it is not surfaced to apps.
- **Action:** Wire `EvPowerState` through to a `CubeApp::powerState()` accessor, or drop from spec for v1.

### A5. [M] `CubeApp::name()` returns `std::string_view`, spec says `std::string`
- **Spec:** §3.1 — `std::string name() const;`.
- **Impl:** `std::string_view name() const noexcept;` (`CubeApp.h:40`).
- **Notes:** `string_view` is fine as long as the backing string outlives the call (it does — `name_` member). Low risk but a signature divergence.
- **Action:** Align signature, or update spec.

### A6. [M] `screen()` accessors are `public`, spec places them `protected`
- **Spec:** §3.1 — `screen(ScreenNumber)` overloads live under `protected:` (subclass-only direct face access).
- **Impl:** `CubeApp.h:87-88` makes them `public`, and adds a `public detail::Frontend& frontendInternal()` leak (documented "Not part of the app-facing API" but still public).
- **Action:** Move `screen()` back to `protected`; hide `frontendInternal()` (friend the backend) to keep the documented encapsulation.

### A7. [M] `cube::Midi::Event::Type` is `enum class`, spec uses unscoped `enum`
- **Spec:** §3.9 — `enum Type { Note, ControlChange, ProgramChange } type;` (unscoped → `Midi::Event::Note`).
- **Impl:** `Midi.h:10` — `enum class Type { Note, ControlChange, ProgramChange }` (scoped → `Midi::Event::Type::Note`).
- **Action:** Trivial; align one to the other (scoped enum is the better choice — update spec).

### A8. [L] `Imu::acceleration()/gyroscope()` are `const`; spec shows non-const
- **Spec:** §3.7 — `Vec3f acceleration();` (non-const).
- **Impl:** `Imu.h:14` — `const noexcept`. Harmless improvement.

### A9. [L] Backend heuristic: non-standard `$CUBE_HOST` w/o `$CUBE_FRAME_HOST` → Local, spec implies Remote/ConfigError
- **Spec:** §5 table — with `$CUBE_BACKEND` unset, `$CUBE_HOST` = "any other Unix path" maps to **RemoteBackend** (frame host required); the final row maps "anything else" to `ConfigError`.
- **Impl:** `src/Run.cpp:78-79` — any non-`/run/cube/ctl` path with no frame host falls through to **LocalBackend**.
- **Notes:** Only reachable when `$CUBE_BACKEND` is unset (the documented dev workflows all set it explicitly), so low impact.
- **Action:** Either tighten to throw `ConfigError` for an ambiguous non-standard path, or relax the spec heuristic to match (treat any unix path w/o frame host as local).

### A10. [L] `cube::Vec*` Eigen interop not present
- **Spec:** §3.4 Eigen note — `cube::Vec3f` "exposes implicit conversion to/from an Eigen vector if Eigen is on the include path."
- **Impl:** `Geometry.h` `Vec2<T>/Vec3<T>` are plain PODs with `.x/.y/.z` + `operator[]` (the spec-allowed POD route) but provide **no** conditional Eigen conversion operators.
- **Action:** Add the `#if __has_include(<Eigen/...>)` conversions, or strike the promise from the spec. (Check whether any ported app relies on it — see §C app-porting.)

_libcube protocol-layer command names (`hello/register/describe/get-all/present/buffer.register/param.changed/input.event/input.snapshot`) all match §5–6. Errors, Run, Params, Joystick, Audio, Geometry constants, Color match the spec._

---
## B. cubed / cubectl ↔ Internal Architecture v1

> **Framing — the arch doc is stale relative to SDS v5.** The Internal Architecture doc (`cube/docs/…-v1.md`) declares itself a *companion to SDS **v4***. The current system spec is **v5**, whose changelog removed the TCP control listener (remote control now reaches `/run/cube/admin` via SSH-forwarded Unix sockets) and reshaped remote rendering. The implementation correctly tracks **SDS v5**. Several "deviations" below are therefore the **arch doc lagging the implementation**, not implementation bugs — flagged as **[doc]**. They should be fixed by revising the arch doc to a v5 companion.

### B1. [H] Threading model: thread-per-connection (blocking), not single-reactor async
- **Spec:** §2/§3/§5 — "reactor + **one** dedicated DRM thread"; **two OS threads** total; `tokio` *current_thread*; "One async task per accepted connection"; "nothing blocks the reactor"; **"No `Arc<Mutex<…>>` for hot state"**, "No shared mutable state across threads … State lives where the thread owning it lives."
- **Impl:** `cubed/src/control_plane/mod.rs` — a dedicated blocking **`cubed-accept`** thread does `accept4()` on the SEQPACKET listener (line ~204), and **each connection gets its own OS thread** `cubed-conn-<id>` running a *synchronous* `connection_thread(ctx)` (line ~296). Shared services (`app_registry`, `param_store`, `brightness`, registry) are passed as **`Arc` clones** into those threads. The reactor still exists (`new_current_thread`, `lib.rs:60`) and the DRM thread still exists (`frame_pipeline/pipeline.rs:69`), but the connection model is thread-per-connection, not one-async-task-per-connection.
- **Why it happened (likely):** `tokio` has no native `SOCK_SEQPACKET` listener, so a blocking accept thread + per-connection worker threads sidestep that gap (`tokio-seqpacket` is used on the client side only).
- **Impact:** This is the single largest architectural divergence. It changes the concurrency contract (now N+2 threads, shared state behind `Arc`, requires the locking the spec set out to avoid). It is *functional*, but the load-bearing §5 invariants no longer hold.
- **Action:** Decide which is canonical. Either (a) update §3/§5 to document the thread-per-connection + `Arc`-shared-services model and its synchronisation, or (b) refactor onto async SEQPACKET (e.g. `AsyncFd<UnixSeqpacket>`) to honour the single-reactor design. Recommend (a) — the impl works and the rewrite is large.

### B2. [doc] Control transport: no TCP listener (arch §4.1 / §8.1 stale)
- **Arch v1:** §4.1 — ControlPlane owns "the TCP listeners (**2018** control, 2017 binary frames)"; §8.1 — cubectl "Remote endpoint: `$CUBE_HOST=host[:port]` (**default port 2018**)".
- **SDS v5 + Impl:** No TCP control listener. cubed listens on `/run/cube/ctl` (apps) and `/run/cube/admin` (admin; `cubed/src/main.rs:83`, `options.rs:149`). cubectl's `Host` enum is **Unix-only** (`cubectl/src/run.rs:69` `let Host::Unix(..)`), connects via `tokio_seqpacket::UnixSeqpacket`, and **rejects `tcp:`** at parse time (`cubectl/src/main.rs`). Remote = SSH-forwarded Unix socket per SDS v5.
- **Action:** Revise arch §4.1 and §8.1 to the v5 transport (admin Unix socket; no TCP control). **[impl is correct]**

### B3. [doc] Remote frames are UDP (2017), not a TCP binary stream (arch §4.1 / §4.5 stale)
- **Arch v1:** §4.1 "2017 binary frames" over TCP; §4.5 "For remote (**TCP**) frames the binary-stream task … copies the incoming frame into a free slot."
- **SDS v5 + Impl:** Remote frames arrive over **UDP** — `cubed/src/udp_frame_receiver/mod.rs` (`UdpSocket::bind`, configurable `port`, `set_rcvbuf`), matching SDS v5 §6.2 "binary frame stream, UDP". `remote_rendering.rs` is present.
- **Action:** Revise arch §4.5 to describe the UDP receiver + scratch ring. **[impl is correct]**

### B4. [L][doc] `cubectl switch` (transitions) command not in arch §8.4
- **Arch v1:** §8.4 command surface has no `switch`.
- **Impl:** `cubectl/src/types.rs:127` — `Switch { app, transition }`. This implements the SDS v5 transitions feature (`[transitions]` config is reloadable per arch §4.11, and `cube/cubed/src/.../transition` paths exist).
- **Action:** Add `switch` to the arch §8.4 canonical surface. Otherwise the rest of the §8.4 surface matches the impl exactly (ls, status, launch, stop, focus, restart, journal, get, get-all, set, set-many, describe, watch, preset {ls,load,save,rm,export,import}, brightness, doctor, version, completion).

### B5. [info] Module decomposition & crate layout match
- All seven crates in §3 exist exactly (`cube-proto, cube-config, cube-drm, cube-sdbus, cube-udev, cube-input, cube-presets`).
- All §4 cubed modules exist as directories/files: `app_registry, app_supervisor, buffer_manager, frame_pipeline, input_router, focus_manager, power_manager, brightness_controller, preset_store, param_store, diagnostics, doctor`. Plus v5-driven additions (`remote_rendering`, `udp_frame_receiver`, `admin_adapters`, `startup`, `signals`, `input_wiring`).
- cubectl output modes (human/json/quiet), exit-code design, and scripting affordances align with §8.2–§8.5 (verify exit-code *values* 0–6 in `cubectl/src/types.rs ExitCode` during follow-up).

---

## C. System ↔ System Design Specification v5

> **Headline: the system implementation tracks SDS v5 closely.** Every load-bearing wire/format/path contract checked below is present and correct. No High-severity system-level deviations were found; the items are confined to (a) cross-document inconsistencies the impl resolves in v5's favour, and (b) follow-up verification points.

### C1. [info] Control-plane events & error codes — fully present
- **Spec:** §6.1 events and the error-code vocabulary.
- **Impl (`cube/cubed`):** All §6.1/§6.2 events implemented — `present.displayed`, `present.dropped`, `buffer.release`, `input.event`, `input.snapshot`, `input.device_state`, `input.dropped`, `frame_stream.bound`, `remote.frames_dropped`, `client.stats`, `app.stopped`, `events.dropped`, `power.state`. Error codes present: `EBADREQ, EBUSY, EEXIST, ENOAPP, ENOTRUNNING, ERANGE, ETYPE, EUNKNOWN, EVERSION`. **libcube** consumes all four `input.*` events (not just event/snapshot).

### C2. [info] Remote-render UDP wire format — matches §6.2
- Frame magic `CUBF` = `0x4355_4246` (`cube-proto/src/frame_header.rs`); handshake magic `CUBH` = `0x4355_4248` (`cube-proto/src/handshake_datagram.rs`). 16-byte frame header / 36-byte handshake, format tag, 384×64, `expected_payload_bytes` validation, `SO_RCVBUF` sizing, latest-frame-wins drain all implemented in `cubed/src/udp_frame_receiver/`. Round-trip tests assert the magics/endianness (`cube-proto/tests/remote_render_wave24.rs`).
- **Follow-up (verify, not a known defect):** confirm the on-wire header endianness end-to-end — the spec says "little-endian"; cubed/libcube agree if both treat the magic as an LE `u32`. The test `remote_render_wave24.rs:215` documents `0x43554246` LE = `[0x46,0x42,0x55,0x43]`; just confirm libcube's `RemoteBackend` writes the same byte order it reads.

### C3. [info] Filesystem & packaging layout — matches §7.1/§7.2
- `cubed` scans `/usr/share/cube/apps` for `<name>/manifest.toml` (`main.rs:29`, `options.rs:139`); state under `/var/lib/cube/apps` (`options.rs:150`). Sockets `/run/cube/ctl` (SEQPACKET) and `/run/cube/admin` (STREAM) per §7.1. `manifest.toml` schema (`cube-config/src/manifest.rs`) matches §7.2 field-for-field: `[app] name/display_name/version/category/icon`, `[requires] libcube/inputs/sensors`. Unit instance naming `cube-app@<name>.service` per §5.2. (App *binary* path `/usr/libexec/cube/apps/<app>` is a unit `ExecStart` concern, not cubed's, so absent from cubed source as expected.)

### C4. [info] Subsystem behaviours spot-checked OK
- **Brightness:** `MIN_INTERVAL = 50ms` ⇒ ≤20 writes/sec, `[0,max]` clamp (`brightness_controller/mod.rs:20`) per §5.10.
- **Power:** idle blanking keyed off `idle_blank_after_sec` with `0 == disabled` (`power_manager/mod.rs`) per §5.12 / §6.4.
- **Transitions:** `[transitions]` config + `cubectl switch <app> [transition]` present per §6.4 (`hard_cut` in v1).

### C5. [doc] Cross-document inconsistency: `idle_blank_after_min` vs `idle_blank_after_sec`
- **Arch v1:** §4.7 / §4.11 PowerManager "Fires at `idle_blank_after_min`".
- **SDS v5 + Impl:** the config key is **`idle_blank_after_sec`** (`system.toml` §6.4; `cube-config/src/system.rs:115`; `power_manager`). The impl is correct per v5; the arch doc names the wrong (and differently-unit'd) key.
- **Action:** Fix the arch doc to `idle_blank_after_sec`.

### C6. [follow-up] Items not exhaustively audited (recommended next pass)
The following v5 sections were not line-by-line verified in this pass and are the highest-value targets for a second audit:
- §5.1 buffer state machine transitions & the exact `buffer.release` `reason` set on every path (focus_lost/blanked/replaced/dropped/displayed).
- §5.5/§5.6 preset/tombstone/schema_version-rejection semantics and the write-temp-rename + dual-fsync ordering in `cube-presets`.
- §8 timing budget (frame deadline accounting) and §11.1 observability counter completeness in `cubectl status`.
- §5.2 systemd model: `TimeoutStopSec=1`, `Restart=` policy, registration timeout (3 s), and `MainPID` identity check on `register`.
- The example apps / launcher (`LEDCube-APP-Luncher`, `LED_Cube-Example_Applications`, `LEDCube-Voxel-Sand`) vs the libcube API they consume — in particular whether any app uses `cube::players::selectMenu` (spec) vs `cube::GameStartMenu` (impl), see A1.

---

## D. Summary & recommended actions

### Deviation count by area
| Area | High | Medium | Low | Doc-only | Info |
|---|---|---|---|---|---|
| A. libcube ↔ Spec v4 | 4 (A1–A4) | 3 (A5–A7) | 3 (A8–A10) | — | — |
| B. cubed ↔ Arch v1 | 1 (B1) | — | — | 3 (B2–B4) | 1 (B5) |
| C. system ↔ SDS v5 | 0 | 0 | 0 | 1 (C5) | 4 |

### What this means
1. **The system is well aligned with SDS v5.** All cross-component contracts (control-plane JSON, UDP frame wire format, error codes, filesystem layout, manifest schema, unit naming, brightness/power behaviour) are implemented as specified. No High-severity system-level divergence.
2. **The real implementation work remaining is in libcube's app-facing C++ surface** (§A): the player-select API was redesigned (A1), and three `CubeApp` accessors are unimplemented (`getLoad` A2, `videoLatency` A3, `powerState` A4) even though A3/A4's underlying wire data is already decoded. These are the items that will bite app authors porting to the spec'd API.
3. **The cubed/cubectl Internal Architecture doc is stale** — it is a companion to *SDS v4* and predates v5's removal of the TCP control plane and reshaping of remote rendering. Most of §B is "doc lags code." The one genuine architectural divergence is **B1**: the daemon uses a thread-per-connection blocking model with `Arc`-shared services, not the single-reactor/two-thread/no-locks design §5 mandates.

### Recommended actions, in priority order
1. **Decide the canonical concurrency model (B1).** Either document the thread-per-connection reality in the arch doc, or refactor to async SEQPACKET. Everything else in §B is doc edits.
2. **Close the libcube API gaps (A2, A3, A4)** or formally drop them from Spec v4 §3.1. A3/A4 are cheap — the data is already on the wire (`EvPowerState`, `video_latency_us`).
3. **Reconcile the player-select API (A1).** Recommend blessing `GameStartMenu` in the spec (it's the better shape) and updating any spec-following app; confirm no app still expects `cube::players::selectMenu` (C6 last bullet).
4. **Re-issue the Internal Architecture doc as a v5 companion** (fixes B2, B3, B4, C5 in one pass): admin Unix socket (no TCP), UDP frame stream, `switch`/transitions in the cubectl surface, `idle_blank_after_sec`.
5. **Tidy the Medium/Low API signatures (A5–A10)** opportunistically: `name()` return type, `screen()` visibility, `Midi::Event::Type` scoping, the backend heuristic edge case, and the optional Eigen interop.
6. **Run the second-pass audit (C6)** over buffer-state-machine reasons, preset durability, timing budget, and systemd policy.
