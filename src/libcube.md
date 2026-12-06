# libcube in a nutshell

`libcube` is the C++ framework every cube app links against. It gives you a drawing
surface for the six faces, runs the frame loop for you, and hides whether you are
rendering to real hardware or to a window on your laptop. If you wrote apps for the
old Cube 1.x `matrixserver`, this will feel familiar — the drawing API was kept
close on purpose. What changed is everything *underneath*: see
[Porting from Cube 1.x](reference/porting-to-cube-2.0.md) for the migration.

## Getting libcube

On an arm64 Debian trixie machine (the cube itself, or a Pi/VM you develop on) install the
released packages from the LED Cube apt repository — see
[Installing the cube system](installing.md) for the one-time repository setup:

```sh
sudo apt install libcube-dev        # pulls in libcube2
```

The packages are arm64-only. On x86-64 or macOS, build libcube from source
([github.com/bjoernh/libcube](https://github.com/bjoernh/libcube); CMake, SDL2 and
OpenGL) and use the SDL backend, which opens a 3D cube simulator window. libcube is
MIT-licensed.

libcube installs a pkg-config module named `cube`. In CMake:

```cmake
find_package(PkgConfig REQUIRED)
pkg_check_modules(CUBE REQUIRED IMPORTED_TARGET cube)
target_link_libraries(myapp PRIVATE PkgConfig::CUBE)
```

(or `pkg-config --cflags --libs cube` for other build systems). The quickest start
is the [app template](https://github.com/bjoernh/cube-app-cpp-template), a copy-me
CMake project with packaging already set up.

## The shape of an app

An app is a subclass of `cube::CubeApp` that overrides `loop()`, handed to
`cube::run()`:

```cpp
#include <cube/cube.h>

class MyApp : public cube::CubeApp {
public:
    MyApp() : cube::CubeApp("myapp", /*fps=*/40) {}

    void onStart() override { /* one-time setup */ }

    bool loop() override {
        clear();
        drawText(cube::ScreenNumber::front,
                 {cube::Font::centered, cube::Font::centered},
                 cube::Color::fromHSV(hue_, 1.0F, 1.0F), "hello");
        hue_ += 2.0F;
        return true;            // present this frame and keep running
    }

private:
    float hue_ = 0.0F;
};

int main() {
    MyApp app;
    return cube::run(app);      // blocking; returns a process exit code
}
```

Two things define an app:

- **The name** you pass to the constructor is load-bearing. It must match the app's
  `manifest.toml` and `schema.toml`, because that is how `cubed` finds the app's
  parameter schema and state. The second argument is the target frame rate (default
  40 fps).
- **`cube::run(app)` owns the loop.** You no longer write your own event pump or
  call a `render()` function — that was the Cube 1.x model. You return from `loop()`
  and the runtime presents the frame, paces it to your fps, and calls you again.

## Lifecycle hooks

Override what you need; all but `loop()` are optional:

| Hook | When it runs |
|---|---|
| `onStart()` | once, before the first `loop()` |
| `loop()` | every frame — **return `false` to request shutdown** |
| `onPause()` | the app lost focus (another app or the launcher took the screen) |
| `onResume()` | the app regained focus |
| `onStop()` | the process is shutting down |

These line up with the lifecycle that `cubed` drives — see
[App lifecycle](lifecycle.md).

## Drawing

`CubeApp` gives you the same two drawing idioms as before:

- **3D, across the whole cube volume:** `setPixel3D(x,y,z, color)`,
  `setPixelSmooth3D(...)` for anti-aliased sub-pixel positions, `drawLine3D(...)`,
  plus queries like `getPixel3D` / `isActivePixel3D`.
- **2D, on a single face:** `drawLine2D`, `drawCircle2D`, `drawRect2D`,
  `drawRectCentered2D`, `drawText`, and `drawBitmap1bpp`, each taking a
  `cube::ScreenNumber` (`front`, `back`, `left`, `right`, `top`, `bottom`).
- **Whole-buffer ops:** `clear()`, `fillAll(color)`, and `fade(factor)` to dim what
  is already there (useful for trails).

Colours are `cube::Color` (RGB888, saturating arithmetic, with `Color::fromHSV` and
`Color::black()` helpers). Geometry helpers such as `isOnSurface`, `getScreenNumber`,
`getEdgeNumber`, and `getPointOnScreen` map between cube coordinates and faces.

For 2D effects that should flow seamlessly around the four side faces,
`cube::Surface2D` (`cube/Surface2D.h`) gives you a flat canvas mapped onto the
cube (six separate faces, a ring with caps, or a polar ring).

Brightness is **not** an app concern — it is global and owned by the system, set via
[`cubectl brightness`](cubectl.md), the launcher or the companion app.

## What an app reaches for besides drawing

These are the other app-facing pieces, each with its own chapter or header:

| Need | Use | Chapter |
|---|---|---|
| Gamepad | `cube::Joystick` | [Handling input](input.md) |
| Tunable values | `app.params().getFloat(...)` etc. | [Parameters & presets](parameters.md) |
| IMU / orientation | `cube::Imu` | header `cube/Imu.h` |
| Microphone / speaker | `cube::Microphone`, `cube::Speaker` | header `cube/Audio.h` |
| FFT bands, beat detection | `cube::AudioAnalysis` | header `cube/AudioAnalysis.h` |
| MIDI input | `cube::Midi` | header `cube/Midi.h` |
| A layer drawn over the cube (e.g. your own menu), focus transitions | `cube::Overlay`, `cube::TransitionSpec` | header `cube/Overlay.h` |
| A start menu / player select | `cube::GameStartMenu` | header `cube/GameStartMenu.h` |

> **Porting note.** The start-menu helper is the class `cube::GameStartMenu`, *not*
> the free function `cube::players::selectMenu` that older spec drafts mention — the
> spec was updated to match the code. See the
> [deviation report](reference/deviation-report.md) item A1.

## Exit codes

`cube::run()` returns a process exit code, which `cubed` (and you, on the command
line) can act on:

| Code | Meaning |
|---|---|
| `0` | clean shutdown |
| `1` | control connection to `cubed` was lost |
| `2` | frame transport hit an unrecoverable error |
| `3` | an uncaught exception escaped your `loop()` / `onPause()` / `onResume()` (on the SDL backend also `onStart()`) |
| `4` | internal libcube bug |

Note that *setup-phase* errors (a misconfigured environment — see the next chapter)
are thrown as exceptions out of `cube::run()` before the loop starts, so wrap
`main()` accordingly if you want to report them nicely.
