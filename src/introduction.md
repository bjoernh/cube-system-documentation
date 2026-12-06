# LED Cube 2.0 Handbook

This is the practical guide to **LED Cube 2.0** — the software that drives the
cube: a 384×64 RGB display wrapped around six faces, plus a gamepad, sensors, and
audio. If you want to *run* the cube, *tune* what it shows, or *write apps* for it,
you are in the right place.

It explains how the system actually behaves and shows you the commands and 
code to use. When you need the exhaustive,
authoritative detail, the original design documents are reproduced under
[Reference → Specifications](reference/index.md).

## How to read this book

The book follows the system from the bottom up, then hands you the tools:

- **Part I — Understanding the cube.** What Cube 2.0 is and why it exists, how the
  pieces fit together, the display driver, how apps are started, paused, and
  stopped, how several apps stay resident at once, and how to choose an SDK. Read
  this if you are new to the system or operate it.
- **Part II — Building apps with libcube.** Writing an app against the `libcube`
  C++ framework, running it on your laptop before it ever touches hardware, reading
  the gamepad, and exposing tunable parameters. Read this if you are a developer —
  especially if you are porting an app from the old Cube 1.x `matrixserver`.
- **Part III — Building apps with cubekit.** The Rust-native SDK: the same cube and
  the same `cubed` protocol, with `cargo`, `#[derive]`, and an embedded async
  runtime. The path for new apps that have no reason to be C++.
- **The Python and Go SDKs.** `ledcube` (Python, over cubekit) and `cubego`
  (pure Go) get a chapter each.
- **Part IV — Operating the cube.** The `cubectl` command-line tool, the MIDI
  bridge for hardware control surfaces, the MCP server for driving the cube from an
  AI agent, live event subscription, the companion phone app, Bluetooth pairing,
  gamepads and multiplayer, packaging apps into installable `.deb`s, the cube
  simulator, the FPGA-less HUB75 variant, and the project's test and review
  tooling.

## The stack at a glance

Cube 2.0 is assembled from layers, each depending only on the ones beneath it:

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
        D["cubed&nbsp;· cubectl · cube-mcp · cube-midi-bridge"]
    end
    drv["driver — cube-fpga-rpispi.ko&nbsp;(DRM/KMS, SPI → FPGA)<br/>or cube-hub75-gpio.ko&nbsp;(GPIO, no FPGA)"]
    gw["gateware — iCE40 HUB75 panel gateware"]

    apps --> sdk --> core --> drv --> gw
```

A single daemon, **`cubed`**, sits in the middle: it is the only program that talks
to the display, and everything else — apps, the CLI, the MIDI bridge, the AI
bridge, the companion app — talks to `cubed`. Apps link **one** SDK: C++
`libcube`, Rust `cubekit`, Python `ledcube` or Go `cubego`; all speak the same
`cubed` control protocol.

The SDKs, the wire-protocol crates (`cube-proto`), the kernel drivers and the app
template are open source. `cubed` and its tools and the companion app are
distributed as binary packages from the project's apt repository. Understanding the
`cubed`-in-the-middle fact explains most of the design, and
[Architecture](architecture.md) starts there.
