# Architecture

The whole system is organised around one idea: **`cubed` is the only program that
talks to the display.** Everything else — apps, the CLI, the MIDI bridge, the AI
bridge — is a client of `cubed`. Once you internalise that, the rest of the design
follows naturally.

## The layers

```mermaid
flowchart TD
    subgraph apps["apps"]
        A["launcher · template&nbsp;(in-tree) · games &amp; visualizers&nbsp;(own repos)"]
    end
    subgraph sdk["sdk &nbsp;·&nbsp; an app links one"]
        L["libcube&nbsp;(C++)"]
        K["cubekit&nbsp;(Rust)"]
        PY["ledcube&nbsp;(Python)"]
        GO["cubego&nbsp;(Go)"]
    end
    subgraph core["core"]
        D["cubed"]
        CTL["cubectl"]
        MCP["cube-mcp"]
        MIDI["cube-midi-bridge"]
        CTL --> D
        MCP --> D
        MIDI --> D
    end
    DRV["driver — cube-fpga-rpispi.ko&nbsp;(DRM/KMS)"]
    GW["gateware — iCE40 HUB75 panel gateware"]
    HUB["driver — cube-hub75-gpio.ko&nbsp;(DRM/KMS, FPGA-less)"]

    A --> sdk
    sdk --> D
    D --> DRV --> GW
    D -. "alternative hardware" .-> HUB
```

Each layer depends only on the ones below it. An app links one SDK (`libcube`,
`cubekit`, `ledcube` or `cubego`); the SDK talks to `cubed`; `cubed` is the sole client of the kernel DRM
driver; the driver pushes pixels to the FPGA, which lights the panels. The cube can
keep **several apps resident** at once (one *focused*, the rest *paused*) — see
[Resident apps & focus](resident-apps.md).

## The components

- **`cubed`** — the daemon and session manager. It is the *sole DRM client*: it
  owns the display, owns input devices, owns brightness, supervises app lifecycle,
  holds the authoritative parameter state, and routes all control traffic. It runs
  as the dedicated `cube-daemon` system user.
- **`libcube`** — the C++ framework an app can link against. It provides the drawing
  surface, hides the difference between rendering on real hardware and rendering to
  a window on your laptop, exposes the gamepad/IMU/audio, and gives the app a
  read-only snapshot of its parameters each frame. See [Part II](libcube.md).
- **`cubekit`** — the Rust-native SDK: the same role as `libcube` for apps written
  in Rust (`cargo`, `#[derive(Params)]`, an embedded async runtime), speaking the
  same `cubed` protocol. It targets SDS v6 only. New apps that needn't be C++ should
  prefer it. See [Part III](cubekit.md), and [Choosing an SDK](choosing-an-sdk.md)
  for when to use which.
- **`ledcube`** (`ledcube-py`) — the Python SDK, a binding over cubekit with a
  numpy pixel strip. See [Building apps with ledcube](ledcube-py.md).
- **`cubego`** — the Go SDK, a pure-Go client of the `cubed` protocol (no cgo).
  See [Building apps with cubego](cubego.md).
- **`cube-proto`** — the published Rust crates that define the wire protocol and
  the config/manifest/schema formats (`cube-proto`, `cube-config`,
  `cube-presets`, `cube-admin-client`). `cubed`, `cubekit` and the companion all
  build on them.
- **`cubectl`** — the command-line client for operators. See [cubectl](cubectl.md).
- **`cube-fpga-rpispi.ko`** — the kernel DRM/KMS driver for the production
  FPGA-over-SPI display. See [The display driver](driver.md).
- **`cube-hub75-gpio.ko`** — the alternative DRM/KMS driver for the FPGA-less
  variant that drives the panels straight from the Pi's GPIO. See
  [Provisioning a HUB75-GPIO cube](hub75-gpio-provisioning.md).
- **`cube-midi-bridge`** — translates a MIDI control surface into parameter changes.
  See [The MIDI bridge](midi-bridge.md).
- **`cube-mcp`** — exposes `cubed`'s control surface to AI agents over MCP. See
  [The MCP server](mcp.md).
- **The companion app** (`cube-gateway`) — a phone/browser remote served by the
  cube itself. See [The companion app](companion-app.md).

`cubed`, `cubectl`, `cube-mcp`, `cube-midi-bridge` and the companion are
distributed as binary Debian packages; the SDKs, `cube-proto`, the drivers and the
app template are open source.

## How a frame reaches the screen

Apps never touch the display. Instead:

1. On startup, an app registers one or more shared-memory **buffers** with `cubed`
   (passed as file descriptors over the control socket). This happens once.
2. Each frame, the app draws into a buffer and sends a small **`present`** message:
   "buffer *N*, sequence *S* is ready."
3. `cubed`'s **compositor** takes the focused app's frame as the base layer, draws
   any overlays on top (system text, the parameter menu, store previews, client
   overlays) and animates focus **transitions** (crossfade, dissolve, push, …),
   then commits the result atomically to the driver.

```mermaid
sequenceDiagram
    participant App as App (libcube / cubekit)
    participant Cubed as cubed
    participant DRM as DRM driver → FPGA
    Note over App,Cubed: once, at startup
    App->>Cubed: register buffers (FDs via SCM_RIGHTS)
    loop every frame
        App->>App: draw into buffer N
        App->>Cubed: present { buffer N, seq S }
        Cubed->>DRM: compose layers, atomic commit
        Cubed-->>App: buffer.release / present ack
    end
```

Because `cubed` holds the only DRM handle, a misbehaving or crashed app can never
wedge the display — it never held the display resource in the first place. This is
the single most important property the architecture buys.

## The control plane

All non-frame communication is JSON messages over **AF_UNIX sockets** — there is no
TCP control listener. `cubed` exposes two sockets:

| Socket | Type | Who connects | Purpose |
|---|---|---|---|
| `/run/cube/ctl` | `SOCK_SEQPACKET` | local supervised apps | register, pass buffer FDs (`SCM_RIGHTS`), `present`, read params |
| `/run/cube/admin` | `SOCK_STREAM` (JSON Lines) | `cubectl`, MIDI/MCP bridges, remote dev | everything an operator does |

```mermaid
flowchart LR
    App["apps&nbsp;(cube-app user)"] -- "SEQPACKET" --> CTL["/run/cube/ctl"]
    CLI["cubectl"] -- "STREAM (JSON Lines)" --> ADM["/run/cube/admin"]
    Bridges["cube-mcp · cube-midi-bridge"] --> ADM
    Remote["remote dev&nbsp;(SSH-forwarded)"] --> ADM
    CTL --> Cubed["cubed"]
    ADM --> Cubed
```

Peers are authenticated by the kernel: `cubed` reads `SO_PEERCRED` to learn the
connecting process's UID and classifies it. `/run/cube/ctl` accepts only the
`cube-app` and `cube-daemon` users (and root); `/run/cube/admin` is mode 0660, so
any user in the **`cubed`** group can issue admin commands. There is no password layer —
for **remote** control you SSH-forward the admin socket, and SSH *is* the
authentication boundary.

Messages come in three kinds: a **request** (carries an `id` and a command), a
**response** (echoes the `id`, reports `ok`/`error` and an optional result), and an
**event** (no `id` — an unsolicited notification like `param.changed` or
`app.started`). The maximum message size is 64 KiB.

Separately from the control plane, `cubed` can accept **remote frames** over UDP
(`[remote_render]` in `system.toml`, port 2017, **off by default**): a process on
another machine registers over the admin socket with `register {mode:"remote"}` and
streams frames, so you can render on a laptop and display on the cube.

> **A note on internals.** The original design called for `cubed` to be a single
> async reactor with no locks. The shipped daemon instead uses a **thread per
> connection** for the app socket (`/run/cube/ctl`), tokio tasks for admin
> connections, and services shared behind `Arc`. This is a deliberate, functional
> simplification; it does not change anything you observe from the outside, but it
> is worth knowing if you read the source. The
> [deviation report](reference/deviation-report.md) (item B1) tracks this.
