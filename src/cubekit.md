# Building apps with cubekit (Rust)

`cubekit` is the **Rust-native** application SDK for Cube 2.0. It is an
alternative to the C++ [`libcube`](libcube.md): same cube, same `cubed`
control protocol, a different language and ergonomics. If you would rather
write your cube app in Rust — with `cargo`, `#[derive]`, and an embedded async
runtime — cubekit is the path. New apps that don't have a reason to be C++
should prefer it.

> cubekit targets **Cube 2.0 / SDS v6 only**. It refuses to talk to a pre-v6
> `cubed` at startup with a clear error, rather than misbehaving against an old
> protocol.

## What you get

- A tiny app surface: implement the `App` trait (`init` + `frame`, plus
  optional lifecycle hooks) and annotate an `info()` with `#[cubekit::main]`.
- **Parameters** by `#[derive(Params)]` — one struct is simultaneously your
  schema, your snapshot type, and your typed accessor. The schema and the
  app's `manifest.toml` are *emitted from the binary*, never hand-written.
- **Rendering**: a 2D `Strip` / per-face `FaceView` (both `embedded-graphics`
  draw targets) and a 3D surface layer (`set_pixel_3d` / `splat_3d` / `line_3d`
  / a `Particles` system) that draws straight onto the cube's geometry.
- **Input** (`f.joystick(player)` for up to 8 players), **IMU** (`gravity()` /
  `up_face()` / `shake()`), and **audio** (FFT bands + beat detection) — each a
  small, total accessor on the frame. Audio is opt-in: call
  `ctx.audio_capture(…)` in `init`, otherwise `f.audio()` stays silent.
- **Overlays** (draw a layer over the cube, e.g. your own menu) and requests to
  launch or focus another app.
- Helpers for games and generative art: `game` (countdown timer, seat roster),
  `time::StepAccumulator`, `noise`, `rng`, `persistence`.
- An embedded **tokio** runtime for background work (`Resource`s, tasks) that
  respects the run-state machine (paused apps stop polling).
- Three **backends** selected from the environment, so the same binary runs in
  a desktop window, against the real panels over the LAN, or in production on
  the Pi — with no code changes.

The normative details live in the [cubekit
Specification](reference/cubekit-spec-v1.md); this chapter is the practical
tour.

## Getting started

cubekit is published on [crates.io](https://crates.io/crates/cubekit); add it like any crate:

```sh
cargo new my-cube-app && cd my-cube-app
cargo add cubekit anyhow embedded-graphics@0.8
cargo run            # no cube needed: a desktop window opens (fallback backend)
```

Or copy the packaging template (`templates/cubekit-app` in the
[cubekit repository](https://github.com/bjoernh/cubekit)), which also contains the
`debian/` packaging that turns your app into a `.deb`. cubekit is a *source* dependency —
each app statically links its own copy; there is no `libcubekit` package.

## A minimal app

```rust
use cubekit::app::{App, AppInfo, Ctx, Frame};
use cubekit::topo::Face;
use embedded_graphics::{pixelcolor::Rgb565, prelude::*, text::Text,
    mono_font::{ascii::FONT_6X10, MonoTextStyle}};

#[derive(Clone, Debug, cubekit::Params)]
#[params(schema_version = 1)]
struct Params {
    #[param(default = 1.0, min = 0.1, max = 1.0)]
    brightness: f32,
}

struct Hello;

impl App for Hello {
    type Params = Params;
    fn init(_ctx: &mut Ctx<Params>) -> anyhow::Result<Self> { Ok(Hello) }
    fn frame(&mut self, f: &mut Frame<Params>) {
        let mut face = f.face(Face::Front);
        face.clear(Rgb565::BLACK).ok();
        let style = MonoTextStyle::new(&FONT_6X10, Rgb565::GREEN);
        Text::new("hello cube", Point::new(2, 20), style).draw(&mut face).ok();
    }
}

#[cubekit::main(app = Hello)]
const fn info() -> AppInfo {
    AppInfo { name: "hello", display_name: "Hello", ..AppInfo::defaults() }
}
```

`cargo run` opens a window on your laptop. That's the whole loop.

## The three backends

Selection is entirely by environment variable (cubekit-spec §4), identical in
spirit to libcube's (see [Running apps on your dev
machine](dev-rendering.md)):

| Backend | Renders to | Selected when |
|---|---|---|
| **Fallback** | a desktop window (winit + softbuffer) | `CUBE_BACKEND=fallback`, or no relevant env vars and no `/run/cube/ctl` |
| **Local** | the real display via `cubed` on the Pi | `CUBE_BACKEND=local`, or no host variables set and `/run/cube/ctl` exists |
| **Remote** | the real cube over the LAN, from your laptop | `CUBE_BACKEND=remote`, or both `CUBE_HOST` and `CUBE_FRAME_HOST` set |

Setting only one of `CUBE_HOST` / `CUBE_FRAME_HOST` is a configuration error
(unlike libcube, where `CUBE_HOST` alone means Local). Local is Linux-only; Remote
and Fallback also work on macOS.

- **Fallback** is the everyday loop: instant, no cube. It needs a display — on a
  headless CI machine run it under a virtual X server (e.g. `xvfb-run`), or test
  against the emit flags instead. Keyboard: arrows/WASD = d-pad, `z` = A, `x` = B,
  Enter = Start, Shift = Select, F1 shows face boundaries, F2 toggles focus, F3
  toggles blank/wake.
- **Local** is what the packaged systemd service runs on the Pi: a
  `SOCK_SEQPACKET` client to `/run/cube/ctl` that hands `cubed` sealed `memfd`
  framebuffers by `SCM_RIGHTS` (zero-copy), paced by a three-buffer ring.
- **Remote** runs your app's loop on your laptop while the pixels light up on
  the cube: control over an SSH-forwarded admin socket, frames as one UDP
  datagram each, paced by per-frame acks (latest-frame-wins, never stalling on
  a drop). It's the developer power-tool — see
  [dev-rendering](dev-rendering.md) for the SSH-forwarding recipe (the cubekit
  remote backend uses the same `CUBE_HOST` / `CUBE_FRAME_HOST` contract).

A backend the selection table picks but that wasn't compiled in (a missing
feature) is a startup error that names the feature, never a silent fallback.

## Example apps

The cubekit repo ships one worked app per archetype under `examples/`, which
double as templates:

- **`sand`** — a falling-sand field driven by IMU gravity and tinted by audio
  band energy (particles + `imu()` + `audio()`).
- **`snake`** — the classic game across the *whole cube surface*, walking face
  edges with `topo::step` and steered by the joystick d-pad.
- **`ha_board`** — a home-automation status board: background `Resource`s,
  toasts, idle-blank, and `[requires] network = true`.
- **`dashboard`** — the original K1 example: params, a polled resource, toasts.
- **`overlay_menu`** — drawing an overlay layer with a modal input grab.
- **`lifecycle_probe`** — logs every lifecycle hook, for checking pause/resume
  behaviour.

Run any of them with `cargo run --example <name>` (e.g. `cargo run --example
ha_board`).

## Packaging an app for the cube

cubekit apps install under the same layout as every app — the binary at
`/usr/libexec/cube/apps/<name>` (that is what `cube-app@<name>.service` runs) and
`manifest.toml` + `schema.toml` in `/usr/share/cube/apps/<name>/`. (Check this if
you start from the template: its `debian/rules` currently installs the binary into
`/usr/share/cube/apps/<name>/`, which the unit does not run.) The repo's `templates/cubekit-app/` is a copy-me Debian package
whose `debian/rules` does the two-stage build cubekit expects (cubekit-spec
§9.4, §11.2):

1. a **host** build that runs the binary with `--cubekit-emit-{schema,manifest,
   systemd}` to generate the app's metadata — pure `const` data, so it never
   needs qemu and never starts a backend;
2. an **arm64 cross-build** of the shipped binary.

Because the metadata is emitted *by the app itself*, the `schema.toml` and
`manifest.toml` can never drift from the code. An app that declares
`[requires] network = true` automatically gets its systemd network drop-in
emitted and installed.

The cubekit crate itself ships no `.deb` — it's a library consumed as a Cargo
dependency, so `scripts/build.sh` skips it by design (§11.2). Your *app*
package is what builds and installs.
