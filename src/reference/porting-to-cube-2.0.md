# Porting Applications to Cube 2.0 (`libcube`)

This guide explains how to port an LED-Cube application from the Cube 1.x
framework (`matrixserver` + `libmatrixapplication`, base classes
`CubeApplication` / `MatrixApplication`) to **Cube 2.0**, where applications link
against **`libcube`** and subclass `cube::CubeApp`.

> **Writing a *new* app, or porting to Rust?** Prefer
> [cubekit](../cubekit.md), the Rust-native SDK — same cube, same `cubed`
> protocol, `cargo`-native ergonomics. This guide covers the C++ `libcube`
> path; the two are interchangeable on the wire.

Every application in LED_Cube-Example_Applications repository (`Snake`, `Breakout3D`, `Rainbow`,
`Genetic`, `MatrixRain`, `Picture`, `ImuTest`, `PixelFlow*`, …) has already been
ported. They are the worked reference: when in doubt, read the corresponding app
next to the relevant section below.

> Source-level the API is *partially preserved* (spec §4.3) — the drawing surface,
> geometry helpers, and lifecycle hooks look familiar — but the wire protocol,
> process model, and connection lifecycle are entirely new. Expect a mechanical
> port for the drawing code and a small set of structural changes around the app's
> entry point, configuration, and I/O.

> **Documentation is part of the port, not an afterthought.** A port is not
> complete until every doc in the repo describes Cube 2.0. Always update
> `AGENTS.md`, `CLAUDE.md`, `README.md`, and any other docs in the same change —
> remove all Cube 1.x references, and add Debian packaging + a deploy script
> (§8.4). See the checklist in §11.

---

## 1. The mental model shift

In Cube 1.x your app **owned the connection and the frame pump**: it constructed
a `CubeApplication("hostname")`, drew, then called `render()` to push each frame
to `matrixserver` over TCP.

In Cube 2.0 your app **owns only the pixels**. `cube::run(app)` owns the loop, the
handshake, the backend selection, the frame timing, and the lifecycle. You fill
the six face buffers inside `loop()`; the runtime packs and presents them.

```
Cube 1.x:  app  ──TCP frames+sensors+params──▶  matrixserver  ──▶ display
Cube 2.0:  app  ──present {buffer_id,seq}────▶  cubed  ──atomic commit──▶ DRM/KMS
           (pixels in shared memory; sensors & input come from elsewhere)
```

Consequences you will feel while porting:

- **No hostname in the constructor.** Where to render is decided at runtime from
  `$CUBE_BACKEND` / `$CUBE_HOST` / `$CUBE_FRAME_HOST` (see §9). The same binary
  runs sandboxed on the Pi, over the LAN from your Mac, or in a local SDL window.
- **No `render()` call.** Returning from `loop()` *is* the present. Return `true`
  to continue, `false` to request a clean shutdown.
- **One base class.** `CubeApplication` and `MatrixApplication` both become
  `cube::CubeApp`. 2D and 3D drawing live side by side on it.
- **Configuration is declarative.** Parameters and metadata move out of C++ into
  `schema.toml` and `manifest.toml` so `cubed` can validate and list your app
  without running it.
- **Sensors/input are decoupled from frames.** IMU is read directly from Linux
  IIO; joystick/buttons arrive as control-plane input events; audio/MIDI go
  through SDL2/ALSA. None of it travels on the rendering path anymore.
- **`setBrightness` is removed.** Brightness is a global system setting owned by
  `cubed` via the Linux backlight interface — apps can no longer set it.

---

## 2. The minimum viable port (entry point)

### 2.1 Base class and headers

```cpp
// Cube 1.x
#include <matrixapplication.h>
class MyApp : public CubeApplication { ... };     // or : public MatrixApplication

// Cube 2.0
#include <cube/cube.h>                              // umbrella header
class MyApp : public cube::CubeApp { ... };
```

`<cube/cube.h>` pulls in everything (`CubeApp`, `Color`, `Geometry`, `Screen`,
`Font`, `Params`, `Joystick`, `Imu`, `Audio`, `Midi`, `GameStartMenu`, `Run`).
You can include the narrower headers (`<cube/Color.h>`, etc.) if you prefer.

### 2.2 Constructor

The constructor signature changes: it takes an **app name** (which must match
`manifest.toml`/`schema.toml` and the systemd instance name) and an optional FPS.
The hostname argument is gone.

```cpp
// Cube 1.x
Snake::Snake() : CubeApplication(40, "192.0.2.10") { ... }

// Cube 2.0  — name first, fps second; no host
Snake::Snake() : cube::CubeApp("snake", 40) { ... }
```

> The name string is load-bearing: `cubed` uses it for `cube-app@<name>.service`,
> for the on-disk registry lookup, and for app-instance identity on the control
> plane (spec §5.2, §5.3). Keep it lowercase, matching the directory you install
> into. See the commit history note: an app whose registration name didn't match
> its install name failed to register.

### 2.3 `main()` and the run loop

There is no hand-written `while` loop and no `app.start()`/event pump. Hand the
app to `cube::run`, which blocks until shutdown and returns the process exit code.

```cpp
// Cube 2.0 — every ported app's main.cpp is essentially this
#include "myapp.h"
#include <cube/cube.h>

int main() {
    MyApp app;
    return cube::run(app);       // blocking; returns the exit code (see §10)
}
```

### 2.4 `loop()` — drop the `render()` call

```cpp
// Cube 1.x
bool loop() override {
    clear();
    // ... draw ...
    render();                    // push frame
    return true;
}

// Cube 2.0
bool loop() override {
    clear();
    // ... draw ...
    return true;                 // returning == present; false == shutdown
}
```

That is the whole minimum port for a non-interactive 3D effect. `ImuTest` is the
smallest real example — its entire `loop()` is three lines.

---

## 3. Lifecycle hooks

`cube::CubeApp` exposes virtual hooks driven by the runtime:

| Hook | When |
|---|---|
| `void onStart()` | once, before the first `loop()` |
| `bool loop()`    | once per frame; **must** be overridden |
| `void onPause()` / `void onResume()` | focus changes (composition/transitions) |
| `void onStop()`  | clean shutdown |

If you previously did setup work in the constructor that needs a live runtime
(rare — most constructor work is fine as-is), move it to `onStart()`. Pure data
setup (allocating game objects, seeding RNG, loading a high score) can stay in the
constructor, exactly as the ported `Snake` and `Rainbow` do.

FPS is set via the constructor or `setFps(int)` / `getFps()`. `pause` / `resume` /
`start` / `stop` semantics from 1.x are now owned by `cubed` and the runtime; you
observe them through the hooks rather than calling them.

---

## 4. Drawing API

### 4.1 Names and types

The drawing surface is intentionally close to 1.x. The main renames:

| Cube 1.x | Cube 2.0 |
|---|---|
| `Vector3i`, `Vector3f` | `cube::Vec3i`, `cube::Vec3f` |
| `Vector2i`, `Vector2f` | `cube::Vec2i`, `cube::Vec2f` |
| `Color` | `cube::Color` (RGB888, saturating arithmetic, `fromHSV`) |
| `ScreenNumber::front` … | `cube::ScreenNumber::front` … (same six faces + `anyScreen`) |
| `CharacterBitmaps::centered` | `cube::Font::centered` (also `cube::Font::right`) |
| `.cast<float>()` on a vector | construct/convert explicitly (`Vec3f{float(v.x), …}`) |

`Vec2`/`Vec3` are simple aggregates with `+ - *`, `+= -=`, `==`, and `operator[]`.
There is **no Eigen-style `.cast<>()`** — the ported apps add small local `toF()` /
`toI()` helpers (see `Snake/snake.cpp` top-of-file) where they need conversions.

### 4.2 3D drawing (former `CubeApplication`)

These are methods on `cube::CubeApp` and map almost 1:1:

```cpp
setPixel3D(Vec3i p, Color c, float intensity = 1.0F, bool add = false);
setPixel3D(int x, int y, int z, Color c, float intensity = 1.0F, bool add = false);
setPixelSmooth3D(Vec3f p, Color c);                  // anti-aliased
drawLine3D(Vec3i start, Vec3i end, Color c);
Color getPixel3D(Vec3i p) const;
bool  isActivePixel3D(Vec3i p) const;
fillAll(Color c);  clear();  fade(float factor);
```

Geometry helpers are now **static** members of `cube::CubeApp` (call as
`cube::CubeApp::getEdgeNumber(p)` or unqualified from inside a method):

```cpp
isOnSurface(Vec3i) / getScreenNumber(Vec3i)
isOnEdge(Vec3i)    / getEdgeNumber(Vec3i)
isOnCorner(Vec3i)  / getCornerNumber(Vec3i)
getRandomPointOnScreen(ScreenNumber)
getPointOnScreen(ScreenNumber, Vec2i) -> Vec3i      // (and Vec2f -> Vec3f)
```

The virtual-cube coordinate constants moved into `cube::` and were renamed for
clarity (`cube::VIRTUAL_CUBE_MAX_INDEX == 65`, `cube::CUBE_SIZE == 64`,
`cube::CUBE_MAX_INDEX == 63`, `cube::CUBE_CENTER == 32`, etc. — see
`include/cube/Geometry.h`). `Snake` keeps a `constexpr int kMax =
cube::VIRTUAL_CUBE_MAX_INDEX;` alias at the top of its translation unit.

### 4.3 2D drawing (former `MatrixApplication`)

There is **no `MatrixApplication`** and **no `screens[]` vector / `screen->` pointer
API**. Per-face 2D work is done either through the face-targeted draw helpers on
`CubeApp`:

```cpp
drawLine2D(ScreenNumber face, Vec2i a, Vec2i b, Color c);
drawCircle2D(ScreenNumber face, int x0, int y0, int r, Color c);
drawRect2D(ScreenNumber face, int x0, int y0, int x1, int y1, Color c,
           bool filled = false, Color fillColor = Color::black());
drawRectCentered2D(ScreenNumber face, int x0, int y0, int w, int h, Color c, …);
drawText(ScreenNumber face, Vec2i topLeft, Color c, std::string_view text);
drawBitmap1bpp(ScreenNumber face, Vec2i topLeft, Color c, const Bitmap1bpp&);
```

…or, for direct pixel access to a face buffer, through `screen(face)`:

```cpp
// Cube 1.x:  screens[i]->setPixel(x, y, r, g, b);
// Cube 2.0:
screen(cube::ScreenNumber::front).setPixel(x, y, cube::Color(r, g, b));
```

`Genetic` shows the per-face loop pattern:

```cpp
screen(static_cast<cube::ScreenNumber>(faceIdx)).setPixel(x, y, col);
```

`cube::Screen` (`include/cube/Screen.h`) is a 64×64 RGB888 buffer with
`setPixel` / `getPixel` / `clear` / `fill` / `fade` and `row(y)` accessors.
Out-of-range writes are silently dropped and reads return black — matching the
legacy clamp behaviour your draw code probably relies on.

### 4.4 Text and fonts

`CharacterBitmaps::centered` → `cube::Font::centered`. There is also
`cube::Font::right` for right-alignment. Both are layout sentinels you pass in the
`topLeft` of `drawText`:

```cpp
// centered on a face:
drawText(face, {cube::Font::centered, cube::Font::centered}, color, text);
// right-aligned at y=58 (Snake's score):
drawText(ScreenNumber::top, {cube::Font::right, 58}, color, std::to_string(score));
```

`cube::Font` also exposes `fontWidth()`, `fontHeight()`, `getStringWidth(sv)`, and
`getBitmapFromChar(c)` if you need manual layout. `Bitmap1bpp` is a
`std::vector<Vec2i>` of on-pixels, drawn via `drawBitmap1bpp`.

### 4.5 Color

`cube::Color` is RGB888 with saturating `+ - *`, `fromHSV(h,s,v)`, the named
constants (`black/white/red/green/blue`), and randomizers
(`random/randomRed/randomGreen/randomBlue`). RGB565 conversion for the wire is the
backend's job — you never see it. **`setBrightness` no longer exists** anywhere;
remove any calls (it was only ever used by the old MainMenu, not by apps).

---

## 5. Parameters (`schema.toml` + `params()`)

Cube 1.x apps that had tunables managed them ad hoc (or via `AnimationParams`).
Cube 2.0 makes parameters **declarative and runtime-tunable** via `cubectl set` /
presets / MIDI, with thread-safe atomic snapshots.

### 5.1 Declare them in `schema.toml`

Ship a `schema.toml` next to the app. Apps with no tunables ship a one-liner;
`Snake`'s is literally:

```toml
# Snake has no runtime-tunable parameters.
schema_version = 1
```

Apps with parameters declare one table per key (see `Rainbow/schema.toml`):

```toml
schema_version = 1

[params.colorMode]
key = "colorMode"
type = "int"          # bool | int | float | string | enum | color | vec2 | vec3
default = 0
min = 0
max = 5
group = "Colors"      # UI grouping (optional)

[params.colorChangeSpeed]
key = "colorChangeSpeed"
type = "float"
default = 1.0
min = 0.0
max = 2.0
step = 0.05
group = "Colors"
```

Optional per-param fields (spec §5.4): `step`, `unit`, `required`, `readonly`,
`shareable` (captured in presets), `enum.values`, and UI metadata `label` /
`description`. There is **no validation code in the app** — `cubed` validates
against this file offline.

### 5.2 Read them in `loop()`

Parameters arrive as a **read-only atomic snapshot**, refreshed at the top of each
`loop()`. Reads never lock and never tear; a value is constant for the whole frame:

```cpp
bool Rainbow::loop() override {
    int   colorMode  = params().getInt("colorMode");
    float speed      = params().getFloat("colorChangeSpeed");
    // ... render using these; they won't change mid-frame ...
}
```

`params()` returns a `const cube::Params&` with `getBool/getInt/getFloat/getString`
and a `seq()` counter. Reading a key not in the schema (or with the wrong type)
throws `cube::UnknownParamError` — that's a programming error, not a runtime
condition, so fix the key name rather than catching it.

Hard-coded constants in a 1.x app that you'd like a user to tune are exactly the
things to promote into `schema.toml`. Everything else can stay a plain member.

---

## 6. Sensors and input

All of these are decoupled from the frame path now. Construct the wrapper as a
member; the runtime binds it once `cube::run` starts. Before binding (and on
platforms where the device is absent, e.g. IMU on macOS), the accessors return
safe defaults rather than blocking or throwing.

### 6.1 Joystick / controller

`cube::Joystick` consumes control-plane input events (not raw evdev). Buttons are
`cube::Btn` (A/B/X/Y, shoulders, triggers, sticks, D-pad); axes are `cube::Axis`
(LeftX/LeftY/RightX/RightY, trigger analogs).

```cpp
cube::Joystick joystick_;                            // member

if (joystick_.isConnected()) {
    if (joystick_.justPressed(cube::Btn::A)) startGame();
    float steer = joystick_.axis(cube::Axis::LeftX);  // deadzone applied
}
```

Mapping from the old integer axis/button indices: the old `getAxis(0)` (left-stick
X) is `axis(cube::Axis::LeftX)` — see the cheat-sheet comment at the top of
`Snake/snake.cpp`. Edge detection (`justPressed` / `justReleased` / `isHeld`) is
built in; you no longer track previous-state booleans yourself (though `Snake`
still latches `lastAxis0` for analog→discrete turn detection).

> **Reserved keys.** Back / Home / Power are consumed by `cubed` and never reach
> your app. A global quit is the system's job now — you don't implement it.

### 6.2 Player-count start menu

The old blocking "HOW MANY PLAYERS?" menus don't fit a runtime-owned loop. Use
`cube::GameStartMenu`, ticked as a `loop()` mode (see `Snake` and `Breakout3D`):

```cpp
cube::GameStartMenu startMenu_{1, 8, /*aiAvailable=*/true};   // member

bool loop() override {
    if (startMenu_.active()) {
        startMenu_.tick(*this);                       // navigate + draw this frame
        if (!startMenu_.active()) {
            if (startMenu_.cancelled()) return false; // B backs out -> quit
            spawnPlayers(startMenu_.playerCount());
        }
        return true;
    }
    // ... gameplay ...
}
```

### 6.3 IMU

`cube::Imu` uses the latest [buffered IMU sample](../input.md#buffered-imu-samples)
when the sampler is running and uses Linux IIO sysfs reads on older setups.
The wrapper applies the mounting angles from
`[imu]` in `/etc/cube/system.toml` (see [IMU orientation](../input.md#imu-orientation)).

```cpp
cube::Imu imu_;                                       // member

auto a   = imu_.acceleration();   // Vec3f, orientation-corrected
auto hit = imu_.cubeAccIntersect(); // Vec3i, where "down" intersects the cube
if (!imu_.isAvailable()) { /* macOS / no sensor: returns zero vectors */ }
```

`ImuTest` is the canonical port (`setPixel3D(imu_.cubeAccIntersect(), green)`).
`Rainbow` reads `acceleration()` per frame and compares successive samples.

> Take a fresh IMU read **each frame**, inside `loop()`. The commit history
> records a fix ("Fix IMU per-frame snapshot in PixelFlow and PixelFlow2") for
> apps that cached a stale reading.

### 6.4 Audio

Use `cube::Microphone` (SDL2 capture; RMS `volume()` + Goertzel `frequencies()`)
and `cube::Speaker` (`play(pcm, rate)` / `playFile(wav)` / `stop()`), from
`<cube/Audio.h>`. Replace any direct ALSA `snd_pcm_*` calls — note `Breakout3D`'s
`aplay.cpp` has its old ALSA path commented out; that is the code to replace with
`cube::Speaker` when wiring sound back up. On the Pi, ALSA backs SDL
(`SDL_AUDIODRIVER=alsa` is set by the app systemd unit); on macOS it's CoreAudio.

### 6.5 MIDI

`cube::Midi` (`poll(Event&)`) is available for direct in-app MIDI, but the
idiomatic 2.0 path is to **not** handle MIDI in the app at all: expose tunables as
parameters (§5) and let `cube-midi-bridge` translate MIDI into `cubectl set` /
`preset.load`. Prefer parameters unless you have a reason to read MIDI directly.

---

## 7. Persistence (high scores, saved state)

Apps run as the `cube-app` user under tight systemd sandboxing. Write persistent
state under your app's state directory, which systemd provisions:

```
/var/lib/cube/apps/<name>/         # read-write, persisted (StateDirectory)
/run/cube/apps/<name>/             # scratch tmpfs, not promised to persist
```

`Snake` and `Breakout3D` write their high score to
`/var/lib/cube/apps/<name>/highscore.txt`, creating parent directories
defensively:

```cpp
#define DEFAULTHIGHSCOREFILE "/var/lib/cube/apps/snake/highscore.txt"
std::filesystem::create_directories(std::filesystem::path(f).parent_path());
```

Replace any old `/home/pi/...` or working-directory-relative paths. Do **not**
write into `/etc/cube` (read-only) or expect a home directory (`ProtectHome=yes`).
For larger structured config, presets (§5, written by `cubed` into the same state
dir) are the supported mechanism.

---

## 8. Build system (`CMakeLists.txt`, `manifest.toml`)

### 8.1 Per-app `CMakeLists.txt`

Drop `find_package(matrixapplication)` and Boost/Imlib plumbing; find `libcube`
via `pkg-config` (it installs a `cube.pc`). Every ported app uses this shape
(`Snake/CMakeLists.txt`, `Rainbow/CMakeLists.txt`):

```cmake
cmake_minimum_required(VERSION 3.20)
project(Snake CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(PkgConfig REQUIRED)
pkg_check_modules(CUBE REQUIRED IMPORTED_TARGET cube)

add_executable(snake main.cpp snake.cpp)
target_link_libraries(snake PRIVATE PkgConfig::CUBE)

# Install to the locations cubed expects:
install(TARGETS snake DESTINATION libexec/cube/apps)
install(FILES schema.toml manifest.toml DESTINATION share/cube/apps/snake)
```

Key points:
- **C++20** is required (the API uses `std::string_view`, `std::span`, etc.).
- Binaries install to `libexec/cube/apps/` → `/usr/libexec/cube/apps/<name>`
  (the `ExecStart=` of `cube-app@.service`). The old `/home/pi/APPS` is gone.
- Config installs to `share/cube/apps/<name>/` → `/usr/share/cube/apps/<name>/`,
  where `cubed` reads `manifest.toml` / `schema.toml` / `presets/`.
- If `cube.pc` is in a non-standard prefix, point pkg-config at it:
  `PKG_CONFIG_PATH=<prefix>/lib/pkgconfig cmake -S . -B build`.

### 8.2 `manifest.toml`

New file, required. `cubed` reads it at startup to list the app without launching
it (`cubectl ls`). Minimal form (`Snake/manifest.toml`):

```toml
[app]
name = "snake"            # MUST match the constructor name and install dir
display_name = "Snake"
version = "2.0.0"
category = "game"         # game | visualizer | …
```

Optional `[requires]` block declares `libcube` version, `inputs` (e.g.
`["joystick"]`), and `sensors` (spec §7.2).

### 8.3 Adding the app to the repo build

Add `add_subdirectory(YourApp)` to the top-level `CMakeLists.txt` (the platform
auto-detection of the old build is gone — `vkms` makes every app buildable
everywhere).

### 8.4 Debian packaging and the deploy script

Ship the app the same way the rest of the system does: a `debian/` directory plus
a `scripts/build-deb.sh` that builds the `.deb` in the shared Debian-trixie
container and optionally deploys it to the cube. Copy the conventions from
`libcube/` and `LED_Cube-Example_Applications/`:

- **`debian/control`** — `Source:` the repo, one binary package named
  `cube-app-<name>` (`Architecture: any`, `Section: games`). `Build-Depends`
  must list `libcube-dev (>= 2.0.0)` plus any app-specific dev packages
  (`libeigen3-dev`, `libsdl2-dev`, …). `Depends: ${shlibs:Depends}, ${misc:Depends}`
  picks up the `libcube2` runtime automatically.
- **`debian/rules`** — `dh $@ --buildsystem=cmake+ninja`; the CMake `install()`
  rules from §8.1 already place the binary in `/usr/libexec/cube/apps/<name>` and
  the config in `/usr/share/cube/apps/<name>/`, so no `*.install` file is needed.
- **`debian/changelog`**, **`debian/copyright`**, **`debian/source/format`**
  (`3.0 (native)`) — mirror the libcube files.
- **`scripts/build-deb.sh`** — mirror `libcube/scripts/build-deb.sh`: build the
  toolchain image from `../docker`, `dpkg -i` the prebuilt `libcube2` +
  `libcube-dev` `.deb`s from `../libcube/dist/<arch>/`, run `dpkg-buildpackage`,
  and on `--deploy` `scp` + `dpkg -i` to `$CUBE_HOST` (default arm64). Install any
  build-deps the shared image lacks inside the container run step.

```bash
./scripts/build-deb.sh                  # build arm64 (the cube device)
./scripts/build-deb.sh amd64            # fast local sanity build
./scripts/build-deb.sh arm64 --deploy   # build + scp + dpkg -i on the cube
```

After deploying, the app must be relaunched (`cubectl stop <name>; cubectl launch
<name>`) to pick up the new binary.

---

## 9. Running and the dev workflow

`libcube` picks its backend at runtime from environment variables (no code
change, no recompile):

| `$CUBE_BACKEND` | `$CUBE_HOST` | `$CUBE_FRAME_HOST` | Backend | Use |
|---|---|---|---|---|
| unset / `sdl` | — | — | **SDL window** | Desktop dev; 384×64 face strip in a window |
| `local` | `/run/cube/ctl` (default) | — | **Local** (SCM_RIGHTS) | On the Pi, under systemd |
| `remote` | forwarded admin socket | `ip:port` | **Remote** (UDP frames) | Mac/Linux dev rendering to a real cube |

**Desktop / simulator (default):** just run the binary. No daemon needed; the SDL
backend seeds parameter defaults from `schema.toml`.

```bash
./snake                     # opens a local SDL window
SDL_VIDEODRIVER=dummy ./snake   # headless smoke test (used in CI)
```

**Remote rendering from a Mac (spec §9):**

```bash
# 1. Forward the Pi's admin (control) socket to a local path:
ssh -L /tmp/cube-admin.sock:/run/cube/admin cube.local
# 2. Point libcube at it; frames go straight to the Pi over UDP:
export CUBE_BACKEND=remote
export CUBE_HOST=/tmp/cube-admin.sock
export CUBE_FRAME_HOST=cube.local:2017
./snake
```

(The UDP frame port is not tunnelled by `ssh -L`; the Pi must have its LAN UDP
listener enabled — `remote_render.bind` in `/etc/cube/system.toml`.)

**On the Pi (production):** you don't launch the binary directly. Install it,
then drive it through the daemon:

```bash
cubectl ls
cubectl launch snake
cubectl set snake colorMode 3       # if it has params
cubectl stop snake
```

`cubed` starts it as `cube-app@snake.service` under the sandboxed `cube-app` user.

---

## 10. Exit codes

`cube::run()` returns a process exit code that integrates with systemd
(`include/cube/Run.h`):

| Code | Meaning |
|---|---|
| `0` | Clean shutdown (`loop()` returned false, or stopped by supervisor / Back) |
| `1` | Control connection to `cubed` lost |
| `2` | Frame transport (UDP) unrecoverable error — remote path |
| `3` | Uncaught exception in your `loop`/`onStart`/lifecycle code |
| `4` | Internal `libcube` bug |

You normally don't deal with these directly; just `return false` from `loop()` for
a clean exit and let exceptions in setup (`cube::ConfigError`,
`cube::SchemaParseError`, `cube::HandshakeFailedError`, etc. from
`<cube/Errors.h>`) propagate.

---

## 11. Porting checklist

For each app:

- [ ] `#include <matrixapplication.h>` → `#include <cube/cube.h>`
- [ ] Base class `CubeApplication` / `MatrixApplication` → `cube::CubeApp`
- [ ] Constructor `(fps, "host")` → `("appname", fps)`; remove the hostname
- [ ] Remove the `render()` call from `loop()`; rely on the return value
- [ ] `main()` → `MyApp app; return cube::run(app);`
- [ ] Types: `Vector3i/2i/3f/2f` → `cube::Vec3i/2i/3f/2f`; add `toF`/`toI` helpers
      instead of `.cast<>()`
- [ ] `Color` → `cube::Color`; `ScreenNumber::x` → `cube::ScreenNumber::x`
- [ ] `CharacterBitmaps::centered` → `cube::Font::centered`
- [ ] 2D apps: `screens[i]->setPixel(...)` → `screen(face).setPixel(...)`
- [ ] Remove every `setBrightness(...)` call
- [ ] Geometry helpers called as `cube::CubeApp::...` (they're static)
- [ ] Promote user-tunable constants into `schema.toml`; read via `params()`
- [ ] Joystick: integer axes/buttons → `cube::Axis` / `cube::Btn`; use
      `justPressed/justReleased/isHeld`; remove any global-quit handling
- [ ] Blocking menus → `cube::GameStartMenu` ticked from `loop()`
- [ ] IMU: `Mpu6050` → `cube::Imu`; read fresh each frame; no orientation code in the app
- [ ] Audio: ALSA `snd_pcm_*` → `cube::Speaker` / `cube::Microphone`
- [ ] Persistence paths → `/var/lib/cube/apps/<name>/`; create dirs defensively
- [ ] `CMakeLists.txt`: `pkg_check_modules(CUBE REQUIRED IMPORTED_TARGET cube)`;
      install to `libexec/cube/apps` and `share/cube/apps/<name>`
- [ ] Add `manifest.toml` (and `schema.toml`, even if just `schema_version = 1`)
- [ ] Add `add_subdirectory(YourApp)` to the top-level `CMakeLists.txt`
- [ ] Add Debian packaging (`debian/`) and a `scripts/build-deb.sh` deploy script
      (§8.4)
- [ ] Smoke test headless: `SDL_VIDEODRIVER=dummy ./yourapp`
- [ ] **Update the docs to match the port** — this is not optional. At minimum,
      rewrite `AGENTS.md`, `CLAUDE.md`, and `README.md` so nothing still
      describes the Cube 1.x framework (no `matrixserver` / `libmatrixapplication`
      / `CubeApplication` / `render()` / hostname / `Mpu6050` / stdin-keyboard
      references). Update build/run instructions to the `cmake` + `cubectl` +
      `build-deb.sh` workflow, the parameter table to mirror `schema.toml`, and
      the file map to the new layout. Keep `AGENTS.md` and `CLAUDE.md` identical
      (and any other agent-instruction or `docs/` files in the repo) — search the
      repo for stale framework terms before you finish.

---

## 12. Reference apps by feature

When porting, copy the closest already-ported app:

| Need | Look at |
|---|---|
| Minimal 3D effect | `ImuTest`, `Blackout3D` |
| 3D game with players, AI, start menu, high score | `Snake`, `Breakout3D` |
| Runtime parameters (`schema.toml` + `params()`) | `Rainbow`, `MatrixRain`, `PixelFlow3` |
| 2D per-face drawing via `screen(face)` | `Genetic`, `MatrixRain` |
| IMU usage | `ImuTest`, `Rainbow`, `PixelFlow`, `PixelFlow2` |
| Image loading / display | `Picture` |
| Audio hooks | `Breakout3D` (`aplay.*`) |

The authoritative API is in `libcube/include/cube/`; the authoritative system
behaviour is the *Cube 2.0 — System Design Specification* (`redesign-docs/`),
especially §4.3 (`libcube`), §5.1 (display model), §5.4 (parameters), §5.7
(sensors/input), and §9 (macOS dev workflow).
