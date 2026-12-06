# The Bluetooth pairing wizard

> **Status:** implemented. `cube-bt` ships the shim (0.2.2); the [companion app](companion-app.md) is the pairing frontend.
> **Depends on:** nothing bespoke — only `bluez` + `bluez-tools` (plus `rfkill` and `python3`) from Debian trixie.
> **Stack:** no daemon, no socket, no protocol. BlueZ's `org.bluez` D-Bus API *is* the engine; `cube-bt` is a **packaging-only shim** — a dependency declaration, one `bt-agent` systemd unit and a Python wizard CLI.
> **Relationship to `cubed`:** strictly below it. `cube-bt` performs the one-time BlueZ bond; once a pad is paired+trusted, `cubed`'s udev discovery adopts the evdev node **by capability** (any `ID_INPUT_JOYSTICK` gamepad — see the seam below). They meet only at the kernel input node.

## Planning checklist

The research is done and the decisions are fixed; the shim and its frontend are built.

**Fixed decisions (do not re-litigate):**

- [x] **No bespoke daemon/socket/protocol.** Building one was rejected as over-engineering for a hobby art project. The maintained Debian stack does the whole job; `cube-bt` only packages and drives it.
- [x] **Scope: game controllers only (v1).** Extensible to other device classes (audio, keyboards) later — that is purely relaxing a display-side filter, not a structural change. See [Future extension](#future-extension).
- [x] **Agent: `bt-agent --capability=NoInputNoOutput`** (from `bluez-tools`), run **in the foreground** as a packaged systemd service — the one always-on piece, so headless pairing requests are auto-accepted with no PIN/prompt. (Not `-d`: `bt-agent`'s daemon mode expects a PIN file and *rejects* pin-less "Just Works" pads — the opposite of what we want. systemd owns the process lifecycle instead.)
- [x] **Frontend (PoC): a Python 3 wizard CLI** (`cube-pair`) driving `bluetoothctl` subcommands. Chosen over shell for maintainability. Used first, to verify the glue end-to-end.
- [x] **Frontend (real UI): the [companion app](companion-app.md)** — a pairing screen in the web SETTINGS menu (scan → pick → pair / forget). The companion's `cube-gateway` exposes token-gated `/bluetooth/*` routes that **shell out to `cube-pair`** (see [The companion pairing screen](#the-companion-pairing-screen-the-real-ui)). BlueZ stays the engine; `cube-bt` stays below `cubed`; no new protocol.

**Recorded v1 posture (decisions, not gaps):** on-demand pairing only (no standing discoverable/pairable advertising — the cube is the *central* that scans and initiates) · gamepad-class filtering is display-side only · pairing is necessary-but-not-sufficient for `cubed` to adopt the pad (capability seam, §below).

---

## Why this exists

Today the cube takes input from a Bluetooth game controller, but getting that controller **bonded in the first place** used to require `ssh` into the Pi and a hand session of `bluetoothctl`. That was the one remaining "you need a terminal" step in an otherwise terminal-free system. `cube-bt` fills it with a guided scan → pick → pair flow — first as a CLI to verify the glue, then as the companion app's SETTINGS pairing screen so a non-developer can add a controller from a phone, no terminal involved.

The realisation that shrinks this from a project to a shim: **BlueZ already is the engine.** `bluetoothd` owns bond persistence (`/var/lib/bluetooth`) and auto-reconnect of trusted devices; `bluetoothctl` performs scan/pair/trust/connect non-interactively; `bt-agent` answers pairing requests headlessly. Nothing about those needs reimplementing — they need *packaging and driving*.

## Architecture

```
bluetoothd (pkg: bluez) ─── the engine + bond persistence (already present)
   ▲ org.bluez D-Bus (system bus)
   │
   ├── bt-agent --capability=NoInputNoOutput   ← packaged systemd unit (auto-accept agent, foreground)
   │
   └── wizard frontends (both drive the SAME engine; neither invents a protocol)
         PoC / CLI  →  cube-pair        (Python 3, wraps bluetoothctl; emits --json)
         real UI    →  companion app    (cube-web SETTINGS → cube-gateway /bluetooth/* → cube-pair)
```

A pairing agent must be registered **at the moment of pairing** — that is the only reason any persistent process exists here. For a gamepad the Pi *initiates* the bond (Just Works / `NoInputNoOutput`), so the agent is barely exercised; what makes it reliable is that an agent is *registered as default*, and that the device is set **trusted** (which auto-authorises the HID service and enables reconnect-on-boot).

## Package contents

`cube-bt` builds one `.deb` (`cube-bt`, `Architecture: all`) that ships **only**:

1. **`Depends: python3, bluez, bluez-tools, rfkill`** — pulls the whole engine (and the tools the boot path needs).
2. **`/lib/systemd/system/cube-bt.service`** — runs `bt-agent --capability=NoInputNoOutput` (foreground), `After=/Requires=bluetooth.service`, `Restart=on-failure` (`RestartSec=2`), enabled on install. It stops `bt-agent` with `SIGINT` (`KillSignal=SIGINT`, `TimeoutStopSec=10s`) because `bt-agent` does not exit cleanly on `SIGTERM`. An `ExecStartPre=/usr/bin/cube-bt-enable-adapter` un-blocks rfkill and powers the adapter on first (fresh Pi images ship BT soft-blocked).
3. **`/usr/bin/cube-pair`** — the Python 3 wizard CLI.
No compiled source. (Up to 0.2.1 the package also shipped a udev ACL rule for game controllers; since 0.2.2 that rule lives in `cubed`'s own package — see the seam below — and the `acl` dependency moved with it.)

## The `cube-pair` wizard CLI

A single Python 3 script, no third-party deps (stdlib + `subprocess` around `bluetoothctl`). Every subcommand except the interactive `wizard` takes `--json` for machine consumption (the gateway relies on this). Subcommands:

| Command | Behaviour |
|---|---|
| `cube-pair scan [--timeout N] [--all]` | discovery window (default 20 s); list discovered devices **filtered to controllers** (name-hint allowlist ∪ input/gaming icon ∪ gamepad/joystick class-of-device), with name + MAC + paired/trusted/connected state. `--all` shows every device. |
| `cube-pair pair <MAC> [--wait N]` | waits up to `N` s (default 20) for the device to be discovered, then `pair` → on success `trust` → `connect`. `trust` is what makes the bond survive reboots. Reports a **named outcome** (`paired` / `already-paired` / `auth-failed` / `not-found` / `timeout` / `failed`), not a bare exit code. |
| `cube-pair list [--all]` | already-bonded pads and their connected/trusted state (`--all` includes non-gamepads). |
| `cube-pair forget <MAC>` | `remove <MAC>` (unpair). |

The interactive `cube-pair wizard [--timeout N]` chains `scan` → pick → `pair`.

## The companion pairing screen (the real UI)

The end-user surface for pairing the **2nd / 3rd / … gamepad** is a screen in the **companion app's SETTINGS menu** (web UI), not on the LED display. It reuses the tested `cube-pair` engine rather than reimplementing BlueZ:

- **`cube-gateway`** exposes token-gated HTTP routes — `POST /bluetooth/scan?timeout=N` (clamped to 1–30 s, default 8), `GET /bluetooth/list`, `POST /bluetooth/pair {address}`, `POST /bluetooth/forget {address}` — that **shell out to `cube-pair … --json`** and relay the result. There is no `org.bluez` client in the gateway and **no `cubed` `bt.*` verb** (that would violate "cube-bt sits below cubed"). The gateway `Depends: cube-bt (>= 0.2.0)`.
- **`cube-web`** SETTINGS renders scan → discovered list → connecting → paired/forget, driving those routes. It supports pairing additional controllers (each bonded pad has its own *Forget*) and shows a connected-controller count.

Because the gateway's child (`cube-pair` → `bluetoothctl`) must reach the `org.bluez` system bus, the `cube-gateway` service runs `ProtectSystem=full` (not `strict`, which would remount `/run` read-only and break the D-Bus socket connect) and its user is a member of the **`bluetooth`** group. The packaged `bt-agent` service makes each bond prompt-free.

The screen also shows which paired pad holds which **player seat** (P1/P2/… badges). This uses the stable per-device `hw_id` that `cubed` reports for every controller in `input.controllers`, so two pads of the same model can be told apart.

## Security & privilege

The `bt-agent` service needs BlueZ access. For the PoC it runs as **`root`** (the unit default) — hardening it to a dedicated `bluetooth`-group service user is a deferred follow-up (pending polkit verification on the Pi). The `cube-pair` CLI (and the gateway child that execs it) issue `org.bluez` calls gated by BlueZ's default D-Bus policy on the **`bluetooth`** group — the companion's `cube-gateway` user is added to that group; a human running `cube-pair` directly needs the same membership (or `sudo`). The cube is **not** made discoverable/pairable; it only ever acts as the central initiating an outbound bond.

## The `cubed` integration seam

Pairing is **necessary but not sufficient.** After `cube-bt` bonds+trusts+connects a pad, the kernel creates the evdev node, udev fires, and `cubed` adopts it via **capability-based discovery**: `cubed` grabs any device with `ID_INPUT_JOYSTICK` (its `system.toml [input] device_allow=[]` default = any gamepad). The old `system_controller_name_pattern` name-glob seam is **gone** — a paired controller of any brand is adopted automatically, provided its evdev node is readable by `cube-daemon`. The `cubed` package ensures that with its udev rule `/usr/lib/udev/rules.d/90-cube.rules`, which grants read/write via `setfacl` on every `ID_INPUT_JOYSTICK` node.

- The 8BitDo test pad is adopted with no config.
- Because adoption is capability-keyed (not name-keyed), the companion screen needs no "name won't match" warning — any real gamepad that bonds will drive the cube.

`cube-bt` never touches the compositor or the control plane.

## Future extension

Everything device-class-specific is **display-side filtering**, not engine logic:

- **More controllers / any HID:** widen or drop the gamepad-class filter in `cube-pair`.
- **Audio (A2DP):** filter on the audio-sink UUID and add `Depends:` on the Bluetooth audio routing (PipeWire module) — a separate, larger piece, explicitly *not* in v1.
- **Keyboards / passkey devices:** these need an *interactive* agent (passkey/confirm round-trip), so `NoInputNoOutput` no longer suffices and the frontend must surface a confirmation step. BlueZ's agent API already models this; only the frontend grows.

## Acceptance (verified on hardware)

1. Install `cube-bt`; `cube-bt.service` active (`bt-agent` up), `bluetoothd` running, adapter un-blocked + powered.
2. Put a controller in pairing mode; `cube-pair scan` (or the companion's Pair button) lists it.
3. `cube-pair pair <MAC>` → bonded, trusted, connected (`bluetoothctl info <MAC>`: `Paired/Trusted/Connected: yes`).
4. `cubed` `EVIOCGRAB`s the new evdev node (`cubectl input controllers` shows it) and a cubekit app receives `input.event`s.
5. Power-cycle the pad; it auto-reconnects (trust path) with no second pairing.
6. Companion path: SETTINGS → Bluetooth → scan → pick → the pad appears paired and drives a game.
