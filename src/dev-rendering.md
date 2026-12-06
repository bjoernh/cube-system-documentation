# Running apps on your dev machine

You do not need a cube to develop for the cube. `libcube` selects one of three
**backends** at startup, controlled entirely by environment variables, so the same
binary can render to a window on your laptop, to the real panels over the network,
or to the production display on the Pi — with no code changes.

## The three backends

`cube::run()` selects the backend once at startup. (This chapter describes
libcube; the other SDKs follow the same idea with slightly different rules — see
[Choosing an SDK](choosing-an-sdk.md#what-is-the-same) and their own chapters.)

| Backend | Renders to | Selected when |
|---|---|---|
| **SDL** | a local desktop window: a 3D cube simulator (or a flat 384×64 strip) | default — no relevant env vars set, or `CUBE_BACKEND=sdl` |
| **Local** | the real display via `cubed` on the same machine | `CUBE_BACKEND=local`, or `CUBE_HOST` set on its own (any path) |
| **Remote** | the real cube over the network, from your laptop | `CUBE_BACKEND=remote` (requires `CUBE_HOST` **and** `CUBE_FRAME_HOST`) |

```mermaid
flowchart TD
    Start["app starts"] --> B{"CUBE_BACKEND set?"}
    B -- "sdl" --> SDL["SDL window"]
    B -- "local" --> LOC["Local → cubed at CUBE_HOST"]
    B -- "remote" --> REM["Remote → admin socket + UDP frames"]
    B -- "unset" --> H{"CUBE_HOST / CUBE_FRAME_HOST set?"}
    H -- "neither" --> SDL
    H -- "CUBE_HOST only" --> LOC
    H -- "both" --> REM
    H -- "CUBE_FRAME_HOST only" --> ERR["configuration error"]
```

The three variables:

- **`CUBE_BACKEND`** — `sdl` | `local` | `remote`. If unset, the backend is inferred
  from the others (no `CUBE_HOST`/`CUBE_FRAME_HOST` ⇒ SDL).
- **`CUBE_HOST`** — the AF_UNIX path of `cubed`'s control socket. Defaults to
  `/run/cube/ctl`. For remote use, this is the path of an **SSH-forwarded** socket.
- **`CUBE_FRAME_HOST`** — `host:port` UDP destination for frames, remote only.

> `tcp://` URIs are explicitly rejected: there is no TCP control plane. Remote
> control always goes over an SSH-forwarded Unix socket, which is also the
> authentication boundary.

## SDL: the everyday loop

This is the default and the fastest way to iterate. Just build and run — no daemon,
no Pi:

```sh
./myapp                       # opens a window with a 3D model of the cube
```

The window shows a rotatable **3D cube simulator** (drawn with OpenGL): drag to
orbit, use the mouse wheel to zoom, press `R` to reset the view. If OpenGL is
unavailable it falls back to the flat strip view.

| Variable | Effect |
|---|---|
| `CUBE_SDL_MODE=strip` | use the flat 384×64 strip of the six faces instead of the 3D view |
| `CUBE_SIM_SIZE` | 3D window size in pixels (default 720, 128–4096) |
| `CUBE_SDL_SCALE` | pixel scale of the strip view |
| `CUBE_SCHEMA_PATH` | where to read `schema.toml` (default: `./schema.toml`) |

The SDL backend also **seeds your parameter defaults from `schema.toml`** so the app
behaves as it would on hardware. For headless environments (CI, a server over SSH),
use the strip view with SDL's dummy video driver:

```sh
CUBE_SDL_MODE=strip SDL_VIDEODRIVER=dummy ./myapp
```

## Local: on the Pi, the production path

When the app runs *on the cube* as a packaged systemd service, the unit sets
`CUBE_BACKEND=local` for you (see [App lifecycle](lifecycle.md)). libcube's
`LocalBackend` then connects to `cubed` at `/run/cube/ctl` over a `SOCK_SEQPACKET`
socket and hands it framebuffers as sealed `memfd`s passed by `SCM_RIGHTS`
(zero-copy). You rarely set this by hand except when running an app manually on the
Pi in dev mode.

## Remote: render here, display there

The remote backend is the developer power-tool: your app's `loop()` runs on your
laptop (fast CPU, your debugger) while the pixels light up on the real cube across
the LAN. Control goes over an SSH-forwarded Unix socket; frames go over UDP.

First enable the frame receiver on the cube. It is **off by default** and bound to
loopback, so in `/etc/cube/system.toml` set:

```toml
[remote_render]
enabled = true
bind = "0.0.0.0"     # or the cube's LAN address; cubed logs a warning for non-loopback binds
port = 2017
```

and restart `cubed` (`sudo systemctl restart cubed`). Then, on your laptop:

```sh
# 1. forward cubed's admin socket from the Pi to a local path
ssh -L /tmp/cube-admin.sock:/run/cube/admin cube.local

# 2. in another shell, point the app at the forwarded socket + the Pi's frame port
export CUBE_BACKEND=remote
export CUBE_HOST=/tmp/cube-admin.sock        # the SSH-forwarded admin socket
export CUBE_FRAME_HOST=cube.local:2017       # UDP frame destination
./myapp
```

Frames are packed RGB565 and sent one UDP datagram per frame to `CUBE_FRAME_HOST`;
the control channel and the frame channel are correlated by a one-shot session
token. Each frame waits up to ~250 ms for its ack and then carries on without
stalling; sends that fail are counted as drops, and `cubed` keeps only the latest
frame (latest-frame-wins), matching how the real display behaves. If the transport
is silent for ~30 s the app exits with code `2`.

To see latency and drop counters in `cubectl status` while developing, opt in with
`cube::publishStats(true)` (a no-op on the SDL backend).

## Picking the right one

- **Writing game logic, drawing, tuning visuals?** SDL. Instant, local, no Pi.
- **Verifying it really works on the panels, but iterating from your laptop?**
  Remote.
- **Final check as a packaged app, or reproducing a hardware-only issue?** Install
  it and let systemd run it Local. See [App lifecycle](lifecycle.md).
