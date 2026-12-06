# Glossary & exit codes

## Glossary

| Term | Meaning |
|---|---|
| **cubed** | The daemon and session manager. The *sole* DRM client; owns display, input, brightness, parameter state, and app lifecycle. Runs as the `cube-daemon` user. |
| **libcube** | The C++ SDK (`cube::CubeApp`, `cube::run`). |
| **cubekit** | The Rust SDK (on crates.io). |
| **ledcube** | The Python SDK (`ledcube-py`, a binding over cubekit). |
| **cubego** | The Go SDK. |
| **cube-proto** | The published Rust crates defining the wire protocol and config formats. |
| **cube-gateway** | The companion app's server on the cube (port 8080). |
| **cubectl** | The operator command-line client. |
| **cube-mcp** | MCP server exposing `cubed`'s control surface to AI agents. |
| **cube-midi-bridge** | Translates a MIDI control surface into parameter/preset changes. |
| **cube-app** | The unprivileged system user every app runs as. |
| **cubed group** | Members may use the admin socket (`/run/cube/admin`, mode 0660). |
| **Control plane** | The JSON-over-AF_UNIX protocol between `cubed` and its clients. Two sockets: `/run/cube/ctl` (SEQPACKET, local apps) and `/run/cube/admin` (STREAM/JSON-Lines, operators & remote). |
| **Focused / paused / resident** | The focused app is on screen; paused apps keep running in the background; both are *resident*. `max_resident` caps how many. |
| **Compositor** | The part of `cubed` that layers overlays over the focused app's frame and animates focus transitions. |
| **Overlay** | A layer drawn over the app: system text, the param menu, store previews, or a client overlay. |
| **Event class / subscription** | A named group of admin events (`lifecycle`, `power`, `param`, …) a client subscribes to. |
| **present** | The per-frame message from an app to `cubed`: "buffer *N*, sequence *S* is ready." |
| **Backend** | An SDK's render target, chosen at startup: a desktop window (libcube **SDL**, cubekit **Fallback**), **Local** (on-Pi via `cubed`), **Remote** (over the network). |
| **Schema** | An app's declarative `schema.toml` defining its parameters. Owned/validated by `cubed`; apps never write parameters. |
| **Preset** | A named, saved set of parameter values (built-in, community or user). |
| **Param overlay menu** | The on-cube menu (hold Select + Start) for tuning the focused app's parameters. |
| **Reserved keys** | Back / Home / Power (Player 1's Select / Start / Guide by default) — consumed by `cubed`, never delivered to an app. |
| **DRM/KMS** | The Linux kernel display interface the driver implements. |
| **vkms** | Virtual KMS — a software DRM device used to run `cubed` on a dev machine without the FPGA. |
| **DKMS** | Dynamic Kernel Module Support — how the drivers (`cube-fpga-rpispi-dkms`, `cube-hub75-gpio-dkms`) are built against the running kernel. |
| **Bitstream version** | The FPGA gateware's protocol version, exposed as a DRM property (version checking is not implemented yet). |

## Exit codes

### libcube apps (returned by `cube::run`)

| Code | Meaning |
|---|---|
| `0` | clean shutdown |
| `1` | control connection to `cubed` lost |
| `2` | frame transport unrecoverable error |
| `3` | uncaught exception in `loop()` / `onPause()` / `onResume()` |
| `4` | internal libcube bug |

Setup-phase configuration errors (a bad `CUBE_BACKEND`/`CUBE_HOST` combination) are
thrown out of `cube::run()` *before* the loop starts.

### cubectl

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | generic error |
| `2` | usage error |
| `3` | could not connect to the daemon |
| `4` | protocol error |
| `5` | the daemon returned an error |
| `6` | command timed out |

### cubed error codes

Admin and app requests that fail return `ok: false` with one of these codes:

| Code | Meaning |
|---|---|
| `EBADREQ` | malformed request |
| `EUNKNOWN` | unknown command |
| `ENOAPP` | no such app (not installed, or not known since the last `SIGHUP` scan) |
| `ENOKEY` | no such parameter |
| `ETYPE` | value has the wrong type |
| `ERANGE` | value outside `min`/`max` |
| `EENUM` | value not one of the enum's values |
| `EREADONLY` | parameter is read-only |
| `EEXIST` | already exists |
| `ENOENT` | not found (e.g. preset) |
| `EVERSION` | protocol version not supported |
| `ETIMEOUT` | operation timed out |
| `EBUSY` | resource busy |
| `ENOTRUNNING` | the app is not running |
| `ESCHEMA` | the app's schema is invalid |
| `EPERM` | not permitted for this peer |
