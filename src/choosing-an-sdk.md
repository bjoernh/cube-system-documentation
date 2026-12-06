# Choosing an SDK

An app links **one** SDK, and that SDK is its entire interface to the cube — drawing,
input, parameters, the lifecycle. There are four, and they are peers, not layers:

- **`libcube`** — the C++20 framework, and the natural home for apps ported from
  Cube 1.x ([Part II](libcube.md)). Open source.
- **`cubekit`** — the Rust-native SDK: `cargo`, `#[derive(Params)]`, an embedded
  async runtime, metadata emitted from the binary ([Part III](cubekit.md)). Open
  source, on crates.io.
- **`ledcube`** (`ledcube-py`) — the Python SDK, a binding over cubekit with a
  numpy pixel strip ([Building apps with ledcube](ledcube-py.md)). Open source.
- **`cubego`** — the Go SDK, a pure-Go protocol client with no cgo
  ([Building apps with cubego](cubego.md)). Newest of the four, **not yet publicly
  available**, and on-cube only for now.

All four speak the same `cubed` control protocol and render to the same cube. The
choice is mostly about *language and ergonomics*: none of them can do something to
the display the others can't.

## The short version

```mermaid
flowchart TD
    Q1{"Porting an existing<br/>C++ / matrixserver app,<br/>or need a C/C++ library?"}
    Q1 -- yes --> LIB["use libcube"]
    Q1 -- no --> Q2{"Want quick sketches<br/>with numpy?"}
    Q2 -- yes --> PY["use ledcube (Python)"]
    Q2 -- no --> Q3{"Team writes Go and<br/>doesn't need a desktop preview?"}
    Q3 -- yes --> GO["cubego (Go)"]
    Q3 -- no --> KIT["prefer cubekit (Rust)"]
```

**New app, free choice? Prefer cubekit.** Reach for libcube when you are porting
C++ or depend on a C/C++ library, for ledcube when Python and numpy make the idea
quicker to try, and for cubego when you want Go.

## How they differ

| | libcube (C++) | cubekit (Rust) | ledcube (Python) | cubego (Go) |
|---|---|---|---|---|
| Get it | `libcube-dev` from the apt repo, or source | `cargo add cubekit` | build the wheel from source (`maturin`); `python3-ledcube` on the cube | `go get` (not public yet) |
| Parameters | hand-written `schema.toml` + `params().getFloat(key)` | `#[derive(Params)]` — one struct is schema, snapshot and accessor | a `Params` subclass | a struct with `cube:"…"` tags |
| `manifest.toml` / `schema.toml` | authored by hand | **emitted from the binary** | emitted by `python -m ledcube` | emitted from the binary (`-cubego-emit-…`) |
| Desktop preview | **3D cube simulator** window (SDL + OpenGL) | window (winit) | window (via cubekit) | none yet |
| Render remotely to a real cube | yes | yes | yes | not yet |
| Audio / microphone | yes (`Microphone`, `AudioAnalysis`) | yes (opt-in) | no | no |
| IMU | yes | yes | yes | not yet |
| Packaging | template with `debian/` | copy-me template + emit build | `python -m ledcube package` → `.deb` | copy `debian/` from the SDK repo |
| `[requires]` key in the manifest | `libcube` | `cubekit` | `cubekit` | `cubego` (needs cubed ≥ 3.3.0) |

## What is the *same*

- **The cube.** 384×64 across six faces, the 3D surface, the gamepad with the same
  canonical buttons, up to 8 players.
- **The backends.** The SDKs pick a backend from the environment, so the same
  binary runs in a desktop window, against the panels over the LAN, or in
  production on the Pi — no code change. The selection rules differ slightly:
  - libcube: no variables → SDL window; `CUBE_HOST` alone → Local; `CUBE_HOST` +
    `CUBE_FRAME_HOST` → Remote.
  - cubekit / ledcube: no variables → Local if `/run/cube/ctl` exists, otherwise
    the desktop window; both variables → Remote; only one of them is a
    configuration error.
  - cubego: Local only (Remote is not wired yet); no window backend.

  Details in [Running apps on your dev machine](dev-rendering.md).
- **The lifecycle.** Same states and the same hooks — `onStart/loop/onPause/
  onResume/onStop` in C++, `init/frame/on_pause/on_resume/on_stop` in Rust and
  Python, `Init/Frame/OnPause/OnResume/OnStop` in Go. See
  [App lifecycle](lifecycle.md).
- **The operator surface.** `cubectl`, presets, the param overlay menu, the
  companion app, the MIDI bridge and the MCP server work identically against an app
  whichever SDK it used.

So the cube doesn't care which you pick — pick the language you want to write.
