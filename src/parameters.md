# Parameters & presets

Most apps have knobs — a speed, a colour, a density, a mode. In Cube 2.0 those
**parameters are owned by `cubed`, not by the app.** The app declares what
parameters exist in a static file; `cubed` holds the authoritative current values,
validates every change, persists them, and hands the app a read-only snapshot each
frame. This is the deliberate fix for the Cube 1.x problem where an app's idea of a
value and a controller's idea of it could silently drift apart.

## The schema is a file, not code

Each app ships a declarative **`schema.toml`** next to its binary (installed at
`/usr/share/cube/apps/<name>/schema.toml`). There are **no runtime
`registerFloat()` calls** — the schema is fixed at build time. A parameter looks
like:

```toml
schema_version = 1

[params.speed]
key = "speed"
type = "float"
default = 1.0
min = 0.1
max = 5.0
step = 0.1
unit = "x"

[params.speed.ui]
group = "Motion"
label = "Speed"
description = "Animation speed multiplier"

[params.mode]
key = "mode"
type = "enum"
default = "calm"
values = ["calm", "wild"]
```

The file needs a top-level `schema_version`, and every `[params.X]` table repeats
its name as `key`. Supported `type`s are **bool, int, float, string, enum, color,
vec2, vec3**. Per-parameter fields: `default` (required), `min`/`max`/`step`,
`unit`, `values` (for `enum`), `required` (default `true`), `readonly`, and
`shareable` (default `true` — only shareable params are persisted, see below).
UI metadata — `group`, `label`, `description` — goes in a nested `ui` table; at
the top level of the param it is ignored. The SDKs (cubekit, ledcube, cubego) can
generate this file from code, see their chapters. `cubed` validates the schema
on load (e.g. `min ≤ max`, an enum must list its values) and validates every
incoming change against it.

## Reading parameters in an app

Apps **never write** parameters — they read an atomic, per-frame snapshot through
`app.params()`:

```cpp
bool loop() override {
    float speed = params().getFloat("speed");
    bool  trails = params().getBool("trails");
    // ... use them this frame ...
    return true;
}
```

The app-facing read API is four typed getters — `getBool`, `getInt`, `getFloat`,
`getString` — plus `seq()`, a monotonic counter that bumps on every change so you
can detect "something was retuned" cheaply. Reads never lock and never tear: the
whole snapshot is swapped atomically between frames, so every value you read in one
`loop()` is mutually consistent. An unknown key or a type mismatch throws
`UnknownParamError`.

> The richer schema types — `color`, `vec2`, `vec3` — exist primarily for external
> control surfaces and UIs (the launcher, `cubectl`, the MIDI bridge). The current
> app-side `Params` getters are the four scalar/string accessors above; an `enum`
> reads back as its string value via `getString`.

## Who changes parameters

Everything *except* the app:

- **`cubectl set` / `set-many`** — from the command line. See [cubectl](cubectl.md).
- **The launcher UI** — on the cube itself.
- **L1 / R1** — for non-game apps that ship a schema, Player 1's shoulder buttons
  cycle through the app's presets. An app opts out with
  `[gamepad] l1r1_preset_switching = false` in its `schema.toml`.
- **The companion app** — from a phone. See [The companion app](companion-app.md).
- **The param overlay menu** — live tuning over the running app, on the cube
  itself, with the gamepad. See below.
- **The MIDI bridge** — a knob on a hardware controller. See
  [The MIDI bridge](midi-bridge.md).
- **The MCP server** — an AI agent. See [The MCP server](mcp.md).

Each change is validated by `cubed`, applied to the authoritative store (bumping
`seq`), published to the running app as a fresh snapshot, and — if the parameter is
`shareable` — written to the app's user config
(`/var/lib/cube/apps/<name>/config.toml`, debounced by about 2 s). A `set-many`
applies all of its values atomically and bumps `seq` exactly once.

## The param overlay menu

Hold **Select + Start for two seconds** (Player 1) while any app is focused and
`cubed` opens a translucent menu over the front and right faces — the app keeps
running (and rendering) underneath. The menu's rows are generated at runtime
from the focused app's `schema.toml`, so it works identically for every SDK
(libcube, cubekit, Python) with **zero app code**:

- **int / float** → a slider (or a `‹ ›` stepper when the param declares no
  min/max); **bool** → a toggle; **enum** → a value cycler. `string`, `color`,
  `vec2`, `vec3` are not editable in v1. `readonly` params show greyed-out.
- **Dpad up/down** moves the highlight, **left/right** adjusts in place (hold
  to autorepeat), **A** resets the highlighted param to its manifest default,
  **X** closes the menu.
- Every adjustment goes through the exact same validated store path as
  `cubectl set` — the app reacts live, the change persists, and a
  `param.changed` event is published with `source: "menu"`. External changes
  (a `cubectl set`, a MIDI knob) update the open menu too.

While the menu is open it holds a **modal input grab**: the app receives no
gamepad input (with a clean synthetic-release seam on open and close, so no
stuck keys), but the reserved Back/Home keys still work — and close the menu
first. If the focused app has no schema, or the launcher / a remote session is
focused, the chord shows a "no adjustable parameters" notice instead.

One deliberate input change ships with this feature: reserved **Back and Home
fire on key release** (not press) so the chord can form. A tap feels the same;
an aborted chord simply fires both keys' actions in the order you release
them. The chord buttons, hold duration, and exit key are configurable in
`/var/lib/cube/gamepad-bindings.toml` under `[system.param_menu]`.

Rust apps must be built against **cubekit ≥ 0.4.2** (current: 0.5) to receive
menu-sourced updates live — older versions cannot decode the `"menu"` change
source and drop the event.

## Presets

A **preset** is a named, saved set of parameter values. Presets live in three
places:

| Origin | Location | |
|---|---|---|
| built-in | `/usr/share/cube/apps/<name>/presets/` | shipped read-only with the app |
| community | `/var/lib/cube/apps/<name>/presets/community/` | imported from the app store's shared presets (via the companion) |
| user | `/var/lib/cube/apps/<name>/presets/` | created by the operator |

When names collide, user beats community beats built-in. Deleting a built-in
preset leaves a `.deleted` tombstone in the user directory, so it stays hidden
after an app upgrade. You manage them with `cubectl preset` (or the equivalents on the MIDI
bridge and MCP server):

```sh
cubectl preset ls    myapp
cubectl preset save  myapp calm          # snapshot current values as "calm"
cubectl preset load  myapp calm
cubectl preset rm    myapp calm
cubectl preset export myapp calm > calm.toml
cubectl preset import myapp calm.toml
```

`list`, `export`, `import`, and `delete` work **even when the app is not running** —
they operate on files on disk. Importing validates against the schema and warns on
mismatches (a missing key, a value that had to be clamped, a dropped unknown key,
or a type mismatch) rather than failing silently. Saved presets are written with a
temp-file-then-rename so an interrupted save never corrupts an existing preset.
