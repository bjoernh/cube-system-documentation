# The MIDI bridge

`cube-midi-bridge` lets you drive the cube's parameters from a physical MIDI control
surface — the knobs, faders, and pads on a controller become live handles on an
app's parameters, with the LEDs and motorised faders reflecting the current values
back. It is a `cubed` client like any other: it connects to the admin socket
(default `/run/cube/admin`) and issues the same parameter and preset commands that
[`cubectl`](cubectl.md) does.

## Running it

With no subcommand, `cube-midi-bridge` runs as a **daemon**: it opens matching MIDI
ports, loads the mappings, and translates incoming MIDI into control-plane commands
until stopped. The helper subcommands exist to build and check mappings:

```sh
cube-midi-bridge monitor [--device PATTERN]   # print incoming MIDI to identify controls
cube-midi-bridge learn   [--append FILE]      # capture one control, emit a [[map]] block
cube-midi-bridge list-ports                   # list available MIDI input ports
cube-midi-bridge validate [FILE]              # check the assembled config, or one controller profile / midi.toml
```

A typical workflow: `list-ports` to find the controller, `monitor` to see which CC
or note each knob sends, `learn` to generate mapping blocks, `validate` to check
them, then run the daemon. The `--dry-run` flag prints the would-be control-plane
commands instead of connecting to `cubed` (LED feedback still drives the real
hardware), which is handy for testing a mapping without a running daemon.

## What MIDI maps to

The bridge understands three kinds of MIDI message and turns each into a
control-plane action:

| MIDI message | Becomes |
|---|---|
| **Control Change (CC)** | a parameter `set` (continuous; latest value wins / coalesced) |
| **Note on/off** | a parameter `set` — `mode = "momentary"` or `"toggle"` |
| **Program Change** | a **preset load** (a fixed `preset`, or `presets[program]`) |

Relative (endless) encoders are supported as well as absolute knobs.

It also drives **LED/fader feedback** the other way: as parameter values change in
`cubed` (from any source — the app, `cubectl`, another controller), the bridge sends
MIDI back to the device so its lights and motor faders track the true state. To
avoid a knob fighting the value it just set ("rubber-banding"), the translator
tracks the last sequence number it saw per parameter and ignores changes whose
`source` is `midi` (its own). On connect it subscribes to `param` events for all
apps.

## Mapping configuration

Mappings are assembled from three roots:

- `--controllers-dir` (default `/usr/share/cube/controllers`) — system-wide
  `[[controller]]` profiles describing a device's knobs/faders (a profile for the
  shipped reference controller is included). The site directory
  `/etc/cube/controllers` is always overlaid on top, so local config overrides
  shipped profiles.
- `--apps-dir` (default `/var/lib/cube/apps`) — per-app bindings at
  `<apps-dir>/<app>/midi.toml`.
- `--schema-dir` (default `/usr/share/cube/apps`) — the app's
  `<app>/schema.toml`, consulted for range and step defaults so a mapping does not
  have to repeat them.

(The old single-file `--config` mode was removed in core 3.2.0.)

The bridge ships as the `cube-midi-bridge` package with a
`cube-midi-bridge.service` unit (user `cube-daemon`, groups `cubed` and `audio`).
Send it `SIGHUP` (`sudo systemctl kill -s HUP cube-midi-bridge`) to reload the mappings and
re-open MIDI ports after plugging in a controller. `--host` / `CUBE_HOST` selects
the admin socket.

Because the bridge reads the same `schema.toml` the app ships (see
[Parameters & presets](parameters.md)), a mapping can name a parameter and let the
schema supply its min/max/step — the knob's physical range is scaled to the
parameter's declared range automatically.
