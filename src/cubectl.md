# cubectl

`cubectl` is the command-line client for `cubed`. It connects to the daemon's admin
socket and drives everything an operator needs: starting and stopping apps, reading
and tuning parameters, managing presets, setting brightness, and running
diagnostics. It is the human-facing twin of the [MCP server](mcp.md).

## Connecting

By default `cubectl` talks to the local daemon's admin socket,
`/run/cube/admin`; your user must be in the **`cubed`** group (or use `sudo`).
Global flags (valid on every subcommand):

| Flag | Effect |
|---|---|
| `--host unix:<PATH>` | override `$CUBE_HOST` / the default socket (e.g. an SSH-forwarded admin socket). Only `unix:` is accepted; anything else is a usage error |
| `--json` | emit JSON Lines on stdout, for scripting (not combinable with `--quiet`) |
| `-q`, `--quiet` | suppress non-error output |
| `--no-color` | disable colourised output |
| `--timeout <DURATION>` | per-command timeout (default `5s`; e.g. `200ms`, `10s`). This also ends `watch` and `input watch` — pass a long timeout for a long watch |

To control a cube over the network, forward the admin socket over SSH and point
`--host` at it (same idea as remote rendering in
[dev rendering](dev-rendering.md)).

## Lifecycle commands

```sh
cubectl ls                      # list installed apps, each with its status
cubectl status [APP]            # daemon status (sessions, compositor); with APP only its remote-frame drop counter
cubectl launch APP [--transition EFFECT]   # start (or resume) and focus an app   (alias: start)
cubectl stop [APP]              # stop the active app, or a named one
cubectl focus APP [--transition EFFECT]    # focus an app (resumes if resident, starts it otherwise)
cubectl restart APP             # stop then launch
cubectl switch APP [--transition EFFECT]   # alias of launch
cubectl journal APP [-f] [-l N] # the app's systemd journal (runs journalctl locally; -f to follow, -l N lines, default 50)
```

Under SDS v6 the cube keeps several apps *resident* at once (see
[Resident apps & focus](resident-apps.md)). `status` reports `focused_app`,
`resident_apps` (how many are loaded now), `max_resident` (the cap) and a `per_app`
map giving each running app's `state` (`focused` / `paused` / `starting` /
`stopping`), `pid`, last-focused stamp and pause causes. `ls` lists every installed
app with its status. `launch`, `focus` and `switch` all *resume* an
already-resident app instead of restarting it.

**Transitions.** `--transition EFFECT` animates the focus change. `EFFECT` is one of
`cut`, `crossfade`, `dissolve`, `dip_to_black`, `particle_dissolve` or `push`,
optionally with a duration (`crossfade:400`); animated effects default to 250 ms
and are clamped to 16–2000 ms. The animation plays when the target is already
resident; a cold start simply cuts in.

## Parameters

```sh
cubectl get      APP KEY                 # print one value
cubectl get-all  APP                     # print the whole snapshot
cubectl set      APP KEY VALUE [--ty T]  # set one value
cubectl set-many APP K1=V1 K2=V2 ...     # set several, atomically
cubectl describe APP [KEY]               # print the parameter schema (one key or all)
cubectl watch    APP                     # stream param.changed / params.changed events
cubectl watch    --events CLASS[,…] [--app APP|*] [--interval DUR] [--snapshot]   # any event class (see Event subscription)
```

The value **type is auto-detected** (int, float, bool, string) for `set`; pass
`--ty` (`bool|int|float|string|enum|color|vec2|vec3`) to force it. See
[Parameters & presets](parameters.md) for how values flow through `cubed`.

## Presets

```sh
cubectl preset ls     APP
cubectl preset load   APP NAME
cubectl preset save   APP NAME
cubectl preset rm     APP NAME
cubectl preset export APP NAME           # TOML to stdout
cubectl preset import APP FILE           # FILE, or - for stdin
```

`ls`, `export`, `import`, and `rm` work even when the app is not running.

## Input & gamepad bindings

The tier-2 gamepad surface: inspect connected controllers and edit each one's
per-controller button bindings and stick tuning.

```sh
cubectl input controllers                                    # connected roster (player, name, VID:PID, profile)
cubectl input bindings get   VID:PID [--scope global|game:APP]   # bindings + tuning for a scope
cubectl input bindings set   VID:PID PHYSICAL ACTION [--scope …] # remap a button
cubectl input bindings reset VID:PID [--scope …]                 # clear a scope's bindings to the profile default
cubectl input tuning  set    VID:PID [--dead-zone F] [--stick-dpad-threshold F] [--invert [BOOL]] [--scope …]
cubectl input watch          [--snapshot]                        # stream live decoded controller input (canonical button + raw evdev triple); --snapshot includes the current roster
```

`VID:PID` is the controller's lower-case `vvvv:pppp` USB identity (shown by
`input controllers`). `PHYSICAL` and `ACTION` are canonical button names
(`A`, `B`, `ShoulderLeft`, `DPadUp`, `Start`, …); `ACTION` may be the literal
`unbound` to drop the event. `--scope` is `global` (default) or `game:APP` for a
per-app override; bindings are keyed by VID:PID and persist across reconnects, so
you can edit a controller even while it is unplugged. Reserved keys
(Home/Back/Power) are never bindable — the daemon rejects them (exit `5`). With
`--json` the raw daemon response is passed through. See
[Gamepad profiles & multiplayer input](cube-gamepad.md) for the underlying model.

## System commands

```sh
cubectl brightness [VALUE]      # read, or set 0–255
cubectl blank                   # blank the display (power off the panels)
cubectl wake                    # wake the display
cubectl overlay text STRING [--duration MS | --sticky] [--z N] [--color #RRGGBB]   # show a system text overlay
cubectl overlay clear [--z N]   # remove it
cubectl doctor                  # run all self-diagnostics
cubectl version                 # cubectl's client protocol version
cubectl completion SHELL        # bash | zsh | fish completion script (works offline)
```

`blank` and `wake` are the system-wide power controls (SDS v6 §5.12). Blanking
pauses the focused app (the SDK calls `on_pause` with `blanked: true`) and shows a
black panel without stopping anything; `wake` resumes it. See
[App lifecycle](lifecycle.md#pause-has-two-axes).

`cubectl doctor` is the first thing to run when something is wrong: it checks the
DRM device, bitstream version, controller, udev ACLs, audio, app manifests, polkit
rules, systemd units, `/etc` permissions, the system users, and that each app's
network drop-in matches its manifest — reporting each as ok / warn / fail.

## Output and exit codes

Default output is human-readable and colourised; `--json` switches to JSON Lines for
scripts; `--quiet` suppresses everything but errors. The process exit code tells a
script what happened:

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | generic error (e.g. a file or stdin could not be read) |
| `2` | usage error (bad arguments) |
| `3` | could not connect to the daemon |
| `4` | protocol error (handshake rejected or malformed response) |
| `5` | the daemon returned an error |
| `6` | the command timed out (`--timeout`) |
