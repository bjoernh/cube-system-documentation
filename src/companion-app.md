# The companion app

> **Status:** shipping — package `cube-gateway` (cube-companion 0.4.4).
> Distributed as a binary package; the source is not public.
> **Depends on:** `cubed` with admin protocol ≥ 1.2
> ([event subscription](cube-event-subscription.md)) and `cube-bt` for Bluetooth
> pairing.

The companion app is a phone/desktop **web app** for everyday control of the cube:
launch apps, tune parameters, manage presets, set brightness, pair gamepads, play
with your phone as a controller, and browse the app store — without a controller
and without a terminal. It is served by the cube itself, so there is nothing to
install on the phone.

Conceptually it is **one more front-end over the same control plane** as the
launcher, [`cubectl`](cubectl.md), [the MIDI bridge](midi-bridge.md) and
[`cube-mcp`](mcp.md): everything it does is an admin-socket operation of `cubed`.

## Getting started

```sh
sudo apt install cube-gateway       # pulls in cube-bt and avahi-daemon
```

On first install the package writes `/etc/cube/gateway.toml` with a **randomly
generated access token** and prints it. To see it again later:

```sh
sudo grep '^token' /etc/cube/gateway.toml
```

Then open **`http://<cube-hostname>.local:8080/`** in a browser on the same
network and enter the token once. The cube also advertises itself over mDNS /
DNS-SD as `_cube._tcp` on port 8080 ("LED Cube on *hostname*").

## What it can do

The web UI has five tabs plus a few full-screen views:

- **NOW** — what's running: the focused app, its live FPS, its parameters
  (rendered from the app's schema: sliders, toggles, enum pickers, colour
  pickers), its presets, and brightness. Parameters are hidden when a system app
  (e.g. the launcher) is focused.
- **Animations** and **Arcade** — the installed apps by kind; tap to launch.
  Apps with a preview GIF show an isometric 3D preview of the cube.
- **Gamepad** — turns the phone into a controller. The gateway creates a virtual
  gamepad on the cube (it identifies as an 8BitDo Zero, so it gets the standard
  profile and a normal player seat); only one phone at a time holds this slot.
  The Guide button is not exposed.
- **Store** — browse, install and update apps from the app store, preview an app's
  GIF on the cube itself, and try **community presets** shared by other users
  (preview → keep or discard, or share your own; sharing needs a store access
  token, entered under Settings).
- **Settings** — Bluetooth gamepad pairing (scan → pick → pair / forget, with
  P1/P2 seat badges; see [the pairing wizard](cube-bt.md)), the store access
  token, and force-quitting a running app.

Not there yet: the **gamepad remapping** screen (the daemon side exists — see
[Gamepad profiles](cube-gamepad.md) — but the companion's MAPPING screen is a
placeholder), and **journal follow** (the wire format is reserved; the gateway
does not stream logs yet).

## How it works

```mermaid
flowchart LR
    subgraph client["browser (Dioxus / Wasm)"]
        UI["cube-web"]
    end
    subgraph pi["the cube"]
        GW["cube-gateway\n(Axum, cubed group)"]
        D["cubed"]
        BT["cube-pair (cube-bt)"]
    end
    UI -- "HTTP /rpc · WS /events · WS /gamepad" --> GW
    GW -- "admin socket, JSON Lines" --> D
    GW -- "exec" --> BT
```

- **`cube-web`** is a Dioxus (WebAssembly) client, served by the gateway from
  `/usr/share/cube/web`.
- **`cube-gateway`** is an Axum daemon on the cube. Downward it is one client of
  `cubed`'s admin socket; upward it is the authenticated HTTP/WebSocket edge. It
  owns the things `cubed` deliberately doesn't: authentication, network transport,
  discovery, and the app-store connection.
- Commands go through **`POST /rpc`**, a near-transparent pass-through to `cubed`
  (the gateway only refuses connection-level verbs such as `hello`, `register`,
  `subscribe` or `present`, with `400`).
- Live state comes over the **`/events`** WebSocket: the gateway holds one standing
  [subscription](cube-event-subscription.md) (`lifecycle`, `power`, `brightness`,
  `param` for all apps), folds the events into a snapshot so a newly opened page
  sees the current state immediately, and forwards the stream.
- **Single active client.** A new `/events` connection supersedes the previous one
  (the old page shows that control moved), which models handing over from desktop
  to phone. `/rpc` commands are stateless and not affected.

### Security posture

Stated as a deliberate posture, not an omission:

> **Trusted home LAN · plaintext HTTP · one static shared token · no per-device
> identity · no TLS.**

The token draws a line against a casual Wi-Fi guest turning the cube off; it is not
strong authentication, and it travels in plaintext. Do not expose port 8080 beyond
your LAN. The gateway runs as its own system user (`cube-gateway`, primary group
`cubed`, plus `bluetooth`, `input` and `systemd-journal`) in a sandboxed unit
(`ProtectSystem=full`, `/dev/uinput` as its only device), because anything in the
`cubed` group has full control of the daemon.

## Reference

### Configuration — `/etc/cube/gateway.toml`

| Key | Default | Meaning |
|---|---|---|
| `listen` | `0.0.0.0:8080` | address:port of the HTTP/WS edge |
| `token` | generated | the shared access token |
| `admin_socket` | `/run/cube/admin` | `cubed`'s admin socket |
| `web_root` | `/usr/share/cube/web` | the web client bundle |
| `telemetry_interval_ms` | `1000` | default FPS/drops sample period |
| `apps_root` | `/usr/share/cube/apps` | where installed app assets are read from |
| `[gamepad] pad_name` | | roster label of the phone gamepad |
| `store_api_url` | | app-store backend (omit to run without the store) |
| `store_previews_dir` | `/run/cube/store-previews` | where preview GIFs are staged for `cubed` |
| `store_token_path` | `/var/lib/cube-gateway/store-token` | where the pasted store token is kept |

Restart the service after editing: `sudo systemctl restart cube-gateway`.

### HTTP API

The token is sent as `Authorization: Bearer <token>` or as `?token=<token>`
(WebSockets).

| Route | Auth | Purpose |
|---|---|---|
| `GET /version` | open | gateway and protocol version |
| `POST /rpc` | token | forward one admin command to `cubed` |
| `GET /events` (WS) | token | snapshot + live event stream |
| `GET /gamepad` (WS) | token | phone-as-gamepad input |
| `GET /catalog` | token | installed apps merged with the store's list |
| `POST /catalog/:app/preview` | token | show the app's preview GIF on the cube |
| `GET /catalog/:app/presets` | token | community presets for an app |
| `POST /catalog/:app/presets/:name/{share,import,preview,keep,discard}` | token | community preset actions |
| `GET/PUT/DELETE /settings/store-token` | token | the store access token |
| `GET /apps/:app/asset/:file` | token | an app's icon / preview asset |
| `POST /bluetooth/scan?timeout=N` · `GET /bluetooth/list` · `POST /bluetooth/pair` · `POST /bluetooth/forget` | token | Bluetooth pairing via `cube-pair` |

On the `/events` socket, server frames are tagged by `frame`: `snapshot`, `event`,
`superseded`, `journal` (reserved), `error`. The client can change the telemetry
cadence with `{"action": "set_telemetry_interval", "interval_ms": …}`.

Errors map to HTTP status codes:

| Condition | HTTP |
|---|---|
| validation / usage error, refused verb | `400` |
| missing/invalid token | `401` |
| unknown app or asset | `404` |
| `cubed` returned an error | `422` |
| cannot reach `cubed` (or it is older than protocol 1.2) | `502` |
| admin command timed out | `504` |

### Values on the wire

Parameter values use the daemon's tagged form `{ "type": …, "value": … }`.
Colours are `"#RRGGBB"` strings (`"#RRGGBBAA"` when alpha ≠ 0xFF); `vec2` / `vec3`
are `{x,y}` / `{x,y,z}` objects.
