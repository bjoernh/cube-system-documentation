# The MCP server

`cube-mcp` exposes `cubed`'s control surface to AI agents over the **Model Context
Protocol (MCP)**. It is a small stdio server that wraps the same admin socket
`cubectl` uses, presenting each control-plane operation as an MCP **tool**. Point an
MCP-capable agent at it and the agent can list and launch apps, read and tune
parameters, manage presets, set brightness, run diagnostics, and watch events —
most of the `cubectl` surface, as callable tools (there are no tools for
blank/wake, overlays, input watch or the journal).

## What it can and cannot do

`cube-mcp` controls the daemon; it does **not** see the screen or press buttons. It
has no access to the framebuffer and no input tools. To give an agent eyes and
hands, combine it with a way to capture the display (`cubed --capture-on-present`
writes every presented frame to disk) and a way to press buttons (a virtual
uinput gamepad, or the admin verb `input.inject`).

## The tools

The server exposes **18 tools**, one per control-plane operation:

| Tool | Purpose |
|---|---|
| `cube_list` | list the apps `cubed` knows about |
| `cube_status` | daemon status, or one app's status (`app` optional) |
| `cube_launch` | launch (start) an app |
| `cube_stop` | stop an app (omit `app` to stop the active one) |
| `cube_focus` | focus an app (resumes it if resident, starts it otherwise) |
| `cube_restart` | restart an app (stop then launch) |
| `cube_get` | read one parameter value |
| `cube_get_all` | read all parameter values for an app |
| `cube_set` | set one parameter (optional `type` hint) |
| `cube_set_many` | set several parameters atomically |
| `cube_describe` | the parameter schema (one `key`, or the whole schema) |
| `cube_preset` | preset `action`: `list`/`current`/`load`/`save`/`delete`/`export`/`import` |
| `cube_brightness` | read brightness, or set it when `value` (0–255) is given |
| `cube_doctor` | run `cubed`'s self-diagnostics |
| `cube_watch` | collect a bounded batch of cubed events. Pass an `events` selector (`lifecycle`/`power`/`telemetry`/`brightness`/`param`, or specific event names; `app` may be `*`) to watch the admin event stream — with optional `interval_ms` (telemetry cadence) and `snapshot` (baseline) — or omit `events` to watch just that `app`'s parameter changes. `app` is always required. Bounded by `max_events` (default 16, max 1000) and `timeout_ms` (default 3000, max 60000) |
| `cube_input_controllers` | list the connected game controllers and their VID:PID identities |
| `cube_input_bindings` | get/set/reset a controller's button bindings (`action`: `get`/`set`/`reset`; `scope`: `global` or `game:APP`) |
| `cube_input_tuning` | set a controller's stick tuning (`dead_zone` / `stick_dpad_threshold` / `invert`; partial — only given fields change) |

Tools return pretty-printed JSON (or an error string). `cube_watch` is the one
time-bounded tool: it gathers events up to a maximum count or a timeout and then
returns, so an agent never blocks indefinitely.

## Running it

`cube-mcp` is a stdio MCP server (package `cube-mcp`), so it is launched by the
agent/host per the usual MCP convention and talks to `cubed` over the admin socket.
Options: `--host unix:<PATH>` / `CUBE_HOST` (default `/run/cube/admin`) and
`--timeout-ms` / `CUBE_MCP_TIMEOUT_MS` (default 5000). To drive a cube from your
laptop, run it on the cube over SSH (`ssh cube@<cube> cube-mcp` as the MCP
command), or forward the admin socket and point `--host` at it. Because it speaks the same admin protocol
as `cubectl`, anything you can express on the command line you can express as a tool
call, and vice versa — they are two front-ends over one control plane.
