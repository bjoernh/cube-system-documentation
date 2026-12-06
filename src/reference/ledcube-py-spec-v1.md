# ledcube-py — Python SDK Specification

**Status:** Draft v1 for review
**Author:** Björn Hauffe (drafted in design dialogue with Claude)
**Date:** 2026-07-04
**Governing documents:** SDS v7.1; cubekit Specification v1 (the SDK being bound)
**Relationship to cubekit:** a binding, not a sibling — ledcube-py exposes the
cubekit runtime to Python and defines **no wire or filesystem contract of its
own**
**Naming (decided 2026-07-04):** repo `LEDCube/ledcube-py`, pip/import name
`ledcube`, Debian package `python3-ledcube`. The component joins the
meta-repo's `manifest.toml` as an `sdk`-role component alongside cubekit.
**Evidence base:** a survey of all shipped cubekit apps (cubeboy, BSOD, Tron3D,
Pongcube, Breathe, Aurora-Drift) and the six SDK examples, 2026-07-04. Scope
decisions below cite it as *(survey)*.

---

## 1. Purpose and positioning

ledcube-py is the **Python SDK for Cube 2.0**, aimed at one job: letting a
Python developer go from idea to pixels on the cube in minutes. It is a
prototyping and creative-coding surface, not a third protocol implementation:

- **libcube (C++)** ports Cube 1.x apps.
- **cubekit (Rust)** is the native SDK for new production apps.
- **ledcube-py (Python)** wraps cubekit for rapid prototyping, generative
  art, and developers who don't write Rust. An app that outgrows Python
  graduates to cubekit with the same mental model (same lifecycle, same
  params, same topology helpers — the names match deliberately).

The target hardware is a Raspberry Pi 3/4, so the split is strict: **all
per-pixel and per-protocol work happens in Rust; Python supplies callbacks
and vectorized (numpy) frame composition.** Where an app category needs a
compute-heavy helper (noise fields, text rasterization, particle splats),
that helper is added to *cubekit itself* (§7) so Rust apps benefit equally —
ledcube-py adds no Rust code that only Python can reach.

### The headline feature: prototyping without packaging

cubekit's three backends come along for free, and they are the whole
developer story:

| Where your `main.py` runs | Backend | What you need |
|---|---|---|
| Laptop, no cube | `fallback` (winit window) | `pip install ledcube` |
| Laptop, rendering on the real cube over LAN | `remote` | `CUBE_HOST=<cube> python main.py` |
| On the Pi, supervised by `cubed` | `local` | the `.deb` (§8) — only at the very end |

Edit → rerun in seconds, no cross-compilation, no packaging until the app is
finished. Backend selection is cubekit's existing environment-driven table
(cubekit-spec §4); ledcube-py adds nothing to it.

### Non-goals

- A pure-Python protocol client. The v6 handshake, param store, run-state
  machine, pacing, and present path are cubekit's; reimplementing them in
  Python would rot and be slow.
- An async framework. No asyncio↔tokio bridge in v1 (§9; zero shipped Rust
  apps use `Ctx`'s async surface either — *(survey)*).
- Overlay/compositor verbs, `launch_app`/`focus_app`, audio capture — all
  unused by every shipped app *(survey)*; deferred, not designed out (§9).
- Source compatibility with anything. ledcube-py is idiomatic Python first.

---

## 2. Design principles

1. **Rust owns the loop.** The cubekit main loop (`run_with_backend`) runs
   unchanged: backend I/O, lifecycle events, input folding, param
   application, pacing, present. Python is called at well-defined points
   (init, frame, lifecycle hooks) and never touches a socket.
2. **The numpy array *is* the API.** The strip is exposed as a zero-copy
   `uint8` RGB888 numpy view. Full-frame vectorized operations are the
   supported way to draw; per-pixel Python loops are documented as
   unsupported on Pi-class hardware (§6).
3. **Same contracts, same tooling.** A Python app is indistinguishable from
   a Rust app to the rest of the system: `cubectl set` works, presets work,
   the companion app sees the same schema, `manifest.toml` is emitted by the
   same code (cubekit's `emit` module), the systemd unit is the same shape.
4. **Helpers sink into cubekit, not into the binding.** Anything
   performance-critical and generic (text, noise, RNG, grids, dither) lands
   in `cubekit::render`/`cubekit::topo`/etc. and is *re-exported* to Python
   (§7). The binding stays a thin FFI layer.
5. **Evidence-scoped v1.** The v1 surface is exactly what ≥1 shipped app
   uses (§9's table); everything only SDK examples use is deferred.

---

## 3. Architecture

One new component: **`LEDCube/ledcube-py`** — a PyO3 extension crate built
with maturin, linking `cubekit` as a git dependency pinned by rev (the same
pinning discipline as Rust apps).

```
┌────────────────────────────────────────────────────────┐
│ python3 main.py                                        │
│                                                        │
│  main.py (app callbacks, numpy composition)            │
│     ▲ init/frame/on_pause/… (GIL held)                 │
│     │                                                  │
│  ledcube (extension module, PyO3)                      │
│   · PyApp: implements cubekit::App, Params = DynParams │
│   · numpy views over Strip / face windows              │
│   · re-exports: topo, text, noise, rng, imu, toast     │
│     │                                                  │
│  cubekit (Rust crate) — loop, backends, params, protocol│
└──────┬─────────────────────────────────────────────────┘
       │ seqpacket /run/cube/ctl (local) · admin+UDP (remote) · winit (fallback)
     cubed / dev window
```

- **`PyApp`** is a Rust struct holding the registered Python callables and
  the user's state object; it implements `cubekit::App` with
  `Params = DynParams` (§7.1). `run_with_backend` needs no changes.
- **`AppInfo`** is built from Python kwargs; its `&'static str` fields are
  satisfied by a once-per-process leak (an accepted cost for a process that
  runs exactly one app).
- **GIL model:** the frame callback holds the GIL for its duration — this is
  fine because every other thread that matters (tokio I/O, audio, backend)
  is pure Rust and never takes it. IMU polling, param application, input
  folding, toast compositing, and present all happen outside Python. A slow
  Python frame degrades *that app's* frame rate and nothing else, exactly
  like a slow Rust `frame()`.
- **Failure semantics:** an uncaught Python exception in `init` aborts
  startup with the traceback on stderr (journal); one in `frame`/hooks stops
  the loop, runs `on_stop` semantics (param flush), and exits nonzero so
  systemd's `Restart=` policy applies. Prototyping backends print the
  traceback and exit — the edit-rerun loop is the debugger.

---

## 4. The Python API

### 4.1 App model — decorator-first

```python
import ledcube
import numpy as np

class Params(ledcube.Params, schema_version=1):
    spawn_rate: int  = ledcube.param(12, min=0, max=64)
    gravity:    float = ledcube.param(90.0, min=10.0, max=300.0, group="physics")
    palette:    str  = ledcube.param("warm", choices=["warm", "cool", "mono"])
    trails:     bool = ledcube.param(True)

app = ledcube.App(
    name="sandstorm",              # manifest [app] name (stable id)
    display_name="Sandstorm",
    version="0.1.0",
    category="animation",          # animation | game | info
    fps=30,
    params=Params,
    requires=ledcube.Requires(sensors=["imu"]),
    # optional catalog metadata (SDS v7.1 §A1): accent=, description=,
    # preview=, players=(min, max), idle_blank=
)

@app.init
def init(ctx):
    return {"grains": np.zeros((0, 3), dtype=np.float32)}   # any object = app state

@app.frame
def frame(f, state):
    f.pixels[:] = (f.pixels.astype(np.uint16) * 230 // 256).astype(np.uint8)  # decay
    down = f.imu.gravity                     # np.ndarray shape (3,)
    ...                                      # vectorized sim on state["grains"]
    f.splat3(state["grains"], color=(255, 140, 0), radius=1.2)  # batched, Rust-side
    if f.input.just_pressed("start"):
        f.toast("reset!")

@app.on_pause                                 # optional, like the Rust hooks
def on_pause(ctx, state, causes): ...

if __name__ == "__main__":
    app.run()
```

Rules:

- `@app.init` returns an arbitrary object — the app state, threaded as the
  second argument into every later hook (the Python analogue of Rust's
  `App::init → Self`). Hooks declared without the state parameter simply
  don't receive it (arity is inspected once, at registration).
- `@app.frame` is the only required hook. `@app.on_pause(ctx, state, causes)`,
  `@app.on_resume(ctx, state)`, `@app.on_stop(ctx, state)` mirror the Rust
  trait; 4 of 6 shipped apps do real work in these *(survey)*, so they are
  first-class, not an afterthought.
- A class-based form is *documentation, not API*: a user who prefers methods
  writes `game = Tron()` in `init` and returns it; the hooks then call its
  methods. No separate base-class machinery in v1.

### 4.2 Frame surface

| Member | Type / behaviour |
|---|---|
| `f.pixels` | `np.ndarray`, `uint8`, shape `(64, 384, 3)`, **zero-copy view** of the strip. Valid only during the callback (§6.1). |
| `f.face(name)` | Correctly-oriented `(64, 64, 3)` view; `name` ∈ `"front" "right" "back" "left" "top" "bottom"` or a `ledcube.Face`. Implemented as a numpy stride view (rot90/flip are stride-expressible), so writes land directly in the strip. |
| `f.put(face, x, y, color)` | Single-pixel convenience (wraps the hoisted `Strip::put`, §7.2#4). |
| `f.clear(color=(0,0,0))` | Whole-strip fill. |
| `f.splat3(points, color, radius)` / `f.line3(a, b, color)` / `f.set3(points, color)` | 3D world-space drawing, **batched**: `points` is `(N, 3)` float32; one FFI call rasterizes N primitives in Rust. Scalar forms accepted too. |
| `f.text(face, s, xy, color, font="5x7", align="left")` | Text via the hoisted `render::text` (§7.2#1) — Python must never rasterize glyphs. |
| `f.dt` / `f.dt_raw` / `f.elapsed` / `f.frame_index` | `float` seconds / `int`. |
| `f.params` | Frozen per-frame snapshot; attribute access (`f.params.gravity`), typed per the schema (enum params surface as `str`). |
| `f.input` | Player 0 joystick. `f.joystick(n)` for seats 0…7. |
| `f.imu` | `.available: bool`, `.gravity: np.ndarray(3)`, `.up_face: Face`, `.shake: float`. |
| `f.toast(text, priority=...)` | Enqueue a toast. |

Joystick surface (string-keyed, `ledcube.Button` enum also accepted):
`pressed("a")`, `just_pressed("start")`, `just_released(...)`,
`dpad() -> "up"|"down"|"left"|"right"|None`, `axis("left_x") -> float`,
`.connected: bool` (hot-plug edges — Pongcube's lobby depends on this
*(survey)*).

### 4.3 Ctx (init and lifecycle hooks)

v1 keeps `Ctx` deliberately small: `ctx.params` (read/write access to the
store for setup), `ctx.set_fps(fps)`, `ctx.pause_causes`, and the blob
persistence pair `ctx.load_blob(name) / ctx.save_blob(name, bytes)`
(hoisted, §7.2#15 — high scores and save-RAM are what shipped apps actually
persist *(survey)*). The Rust `Ctx` async surface (`spawn`, `resource`,
`events`, …) is **not** bound in v1 — no shipped Rust app uses it either
*(survey)*; the info-board archetype gets a `ctx.every(seconds, fn)` helper
in a later minor version (§9).

### 4.4 Params

`ledcube.Params` subclasses declare fields with annotations +
`ledcube.param(default, min=, max=, step=, choices=, group=, shareable=,
read_only=)`. Supported types: `int`, `float`, `bool`, `str`-with-`choices`
(the schema enum). That is the complete set used by shipped apps; color
params are used by none and are omitted *(survey)*. The class is introspected
once at `App(...)` construction into a runtime schema; from there cubekit's
existing machinery does everything (validation, clamping, persistence,
`cubectl` round-trip, preset load, companion schema) via `DynParams` (§7.1).

Topology and helper re-exports round out the module: `ledcube.topo`
(`to_world`, `to_strip`, `step`, `FacePos`, `Face`), `ledcube.noise`
(`value3`, `fbm` — **vectorized over numpy arrays**), `ledcube.Rng`
(SplitMix64), `ledcube.FaceGrid`, `ledcube.StepAccumulator` — all thin
wrappers over the §7.2 hoists.

---

## 5. What runs where

The dividing line, stated once and used everywhere in the docs:

> **Python decides *what* to draw; Rust draws it.**

| Python side (per frame) | Rust side (per frame) |
|---|---|
| Game/sim logic on numpy state | Backend I/O, pacing, present |
| Whole-frame vectorized composition on `f.pixels` | RGB888→Rgb565 conversion |
| Choosing text/toasts/splat batches | Glyph rasterization, splat/line rasterization |
| Reading input/imu/params | Input folding, IMU estimation, param validation |
| — | Noise field evaluation (batched), FaceGrid ops |

---

## 6. Performance model

Budget: 384×64 = 24 576 px at 30 fps on a Pi 3 (~33 ms/frame, one core).

1. **Vectorized numpy over `f.pixels` is the contract.** Full-frame u8
   arithmetic is well under 1 ms; a pure-Python `for y/for x` loop is
   ~100× over budget. The tutorial says this on page one.
2. **FFI crossings are cheap but not free** (~1 µs each): the drawing API is
   batched (`splat3` takes `(N,3)` arrays), so a 1 500-particle app is one
   crossing, not 1 500.
3. **RGB888↔Rgb565**: the strip's native format is Rgb565; the binding keeps
   an RGB888 shadow buffer as the numpy target and converts on present
   (~tens of µs in Rust). Apps that also use Rust-side drawing (`splat3`,
   `text`) in the same frame get well-defined layering: the shadow buffer is
   converted first, Rust primitives draw on top.
4. **§6.1 View validity:** `f.pixels`/`f.face()` views alias frame-local
   memory. Holding one past the callback raises on next access (the binding
   invalidates the base object). Keeping state in your *own* arrays and
   assigning into `f.pixels[:]` is the documented pattern.
5. **Memory:** CPython + numpy ≈ 40–60 MB RSS. One focused app at a time
   under `cubed` makes this acceptable on a Pi 3; the handbook states it.

---

## 7. Required cubekit changes

Everything in this section lands in **cubekit** (and is released/pinned like
any cubekit change) — each item independently improves Rust apps, and the
survey found each one hand-rolled in shipped code today.

### 7.1 `DynParams` — the one hard prerequisite

The `Params` trait is compile-time-static (`schema(app)` and `keys()` are
associated functions; `keys()` returns `&'static [&'static str]`), so a
runtime-declared parameter set cannot implement it. Change: make `schema`
and `keys` take `&self` (the derive macro and all in-tree callers update in
the same commit; apps consume cubekit as a source dependency, so this is a
coordinated minor break, not an ABI event). Then add:

```rust
/// A Params implementation whose schema is built at runtime.
/// Backing store: IndexMap<String, ParamValue> + a ParamSpec list.
pub struct DynParams { /* specs, values */ }
impl Params for DynParams { /* same validation/clamping code path */ }
```

`DynParams` reuses the existing validation/clamp/enum logic so a Python app
and a Rust app reject exactly the same writes. It is also the enabler for
any future dynamic consumer (config-defined apps, other language bindings).

### 7.2 Helper hoists (dedup found by the survey, verbatim ranks)

| # | New cubekit API | Deletes duplicated code in |
|---|---|---|
| 1 | `render::text` — bundled `MonoFont`s, `draw`, `draw_centered`, `draw_multiline` | Tron3D, BSOD, cubeboy, Breathe, overlay example (~140 LoC) |
| 2 | `rng::Rng` — SplitMix64: `next_u32/u64`, `range`, `chance`, `jitter` | byte-identical impls in Tron3D + Pongcube (+6 Pongcube test files), LCGs in sand/snake examples |
| 3 | `time::StepAccumulator::new(hz)` — fixed-step drain with catch-up clamp | Tron3D, Pongcube, cubeboy, snake/sand examples |
| 4 | `Strip::put(FacePos, Rgb565)` + `Strip::face_base(Face)` | Tron3D, Breathe, snake example |
| 5 | `topo::FaceGrid<T>` — `[T; 6·64·64]` keyed by `FacePos` | Tron3D `grid.rs`; every board/trail game to come |
| 6 | `color::scale(Rgb565, f32)` + Bayer `dither` / `Palette::sample_dithered` | scale: BSOD, Tron3D, Breathe; dither: Aurora |
| 7 | `math::{smoothstep, smootherstep, lerp, clamp01}` | Breathe (×3 internal copies), Aurora |
| 8 | `game::{CountdownTimer, SeatRoster<N>, MatchTally}` — the *blocks* only; phase machines stay app-specific | Tron3D, Pongcube |
| 9 | `topo::step_continuous(face, pos: Vec2, vel: Vec2)` — float edge-crossing with velocity rotation | Pongcube `geom.rs` (which verbatim-copies topo's private `rotate_offset`) |
| 10 | `noise::{hash3, value_noise_3d, fbm}` | Aurora `field.rs`; the whole ambient-animation category |
| 11 | `impl From<input::Dir> for topo::Dir` | snake, Tron3D, Pongcube |
| 15 | `persistence::{load_blob, save_atomic}(app, name)` | Tron3D high scores, cubeboy save-RAM |

(Numbering preserved from the survey report; items 12–14 —
`OrientationTracker`, `ListSelect`, `Particles` lifetime — are *consider*,
not prerequisites.)

### 7.3 Small fixes

- **Public `accent`:** re-export `cube_config::Accent` at the cubekit root.
  Pongcube currently reaches into the doc-hidden `__private` module to set
  its catalog accent — that is an SDK omission, fixed independently of
  everything else here.

**Out of scope for this spec but recorded:** an audio *output* subsystem.
cubeboy (cpal + hand-rolled ring), Breathe (rodio), and Tron3D (a reserved
no-op `sound` param) all want one *(survey)*; it deserves its own design
round and is neither a prerequisite for nor blocked by ledcube-py.

---

## 8. Packaging and deployment

### 8.1 The extension: wheels + one deb

- Built with **maturin**, `abi3-py311` (one wheel per arch covers Python
  ≥ 3.11: trixie's 3.13, bookworm's 3.11, dev machines).
- Arches: `aarch64` (cube) and `x86_64` (dev laptops); the x86_64 wheel
  compiles cubekit with `remote` + `fallback` features, the aarch64 deb
  build adds `local`.
- **`python3-ledcube`** deb (built in the existing cross-build container via
  `scripts/build.sh`, dependency-ordered after the sdk role):
  `Depends: python3 (>= 3.11), python3-numpy`. Ships the extension into
  `dist-packages` plus the `python -m ledcube` CLI.
- **Manifest membership:** ledcube-py is pinned in the meta-repo's
  `manifest.toml` as an `sdk`-role component alongside cubekit, and bumps
  its cubekit `rev` in lockstep with the meta-repo's cubekit pin.
- Dev install: `pip install ledcube` (PyPI or the project index — open
  question §11).

### 8.2 A Python app deb

Tiny by construction: `manifest.toml` + `main.py` (+ assets), exec line
`python3 /usr/lib/cube-apps/<name>/main.py`, `Depends: python3-ledcube`.
`manifest.toml` and the schema are **emitted by cubekit's existing `emit`
module** through the binding (`python -m ledcube emit`), so a Python app's
manifest is correct by the same construction as a Rust app's.

### 8.3 CLI

```
python -m ledcube new <name>     # scaffold: main.py, manifest stub, debian/, README
python -m ledcube emit           # manifest.toml + schema from the app's declarations
python -m ledcube package        # build the .deb (wraps dpkg-buildpackage template)
```

The scaffold mirrors the apptemplate workflow; the generated `debian/rules`
follows the app-release template from the handbook's packaging chapter.

---

## 9. v1 scope table

| Surface | v1 | Evidence *(survey)* |
|---|---|---|
| `init`/`frame` + state threading | ✔ | universal |
| `on_pause`/`on_resume`/`on_stop` | ✔ | real work in 4/6 apps |
| Params: int/float/bool/enum, min/max/step/group/shareable | ✔ | universal; enums in 4/6 |
| `f.pixels` numpy + `f.face()` views | ✔ | universal |
| Joystick incl. multi-player + `.connected` + axes | ✔ | 6/6 apps; multi-pad in Tron3D/Pongcube; axes in cubeboy |
| topo helpers, `f.put` | ✔ | 4/6 apps |
| `f.text` (via hoist #1) | ✔ | 4/6 apps hand-roll text |
| IMU (`gravity`/`up_face`/`shake`) | ✔ | cubeboy, sand, C++ Voxel-Sand |
| 3D drawing (`splat3` batched, `line3`, `set3`) | ✔ | Tron3D, sand |
| Toasts | ✔ | cubeboy + 2 examples |
| Blob persistence (`ctx.load_blob`/`save_blob`, hoist #15) | ✔ | Tron3D, cubeboy hand-roll it |
| Catalog metadata (accent/description/preview/players) | ✔ | Pongcube (post §7.3 fix) |
| noise / Rng / FaceGrid / StepAccumulator re-exports | ✔ | §7.2 |
| `ctx.every(seconds, fn)` polled task | v1.1 | info-board archetype (examples only) |
| Audio capture (`f.audio`) | deferred | sand example only |
| Overlays, `launch_app`/`focus_app` | deferred | zero apps |
| asyncio bridge, `ctx.spawn` | deferred | zero apps (Rust included) |
| Color params | dropped | zero apps |
| `ExternalSurface` blit (emulator archetype) | deferred | cubeboy only; revisit if a Python emulator/video app appears |

---

## 10. Validation milestones

- **M0 — cubekit enrichment release.** §7.2 hoists + §7.3 + `DynParams`
  land in cubekit; **proof = porting**: Tron3D/Pongcube adopt `rng` +
  `StepAccumulator` + `text`, Breathe adopts `math` + `color::scale`,
  Pongcube drops its `geom.rs` portal code for `step_continuous` and its
  `__private` accent hack. Rust apps get smaller before Python exists.
- **M1 — walking skeleton.** Fallback backend only: `App` + `@app.frame` +
  `f.pixels` + `f.dt`. Exit criterion: a 20-line numpy plasma at 60 fps in
  the dev window, and the GIL/loop integration proven.
- **M2 — params round-trip.** `DynParams` wired; `cubectl set` against the
  fallback admin socket changes a running Python app's behaviour; presets
  save/load. Exit criterion: the plasma's palette switched live.
- **M3 — the real cube.** Remote backend from a laptop; input, IMU, text,
  toasts bound. Exit criterion: **BSOD and snake re-implemented in Python**
  (the survey's two simplest real apps), running on a development cube over LAN at
  their native fps with < 50 % of one Pi core.
- **M4 — deployment.** aarch64 wheel + `python3-ledcube` deb; scaffolder +
  `emit` + `package`; Python snake installed on-cube under `cubed` with the
  local backend, launched from the launcher like any app; the ledcube-py pin
  added to `manifest.toml`. Handbook grows a "Part III½ — Building apps with
  ledcube-py (Python)" chapter.

---

## 11. Open questions

Resolved 2026-07-04: naming (repo `LEDCube/ledcube-py`, pip/import
`ledcube`, deb `python3-ledcube`) and manifest membership (yes, `sdk` role).

1. **Distribution channel.** `pip install ledcube` from PyPI proper, or
   project-index-only (apt.64b.de-style)? PyPI squatting risk vs. publish
   overhead.
2. **`Params` trait break.** §7.1 relaxes `schema`/`keys` to instance
   methods — confirm no external consumer beyond the known apps before the
   coordinated bump.
3. **Free-threaded Python.** 3.13t would let the frame callback overlap
   Rust work; ignored for now (abi3 wheels, GIL assumed), revisit when
   trixie ships a supported free-threaded build.
4. **`ctx.every` shape.** Thread + latest-value snapshot (matching
   `Ctx::resource` semantics) vs. binding tokio directly — decide at v1.1
   with a real info-board app in hand.
5. **Audio output.** The one subsystem three apps hand-roll; needs its own
   spec (shared by Rust and Python). Who owns the ALSA device story on-cube?
