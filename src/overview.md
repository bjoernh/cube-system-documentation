# What is Cube 2.0?

Cube 2.0 is a ground-up rewrite of the software that drives the LED cube, with a
Rust core and app SDKs for C++, Rust, Python and Go. The
hardware is a cube whose six faces are tiled with RGB LED panels — presented to
software as a single **384×64 RGB565** surface — together with gamepads (up to
eight players), an inertial measurement unit (IMU) and a microphone.

The job of the software is to put pixels on those panels reliably, let one app at a
time take the screen, route the controller and sensors to it, and make all of that
controllable and tunable from the outside. Cube 2.0 does this by leaning on
standard Linux subsystems instead of reinventing them.

## Why replace Cube 1.x?

The previous system — `matrixserver` plus the `libmatrixapplication` app library —
worked, but it had accumulated structural problems that made it fragile and
expensive to extend:

- **App switching was unreliable.** There was no supervisor that owned the screen
  and could guarantee that stopping one app and starting another actually
  happened. A wedged app could take the display down with it.
- **Parameters over the network were fragile.** Tunable values were pushed around
  between processes with no single owner, so it was easy for an app's idea of a
  value and the controller's idea of it to drift apart.
- **Rendering, sensors, and display were tangled together.** The display path
  reimplemented buffer management by hand instead of using the kernel's, and sensor
  and audio handling were coupled into the same code.
- **Every new capability was expensive.** Adding a feature meant writing bespoke
  code rather than wiring up an existing Linux facility.

Cube 2.0 addresses each of these by borrowing from the Linux toolbox:

| Concern | Cube 1.x | Cube 2.0 |
|---|---|---|
| Display | bespoke buffer management | **DRM/KMS** kernel driver |
| App lifecycle | ad-hoc | **systemd** service supervision |
| Sensors (IMU) | custom | **IIO** |
| Audio / MIDI | custom | **ALSA** |
| Gamepad / buttons | custom | **evdev** |
| Parameters | pushed between peers | **owned by one daemon** (`cubed`) |

## What carries over, and what doesn't

The goal was to make Cube 2.0 *familiar to app authors* without preserving any of
the old plumbing:

- **The app-level drawing API is largely preserved** (in libcube). If you wrote 3D/2D drawing
  code against `matrixserver`, the shapes, colours, geometry helpers, and per-face
  drawing calls look almost the same in `libcube`. Porting an app is mostly
  mechanical — see [Porting from Cube 1.x](reference/porting-to-cube-2.0.md).
- **Everything below the app is new.** The wire protocol, the process model, how
  apps are launched, how parameters are declared, and how frames reach the display
  are all completely different. **There is no backward compatibility with Cube 1.x
  wire protocols** — a 1.x app must be recompiled against libcube, not merely
  reconnected.

If you just want a cube running, start with
[Installing the cube system](installing.md). If you are coming from Cube 1.x as a
developer, read [libcube in a nutshell](libcube.md) next; for a new app, see
[Choosing an SDK](choosing-an-sdk.md). If you want to understand how the system
is put together, continue to [Architecture](architecture.md).
