# Building apps with cubego (Go)

> **Status:** early. cubego works on the cube today, but it is **not yet publicly
> available** (the module is not published), it has **no desktop preview** and
> **cannot render remotely** yet. This chapter describes what exists so far. The
> design is in the [cubego specification](reference/cubego-spec-v1.md); where the
> two differ, this chapter describes the code.

cubego is the Go SDK for the cube: a **pure-Go implementation of the `cubed`
control protocol**, with no cgo. It is not a binding: it is a third independent
client of the protocol, alongside libcube (C++) and cubekit (Rust). Because there is
no C code anywhere, a Pi-ready binary builds from any machine with a Go toolchain:

```sh
GOOS=linux GOARCH=arm64 go build -o myapp .
```

No Docker image, no cross C toolchain, no qemu. Go **1.25** or newer is required.

## A minimal app

An app is a value with a `Frame` method, plus an `AppInfo` describing it. This is
the shape of the `gosnake` example that ships with the SDK:

```go
package main

import (
	"log"

	cubego "<cubego module path>"
)

type Params struct {
	Speed float32 `cube:"key=speed,default=6.0,min=1.0,max=30.0,unit=cells/s,label=Speed"`
}

type Snake struct{ /* game state */ }

var Version = "0.1.0" // set at build time with -ldflags "-X main.Version=…"

func (g *Snake) Init(ctx *cubego.Ctx) error {
	ctx.SetFPS(60)
	return nil
}

func (g *Snake) Frame(f *cubego.Frame) {
	p := cubego.P[Params](f) // typed, read-only parameter snapshot
	pad := f.Joystick(0)
	strip := f.Strip()       // the 384×64 surface; persists between frames
	_ = p; _ = pad; _ = strip
	// … update and draw …
}

func main() {
	info := cubego.AppInfo{
		Name:        "gosnake",
		DisplayName: "Snake",
		Version:     Version, // must be valid semver
		Category:    cubego.CategoryGame,
		Requires:    cubego.Requires{Inputs: []cubego.Input{cubego.InputJoystick}},
		Description: "Classic snake gliding across all six faces of the cube.",
		Params:      &Params{},
	}
	if err := cubego.Run(info, func() cubego.App { return &Snake{} }); err != nil {
		log.Fatalf("gosnake: %v", err)
	}
}
```

`cubego.Run` connects to `cubed`, registers the app, runs the frame loop and
handles `SIGTERM`/`SIGINT` for a clean stop.

## The app model

- **`App`** needs only `Frame(*Frame)`. Optional interfaces are detected by type
  assertion:
  - `Init(*Ctx) error` — once, before the first frame;
  - `OnPause(*Ctx, PauseCauses)` / `OnResume(*Ctx)` — the same two-axis pause as
    the other SDKs (`PauseCauses{FocusLost, Blanked}`, see
    [App lifecycle](lifecycle.md#pause-has-two-axes));
  - `OnStop(*Ctx)` — the process is shutting down.
- **`Ctx`**: `SetFPS` (default 30), `PauseCauses()`, `LoadBlob`/`SaveBlob` for
  small persistent files (stored under `/var/lib/cube/apps/<name>/`), and a
  `Lifecycle()` channel.
- **`Frame`** (valid during `Frame`):
  - drawing: `Strip()` and `Face(face)` return RGB565 surfaces that implement Go's
    `draw.Image`, so the standard `image/draw` ecosystem works; `Clear`,
    `Set(x, y, c)`, and 3D helpers `Set3`, `Splat3`, `Line3`;
  - `Toast(text, priority)` for short on-cube messages;
  - input: `Joystick(seat)` — seat 0 always exists, other seats appear once that
    player has sent input (otherwise `nil`). The joystick has `Pressed`,
    `JustPressed`, `JustReleased`, `Axis`, `DPad` and `Connected`, over the same
    canonical buttons as every SDK (`ButtonA` … `Start`, `Select`, `Guide`);
  - time: `DT()` (clamped), `DTRaw`, `Elapsed`, `Index`;
  - parameters: `Params()`, or typed with `cubego.P[T](f)`.
- Helper packages: `topo` (cube topology — faces, neighbours, strip/world
  coordinates, `FaceGrid`), `noise`, `rng` (SplitMix64), `mathx`. `topo`, `noise`
  and `rng` produce the same values as their cubekit counterparts.

## Parameters

Parameters are fields of a struct, declared with `cube:"…"` tags; `AppInfo.Params`
points at a zero value of it. Tag keys: `key`, `default`, `min`, `max`, `step`,
`unit`, `group`, `label`, `description`, `enum=a|b|c`, and the flags `readonly`,
`required`, `shareable`. Without `key=` the field name is converted to
snake_case. Supported field types: `bool`, integers, floats, `string`, and
`string` with `enum=` (an enum). The schema is generated from the struct — you
never write `schema.toml` by hand — and `cubed` validates and owns the values as
for every SDK (see [Parameters & presets](parameters.md)).

## Current limitations

- **No desktop preview and no remote rendering.** Only the Local backend (on the
  cube, via `/run/cube/ctl`) is wired up. The development loop is: cross-build for
  arm64, copy to the cube, run or install it there.
- **Text is minimal.** The built-in 5×7 font covers only a few glyphs, and
  `Frame.Text` always draws at the top-left in white. Draw text yourself with
  `image/draw` and a Go font package onto `f.Face(…)` instead.
- **No IMU data yet** (`Frame.IMU()` always reports "not available"), **no audio**
  and **no MIDI**.
- No overlay API yet, and no tagged releases of the module.

## Backend selection

`CUBE_BACKEND=local` forces the on-cube backend. With nothing set, cubego uses
Local when `/run/cube/ctl` exists and otherwise fails with a configuration
error. Setting `CUBE_HOST` and `CUBE_FRAME_HOST` selects Remote, which currently
reports "not yet wired". `CUBE_REGISTER_MODE=dev` registers an app you started by
hand (instead of through systemd) — run it as the `cube-app` user on the cube.

## Metadata emission and packaging

The binary describes itself, like cubekit apps do. These flags run **before** any
backend is set up, so a host build can emit them on your machine:

```sh
go build -o myapp-host .
./myapp-host -cubego-emit-manifest   -o out/
./myapp-host -cubego-emit-schema     -o out/
./myapp-host -cubego-emit-unit-dropin -o out/   # only non-empty if the app needs the network
```

The manifest declares `[requires] cubego = "0.1"`, which **needs cubed ≥ 3.3.0**.

To build a `.deb`, copy the SDK's own `debian/` directory (it packages the gosnake
example) and adjust `APP`/`APPID` (must equal `AppInfo.Name`). Its `rules`:

1. builds for the host and runs the three emit flags into `debian/emit`;
2. cross-builds with `CGO_ENABLED=0 GOOS=linux GOARCH=arm64`, stamping the
   version from the Debian changelog via `-ldflags -X`;
3. installs the binary to `/usr/libexec/cube/apps/<id>`, `manifest.toml` and
   `schema.toml` to `/usr/share/cube/apps/<id>/`, and the network drop-in (if any)
   to `/usr/lib/systemd/system/cube-app@<id>.service.d/`.

The package is `cube-app-<id>`, `Architecture: any`, `Depends: cubed (>= 3.3.0)`.
`go` (≥ 1.25) must be on `PATH` at build time — Debian trixie's packaged Go is too
old. After installing, rescan and launch as usual:

```sh
sudo systemctl kill -s HUP cubed
cubectl launch <id>
```

See [Packaging & installing apps](packaging.md) for the conventions shared by all
SDKs.
