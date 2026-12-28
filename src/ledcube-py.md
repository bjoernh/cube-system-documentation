# Building apps with ledcube (Python)

`ledcube` is the **Python SDK** for Cube 2.0 — the fastest path from idea to
pixels. It is a thin [PyO3](https://pyo3.rs) binding over the
[`cubekit`](cubekit.md) runtime, not a third protocol implementation: the loop,
the backends, the param store, and the present path are all cubekit's, run
unchanged. Python supplies the callbacks and the frame composition, and it draws
with **numpy**.

Reach for it when you want to prototype, make generative art, or you simply
don't write Rust. An app that outgrows Python graduates to
[cubekit](cubekit.md) with the same mental model — same lifecycle, same params,
same topology helpers, deliberately the same names.

> ledcube targets **Cube 2.0** only, exactly like cubekit. The dividing line,
> stated once: **Python decides *what* to draw; Rust draws it.** All per-pixel
> and per-protocol work stays in Rust — a pure-Python `for y/for x` loop is
> ~100× over the Pi frame budget (§[The numpy contract](#the-numpy-contract)).

The normative details live in the [ledcube-py
Specification](reference/ledcube-py-spec-v1.md); this chapter is the practical
tour.

## Quickstart

ledcube is not on PyPI yet; build it from source into a virtualenv (needs a Rust
toolchain):

```sh
git clone https://github.com/bjoernh/ledcube-py && cd ledcube-py
python -m venv .venv && . .venv/bin/activate
pip install maturin numpy
maturin develop --release      # build + install the extension into the venv
python main.py                 # your app: opens a dev window — the whole loop
```

The extension is an abi3 module, so one build serves CPython 3.11 and newer.

A minimal animation is a decorated `frame` callback over `f.pixels` — a
zero-copy `uint8` numpy view of the whole strip, shape `(64, 384, 3)`:

```python
import numpy as np
import ledcube

app = ledcube.App(name="plasma", display_name="Plasma", fps=30)

@app.init
def init(ctx):
    return {"t": 0.0}                       # any object is your app state

@app.frame
def frame(f, state):
    state["t"] += f.dt
    ys = np.linspace(0, np.pi * 2, 64)[:, None]
    xs = np.linspace(0, np.pi * 2, 384)[None, :]
    v = np.sin(xs + state["t"]) + np.sin(ys + state["t"])
    f.pixels[..., 0] = ((v + 2) * 63).astype(np.uint8)   # whole-frame, vectorized

if __name__ == "__main__":
    app.run()
```

`@app.frame` is the only required hook. `@app.init` returns your state (threaded
as the second argument into every later hook); `@app.on_pause(ctx, state,
causes)`, `@app.on_resume(ctx, state)`, and `@app.on_stop(ctx, state)` mirror the
Rust lifecycle trait. Hooks declared without the `state` parameter simply don't
receive it — arity is inspected once, at registration.

The frame surface is small and total: `f.face(name)` for a correctly-oriented
`(64, 64, 3)` per-face view, `f.put` / `f.clear`, batched 3D drawing
(`f.splat3(points, color, radius)`, `f.line3`, `f.set3` — `points` is an
`(N, 3)` float32 array, one FFI call rasterizes them all in Rust), `f.text`,
`f.toast`, and the read-only accessors `f.dt` / `f.elapsed` / `f.frame_index`,
`f.input` (the joystick), and `f.imu` (`.gravity`, `.up_face`, `.shake`).

## The three backends

Selection is entirely by environment variable — the *same* cubekit table the
Rust SDK uses (cubekit-spec §4, and [Running apps on your dev
machine](dev-rendering.md)). ledcube adds nothing to it:

| Backend | Renders to | Selected when | In the wheel? |
|---|---|---|---|
| **Fallback** | a desktop window (winit) | default — no relevant env vars | dev build |
| **Remote** | the real cube over the LAN, from your laptop | `CUBE_HOST` **and** `CUBE_FRAME_HOST` set | dev build |
| **Local** | the real display via `cubed` on the Pi | `/run/cube/ctl` exists (the systemd unit) | the `.deb` only |

The split matters: the **dev build carries `fallback` + `remote`** — the whole
edit-rerun developer story — while the on-cube **`python3-ledcube` `.deb` carries
`local` only** (dropping winit/X11 keeps the arm64 cross-build self-contained,
exactly as the Rust apps' packaging does). A backend the table picks but that
wasn't compiled into your build is a clear startup error naming the backend,
never a silent fallback.

### Remote: render here, display there

The remote backend runs your `main.py` on your laptop while the pixels light up
on the real cube. Control goes over an **SSH-forwarded Unix socket**; frames go
over UDP — `CUBE_HOST` is a *socket path*, not a hostname:

```sh
# 1. forward cubed's admin socket from the Pi to a local path
ssh -L /tmp/cube-admin.sock:/run/cube/admin cube.local

# 2. in another shell, point the app at the forwarded socket + the Pi's frame port
export CUBE_HOST=/tmp/cube-admin.sock        # the SSH-forwarded admin socket
export CUBE_FRAME_HOST=cube.local:2017       # UDP frame destination
python main.py
```

Two things must be true on the cube side or the frames go nowhere:

- **`remote_render` must be enabled** in `cubed`'s system config
  (`[remote_render] enabled = true`, plus a non-loopback `bind`, see
  [dev rendering](dev-rendering.md#remote-render-here-display-there)) — otherwise
  the UDP frame port isn't listening and you'll connect but see nothing.
- The **admin** socket (`/run/cube/admin`), not the control socket, is the one to
  forward; that is what the remote backend speaks to.

Frames are packed RGB565, one UDP datagram per frame, latest-frame-wins on
congestion — matching how the real display behaves.

## The numpy contract

This is the performance model, stated on page one:

1. **Vectorized numpy over `f.pixels` is the way to draw.** Full-frame `uint8`
   arithmetic is well under 1 ms; a per-pixel Python loop over 24 576 pixels is
   ~100× over the 33 ms/frame Pi 3 budget. Keep state in your *own* arrays and
   assign into `f.pixels[:]`.
2. **`f.pixels` persists between frames.** It is the same shadow buffer every
   frame, so what you drew last frame is still there — that is what makes trails
   and fades cheap (`f.pixels[:] = f.pixels * 0.9`). Clear it yourself when you
   want a fresh frame.
3. **FFI crossings are cheap but batched.** `f.splat3` takes an `(N, 3)` array,
   so 1 500 particles is one crossing, not 1 500.
4. **Layering is well-defined.** Your numpy composition is converted to the
   strip first; Rust-side primitives (`splat3`, `text`) then draw on top.

## Parameters

Declare a `Params` subclass; it is introspected once, at `App(...)`
construction, into cubekit's runtime `DynParams`. From there the *existing*
machinery does everything — validation, clamping, `cubectl set`, presets, the
companion schema:

```python
class Params(ledcube.Params, schema_version=1):
    speed:   float = ledcube.param(6.0, min=1.0, max=30.0)
    palette: str   = ledcube.param("warm", choices=["warm", "cool", "mono"])
    trails:  bool  = ledcube.param(True)

app = ledcube.App(name="snake", category="game", fps=30, params=Params)
```

Supported types are `int`, `float`, `bool`, and `str`-with-`choices` (the schema
enum) — the complete set shipped apps use. Read them per frame off the frozen
snapshot `f.params` (`f.params.speed`), typed per the schema. `cubectl set
snake.speed 12` against a running Python app changes its behaviour live, exactly
as for a Rust app.

`ledcube.param(...)` also takes `step=`, `group=`, `shareable=` and `read_only=`.

Catalog metadata rides along on `App(...)`: `version=` (default `"0.0.0"`),
`category=` (`"animation"`, `"game"` or `"info"`), `requires=ledcube.Requires(
inputs=["joystick"], sensors=["imu"], network=False)`, `players=(1, 4)`,
`accent="cyan"`, `description=...`, `preview=...`, `idle_blank=...`. These feed
the emitted `manifest.toml`.

Besides drawing, `ctx` offers `ctx.set_fps(...)` and small persistent files with
`ctx.load_blob(name)` / `ctx.save_blob(name, data)`; `f.joystick(n)` reads player
`n`'s pad. The `ledcube.noise`, `ledcube.topo` (incl. `FaceGrid`) and `Rng`
helpers match cubekit's. There is no audio access in ledcube yet.

## Packaging an app for the cube

Packaging is deferred to the very end — you never cross-compile or build a
`.deb` while iterating. When the app is finished, the `python -m ledcube` CLI
does it in three verbs:

```sh
python -m ledcube new pysnake     # scaffold: main.py, README, a debian/ skeleton (name: [a-z][a-z0-9]*)
python -m ledcube emit            # write manifest.toml + schema.toml
python -m ledcube package         # build cube-app-pysnake_<version>_all.deb
```

- **`emit`** generates `manifest.toml` and `schema.toml` **through cubekit's own
  `emit` module** — so a Python app's metadata is correct *by the same
  construction* as a Rust app's, and can't drift from the declarations.
- **`package`** stages the on-cube layout and calls `dpkg-deb`: a two-line
  launcher at `/usr/libexec/cube/apps/<name>` (`exec /usr/bin/python3
  /usr/share/cube/apps/<name>/main.py` — what `cubed` runs), with `main.py` +
  the emitted `manifest.toml` + `schema.toml` under
  `/usr/share/cube/apps/<name>/` (other `*.py` files next to `main.py` are copied
  too). An app that declares `network=True` also gets the systemd drop-in that opens
  the network; for other permissions see
  [Granting an app extra permissions](packaging.md#granting-an-app-extra-permissions).
  The package is `Architecture: all` and `Depends: python3-ledcube`.

The app deb is tiny by construction — it's a script plus metadata. All the
compiled weight lives once in **`python3-ledcube`**, the SDK deb built in the
cross-build container by `scripts/build.sh` (dependency-ordered after the `sdk`
role) and published in the apt repository. Install both on the cube, then
`sudo systemctl kill -s HUP cubed` so `cubed` rescans
`/usr/share/cube/apps/*/manifest.toml`; your app then appears in the launcher like
any other.

## Dev-input caveats

Input works across the backends, with one thing to know while developing:

- On the **fallback** window, the keyboard maps to the joystick (arrows/WASD =
  d-pad, `z` = A, `x` = B, Enter = Start, Shift = Select) — enough to steer, no
  gamepad required.
- On the **remote** backend, a **gamepad plugged into your dev machine** drives
  the app.
- On the **cube** under `cubed`, the real attached controllers work as for any
  app — the local backend folds the same input the Rust SDK sees.

## Example apps

The ledcube-py repo ships worked examples under `examples/`:

- **`plasma`** — the 20-line vectorized-numpy animation above.
- **`snake`** — the classic game across the whole cube surface, walking face
  edges with `ledcube.topo.step`, steered by the d-pad, paced by a
  `StepAccumulator`.
- **`bsod`** — a faithful blue-screen visualizer (text via the hoisted
  `f.text`).
- **`packaged/pysnake`** — snake carrying full catalog metadata (a one-player
  `game` requiring a joystick), ready for `python -m ledcube package`.

Run any of them with `python examples/<name>.py`.
