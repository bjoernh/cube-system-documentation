# Installing the cube system

The whole LED Cube 2.0 system is distributed as Debian packages from a public apt
repository. You do not need any source checkout to run a cube — only to build your
own apps.

| | |
|---|---|
| Repository | `https://apt.64b.de` |
| Suite / component | `stable` / `main` |
| Architectures | `arm64` (cube system and SDKs); the index also lists `armhf`/`amd64` |
| Signing key | `https://apt.64b.de/matrixserver.gpg` (ASCII-armored) |

## 1 · Add the repository

On the cube (Raspberry Pi OS / Debian trixie, arm64):

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.64b.de/matrixserver.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/apt-64b.gpg
echo "deb [signed-by=/etc/apt/keyrings/apt-64b.gpg] https://apt.64b.de stable main" \
  | sudo tee /etc/apt/sources.list.d/led-cube.list
sudo apt update
```

The key is downloaded once and pinned with `signed-by`, so it is only trusted for this
repository. The repository index is signed (`InRelease`); apt verifies it on every update.

## 2 · Install the system

```sh
# the compositor daemon and its CLI
sudo apt install cubed cubectl

# the panel driver for your hardware — pick ONE
sudo apt install cube-fpga-rpispi-dkms      # FPGA + SPI panel controller
sudo apt install cube-hub75-gpio-dkms       # GPIO-driven HUB75 panels (no FPGA)

# the home screen / app launcher
sudo apt install cube-app-launcher
```

Optional packages:

| Package | What it adds |
|---|---|
| `cube-battery-dkms` | battery level, for cubes with a supported pack — see [The battery](battery.md) |
| `cube-gateway` | the companion app's relay (arm64) — see [The companion app](companion-app.md) |
| `cube-bt` | Bluetooth pairing shim for gamepads — see [The Bluetooth pairing wizard](cube-bt.md) |
| `cube-mcp` | the MCP server for AI-assisted control — see [The MCP server](mcp.md) |
| `cube-midi-bridge` | MIDI controller bridge — see [The MIDI bridge](midi-bridge.md) |
| `python3-ledcube` | the Python SDK on the cube — see [Building apps with ledcube](ledcube-py.md) |

Then check the daemon:

```sh
cubectl status
cubectl ls
```

## 3 · Install apps

Apps are ordinary packages named `cube-app-<name>`. Installing one registers it with the
daemon on its next registry scan; after installing a *new* app, tell `cubed` to rescan:

```sh
sudo apt install cube-app-<name>
sudo systemctl kill -s HUP cubed
cubectl ls                     # shows the app names the daemon knows
cubectl launch <name>
```

## 4 · Develop your own apps

Pick an SDK ([Choosing an SDK](choosing-an-sdk.md)):

- **Rust** — `cargo add cubekit` (crates.io). No apt package is needed on your dev machine;
  see [Building apps with cubekit](cubekit.md).
- **C++** — `sudo apt install libcube-dev` on an arm64 Debian trixie machine (or build libcube
  from source elsewhere); see [libcube in a nutshell](libcube.md).
- **Python** — `sudo apt install python3-ledcube` on the cube, or build `ledcube-py` from source
  on your laptop; see [Building apps with ledcube](ledcube-py.md).
- **Go** — cubego is not publicly available yet; see
  [Building apps with cubego](cubego.md).

The C++, Rust and Python SDKs run on your laptop in a desktop window with no cube
attached ([Running apps on your dev machine](dev-rendering.md)), and every SDK
packages to a `.deb` you install exactly like any other app
([Packaging & installing apps](packaging.md)).

## Source availability

The SDKs are open source on GitHub — [`cubekit`](https://github.com/bjoernh/cubekit),
[`libcube`](https://github.com/bjoernh/libcube),
[`ledcube-py`](https://github.com/bjoernh/ledcube-py), the
[app template](https://github.com/bjoernh/cube-app-cpp-template) and the shared wire crates
[`cube-proto`](https://github.com/bjoernh/cube-proto), and so are the kernel drivers
[`cube-fpga-rpispi-drm`](https://github.com/bjoernh/cube-fpga-rpispi-drm) and
[`cube-hub75-gpio-drm`](https://github.com/bjoernh/cube-hub75-gpio-drm) and this
handbook. The system packages themselves (`cubed`, `cubectl`, `cube-mcp`,
`cube-midi-bridge`, the companion) are distributed as binaries only.
