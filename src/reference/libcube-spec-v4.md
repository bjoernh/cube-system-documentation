# Cube 2.0 — `libcube` Specification

**Status:** Final v4
**Author:** Bjoern Hauffe
**Date:** 2026-05-28
**Companion to:** `Cube 2.0 — System Design Specification-v5.md` (referred to below as *SYS*)
**Scope:** The userspace rendering / sensor / control library that applications link against, plus the contract between `libcube` and `cubed`. The kernel driver, `cubed`'s internals, packaging, and the launcher are out of scope here and live in their own documents.

This document is the source of truth for **the application-facing C++ API** and for **how `libcube` implements the local SCM_RIGHTS path, the remote UDP path, and the macOS SDL2 path** that SYS §4.3, §5.1, §5.7.1, and §6.2 describe at the system level.

---

## 1. Goals and non-goals

**Goals.**

1. Replace `libmatrixapplication` with a library that speaks `cubed`'s control protocol and submits frames through the three transports SYS §6 defines.
2. Preserve the **shape** of the legacy API surface enough that the existing example apps (Snake, Breakout3D, Rainbow, PixelFlow{,2,3}, MatrixRain, Blackout3D, Genetic) port with mechanical edits (rename of base class, joystick rebinding to evdev names, no `setBrightness`, schema moved out of code).
3. Hide every transport detail behind one C++ surface so the same app binary runs unchanged across:
   - Pi (system service, `/run/cube/ctl` + SCM_RIGHTS, real hardware DRM driver under `cubed`),
   - Mac driving Pi (admin socket via SSH forward + UDP frames to `cubed:2017`),
   - Mac alone (SDL2 window, no `cubed`).
4. Be a *thin* library — opinions on threading, color, coordinates, and parameter access; **no** opinions on game architecture beyond a small `cube::players::selectMenu` helper.

**Non-goals.**

- Wire-protocol compatibility with Cube 1.x. (`libmatrixapplication`'s protobuf surface is gone entirely.)
- Source-level drop-in compatibility. Apps need a one-time port (estimated <1 hour per app, mostly find-and-replace).
- A scene graph, asset pipeline, or game-engine framework. Apps still write their own logic inside `loop()`.
- Multi-controller support inside libcube before `cubed` itself supports it (§5.7.1 of SYS says one controller in v1).
- Bridging the MIDI mapper daemon (`cube-midi-bridge`). That daemon is separate and only emits `cubectl set` calls; `libcube`'s `cube::Midi` wrapper is for apps that want raw MIDI events.

---

## 2. Decisions captured from design dialogue

The shape of the library is fixed by the following decisions (all confirmed with the user):

| # | Decision | Implication |
|---|---|---|
| D1 | **Parameter schema is hand-written `schema.toml`** shipped at `/usr/share/cube/apps/<app>/schema.toml`. No `registerFloat/Int/Bool/Enum` runtime API. | Apps call only `params.getFloat("speed")` etc. Validation is `cubed`'s job per SYS §5.4. Mismatched key at runtime → `cube::UnknownParamError`. |
| D2 | **New base class name `cube::CubeApp`** under namespace `cube`. Legacy `MatrixApplication` / `CubeApplication` names are dropped. | One-line rename in every ported app. No `MatrixApplication`-only public class; per-face 2D operations live as methods on `CubeApp`. |
| D3 | **Joystick API is evdev-named** with strongly-typed `cube::Btn` / `cube::Axis` enums. One physical pad in v1. | Multi-player no longer means "more pads"; games call `cube::players::selectMenu(min, max)` to ask the user. Legacy integer indices are gone. |
| D4 | **Backend chosen by `$CUBE_BACKEND` (explicit) or by the shape of `$CUBE_HOST` / `$CUBE_FRAME_HOST` (heuristic).** `$CUBE_HOST` always controls the control-socket path within a given backend. | Pi systemd unit sets `CUBE_BACKEND=local`; Mac dev sets `CUBE_BACKEND=remote`; absence of all three → SDL2 window mode. |
| D5 | **Sensor wrappers in libcube**: `Imu`, `Microphone`, `Speaker`, `Midi`. | Apps don't open `/dev/iio:*`, ALSA, or RtMidi directly except as a deliberate escape hatch. Mac dev gets null IMU + CoreAudio + CoreMIDI for free. |
| D6 | **Coordinate space stays VIRTUALCUBESIZE = 66** (surface voxels at 0 and 65, interior 1..64 is non-rendering scaffolding). | Direct port for the existing 3D code in Snake / Rainbow / PixelFlow / Breakout3D. |
| D7 | **Color is RGB888 internally** in app-visible `Screen` buffers; RGB565 conversion happens once per frame when packing into the shared-memory output buffer. | Color arithmetic stays precise. Pack cost ≈ 2.8 MiB/s @ 60 fps, negligible. |
| D8 | **Face strip order is fixed: front \| right \| back \| left \| top \| bottom** in horizontal columns of the 384×64 RGB565 framebuffer. | This is the canonical layout shared with `cubed` and the kernel driver. The kernel driver maps strip → FPGA wiring internally. |
| D9 | **App entry point is `cube::run(app)`** which blocks until `cubed` requests stop. Two internal threads on Local/Remote (render + I/O); on `SdlBackend`, the calling thread *is* the render loop because macOS requires SDL video on the main thread. | Apps replace legacy `app.start(); while(1) sleep(2);` with `cube::run(app);`. |
| D10 | **`videoLatency()` is always measured**, `cubectl status` publishing is opt-in via `cube::publishStats(true)`. | Audio-sync apps just read it; quiet apps don't spam `client.stats`. |
| D11 | **Focus loss is pause, not stop.** `onPause()` fires when focus is lost; `onResume()` fires when it returns; `onStop()` only on process termination. Idle blanking (SYS §5.12) only ever fires while the launcher is focused, so app code never observes a blanked-while-focused state. `power.state` events are forwarded to apps for observation but do not flip libcube's paused state. | The process survives focus changes. Apps keep their state across `cubectl launch <other-app>` round-trips if cubed re-focuses them later (today: it doesn't, but the API leaves the door open). |
| D12 | **Two-tier error model.** Setup-phase failures — env-vars, backend connect, schema fetch, initial snapshots, and the app's own `onStart()` — throw out of `cube::run` to the caller's `main()`. `onStop()` is not invoked for setup failures. After `onStart()` returns, *every* exception — including `UnknownParamError` from app code — is caught uniformly, drained through `onStop()`, and converted to a non-zero exit code. No exception escapes a worker thread. | App `main()` is `return cube::run(app);` for the common case; setup errors get a meaningful message instead of `std::terminate`, runtime errors get a consistent exit code regardless of where they originated. |
| D13 | **Schema is owned by `cubed`, not by the app process.** libcube fetches schema via `describe` / a `cubed`-written cache after `register`. In SdlBackend (no cubed), libcube falls back to a local `schema.toml` lookup. | Remote-dev workflow: edit `schema.toml` on the Pi (where `cubed` runs); Mac libcube reads it back over the control plane. No two-copy drift. |

---

## 3. Public API surface

All public types live in namespace `cube`. Internal types live in `cube::detail`. Headers:

```
#include <cube/CubeApp.h>     // base class, run(), shutdown signals
#include <cube/Color.h>       // RGB888 Color with HSV / blending helpers
#include <cube/Screen.h>      // per-face 64x64 buffer (rarely accessed directly)
#include <cube/Geometry.h>    // ScreenNumber/EdgeNumber/CornerNumber enums, Vec types
#include <cube/Joystick.h>    // evdev-named pad wrapper
#include <cube/Imu.h>         // IIO-backed accelerometer/gyro
#include <cube/Audio.h>       // Microphone + Speaker (SDL2)
#include <cube/Midi.h>        // RtMidi-backed event source
#include <cube/Params.h>      // schema.toml-backed read-only snapshot view
#include <cube/Players.h>     // selectMenu helper
#include <cube/Font.h>        // 6px font + drawText helpers
```

Apps include `<cube/cube.h>` (umbrella) for the common cases.

### 3.1 `cube::CubeApp`

```cpp
namespace cube {

class CubeApp {
public:
    explicit CubeApp(std::string appName, int fps = 40);
    virtual ~CubeApp() = default;

    // The render hook the app overrides. Return false to request shutdown,
    // true to keep going. Called once per frame, on the render thread, with
    // an atomic parameter snapshot already in scope.
    virtual bool loop() = 0;

    // Called once after construction but before the first loop(). Optional;
    // override to register input handlers or load assets that need the
    // control plane already up. Sensor wrappers are safe to construct here.
    virtual void onStart() {}

    // Called when the app loses focus (cubed focused a different app
    // — typically a `cubectl launch <other>` or `stop`). The process
    // is still alive; loop() will not be invoked until onResume()
    // fires. Used for pausing internal state (e.g. silencing the
    // Speaker, freezing physics integrators).
    //
    // Not triggered by display blanking — SYS §5.12 only blanks while
    // the launcher is focused, so a foreground app never observes a
    // blanked-while-focused state.
    virtual void onPause() {}

    // Called when focus returns to the app. The next loop() invocation
    // follows immediately. Input snapshot has already been refreshed with
    // input.snapshot from cubed; param snapshot is current.
    virtual void onResume() {}

    // Called exactly once, immediately before cube::run returns, regardless
    // of how shutdown was reached (loop() returned false, cubed sent
    // app.stop, control connection EOF, SIGTERM). Use for final state
    // flushing the app wants done before exit. Bounded to a few hundred
    // milliseconds — systemd's TimeoutStopSec=1 puts a hard ceiling above.
    virtual void onStop() {}

    // ── Drawing — 3D (voxel-space, 0..VIRTUALCUBEMAXINDEX = 65) ────────
    void setPixel3D(int x, int y, int z, Color c,
                    float intensity = 1.0f, bool add = false);
    void setPixel3D(Vec3i p, Color c, float intensity = 1.0f, bool add = false);
    void setPixelSmooth3D(float x, float y, float z, Color c);
    void setPixelSmooth3D(Vec3f p, Color c);
    Color getPixel3D(Vec3i p) const;
    Color getPixel3D(int x, int y, int z) const;
    bool isActivePixel3D(Vec3i p) const;

    void drawLine3D(Vec3i a, Vec3i b, Color c);
    void drawLine3D(int x1,int y1,int z1, int x2,int y2,int z2, Color c);

    // ── Drawing — 2D per face ──────────────────────────────────────────
    void drawLine2D  (ScreenNumber face, Vec2i a, Vec2i b, Color c);
    void drawCircle2D(ScreenNumber face, int x0, int y0, int r, Color c);
    void drawRect2D  (ScreenNumber face, int x0, int y0, int x1, int y1,
                      Color c, bool filled = false,
                      Color fillColor = Color::black());
    void drawRectCentered2D(ScreenNumber face, int x0, int y0, int w, int h,
                            Color c, bool filled = false,
                            Color fillColor = Color::black());
    void drawText    (ScreenNumber face, Vec2i topLeft, Color c,
                      std::string_view text);
    void drawBitmap1bpp(ScreenNumber face, Vec2i topLeft, Color c,
                        Bitmap1bpp bitmap);

    // ── Buffer ops ─────────────────────────────────────────────────────
    void fillAll(Color c);
    void clear();
    void fade(float factor);  // multiply every pixel by factor in [0,1]

    // ── Geometry helpers (preserved from legacy CubeApplication) ───────
    bool         isOnSurface (Vec3i p) const;
    ScreenNumber getScreenNumber(Vec3i p) const;
    bool         isOnEdge    (Vec3i p) const;
    EdgeNumber   getEdgeNumber(Vec3i p) const;
    bool         isOnCorner  (Vec3i p) const;
    CornerNumber getCornerNumber(Vec3i p) const;
    Vec3i        getRandomPointOnScreen(ScreenNumber face);
    Vec3i        getPointOnScreen(ScreenNumber face, Vec2i facePoint) const;
    Vec3f        getPointOnScreen(ScreenNumber face, Vec2f facePoint) const;

    // ── Run-time state ─────────────────────────────────────────────────
    int   getFps() const;
    void  setFps(int fps);           // 1..200, clamped
    float getLoad() const;            // 0..1, fraction of the frame budget used
    std::string name() const;         // appName passed to constructor

    // Audio/video sync.
    struct VideoLatency {
        std::chrono::microseconds mean, p95, min, max;
        uint32_t window_frames;
    };
    VideoLatency videoLatency() const;

    // Param access (read-only snapshot, refreshed at the top of every loop()).
    const Params& params() const;

    // System power state forwarded from cubed (SYS §5.12). Updated by
    // the I/O thread as power.state events arrive. Per SYS, blanking
    // only fires while the launcher is focused, so a regular foreground
    // app always observes `active` for its own session — the accessor is
    // exposed so future system-aware apps (overlays, ambient effects)
    // can react to global blank/unblank.
    enum class PowerState { active, blanked };
    PowerState powerState() const;

protected:
    // Direct face access for apps that need it (e.g. blitting an image).
    // Modifying the underlying RGB888 buffer is allowed; the next render()
    // pass will pack it into RGB565 and submit.
    Screen& screen(ScreenNumber face);
    const Screen& screen(ScreenNumber face) const;

private:
    /* implementation owned via PIMPL — sees Frontend, Backend, ControlPlane */
    std::unique_ptr<detail::AppImpl> impl_;
};

// Entry point. Blocks until the app's loop() returns false or cubed
// asks for stop.
//
// Two-tier error model:
//
//   * Setup-phase exceptions propagate out of run() so the app's
//     main() can catch and surface them. The setup phase covers:
//       - env-var resolution and backend selection,
//       - backend.connect() (hello / register / buffer.register / UDP
//         handshake / SDL_Init),
//       - schema fetch and initial param/input snapshot,
//       - the app's own onStart() override.
//     The render loop has not yet started. onStop() is NOT called for
//     setup-phase failures because onStart() may not have run yet.
//
//   * Once onStart() returns cleanly, run() catches every
//     std::exception thrown from loop() / onPause() / onResume() / the
//     I/O thread / the backend. The flow on a caught exception is:
//       1. log the exception (`what()` + type) to the journal,
//       2. invoke onStop() (best effort; further exceptions are
//          swallowed and logged),
//       3. tear down the backend and threads,
//       4. return the matching non-zero exit code.
//     Even UnknownParamError thrown from inside the app's loop() is
//     caught — apps that want to crash the process loudly do so by
//     catching it themselves and calling std::abort(), but the
//     library's default behaviour is uniform across backends.
//
// Return values:
//   0  — clean shutdown (loop() returned false, or cubed stop)
//   1  — control connection lost mid-flight (ConnectionLostError)
//   2  — frame transport unrecoverable error (FrameTransportLostError;
//        see §5.2 for the soft/hard ack-timeout distinction on remote)
//   3  — uncaught app-code exception in loop() / onPause / onResume
//        (UnknownParamError, std::bad_alloc, etc.)
//   4  — internal libcube bug (caught std::exception not classified
//        above; details in the journal)
int run(CubeApp& app);

// Opt-in: ask libcube to emit periodic client.stats with videoLatency so it
// surfaces in `cubectl status`. Default off.
void publishStats(bool enabled);

} // namespace cube
```

**Notes on the surface.**

- The legacy `render()` no-op is removed. Frames are submitted automatically once `loop()` returns.
- `setBrightness` and `getBrightness` are removed (SYS §4.3, §5.10).
- `pause()` / `resume()` at the legacy app surface (cooperative pause from the protobuf channel) are gone. Focus changes are now driven by `cubed`: when the app loses focus, libcube invokes `onPause()`, stops calling `loop()`, and releases any in-flight buffers with `reason: "focus_lost"`. When focus returns, `onResume()` fires and the render loop resumes. The process keeps running across focus changes; only `onStop()` indicates termination.
- `start()` / `stop()` are removed; `cube::run(app)` replaces them.
- No `serverUri` constructor argument; transport is env-driven (§5 below).

### 3.2 `cube::Color`

Behaviorally identical to legacy `Color`, kept RGB888 internally. Operators `+`, `-`, `*`, `==`, `!=`, factory statics `black/white/red/green/blue/random*`, `fromHSV(h,s,v)`. Header-only-friendly. Conversion to the wire-format RGB565 happens inside the frontend's pack step, not in user code.

### 3.3 `cube::Screen`

A 64×64 RGB888 buffer with the familiar `getPixel/setPixel/clear/fill/fade` API. Apps rarely interact with it directly; the per-face draw helpers on `CubeApp` are usually enough. Direct access is supported for image blits and effects that prefer to work in the strip.

### 3.4 `cube::Geometry` (replaces Eigen surface)

```cpp
namespace cube {

using Vec2i = std::array<int, 2>;    // or a small POD with [0]/[1] accessors
using Vec2f = std::array<float, 2>;
using Vec3i = std::array<int, 3>;
using Vec3f = std::array<float, 3>;

// Face-local (per-screen) coordinates. A face is 64×64, indexed [0..63].
inline constexpr int CUBE_SIZE             = 64;
inline constexpr int CUBE_MAX_INDEX        = 63;
inline constexpr int CUBE_CENTER           = 32;

// Virtual cube coordinates used by setPixel3D / drawLine3D / etc.
// Valid range on every axis is [0..65] (inclusive), giving 66 positions.
// Surface voxels — the ones that actually light up — are those where at
// least one axis is at VIRTUAL_SURFACE_LOW (0) or VIRTUAL_SURFACE_HIGH (65).
// Interior voxels (all three axes in [1..64]) are scaffolding for app
// logic only; they produce no pixels.
inline constexpr int VIRTUAL_CUBE_SIZE     = 66;
inline constexpr int VIRTUAL_CUBE_MIN_INDEX = 0;   // first valid coord
inline constexpr int VIRTUAL_CUBE_MAX_INDEX = 65;  // last valid coord
inline constexpr int VIRTUAL_CUBE_CENTER   = 33;
inline constexpr int VIRTUAL_SURFACE_LOW   = 0;    // surface plane "near" each axis
inline constexpr int VIRTUAL_SURFACE_HIGH  = 65;   // surface plane "far"  each axis
inline constexpr int VIRTUAL_INTERIOR_MIN  = 1;    // non-rendering interior range
inline constexpr int VIRTUAL_INTERIOR_MAX  = 64;

enum class ScreenNumber {
    front = 0, right = 1, back = 2, left = 3, top = 4, bottom = 5,
    anyScreen  // sentinel; see below
};

enum class EdgeNumber {
    frontRight, rightBack, backLeft, leftFront,
    topFront, topRight, topBack, topLeft,
    bottomFront, bottomRight, bottomBack, bottomLeft,
    anyEdge
};

enum class CornerNumber {
    frontRightTop, rightBackTop, backLeftTop, leftFrontTop,
    frontRightBottom, rightBackBottom, backLeftBottom, leftFrontBottom,
    anyCorner
};

} // namespace cube
```

**`anyScreen` semantics.** `anyScreen` is a sentinel returned by `getScreenNumber` for interior points (no face matched). It is accepted as an *input* by exactly one method: `getRandomPointOnScreen(anyScreen)` interprets it as "pick a random face." All other `ScreenNumber`-accepting methods (`drawText`, `drawLine2D`, `drawCircle2D`, `drawRect2D`, `getPointOnScreen`) treat `anyScreen` as a no-op and return early without drawing. Calling `drawLine2D(anyScreen, …)` is therefore legal but does nothing — useful when an app computes a face dynamically and may not get a real one. `anyEdge` and `anyCorner` follow the same pattern (return values only, never inputs that do useful work).

> **Eigen note.** The legacy code uses `Eigen::Vector3i / Vector3f / Vector2i / Vector2f`. Eigen is a heavy dependency for the very small subset apps actually use (component arithmetic and comparison). The plan is to ship `cube::Vec*` as a thin POD type with the same operator surface used by Snake/Breakout (`a + b`, `a - b`, `a * scalar`, `a[0]/[1]/[2]`, `a.cast<float>()` analog). Apps that genuinely need Eigen include it themselves — `cube::Vec3f` exposes implicit conversion to/from an Eigen vector if Eigen is on the include path. This keeps libcube lean while not breaking apps that already lean on Eigen.

### 3.5 `cube::Params`

Read-only view of the atomic parameter snapshot the render thread holds for the current frame.

```cpp
class Params {
public:
    bool         getBool  (std::string_view key) const;  // throws UnknownParamError
    int          getInt   (std::string_view key) const;
    float        getFloat (std::string_view key) const;
    std::string  getString(std::string_view key) const;
    // (color, vec2, vec3 if/when schema.toml grows them — see SYS §5.4)

    uint64_t seq() const;  // monotonic per-app sequence number; bumps on every set/preset.load
};
```

There is **no** `set*` on the app side. Parameters are mutated by `cubed` (in response to `cubectl set` / `preset.load` / MIDI bridge / param.changed events) and the new snapshot is published atomically before the next `loop()` invocation. The app reads, never writes.

The snapshot is refreshed exactly once per frame, at the top of `loop()`, so a single frame's worth of reads is consistent (SYS §5.4 "atomic snapshot"). Reading a key the schema declares but `cubed` has not yet sent a value for returns the schema default. Reading an undeclared key throws.

### 3.6 `cube::Joystick`

```cpp
namespace cube {

enum class Btn {
    // Face buttons (south/east/west/north on a standard pad)
    A, B, X, Y,
    // Shoulders + triggers (digital part of triggers)
    ShoulderLeft, ShoulderRight, TriggerLeft, TriggerRight,
    // Sticks pressed in
    StickLeft, StickRight,
    // D-pad
    DPadUp, DPadDown, DPadLeft, DPadRight,
    // Note: Select / Start / Mode are reserved by cubed (Back / Home /
    // Power) and never reach the app, so they have no enum members.
};

enum class Axis {
    LeftX, LeftY, RightX, RightY,
    TriggerLeftAnalog, TriggerRightAnalog,
};

class Joystick {
public:
    Joystick();                       // single physical pad, owned by cubed

    bool isConnected() const;         // false while no controller is paired
    bool isHeld(Btn) const;           // pressed this frame
    bool justPressed(Btn) const;      // rising edge in last frame
    bool justReleased(Btn) const;     // falling edge in last frame
    float axis(Axis, float deadZone = 0.08f) const; // normalized -1..+1
    bool axisAtMax(Axis a) const;     // |axis| > 0.95
};

} // namespace cube
```

**Binding to the libcube runtime.** `cube::Joystick` (and `Imu`, `Microphone`, `Speaker`, `Midi`) is a *lightweight handle* — sizeof is on the order of one pointer. It looks up a process-global libcube runtime owned by `cube::run`. Construction is legal anywhere, including as a non-static data member of a `CubeApp`-derived class (member initialisers run before `CubeApp`'s constructor body, which is the typical site). Behaviour:

- **Constructed before `cube::run` starts** (e.g. as a member of the derived app): accessors return safe defaults — `isConnected() == false`, `isHeld(...) == false`, `axis(...) == 0.0f`, `imu.isAvailable() == false`. No data races; the underlying runtime simply isn't there yet.
- **Inside `onStart()` or `loop()`**: the handle is bound; all accessors are live.
- **During / after `onStop()`**: the handle drains to safe-default behaviour again.

This shape is deliberate so the legacy member pattern (`cube::Joystick joystick;`) ports without changes. Local function-scope construction inside `loop()` also works, but is wasteful — the handle is intended to live for the app's lifetime.

`cube::Joystick` reads its state from the per-app input snapshot maintained by libcube's control-plane thread. It consumes `input.event` from `cubed` (SYS §5.7.1) and updates the snapshot atomically between frames. Edge detection (`justPressed` / `justReleased`) is derived in libcube from the current-frame and previous-frame state, so the app does not need to call `clearAllButtonPresses()` (which is gone — the legacy buttonPress latch was a workaround for the polling cadence and isn't needed on a JSON-event source).

**Reserved keys** (Back / Home / Power per SYS §5.7.1) never arrive in libcube — `cubed` consumes them before forwarding. Apps cannot intercept the system-quit button.

**Code → enum mapping.** libcube ships a default mapping from evdev `BTN_*` / `ABS_*` codes to the enums above, calibrated against the 8BitDo SN30 Pro that the system spec names as the reference pad. The mapping table lives at `/usr/share/cube/joystick_map.toml` and can be overridden at install time for alternate pads.

**Mac local-only mode.** When `$CUBE_HOST` is unset, `libcube` opens SDL2's joystick subsystem directly (SDL2's HID backend on macOS) and feeds the same `Btn` / `Axis` snapshot from there (SYS §5.7.1 Mac dev mode). The app sees no difference.

**Multiplayer.** With one shared pad, games partition buttons among players themselves. `cube::players::selectMenu` (§3.10) returns the player count the user picked; The legacy "more controllers = more players" pattern is gone. It should be possible to play single player, with 2 or more controllers connected. 

### 3.7 `cube::Imu`

```cpp
class Imu {
public:
    Imu();   // opens /dev/iio:deviceN that exposes MPU6050; on Mac, returns synthetic zeros

    bool   isAvailable() const;
    Vec3f  acceleration();      // m/s^2, orientation-corrected
    Vec3f  gyroscope();         // rad/s
    Vec3i  cubeAccIntersect();  // surface intersection point (legacy helper)
};
```

The orientation correction read from `/etc/cube/system.toml` `[imu]` (xy/xz/yz rotation degrees) is applied exactly as in legacy `Mpu6050::applyOrientation`. On macOS without `$CUBE_HOST` `isAvailable()` returns false and `acceleration()/gyroscope()` return zero vectors. With `$CUBE_HOST` set the IMU is still local to the renderer — `libcube` does not transport IMU samples over the network; the legacy "simulator IMU pushed by the server" surface is gone. Dev workflows that need fake IMU data can use a small `cube::Imu` constructor variant accepting a callback that supplies samples (test/dev only).

### 3.8 `cube::Audio` — `Microphone` + `Speaker`

```cpp
class Microphone {
public:
    Microphone(int sampleRate = 44100, int bands = 8);

    bool   isAvailable() const;
    uint8_t volume() const;                       // 0..255, RMS of last buffer
    std::vector<uint8_t> frequencies() const;     // size == bands, 0..255
    void   setBandCount(int bands);
};

class Speaker {
public:
    Speaker();

    void play(std::span<const int16_t> pcm, int sampleRate); // queue
    void playFile(const std::filesystem::path& wav);
    void stop();
};
```

Both are SDL2-backed (ALSA on Linux because `SDL_AUDIODRIVER=alsa` is set in the unit, CoreAudio on macOS per SYS §5.8). `Microphone` computes RMS volume and a small power-of-two FFT (default 8 bands) so MatrixRain's audio-reactive parameters port unchanged from the legacy `MatrixApplication::latestAudioVolume / latestAudioFrequencies` pattern — the app's call site replaces the static globals with a `Microphone mic;` member and `mic.volume()` / `mic.frequencies()`. `Speaker` replaces the per-app `Aplay` helper Breakout3D ships today.

### 3.9 `cube::Midi`

```cpp
class Midi {
public:
    struct Event {
        enum Type { Note, ControlChange, ProgramChange } type;
        int channel; // 1..16
        int data1, data2;
    };

    Midi();
    bool poll(Event& out);          // non-blocking; returns false when empty
    bool isAvailable() const;
};
```

RtMidi-backed. Apps that want raw MIDI events use this. The `cube-midi-bridge` daemon described in SYS §4.6 / §5.9 is separate from `cube::Midi` — the bridge translates MIDI into `cubectl set` commands and feeds the parameter system; `cube::Midi` lets an app see the events directly when that level of control matters (e.g. an in-app MIDI sequencer demo).

### 3.10 `cube::players::selectMenu`

```cpp
namespace cube::players {

struct SelectResult {
    int count;
    bool cancelled;  // user pressed B / Back equivalent
};

SelectResult selectMenu(CubeApp& app, int min = 1, int max = 4,
                        Color highlight = Color::white());

} // namespace cube::players
```

A small, opinionated screen that calls back into `app`'s draw methods to render itself across all six faces — a number `1..max`, with the current value highlighted, navigable with the d-pad and confirmed with A. Returns the player count the user picked. Games call it once before gameplay; the menu runs inside the normal render loop (it is just a `loop()` mode the helper drives until the user picks).

Implementation budget: under 100 lines of code, no external dependency, no parameters of its own. Future extension (post-v1) can grow per-player bindings here.

### 3.11 `cube::Font`

```cpp
namespace cube {

// A 1-bit-per-pixel sprite: list of "on" pixel coordinates relative to a
// top-left anchor. Used by drawBitmap1bpp and as the storage type for
// glyph data inside cube::Font.
using Bitmap1bpp = std::vector<Vec2i>;

class Font {
public:
    // Sentinel x/y values usable in the `topLeft` argument to drawText().
    // Negative so they cannot collide with valid 0..63 coordinates.
    static constexpr int centered = -1;
    static constexpr int right    = -2;

    static int        getStringWidth(std::string_view s);
    static int        fontWidth();    // 6
    static int        fontHeight();   // 6
    static Bitmap1bpp getBitmapFromChar(char c);
};

} // namespace cube
```

The legacy 6×6 bitmap font (`Font6px.h`) is preserved verbatim — same glyph bitmaps, same `centered` / `right` layout sentinels (renamed from `CharacterBitmaps::centered` etc.). `drawText` on `CubeApp` accepts `cube::Font::centered` / `cube::Font::right` in the `topLeft.x` and `topLeft.y` positions exactly as legacy code does — `{Font::centered, Font::centered}` keeps Snake's high-score banner working with no logic change.

### 3.12 Exceptions and error model

```cpp
namespace cube {

// Setup-phase errors. Thrown out of cube::run before the first loop().
// The app's main() can catch and surface them; otherwise std::terminate
// runs and systemd restarts according to the unit's Restart= policy.
class ConfigError             : public std::runtime_error {};  // $CUBE_HOST malformed, etc.
class SchemaParseError        : public std::runtime_error {};  // schema.toml invalid
class HandshakeFailedError    : public std::runtime_error {};  // hello/register rejected
class IncompatibleVersionError: public std::runtime_error {};  // protocol mismatch

// Programming errors from app code. Thrown out of accessors that the
// app calls during loop(). Caught by cube::run's render-thread guard,
// which logs the failure, invokes onStop(), and returns exit code 3.
// Apps that want process-abort semantics catch UnknownParamError
// themselves and std::abort() — the library's default is uniform.
class UnknownParamError       : public std::runtime_error {};

// Runtime errors. Thrown internally; caught by cube::run before they
// escape. The journal entry names the cause; the exit code identifies
// the class.
class ConnectionLostError     : public std::runtime_error {};  // exit 1
class FrameTransportLostError : public std::runtime_error {};  // exit 2

} // namespace cube
```

**Two-tier model.** Setup-time problems are loud (exceptions); steady-state failures are quiet (non-zero return). The boundary is **the return of `onStart()`**. The setup phase covers env-var resolution, backend connect/handshake, schema fetch, initial snapshots, and `onStart()` itself; any exception in this phase — including an exception thrown by the app's own `onStart()` override — escapes `run()` to the caller's `main()`. `onStop()` is not invoked, because `onStart()` may not have completed. After `onStart()` returns, **every** exception — whether thrown from inside the app's `loop()` (e.g. `UnknownParamError`), from inside libcube's I/O thread (e.g. `ConnectionLostError`), or from the backend (e.g. `FrameTransportLostError`) — is caught by the render-thread guard, surfaced as a logged failure, drained through `onStop()`, and converted to a non-zero exit code per §3.1.

The render-thread / I/O-thread / backend exceptions are shuttled to the render thread's catch site via a `std::exception_ptr` rendezvous; libcube does not let an exception propagate out of a worker thread (which would `std::terminate`). This is the price of the uniform rule, but it costs only a tiny std::exception_ptr juggle in the failure path.

App code typically writes `return cube::run(app);` and ignores both exception and return-code paths — the systemd unit's `Restart=` and `cubectl status` together surface everything. Apps that want to handle setup errors specifically catch the four setup exceptions in `main()`.

---

## 4. Internal architecture

### 4.1 Layers

```
┌────────────────────────────────────────────────────────────────┐
│                        Application (loop)                      │
├────────────────────────────────────────────────────────────────┤
│                  cube::CubeApp public surface                  │
├────────────────────────────────────────────────────────────────┤
│  Frontend                                                      │
│   - 6 RGB888 Screen buffers                                    │
│   - 3D ↔ face mapping                                          │
│   - drawText / drawLine* implementations                       │
│   - per-frame pack: 6×64×64 RGB888 → 384×64 RGB565             │
├────────────────────────────────────────────────────────────────┤
│  Backend (one of: LocalBackend, RemoteBackend, SdlBackend)     │
│   - Buffer pool (3× 384×64 RGB565 in shm or in heap)           │
│   - submitFrame(seq) → present(buffer_id) or sendto(UDP) or    │
│                         SDL window blit                        │
├────────────────────────────────────────────────────────────────┤
│  ControlPlaneClient                                            │
│   - hello / register / buffer.register (local) / param events  │
│   - input.event ingest → input snapshot                        │
│   - present.displayed / buffer.release accounting              │
└────────────────────────────────────────────────────────────────┘
```

### 4.2 Threads

`cube::run(app)` starts up to three execution contexts. The exact mix depends on backend; see the table below.

1. **Main thread** — the caller's thread. On `LocalBackend` / `RemoteBackend`, blocks in `cube::run` on a condition variable and joins the workers on shutdown. On `SdlBackend`, *is* the render loop (macOS requires SDL video on the main thread).
2. **Render thread** (LocalBackend / RemoteBackend only) — calls `app.loop()` at the configured fps. At the top of each iteration:
   - publishes the next param snapshot (read from a lock-free MPSC queue the I/O thread fills),
   - publishes the next input snapshot,
   - calls `app.loop()`,
   - if `loop()` returned `true` and the app is focused, packs the 6 screens into the next free shm buffer and asks the backend to submit it.
   The render thread is gated by `present.displayed` from the previous frame (or by buffer availability) so a buggy app cannot outrun the cube — the same backpressure the legacy `frameAcked` mutex provided, now expressed as buffer state.
3. **Control-plane I/O thread** (LocalBackend / RemoteBackend only) — owns the AF_UNIX SEQPACKET (or AF_UNIX STREAM on the admin socket) connection. Single epoll-driven reactor reading JSON Lines / SEQPACKET packets. Dispatches:
   - `param.changed` / `params.changed` / `preset.loaded` → into the param snapshot queue,
   - `input.event` / `input.snapshot` / `input.dropped` → into the input snapshot queue,
   - `present.displayed` / `buffer.release` → into the buffer pool state machine, unblocks the render thread,
   - `power.state` → updates the value returned by `CubeApp::powerState()`; does **not** pause `loop()`. Per SYS §5.12, blanking happens only while the launcher is focused, so a foreground app never observes `blanked` for itself; the event is forwarded for completeness (e.g. an audio-reactive overlay app post-v1 might dim its own output when it sees system blanking),
   - focus transitions → invokes `onPause()` / `onResume()` on the render thread,
   - lifecycle events (`app.stop`, control-plane EOF) → sets a shutdown latch that wakes the main thread.

| Backend | Main thread | Render thread | I/O thread |
|---|---|---|---|
| `LocalBackend`  | wait + join | render loop | epoll over `/run/cube/ctl` |
| `RemoteBackend` | wait + join | render loop | epoll over admin STREAM + UDP frame socket |
| `SdlBackend`    | render loop (also drains SDL events) | — | — |

`cube::Microphone`, `cube::Speaker`, and `cube::Midi` each manage their own SDL2 / RtMidi background threads internally; those are not part of the libcube core threading model and are identical across backends.

### 4.3 Buffer pool

Three RGB565 framebuffers of size 384 × 64 × 2 = 49,152 bytes each are allocated at startup. Each has a state in the SYS §5.1 state machine: `free → submitted → queued → (displayed | replaced | dropped) → released → free`.

- **Local backend** allocates each buffer as a sealed memfd (`memfd_create("cube-app-fb", MFD_ALLOW_SEALING)` + `ftruncate` + `mmap(PROT_READ|PROT_WRITE, MAP_SHARED)` + `F_ADD_SEALS = F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL`) and registers it once with `cubed` via `buffer.register` carrying the fd over `SCM_RIGHTS`. Per frame: `present {buffer_id, seq}`, then wait for `buffer.release` to mark it free again.
- **Remote backend** allocates each buffer as plain heap memory (`std::aligned_alloc`). Per frame: write the 16-byte header into a thread-local scratch space (`magic = CUBF`, `seq`), call `sendmsg` with two iovecs (header + payload), advance the buffer to `submitted`. The buffer is marked free immediately on the next render-thread iteration that sees a `present.displayed` or `present.dropped` ack from `cubed` over the admin connection (or after a 250 ms timeout — UDP is best-effort, the local mirror of the buffer is heap memory anyway).
- **SDL backend** allocates one buffer; "submit" is `SDL_UpdateTexture` + `SDL_RenderCopy` + `SDL_RenderPresent` on a 384×64 window. The buffer is free as soon as `SDL_RenderPresent` returns. No network, no `cubed`.

Triple buffering means the render thread can pack frame N+1 while the kernel is still scanning out frame N (local) or in flight over UDP (remote), and a third buffer is free for the next iteration.

### 4.4 Frame pack step

After `loop()` returns and a free buffer is available, the render thread runs:

```cpp
void packStripRGB565(const Screen (&faces)[6], uint16_t* out) {
    // out layout: 384x64, row-major, row stride = 384 uint16_t.
    // Face order: front, right, back, left, top, bottom — column ranges:
    //   front  x = 0..63
    //   right  x = 64..127
    //   back   x = 128..191
    //   left   x = 192..255
    //   top    x = 256..319
    //   bottom x = 320..383

    for (int y = 0; y < 64; ++y) {
        for (int f = 0; f < 6; ++f) {
            const Color* src = faces[f].row(y);
            uint16_t*    dst = out + y * 384 + f * 64;
            for (int x = 0; x < 64; ++x) {
                dst[x] = rgb565(src[x]);  // (r>>3)<<11 | (g>>2)<<5 | (b>>3)
            }
        }
    }
}
```

That is 24,576 pixels × ~10 cycles each = ~250k cycles per frame at 60 fps on a Pi 4 (~1.5 GHz) — well under 1 % of one core. Damage tracking is not implemented in v1; the spec's `damage` argument on `present` is set to the full frame (or omitted, which `cubed` treats as full-frame per SYS §6.1).

### 4.5 Per-face buffer access from `setPixel3D`

The legacy `setPixel3D` mapping (Snake/Rainbow/etc. depend on it character-for-character) is preserved. The cases are evaluated in fixed priority order — the first match wins, so edge and corner voxels (two or three coordinates simultaneously at 0 or 65) consistently render on exactly one face:

| Priority | Voxel coord | Lands on face | Face-local (x, y) |
|---:|---|---|---|
| 1 | `y == 0`  | front  | `(x − 1, z − 1)` |
| 2 | `x == 65` | right  | `(y − 1, z − 1)` |
| 3 | `y == 65` | back   | `(64 − x, z − 1)` |
| 4 | `x == 0`  | left   | `(64 − y, z − 1)` |
| 5 | `z == 0`  | top    | `(x − 1, 64 − y)` |
| 6 | `z == 65` | bottom | `(x − 1, y − 1)` |

Where `65 = VIRTUAL_CUBE_MAX_INDEX` and `64 = VIRTUAL_INTERIOR_MAX`. So the edge between *front* and *right* (y=0, x=65) draws on *front* only — never doubled. The corner front-right-top (y=0, x=65, z=0) likewise draws only on *front*. Interior voxels (all three coords in [1..64]) match no rule and are silently dropped — there are no LEDs there. This is identical to legacy `CubeApplication::setPixel3D`'s `else if` chain. `setPixelSmooth3D` keeps its 8-corner weighted distribution; each of the up-to-8 contributing voxels goes through this same priority chain.

Face-local coordinates can land at `-1` for the row/column adjacent to a corner (e.g. `(y-1, z-1)` with `y=0`). The face's `setPixel` clamps these silently, which is the legacy behaviour and the reason face indexing tolerates the off-by-one.

---

## 5. Backend selection

Three env vars, evaluated once at `cube::run` entry. `$CUBE_BACKEND` is the explicit override; the others are read only when `$CUBE_BACKEND` is unset.

| `$CUBE_BACKEND` | `$CUBE_HOST` | `$CUBE_FRAME_HOST` | Backend |
|---|---|---|---|
| `local`  | optional (defaults to `/run/cube/ctl`) | (ignored) | **`LocalBackend`** |
| `remote` | required (Unix socket path) | required (`host:port`) | **`RemoteBackend`** |
| `sdl`    | (ignored) | (ignored) | **`SdlBackend`** |
| unset | unset | unset | **`SdlBackend`** (Mac / Linux desktop default) |
| unset | `/run/cube/ctl` | (ignored) | **`LocalBackend`** |
| unset | any other Unix path | required | **`RemoteBackend`** |
| unset | anything else (including `tcp://…` legacy URI) | — | `cube::run` throws `ConfigError`. No TCP transport exists. |

The rule for `$CUBE_HOST` is uniform across backends: **it always names the control-socket path**. `LocalBackend` opens it as `SOCK_SEQPACKET`; `RemoteBackend` opens it as `SOCK_STREAM`. `LocalBackend` defaults to `/run/cube/ctl` when `$CUBE_HOST` is unset; `RemoteBackend` requires it (no sensible default). `$CUBE_FRAME_HOST` is consulted only by `RemoteBackend`.

`$CUBE_BACKEND` exists so a developer running their own `cubed` at a non-standard path can name it explicitly without fighting the heuristic. The heuristic only fires when `$CUBE_BACKEND` is unset.

Systemd unit on the Pi:

```
[Service]
Environment=CUBE_BACKEND=local
# CUBE_HOST omitted — defaults to /run/cube/ctl
```

Mac dev workflow (SYS §9):

```bash
export CUBE_BACKEND=remote
export CUBE_HOST=/tmp/cube-admin.sock
export CUBE_FRAME_HOST=cube.local:2017
```

Local dev against an alternate cubed:

```bash
export CUBE_BACKEND=local
export CUBE_HOST=/tmp/my-cube/ctl
```

### 5.1 LocalBackend (Pi system service)

1. `socket(AF_UNIX, SOCK_SEQPACKET, 0)` and `connect($CUBE_HOST ?: "/run/cube/ctl")`. Set `SO_PASSCRED` (informational).
2. Send `{"id":1,"cmd":"hello","protocol":1}`. Expect `{"id":1,"ok":true}` or `EVERSION`.
3. Send `{"id":2,"cmd":"register","name":"<appName>","mode":"local"}`. Expect `ok`.
4. For each of 3 framebuffers:
   - `memfd_create("cube-fb", MFD_ALLOW_SEALING)`, `ftruncate(49152)`, `mmap`, `F_ADD_SEALS = F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL`.
   - Send `{"id":i,"cmd":"buffer.register","buffer_id":bid,"format":"RGB565","width":384,"height":64,"stride":768,"size":49152}` with `SCM_RIGHTS = [memfd]` on the same packet.
   - Expect `ok`.
5. Render thread submits `{"id":n,"cmd":"present","seq":s,"buffer_id":bid}` after writing the buffer. No fd on the per-frame packet.
6. I/O thread consumes `present.displayed`, `buffer.release` and feeds latency stats / buffer state.

`cubed` validates seals on its side (SYS §5.1, §6.1). If validation fails the connection is torn down and `cube::run` exits non-zero.

### 5.2 RemoteBackend (Mac dev → Pi)

1. `socket(AF_UNIX, SOCK_STREAM, 0)` and `connect("$CUBE_HOST")` (the SSH-forwarded admin socket). Send `hello` + `register {mode:"remote", session_token: <16-byte random hex>}`. Expect `ok`.
2. `socket(AF_INET, SOCK_DGRAM, 0)` and `connect("$CUBE_FRAME_HOST")`. Set `IP_PMTUDISC_DONT` (Linux) / `IP_DONTFRAG = 0` equivalent (macOS) so the kernel performs IP fragmentation.
3. Send the **handshake datagram** (36 bytes, SYS §6.2): magic `CUBH`, flags=0, the 16-byte session_token, format tag 1 (RGB565), width=384, height=64, expected_payload_bytes=49152.
4. Wait for `frame_stream.bound` on the admin connection within 5 s, else abort.
5. Render thread submits one `sendto` per frame: 16-byte header (magic `CUBF`, seq, reserved=0, reserved=0) + 49,152-byte RGB565 payload, in a single `sendmsg` with two iovecs. Drop locally on `EAGAIN`/`ENOBUFS` and bump `remote_sender_dropped`.
6. I/O thread consumes `present.displayed` / `present.dropped` / `remote.frames_dropped` over the admin connection. Periodically (≈1 Hz when enabled by `cube::publishStats(true)`) emits `client.stats {remote_sender_dropped, last_seq, video_latency_us}` back to `cubed`.

**Backpressure and ack timeouts.** The render thread does not wait on UDP. It does wait on `present.displayed` from the admin connection (latest-frame-wins on the cubed side). Two timeouts apply, with very different consequences:

- **Soft (missed-ack) timeout — 250 ms.** If no `present.displayed` has arrived for the most recently submitted frame within 250 ms, libcube assumes the ack itself was lost (or the frame was) and unblocks the render thread. The next frame's `present.displayed` resyncs. This timeout fires routinely under heavy LAN loss; it is **not** a fatal condition.
- **Hard (transport-dead) timeout — 30 s.** A 30 s liveness timer is reset on **any remote-path event** observed by libcube: an inbound `present.displayed`, `present.dropped`, `remote.frames_dropped`, or `app.stopped` on the admin connection. If 30 s elapse without any such event while the render thread is actively submitting frames, the UDP path is presumed dead — kernel-level error, LAN partition, or `cubed` wedged. libcube throws `FrameTransportLostError` from the I/O thread, which the render-thread guard catches and translates into exit code 2. The 30 s value matches SYS §6.2's "30 s of no UDP datagrams" teardown on the `cubed` side, so both ends time out roughly together; resetting on *any* admin-channel evidence of life avoids the failure mode where `cubed` is dropping every frame for `too_late` (still alive, still acking with `present.dropped`) while libcube would otherwise think the transport is dead.

Permanent kernel errors on the UDP socket (e.g. `EHOSTUNREACH` reported asynchronously, `ENETDOWN`) skip the 30 s wait and throw `FrameTransportLostError` immediately. The `app.stopped {reason:"frame_stream_lost"}` event from `cubed` on the admin connection also triggers this exit.

### 5.3 SdlBackend (Mac, Linux Desktop — no `cubed`)

The SDL backend deviates from the §4.2 two-thread model **because macOS requires SDL video calls on the main thread.** Trying to create or present an `SDL_Window` from a background thread on macOS produces undefined behaviour at best and an immediate crash at worst. Linux SDL is more forgiving but we keep one shape across platforms.

**Threading on SdlBackend.**

- The control-plane I/O thread is **not started**. There is no `cubed` to talk to; nothing to read.
- The render loop runs on the **calling (main) thread** — `cube::run` does not spawn a render thread in this backend. `cube::run` blocks the caller until shutdown, just like the other backends, but it does so by *running* the loop itself rather than waiting on a worker.
- SDL audio (`cube::Microphone`, `cube::Speaker`) and SDL joystick polling drive their own SDL-managed threads internally; the app's `loop()` always sees per-frame snapshots, identical to the other backends.

**Per-frame flow.**

1. `SDL_Init(SDL_INIT_VIDEO | SDL_INIT_JOYSTICK | SDL_INIT_AUDIO)` at backend connect.
2. Create a 384×64 window (optionally scaled, default 4× = 1536×256, configurable via `$CUBE_SDL_SCALE`).
3. Main thread loop:
   - poll SDL events (window close → request shutdown, joystick state → update input snapshot),
   - refresh param snapshot from the local schema/state files,
   - call `app.loop()`,
   - pack 6 Screens → one 384×64 RGB565 buffer,
   - `SDL_UpdateTexture` + `SDL_RenderClear` + `SDL_RenderCopy` + `SDL_RenderPresent`,
   - sleep until next vsync / fps tick.
4. Joystick input goes through SDL2's joystick subsystem (HID on macOS), mapped via the same evdev → `cube::Btn`/`cube::Axis` table.

**Schema and parameter handling in SDL mode.** No `cubed`, so the cubed-side schema fetch (§6.1) is not available. libcube falls back to:

- Reading `schema.toml` from `$CUBE_SCHEMA_PATH` (env var) or, if unset, the working directory's `schema.toml`, or `./<appName>/schema.toml`.
- Persistence is a TOML file at `${XDG_CONFIG_HOME:-$HOME/.config}/cube/<appName>.toml` (same format as the Pi's `/var/lib/cube/apps/<appName>/config.toml`). Loaded at start, overlaid on schema defaults. **libcube never writes this file in v1** — there is no `cubed` to debounce writes and no `cubectl` to drive them. The developer creates and edits it by hand with a text editor when they want non-default values for an SDL run; restart the app to pick up changes. (Live param updates while the app is running require a `cubed`, which by definition means the LocalBackend or RemoteBackend; SdlBackend is for visual iteration on rendering code, not for parameter UI work.)

If no `schema.toml` is found, libcube logs a warning and runs with empty schema — `params().getFloat(...)` will throw `UnknownParamError` for every key. This makes the dev path "no schema" visible without dying immediately.

`SdlBackend` is the "writes the same code, sees something on screen" dev path. It does not pretend to be a cube simulator with per-face wraparound — the 384×64 strip just appears flat in a window. A future enhancement could fold it into a 3D cube using SDL's OpenGL backend; out of scope for v1.

---

## 6. Schema, parameters, and presets

### 6.1 Reading the schema

The **schema is owned by `cubed`**, not by the app process. Apps don't ship `schema.toml` alongside the running binary — it lives next to the app *install* on the machine that runs `cubed` (the Pi in production, `vkms`-host in CI, etc., always at `/usr/share/cube/apps/<appName>/schema.toml` per SYS §7.1).

`libcube` populates its in-process param snapshot via the control plane. After `register` succeeds, libcube issues a `describe` request to fetch parameter type information, then a `get-all` request to seed the current values. The schema's declared *types* are needed only to give `getFloat / getInt / getBool / getString` correct return types for a given key.

Source per backend:

- **`RemoteBackend`**: `describe` is **mandatory**. The Mac has no access to the Pi's filesystem; it must ask `cubed`. There is no fallback.
- **`LocalBackend`**: `describe` is the canonical source. As a startup-latency optimization, libcube *may* read a cached copy that `cubed` writes at app start to `/run/cube/apps/<appName>/schema.cache.toml` (writable by `cubed` on the tmpfs that backs `/run/cube/apps/<appName>/`, see SYS §5.2). If the cache is missing or stale, libcube falls back to `describe`. The cache is purely a local-host shortcut.
- **`SdlBackend`**: no `cubed`, so neither `describe` nor the cache applies. libcube reads a local `schema.toml` instead — see §5.3.

The **Mac in remote-dev mode does not need `/usr/share/cube/apps/<appName>/schema.toml` to exist locally** — it asks `cubed` (over the SSH-forwarded admin socket) for the schema after registering, and that is enough.

In remote-dev workflows where the developer wants to iterate on schema.toml without installing on the Pi:

- The developer keeps `schema.toml` next to the app sources on the Mac.
- They `scp` (or sync via their editor) to the Pi's `/usr/share/cube/apps/<appName>/schema.toml`.
- `cubed` re-reads the schema on the next `register` (no daemon restart).
- libcube on the Mac never opens the file directly; it always asks `cubed`.

This avoids the "schema in two places, drifting" failure mode entirely.

**Boot flow on libcube startup (LocalBackend / RemoteBackend):**

1. Open the control connection.
2. Send `hello` + `register`.
3. Fetch types: `describe` (RemoteBackend always; LocalBackend if no cache or cache missing/stale). LocalBackend may instead read `/run/cube/apps/<appName>/schema.cache.toml`.
4. Send `get-all` to fetch current values (result of overlaying user `config.toml` over schema defaults, done by `cubed` per SYS §5.6).
5. Publish the initial param snapshot before the first `loop()` call.

`SdlBackend`'s schema flow is described in §5.3 (it reads a local `schema.toml` instead).

No `params.register*()` API exists. Apps that need a parameter add it to `schema.toml` (installed on the `cubed` host) and read it with `params().getFloat(...)`.

### 6.2 Snapshot lifecycle

```
cubed                 libcube I/O thread        libcube render thread
─────────             ────────────────          ──────────────────
param.changed   ──▶   queue.push(delta)
                                                top-of-loop:
                                                  if (queue not empty)
                                                    apply deltas
                                                    bump seq()
                                                  publish snapshot
                                                app.loop() reads
```

The render thread holds the only writable copy; the I/O thread only enqueues deltas. This avoids locking on `params().getFloat()` — it's a load from a stable copy for the whole frame. The application sees a consistent set of values for one frame; mid-frame tearing is impossible by construction (SYS §5.4 "atomic snapshot").

### 6.3 Presets

`preset.load` arrives at the I/O thread as a single message; the render thread applies it atomically at the next frame boundary. From the app's perspective preset loads are indistinguishable from a batch `set-many` — only the `seq` jump and the source bookkeeping in `cubed` differ.

**Apps do not save presets themselves in v1.** `preset.save` is initiated externally (`cubectl preset save <name>`, the launcher UI, or the MIDI bridge) and `cubed` requests the current parameter snapshot from libcube over the control plane. libcube replies automatically with the current `shareable=true` values; **no app code is invoked, no public API on `CubeApp` is exposed.** This matches the v1 principle that parameter state is owned by `cubed`, not by the app, and avoids two divergent save paths.

A future revision can add a `cube::savePreset(std::string_view name)` helper if a real use case appears (e.g. an in-app "save" button on a creative-tool app). For v1 it is out of scope and intentionally omitted.

### 6.4 Persistence

App **never** writes `config.toml` itself. `cubed` debounces and writes it on behalf of the app (SYS §5.6). Apps that want app-private state beyond parameters use `/var/lib/cube/apps/<appName>/` directly (Snake's highscore file moves to `/var/lib/cube/apps/snake/highscore.txt` from the legacy `/home/pi/.snakehighscore`). libcube does **not** provide a state-file abstraction in v1 — file I/O is the app's business.

---

## 7. Input handling

### 7.1 Receiving `input.event`

The I/O thread parses each `input.event` from `cubed`:

```json
{"event":"input.event","input_seq":120,"t_us":1234567890,
 "type":"key","code":"BTN_A","value":1}
```

and:

1. Translates `code` via the joystick map (`/usr/share/cube/joystick_map.toml`) into a `cube::Btn` or `cube::Axis`.
2. Updates the **next** input snapshot's button/axis state.
3. On `input.snapshot` (focus gain, reconnect, or post-drop resync) overwrites the entire input state.
4. On `input.dropped {since_seq}` clears any pending edge-state until the next snapshot arrives.

The render thread, at the top of each `loop()`, swaps in the latest input snapshot. `justPressed(Btn::A)` is computed as `(snapshot.held[A] && !prev_snapshot.held[A])`.

### 7.2 What apps never see

- Reserved keys: Back / Home / Power. Always consumed by `cubed`.
- Multiple physical controllers: not supported in v1.
- Mouse / keyboard events: not part of the v1 input model. SDL backend exposes the same `cube::Joystick` surface only.

### 7.3 Joystick map file

```toml
# /usr/share/cube/joystick_map.toml — vendor-installed default for 8BitDo SN30 Pro
[buttons]
BTN_SOUTH       = "A"
BTN_EAST        = "B"
BTN_WEST        = "X"
BTN_NORTH       = "Y"
BTN_TL          = "ShoulderLeft"
BTN_TR          = "ShoulderRight"
BTN_TL2         = "TriggerLeft"
BTN_TR2         = "TriggerRight"
BTN_THUMBL      = "StickLeft"
BTN_THUMBR      = "StickRight"
BTN_DPAD_UP     = "DPadUp"
BTN_DPAD_DOWN   = "DPadDown"
BTN_DPAD_LEFT   = "DPadLeft"
BTN_DPAD_RIGHT  = "DPadRight"

[axes]
ABS_X    = { axis = "LeftX",  range = [-32768, 32767] }
ABS_Y    = { axis = "LeftY",  range = [-32768, 32767], invert = true }
ABS_RX   = { axis = "RightX", range = [-32768, 32767] }
ABS_RY   = { axis = "RightY", range = [-32768, 32767], invert = true }
ABS_Z    = { axis = "TriggerLeftAnalog",  range = [0, 255] }
ABS_RZ   = { axis = "TriggerRightAnalog", range = [0, 255] }
```

Local overrides go to `/etc/cube/joystick_map.toml`. libcube reads vendor first then layers the local file on top.

---

## 8. Lifecycle of one app invocation

### 8.1 States

A `CubeApp` moves through these states between `cube::run` entry and exit:

```
   construct  ──▶  starting  ──▶  focused  ◀──▶  paused  ──▶  stopping  ──▶  destroyed
                     │              │       (focus loss)      │
                     │              │                         │
                     ▼              ▼                         ▼
                  setup error    runtime error           clean shutdown
                  → throw        → log + exit code != 0  → exit code 0
```

- `construct`: app object instantiated (constructor body); no libcube runtime yet.
- `starting`: `cube::run` entered. Reads env vars, calls `backend.connect()`, sends `hello` + `register`, fetches schema/values, builds initial snapshots. Any error here throws.
- `focused`: the steady state. Render loop calls `app.loop()` at the configured fps.
- `paused`: focus is on another app. `app.loop()` is not invoked; sensor wrappers continue reading; param snapshots continue to refresh from `cubed`. `onPause()` was invoked when this state was entered. (Display blanking per SYS §5.12 only fires while the launcher is focused, so a regular app never reaches `paused` via that path.)
- `stopping`: shutdown initiated. Render loop is winding down; `onStop()` is invoked exactly once.
- `destroyed`: `cube::run` returned.

### 8.2 Flow

```
process start
   │
   ├─ libcube reads $CUBE_BACKEND / $CUBE_HOST / $CUBE_FRAME_HOST → picks backend
   ├─ backend.connect()
   │     LocalBackend  : SEQPACKET + buffer.register × 3
   │     RemoteBackend : admin STREAM + UDP handshake
   │     SdlBackend    : SDL_Init + window
   ├─ for non-SDL backends: control-plane I/O thread enters epoll loop
   ├─ libcube fetches schema (describe / cache) + initial values (get-all)
   ├─ app::onStart()
   │
   └─ render loop (render thread on Local/Remote; main thread on SDL):
        while not shutting_down:
           wait for next-frame condition
              (free buffer + cubed ack on Local/Remote; vsync tick on SDL)
           if state == paused: continue
           publish next snapshot (params + input)
           call app.loop()
           if returned false → request shutdown, break
           pack 6×64×64 RGB888 → 384×64 RGB565
           backend.submit(seq)
           seq += 1

focus loss (I/O thread sees the focus event):
   ├─ set state = paused
   ├─ app::onPause()  (invoked on render thread between frames)
   └─ mark buffers as released as buffer.release {reason:"focus_lost"}
      events arrive from cubed (cubed is the buffer-release authority;
      libcube does not initiate releases on its own — it only updates
      its local buffer pool state machine to match).

focus regained:
   ├─ refresh input snapshot from input.snapshot
   ├─ set state = focused
   └─ app::onResume()  (invoked on render thread before next loop())

shutdown (any of):
   - app.loop() returned false
   - cubed sent app.stop / control connection EOF
   - SIGTERM (from systemd or the user)
   - frame transport unrecoverable error (Local/Remote backends)
       │
       ├─ set state = stopping
       ├─ render loop observes the latch, exits
       ├─ app::onStop()
       ├─ backend.disconnect()    (releases buffers; UDP socket close)
       ├─ control-plane I/O thread exits (Local/Remote)
       └─ cube::run returns exit code (see §3.1 table)
```

The systemd unit's `TimeoutStopSec=1` (SYS §5.2) gives the app exactly one second to drain. If `app.onStop()` takes longer, SIGKILL arrives and `cubed` returns focus to the launcher regardless — buffers were owned by `cubed`, so there is nothing to leak.

---

## 9. Build and package layout

`libcube` is a single shared library `libcube.so.2` (SONAME), C++20, no exported templates. Public headers under `<cube/...>`. Pkg-config file `cube.pc` for dependents.

**ABI scope.** The C++ standard library is part of the public API (`std::string`, `std::vector`, `std::string_view`, `std::span`, `std::filesystem::path`, `std::chrono::*`). libcube is built per distro/SDK; it does **not** promise a cross-compiler or cross-libstdc++/libc++ binary ABI. Pin to the libcube build matching your toolchain (the Debian package ships against the Pi OS toolchain; the macOS dev build ships against the Xcode toolchain). The SONAME bumps when the **source** API changes incompatibly — not on every stdlib bump.

**Direct dependencies (cross-platform):**

- `libsdl2` (audio + joystick + the SdlBackend window).
- `rtmidi` (cube::Midi).
- `tomlplusplus` (header-only, for schema.toml parsing in SdlBackend's fallback path).
- The font bitmap data (compiled in).

**Linux-only direct dependencies:**

- `libsystemd` (sd-journal logging from libcube's handshake and buffer-state layers — apps' own stderr is captured by the unit, but libcube emits structured journal records for transport-level events).
- IIO sysfs reader (`/sys/bus/iio/devices/iio:device*`) — `cube::Imu`. No external library; libcube parses sysfs directly.

**macOS-equivalents.** Where Linux uses sd-journal, libcube logs to `stderr` on macOS (no `os_log` integration in v1 — `stderr` is what the dev workflow sees). `cube::Imu` is a stub that returns `isAvailable() == false`. CoreAudio and CoreMIDI are reached transparently through SDL2 / RtMidi.

**No Eigen as a hard dependency.** `cube::Vec*` is a small POD with operator overloads; legacy Eigen-style usage compiles via implicit conversion if Eigen is available, but app authors are encouraged to use the `cube::Vec*` types.

**No Boost.** Boost::thread and Boost::log are dropped — `std::thread` + sd-journal (Linux) / stderr (macOS) cover their use.

**No protobuf.** All control-plane wire format is JSON over Unix sockets.

Per-app package layout (SYS §7.1):

```
/usr/libexec/cube/apps/<app>                          # app binary, links libcube
/usr/share/cube/apps/<app>/manifest.toml              # name, version, requires
/usr/share/cube/apps/<app>/schema.toml                # parameter schema
/usr/share/cube/apps/<app>/presets/<name>.toml        # built-in presets
/usr/share/cube/apps/<app>/icon.png                   # launcher icon
```

The app's `main` is conventionally:

```cpp
#include <cube/cube.h>

class Rainbow : public cube::CubeApp {
public:
    Rainbow() : cube::CubeApp("rainbow", 40) {}
    bool loop() override {
        float speed = params().getFloat("colorChangeSpeed");
        // … rest of the rainbow logic, unchanged from legacy except for:
        //   - `screens[0]` → `screen(ScreenNumber::front)`
        //   - `joysticks.at(0)->getButtonPress(3)` → `joystick.justPressed(cube::Btn::Y)`
        //   - `Imu.getAcceleration()` → `imu.acceleration()`
        return true;
    }
private:
    cube::Joystick joystick;
    cube::Imu      imu;
};

int main() {
    Rainbow app;
    return cube::run(app);
}
```

---

## 10. Mapping legacy code to libcube

A short porting cheat sheet for the kept apps:

| Legacy | libcube |
|---|---|
| `class Snake : public CubeApplication` | `class Snake : public cube::CubeApp` |
| `CubeApplication(40, serverUri, "Snake")` | `cube::CubeApp("snake", 40)` |
| `screens[0]->setPixel(x, y, col)` | `screen(ScreenNumber::front).setPixel(x, y, col)` |
| `setPixel3D(point, col)` | unchanged (`setPixel3D(point, col)` on `CubeApp`) |
| `drawText(top, Vector2i(centered, centered), col, "Hi")` | `drawText(ScreenNumber::top, {Font::centered, Font::centered}, col, "Hi")` |
| `joysticks.at(0)->getButton(0)` | `joystick.isHeld(cube::Btn::A)` |
| `joysticks.at(0)->getButtonPress(3)` | `joystick.justPressed(cube::Btn::Y)` |
| `joysticks.at(0)->getAxis(0)` | `joystick.axis(cube::Axis::LeftX)` |
| `Imu.getAcceleration()` | `imu.acceleration()` |
| `params.registerFloat("speed", "Speed", 0, 1, 0.5)` (constructor) | move to `schema.toml`; the `registerFloat` call disappears |
| `params.getFloat("speed")` | `params().getFloat("speed")` |
| `MatrixApplication::latestAudioVolume` | `mic.volume()` (after `cube::Microphone mic;` member) |
| `setBrightness(x)` | removed; system setting via `cubectl brightness <x>` |
| `App1.start(); while(1) sleep(2);` | `return cube::run(app);` |

For Snake, this is roughly 20 lines of edits across ~600 lines of code.

For Breakout3D the Aplay helper goes away in favour of `cube::Speaker`.

For Rainbow, the parameter constructor's `params.registerInt(...)` lines move verbatim into `/usr/share/cube/apps/rainbow/schema.toml` — same keys, same ranges, same defaults.

---

## 11. Validation

Echoing SYS §10 with libcube-specific checks:

**Unit-level.**

- `Color::fromHSV` and RGB565 packing have golden-image regression tests against the legacy `FPGARendererRPISPI::convertToFpgaFormat` byte stream.
- `setPixel3D` legacy-equivalence test: for every voxel coordinate `(x, y, z) ∈ [0..65]³`, calling `setPixel3D` on a clean buffer produces the same face / face-local-pixel result as the legacy `CubeApplication::setPixel3D`. (A strict `setPixel3D → getPixel3D` round-trip is *not* required and would be misleading: edge and corner voxels deliberately alias onto a single face per the priority order in §4.5, so multiple distinct voxel inputs map to the same face pixel by design.)
- Parameter snapshot atomicity: stress test that bombards the I/O thread with `param.changed` while the render thread reads, asserts no torn reads.
- Joystick edge detection: synthetic `input.event` stream produces the expected `justPressed` sequence.
- Schema parsing rejects malformed files with a specific error code each.

**Integration (gated by SYS Phase 1).**

- `Rainbow` running against `vkms` produces a writeback-equivalent strip to the legacy `Rainbow` against `matrixserver` (within color-quantization tolerance).
- `Snake` joystick→action: synthetic `input.event` from `cubed` drives a snake head turn, verified by the writeback dump.
- Frame stream backpressure: render thread that returns instantly from `loop()` does not outrun `cubed`'s ack rate — measured by `present.displayed` arrival cadence.

**Remote (gated by SYS Phase 3).**

- One `sendto` per frame on the Mac with `IP_PMTUDISC_DONT`; `tcpdump` confirms the 6-fragment / 34-fragment pattern at 9000 / 1500 MTU.
- `session_token` mismatch in the handshake is silently dropped by `cubed`; `frame_stream.bound` never arrives; `cube::run` exits with `HandshakeFailedError` after 5 s.

---

## 12. Open questions for follow-up

These are out of scope for this v2 draft but flagged for future iteration:

1. **Damage tracking.** `present` accepts a `damage[]` rectangle. v1 always submits full-frame. Worth measuring on PixelFlow / Rainbow whether per-frame damage tracking inside libcube would actually save anything — given the 48 KiB framebuffer it likely doesn't.
2. **Pluggable joystick maps per app.** Some games might want to override the default mapping (e.g. swap A/B for cancel/confirm regional preference). v1 has one map per system, no per-app overrides. If real demand appears, add `~/.cube/<app>/joystick_map.toml` overlays.
3. **`cube::Speaker` queue semantics.** Whether `play()` should mix with already-queued sound or replace it. Current spec is implicit mixing (SDL2 lets us); revisit if it turns out Breakout3D wanted replace-only semantics.
4. **Mac SDL window face layout.** Plain horizontal strip is the v1 choice. A cross/unfolded layout (T-shape) or a textured 3D cube via SDL+OpenGL would be nicer for visual inspection — defer to post-v1.
5. **`cube::players::selectMenu` aesthetics.** The visual style is intentionally bland in v1 ("HOW MANY PLAYERS?" with 1..N digits). Once the launcher has a proper UI style, the menu should adopt it.
6. **Schema versioning at the libcube boundary.** `schema_version` is read but libcube does not currently fail-fast on a mismatch with the linked libcube version. Whether that check belongs in libcube or only in `cubed` is an open question — likely just `cubed` per SYS §5.5 (which says no migrations in v1).

---

## 13. Glossary (libcube-specific)

| Term | Meaning |
|---|---|
| **`cube::CubeApp`** | The application base class. Override `loop()`. Has `setPixel3D`, `drawText`, `params()`, …. |
| **Frontend** | Internal libcube layer that owns the six 64×64 RGB888 Screen buffers and implements the drawing API. |
| **Backend** | Internal libcube layer that owns the framebuffer pool and submits frames. One of `LocalBackend`, `RemoteBackend`, `SdlBackend`. |
| **ControlPlaneClient** | Internal libcube layer that owns the JSON Lines / SEQPACKET connection to `cubed` and dispatches events to the appropriate snapshot queue. |
| **Snapshot** | A point-in-time consistent set of values (params snapshot, input snapshot). The render thread sees exactly one per frame. |
| **Face strip** | The 384×64 RGB565 framebuffer produced once per frame from the 6 face Screens: `front | right | back | left | top | bottom`. |
| **Pack step** | The per-frame RGB888 → RGB565 conversion + face concatenation that produces the face strip. |
| **Joystick map** | `/usr/share/cube/joystick_map.toml` translation table from evdev codes to `cube::Btn` / `cube::Axis`. |
| **`cube::run`** | Blocking entry point that drives the lifecycle. Returns exit code. |

---

## 14. Document status

Draft v2, awaiting review. Once accepted, this spec is the input to:

- the `libcube` header skeleton (§3) and CMake project layout (§9),
- the joystick-map default TOML (§7.3),
- the porting work on each kept legacy app (§10),
- the SYS Phase 1 / Phase 2 / Phase 3 acceptance criteria (§11) wherever they touch the library.
