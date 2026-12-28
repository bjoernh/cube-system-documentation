# App lifecycle

The cube shows **one app at a time** — the *focused* app — but under SDS v6 it can
keep **several apps resident** at once: the focused one plus a few that are paused
in the background, ready to resume instantly when you switch back. (The launcher is
just another app.) Starting, pausing, stopping, and switching apps is `cubed`'s
job, and it does it by driving **systemd** rather than forking processes itself.

This chapter follows a *single* app through its states and the hooks it receives.
The companion chapter [Resident apps & focus](resident-apps.md) covers the
*multi-app* side — how many stay resident, and which one gets evicted when. Why a
broken app can't take the system down with it is explained here too.

## Apps are systemd services

Each installable app is a systemd **template instance**:
`cube-app@<name>.service`. `cubed` (running as `cube-daemon`) asks systemd to start
and stop these units over the D-Bus API; systemd does the actual supervising. The
unit runs the app as the unprivileged **`cube-app`** user, with a tight sandbox.

The key lines of the unit — installed as
`/usr/lib/systemd/system/cube-app@.service` by the `cubed` package — are worth
seeing, because they encode several hard-won decisions (the real file has more:
`Requires=`/`After=cubed.service`, per-app `RuntimeDirectory=`/`StateDirectory=cube/apps/%i`,
`PrivateTmp`, `ProtectHome`, `ProtectKernel*`, `LimitNOFILE=1024`, …):

```ini
[Service]
ExecStart=/usr/libexec/cube/apps/%i
User=cube-app
Group=cube-daemon
SupplementaryGroups=audio cubed
KillSignal=SIGTERM
TimeoutStopSec=1
Restart=no
Environment=CUBE_BACKEND=local          # force libcube to talk to cubed, not open an SDL window
DevicePolicy=closed
DeviceAllow=char-alsa rw                 # audio…
DeviceAllow=char-iio  rw                 # …and IMU sensors — but NO drm, evdev, or backlight
# Sandbox
NoNewPrivileges=yes
ProtectSystem=strict
RestrictAddressFamilies=AF_UNIX
# Resource caps
MemoryMax=256M
CPUQuota=200%
TasksMax=64
```

Things to note:

- **No display, input, or brightness access.** Apps get audio and IIO sensors and
  nothing else hardware-wise. They reach the screen and the gamepad only *through*
  `cubed` over the control socket. This is what makes the "sole DRM client"
  guarantee enforceable, not just conventional.
- **`CUBE_BACKEND=local`** tells libcube to connect to `cubed`. Without it, libcube
  would default to opening a desktop SDL window (see [dev rendering](dev-rendering.md)).
- **Device access uses subsystem groups (`char-alsa`, `char-iio`), not path
  globs.** A glob like `/dev/snd/*` looks right but does *not* grant cgroup device
  access, so ALSA would fail to open the card. (This was a real bug; the comment in
  the unit preserves the lesson.)
- **`RestrictAddressFamilies=AF_UNIX`** — an app can use Unix sockets (to reach
  `cubed`) but cannot open the network by default. An app that needs the network
  declares `[requires] network = true` in its manifest **and** ships a
  `cube-app@<name>.service.d/50-network.conf` drop-in that relaxes the restriction;
  `cubectl doctor` checks that the two agree.
- **Other permissions work the same way.** For I²C, SPI, GPIO or low ports, see
  [Granting an app extra permissions](packaging.md#granting-an-app-extra-permissions).

## The states

A session moves through a small state machine. `cubed` tracks one of these per
running app:

```mermaid
stateDiagram-v2
    [*] --> Starting: launch (StartUnit)
    Starting --> Focused: register (PID-checked)
    Focused --> Paused: focus.lost
    Paused --> Focused: focus.gained
    Focused --> Stopping: stop / crash
    Paused --> Stopping: stop / crash / LRU eviction
    Starting --> Stopping: register timeout
    Stopping --> [*]
```

- **Starting** — the unit was started; `cubed` is waiting for the app to register.
- **Focused** — registered and holding focus. Exactly one app is focused at a time;
  it receives display submissions and input.
- **Paused** — registered and *resident*, but not focused. The process keeps
  running; it just gets no input and its frames are dropped. Resuming is instant.
- **Stopping** — `StopUnit` was issued; `cubed` is waiting for the unit to go away.

Blanking the display does **not** change a session's state in `cubed` — a blanked
focused app is still *Focused*. The SDKs report the blank to the app as a pause
cause (see [Pause has two axes](#pause-has-two-axes)).

## Launching an app

A launch is **transactional** — `cubed` makes sure the screen is never left in an
ambiguous state:

1. **Validate** the requested app name against the installed manifests.
2. If the app is **already resident**, this is just a focus switch — `cubed` resumes
   it without restarting (no new process). Otherwise:
3. **Pause the currently focused app** and, if the resident cap (`max_resident`) is
   full, **evict** the least-recently-used paused app (see
   [Resident apps & focus](resident-apps.md)).
4. **`StartUnit`** the new `cube-app@<name>.service` over sd-bus → state **Starting**.
5. **Focus.** A launch requested over the app socket (by the launcher) focuses the
   new session immediately. A launch requested over the admin socket (`cubectl`,
   MCP, the companion) leaves it *Starting* and commits focus when the app
   registers. Either way, cubed validates the registering process's PID against
   the unit's systemd `MainPID`.
6. **Wait for the app to register** on the control socket, up to a fixed 3 s
   timeout. On success `cubed` emits an **`app.started`** event; if the app never
   registers in time, the launch fails.

`cubed` learns which apps are installed by scanning
`/usr/share/cube/apps/*/manifest.toml` **at startup and on `SIGHUP`** only. After
installing a new app package, run `sudo systemctl kill -s HUP cubed` (no restart
needed) or the new app is unknown (`ENOAPP`). A `SIGHUP` also reloads
`system.toml` and emits `config.reloaded`.

## Stopping, switching, and crashing

Stop, switch, and crash all converge on the same safe path:

- On **stop** (an operator command, or focus moving elsewhere), `cubed` marks the
  app *stopping* and **queues the launcher frame within one vblank**. From that
  moment, frames from the stopping app are dropped — the user sees the launcher
  immediately, regardless of what the dying app does next.
- It then asks systemd to stop the unit: **SIGTERM**, and after
  `TimeoutStopSec=1` second, **SIGKILL**. An app gets one second to clean up.
- A **crash** is detected either as the unit failing (`app.stopped` with reason
  `failed`) or as EOF on the app's control connection (reason `control_lost`), and
  is handled exactly like a stop. There is nothing special an app must do to crash
  safely.

Because the app never held the display, "stuck app" and "crashed app" are the same
benign event from the system's point of view.

## Lifecycle hooks, from inside an app

From inside an app, these transitions surface as lifecycle hooks. The SDKs expose
the same shape (Python and Go follow cubekit's names; see their chapters):

| When | libcube (C++) | cubekit (Rust) |
|---|---|---|
| once, before the first frame | `onStart()` | `init()` |
| every frame | `loop()` | `frame()` |
| the app is paused | `onPause()` | `on_pause(causes)` |
| the app resumes | `onResume()` | `on_resume()` |
| the process is shutting down | `onStop()` | `on_stop()` |

See [libcube in a nutshell](libcube.md) and [Building apps with
cubekit](cubekit.md) for how to use them.

### Pause has two axes

An app is *running* (drawing, getting input) only when it is **both focused and the
display is awake**. Two independent things can therefore pause it:

- **focus** — another app took the foreground (`focus.lost`), or it came back
  (`focus.gained`);
- **power** — the display was blanked (`blank`) or woken (`wake`), system-wide.

cubekit reports *why* in `on_pause(PauseCauses { focus_lost, blanked })`:

| `focus_lost` | `blanked` | what happened |
|:---:|:---:|---|
| `true` | `false` | another app was focused; you are resident in the background |
| `false` | `true` | the whole display was blanked while you held focus |
| `true` | `true` | you lost focus *and* the display is blanked |

`on_pause` fires once, when the **first** cause appears; `on_resume` fires once,
when the **last** cause clears. Causes changing while you are already paused do not
re-fire the hook. (libcube's `onPause()`/`onResume()` are the same edges without the
cause argument.)

### Graceful stop

A stop is a `SIGTERM` (the unit's `KillSignal`), and the SDK turns it into a clean
shutdown within the one-second budget:

```mermaid
sequenceDiagram
    participant SD as systemd
    participant App as App (SDK runtime)
    SD->>App: SIGTERM
    Note over App: if still running, pause first
    App->>App: on_pause(focus_lost: true)
    App->>App: on_stop()
    App-->>SD: exit 0 (well under TimeoutStopSec=1)
```

If the app was still running, it is paused **before** `on_stop` (so a single
code path handles "lost the foreground" and "going away"); an already-paused app
goes straight to `on_stop`. After `TimeoutStopSec=1` an app that has not exited is
`SIGKILL`ed — but because it never held the display, that is still safe.

## Running an app by hand (dev mode)

During development you don't have to go through systemd. `cubed` accepts a
**dev-mode** registration: run the app binary yourself (as the `cube-app` user) and
libcube connects to `cubed` directly, skipping `StartUnit`. This is how you iterate
on a real Pi without packaging the app first. The [dev rendering](dev-rendering.md)
chapter covers the backend/env-var details.
