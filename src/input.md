# Handling input

The cube has a gamepad. Apps read it through `cube::Joystick` — a lightweight handle
you construct and poll each frame. You never touch `evdev` or raw device nodes:
`cubed` owns the input devices and forwards events to the focused app over the
control plane, exactly as it owns the display.

## Polling the gamepad

`cube::Joystick` is safe to construct as a member before the runtime starts; its
accessors simply return `false`/`0` until `cube::run()` binds it.

```cpp
#include <cube/Joystick.h>

class MyGame : public cube::CubeApp {
    cube::Joystick pad_;
public:
    MyGame() : cube::CubeApp("mygame", 60) {}

    bool loop() override {
        if (pad_.justPressed(cube::Btn::A)) fire();
        if (pad_.isHeld(cube::Btn::ShoulderRight)) slowMotion();
        float steer = pad_.axis(cube::Axis::LeftX);   // already dead-zoned
        moveBy(steer);
        return true;
    }
};
```

### The API

| Call | Returns |
|---|---|
| `isConnected()` | whether a controller is currently present |
| `isHeld(Btn)` | the button is down **this** frame |
| `justPressed(Btn)` | the button went up→down **since last frame** |
| `justReleased(Btn)` | the button went down→up since last frame |
| `axis(Axis, deadZone = 0.08F)` | analog value in `[-1, 1]`, already dead-zoned |
| `axisAtMax(Axis)` | the axis is pegged at its extreme (handy for triggers) |

Edge detection (`justPressed` / `justReleased`) is computed for you against the
previous frame — you do not need to track previous button state yourself.

### Buttons and axes

```cpp
enum class Btn  { A, B, X, Y,
                  ShoulderLeft, ShoulderRight, TriggerLeft, TriggerRight,
                  StickLeft, StickRight,
                  DPadUp, DPadDown, DPadLeft, DPadRight,
                  Start, Select, Guide };

enum class Axis { LeftX, LeftY, RightX, RightY,
                  TriggerLeftAnalog, TriggerRightAnalog };
```

The other SDKs expose the same canonical buttons and axes (cubekit's
`f.joystick(player)`, ledcube's `f.joystick(n)`, cubego's `f.Joystick(seat)`).

## Multiplayer: one handle per player

The cube is a couch-co-op machine — up to 8 pads (`max_players` in `system.toml`) all route to the focused app, each tagged with a stable **player slot** 0–7. You read each pad through its own `cube::Joystick`, constructed with the slot index:

```cpp
cube::Joystick p1_;        // player 0 (Player 1) — the default
cube::Joystick p2_{1};     // player 1 (Player 2)
```

A single-player app just uses the default `cube::Joystick` (player 0) and is completely unchanged — the player index defaults to 0. There is no separate "multiplayer mode" to opt into: construct as many handles as you support, poll each every frame, and let `isConnected()` (below) tell you which slots actually have a pad.

Reserved keys (Back/Home/Power, see below) are **Player 1 only**. Pads in slots 1–7 are game-only, so a Player-2 button mash can never yank everyone back to the launcher.

## Knowing when a pad is there

`isConnected()` reports whether *that player's* slot currently owns a controller. Two things are worth relying on:

- **A pad seated before your app launched still shows connected.** When your app gains focus — including the instant it is launched — `cubed` re-announces every already-seated controller to it. A game started after the controllers are already on the table sees them immediately; you never have to ask the user to re-plug.
- **Connect/disconnect during play flips it live.** A pad plugged in or dropped while you are running updates `isConnected()` on the next frame and synthesizes releases for that player, so no button is left stuck.

> If you gate gameplay on `isConnected()` (e.g. "this snake is AI until a human takes the slot"), poll it **every frame**, not just at startup — players join and leave mid-game.

## Reserved keys you never see

Three buttons are **reserved by the system** and are consumed by `cubed` — they
never reach your app:

- **Back**, **Home**, and **Power** — by default Player 1's **Select**, **Start**
  and **Guide** buttons (`key_back`, `key_home`, `key_power` under `[input]` in
  `/etc/cube/system.toml`).

So Player 1's Select, Start and Guide never reach your app. Back and Home fire
when the button is **released**; Power fires on press. Holding Select + Start
together for two seconds opens the [param overlay menu](parameters.md#the-param-overlay-menu)
instead.

For non-game apps that ship a parameter schema, `cubed` also takes Player 1's
**L1/R1** to cycle presets (opt out with `[gamepad] l1r1_preset_switching = false`
in `schema.toml`).

`cubed` uses the reserved keys to navigate between your app and the launcher and to manage
power. This means you must **not** write your own "press Start+Select to quit"
logic for these — and conversely, you can rely on the system always being able to
return the user to the launcher no matter what your app does. When focus is taken
away, `cubed` synthesizes key-releases for every held button and delivers them so
your app never sees a button stuck down across a focus change.

## Sensors, not buttons

Orientation and motion come from the IMU, not the gamepad — use `cube::Imu`
(`cube/Imu.h`). Audio/mic input is `cube::Microphone` (`cube/Audio.h`, with
`cube::AudioAnalysis` for FFT bands and beat detection). Unlike the gamepad, these
are **not** routed through `cubed`: the app reads the IIO sensor and the ALSA
microphone directly (the app's systemd unit grants exactly those two device
classes).

### IMU orientation

How the sensor is mounted is set once per cube, in `/etc/cube/system.toml`. The
SDKs read it when an app starts and hand your app already corrected values:

```toml
[imu]
xy_rotation_deg = 0.0     # about z
xz_rotation_deg = 45.0    # about y
yz_rotation_deg = 180.0   # about x
```

The angles rotate the sensor axes onto the cube axes, which are right-handed:
`+X` = right, `+Y` = top, `+Z` = front face.

`v_cube = Rz(xy) · Ry(xz) · Rx(yz) · v_sensor`

The values above are the default and match the standard mounting. After a change,
restart the app; `cubed` itself does not use these values.

cubekit and ledcube-py report vectors in these cube axes. libcube's `cube::Imu`
uses the axes of `setPixel3D` instead (x = right, y = back, z = down), so its
vectors can be used directly with voxel coordinates.

### Buffered IMU samples

On KiSS masterboards with the LSM6DS3, `cube-imu.service` keeps the
accelerometer and gyroscope enabled and reads their Linux IIO buffers. The SDKs
read the most recent pair from `/run/cube-imu/latest`; reading the same sample
from multiple apps does not consume it. Apps get the latest snapshot when they
request it, and cubekit and ledcube-py update their IMU view once per frame.

Each snapshot contains a Unix timestamp in nanoseconds, three accelerometer
values in m/s², and three gyroscope values in rad/s, in sensor axes. The SDKs
apply the mounting correction above. On older setups, the SDKs can still read
supported devices through their sysfs attributes. The LSM6DS3's buffered
channels are reserved for the service while it is active.

## Debugging input

When a pad "doesn't react", the question is always *where* the signal stops — at the device, in the daemon, on the wire, or in the app's decode. Two opt-in traces answer that end to end. Both are silent and behaviour-neutral unless enabled.

- **App side — `CUBE_INPUT_DEBUG=1`** (read by libcube). The consumer's-eye view: every connectivity event your app receives (`input.player_connected` / `_disconnected`, `input.snapshot`) and every decoded button/axis with its outcome — e.g. `p0 right=1 -> btn down`, `abs_x=255 -> axis norm=0.0078`, `-> ignored (unmapped)`. Answers "did the event reach the app, and how was it decoded?"
- **Daemon side — `CUBED_INPUT_DEBUG=true`** (read by cubed). The producer's-eye view: each gamepad grab with the axis ranges read from `EVIOCGABS`, the per-event forwarding decisions, and the focus-gain re-announce. Answers "did `cubed` grab the pad, and what did it forward?"

On the cube both are systemd environment settings. For an app, drop in a unit override and relaunch:

```ini
# /etc/systemd/system/cube-app@mygame.service.d/20-input-debug.conf
[Service]
Environment=CUBE_INPUT_DEBUG=1
```

```sh
sudo systemctl daemon-reload
cubectl launch mygame
journalctl -u cube-app@mygame.service -f     # app-side trace
journalctl -u cubed -f                        # daemon-side trace (CUBED_INPUT_DEBUG on the cubed unit)
```

> **Pad not detected at all?** `cubed` discovers any gamepad by *capability*, and the udev rule that grants it access (`/usr/lib/udev/rules.d/90-cube.rules`) matches the same way — any node udev tags `ID_INPUT_JOYSTICK`. A device udev does not classify as a joystick never gets the ACL. For such a device, copy the example `/usr/share/doc/cubed/examples/91-cube-input.rules` to `/etc/udev/rules.d/` and adapt it. `cubectl doctor` reports missing ACLs.
