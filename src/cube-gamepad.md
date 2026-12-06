# Gamepad profiles & multiplayer input

> **Status:** implemented and shipping in `core` (this chapter doubles as the v1 design record; the behaviour below is live, not proposed). The daemon-side rebinding surface (tier 2) is complete; the companion app's editor screen for it is **not built yet** (its MAPPING screen is a placeholder) — use `cubectl input …` or the MCP tools meanwhile.
> **Depends on:** SDS v6 §5.7.1 (input routing) — extends it; and [§5.13 event subscription](cube-event-subscription.md) — the tier-2 roster/binding/tuning events and the `input.capture` tap are new classes on that stream. No new component repo. Touches `core` (cubed / `cube-input` / `cube-config`), `cubekit`, and `sdk` (libcube).
> **Relationship to [`cube-bt`](cube-bt.md):** strictly above it. `cube-bt` gets a pad *bonded*; this spec governs what happens once the evdev node exists — discovery, per-model normalization, player-slot assignment, and event routing. They meet only at the kernel input node.
> **Relationship to the SDKs:** this defines the **canonical button set** that is the contract between the daemon and every app. Tier 1 makes every controller speak it; tier 2 (user bindings) remaps it.
> **Relationship to the [companion app](companion-app.md):** the companion is the intended **rebinding/tuning UI** for this system (its editor screen is still pending). So everything the companion needs from the daemon — the controller roster, the recognized/generic profile state, read/write of user bindings and tuning, and a live input-event tap for press-to-bind — is **in scope here and committed**, not deferred. The cube-system stays fully usable **without** the companion (bindings default to the profile's 1:1 map); the companion is an optional editor over a control-plane surface this spec provides. See [Tier 2 — user bindings](#tier-2--user-bindings--the-companion-control-plane-surface).

## Planning checklist

The front page for whoever picks this up. The scope below is fixed; the design beneath it is the draft under review.

**Fixed decisions (resolved in design dialogue — do not re-litigate):**

- [x] **Scope is tier 1 (device profiles + general discovery + multiplayer) *plus* the tier-2 engine surface (user bindings + tuning).** The [companion app](companion-app.md) is built in parallel and is the rebinding UI, so the daemon-side bindings model and its control-plane verbs/events are **built, not stubbed**. Only the *on-cube* runtime rebinding screen stays deferred (the companion covers that surface). See [Tier 2](#tier-2--user-bindings--the-companion-control-plane-surface).
- [x] **The cube-system works standalone.** With no companion, bindings are the profile's 1:1 default and everything functions; the tier-2 verbs/events are simply an unused API. The companion adds no daemon capability `cubectl`/`cube-mcp` couldn't also drive.
- [x] **Two tiers, canonical set is the contract.** `physical pad → [profile: normalize] → canonical buttons → app`. The canonical set is the load-bearing interface; get it right and the rest is swappable.
- [x] **Canonical set = the full standard-gamepad superset.** Unify `cubekit`'s `Button`/`Axis` enums *up* to libcube's `Joystick.h` layout (A/B/X/Y · L1/R1 · L2/R2 analog · L3/R3 · D-pad · two sticks · Start/Select/Guide). Breaking change to `cubekit`'s enum — acceptable, the project is pre-1.0. See [The canonical set](#the-canonical-button-set).
- [x] **Profile match key is SDL-compatible.** Match on USB VID:PID (SDL's GUID scheme) with a name-glob fallback, so the community `gamecontrollerdb.txt` *could* be imported later. v1 hand-authors lean TOML profiles + a generic fallback; no DB import yet.
- [x] **Multiplayer: all pads → the one focused app** (couch co-op on a shared cube), each event tagged with a player slot. Not split-screen-across-apps — that would break the single-focus compositor.
- [x] **Slot assignment is persisted-preferred.** Lowest free slot on connect, but remember VID:PID → last slot and prefer it when free. Stable couch seating across reconnects; reuses the per-device persistence profiles already need.
- [x] **Max 8 players, configurable** (`max_players` in `system.toml`). Sizes the per-player arrays.
- [x] **Reserved keys (Home/Back/Power) are Player-1-only.** Only the slot-0 pad performs system navigation; all other pads are game-only.
- [x] **Profile *logic* lives in `cube-input` (core); profile *files* ship as a data dir in `core`,** mirroring how `system.toml` lives there. Discovery/grab/slot assignment stay in cubed's `input_router`.

**Recorded v1 posture (decisions, not gaps):** axis range normalization is **part of this work** — tier-1 reads the device's `EVIOCGABS` ranges at open and rescales each axis to signed full-scale (an earlier `reader.rs` hack that did exactly this was discarded so the logic lives inside the profile/normalization pipeline, not bolted onto the reader); the profile's axis job is assignment + range-normalization + inversion + per-axis deadzone · the generic fallback (today's hardcoded `names.rs` table) covers most kernel-normalized pads; explicit profiles are the override list for quirky models.

---

## Why this exists

Before this work the cube had no gamepad-mapping infrastructure, and only one pad
was ever adopted. The four problems it set out to fix — all now resolved in `core`:

- **Discovery was hardcoded to one model.** cubed grabbed the first device whose name matched `system_controller_name_pattern`. That glob is now a deprecated alias (unset by default — `cube-config/src/system.rs`) that seeds the `device_allow` policy; discovery is **capability-based** by default, so any standard gamepad is recognized.
- **The button mapping was a single fixed table** for exactly one layout. Per-model **profiles** now normalize each controller to one canonical set, and tier-2 user bindings remap it.
- **Only one player.** The single-device discovery state machine is now a `max_players` **slot array** (`cubed/src/input_router/`) with per-slot device state, so up to 8 pads route to the focused app as distinct players.
- **The canonical set was split and undersized** across `cubekit`/libcube. A single **canonical superset** (`cube-input/src/canonical.rs`) now describes an arbitrary controller and is the daemon↔app contract.

## Architecture

```
physical pad ──▶ [TIER 1: device profile]  ──▶ canonical buttons ──▶ [TIER 2: bindings] ──▶ app action
  (evdev)         normalize per-model           (the API boundary)     remap / per-game      (game button)
  cube-input      codes·axes·hats·quirks                                BUILT · default 1:1   cubeboy, …
  + cubed router  + slot assignment + player tag                        edited via companion
```

Both tiers are in scope. Tier 1 normalizes every pad to the canonical set. Tier 2 applies the user's bindings (a canonical→canonical remap, plus tuning overrides) before the event reaches the app; with no override it is the profile's 1:1 default, so apps consume exactly what they do today. The **canonical button set is the contract** across the seam, and tier 2 is edited entirely over the control plane — by the companion app, or any admin client. The *only* deferred piece is an on-cube screen for the same edits.

The event pipeline, per device, becomes:

```
evdev event ─▶ profile.map(code) ─▶ canonical button + axis ─▶ tag with slot ─▶ classify(canonical, slot)
                                                                                   │
                              slot 0 & reserved ───────┤─▶ consume in cubed (Home/Back/Power)
                                      else ────────────┴─▶ apply tier-2 binding ─▶ forward to app, player = slot
                                                           (+ tap → input.capture subscribers)
```

Classification runs on the **canonical button + the player slot** (not on the raw evdev code), so "Home = the Start button on Player 1's pad" holds across every controller model. Reserved-key classification runs **before** the tier-2 binding, so a user remap can never shadow Home/Back/Power; bindings apply only to events being forwarded to the app.

## The canonical button set

The canonical set is libcube's `Joystick.h` layout, adopted verbatim as the system-wide superset:

- **Buttons:** `A B X Y · ShoulderLeft ShoulderRight TriggerLeft TriggerRight · StickLeft StickRight · DPadUp DPadDown DPadLeft DPadRight · Start Select Guide`
- **Axes:** `LeftX LeftY RightX RightY · TriggerLeftAnalog TriggerRightAnalog`

(`Guide` — the centre/home button — is added; it is a natural reserved-key candidate and most pads expose it as `BTN_MODE`.)

`cubekit`'s `Button`/`Axis` enums (`cubekit/src/input.rs`) expand to match. This is a **breaking change** to `cubekit` and every app importing it (cubeboy, voxel-sand, launcher, examples). Apps consume whatever subset they care about — cubeboy still reads only `A/B/Up/Down/Left/Right` + folds the stick — so the blast radius is "recompile against the wider enum", not behaviour change. The wire vocabulary (`btn_a`, `abs_x`, …) grows the same way; `map_wire` gains the new names.

## Tier 1 — device profiles

### Discovery (replace the name glob)

Match on **capability**, not name. A udev `Add` is a candidate gamepad if its evdev capabilities include `BTN_GAMEPAD`/`BTN_SOUTH`, or `ABS_X` plus buttons. `system.toml` keeps only **policy** knobs:

```toml
[input]
# Capability-based discovery is the default. These are optional filters.
device_allow = []          # VID:PID or name-glob allowlist; empty = allow any gamepad
device_deny  = []          # VID:PID or name-glob denylist (wins over allow)
max_players  = 8
profiles_dir = "/etc/cube/gamepad-profiles"   # local overrides; shipped profiles in /usr/share

# Reserved keys, now in CANONICAL button terms (Player 1 only):
key_back  = "Select"
key_home  = "Start"
key_power = "Guide"
```

`system_controller_name_pattern` is retained as a deprecated alias that seeds `device_allow` for one release, so existing `system.toml` files keep working. The `cubed --input-device <path>` debug-adopt flag stays, bypassing discovery for a forced node (it only takes effect together with `--input-debug` and a real input backend).

### Profile data model

One profile describes one controller model. Shipped as TOML:

```toml
# /usr/share/cube/gamepad-profiles/8bitdo-zero.toml
# Shipped device profile for the 8BitDo Zero (cube-gamepad spec, Tier 1).
# Local overrides go in /etc/cube/gamepad-profiles/ (same name wins).

name = "8BitDo Zero"
match.vid_pid = ["2dc8:9018", "05a0:3232"]  # USB and Bluetooth identities (SDL GUID-compatible)
match.name    = ["8BitDo Zero*"]            # fallback glob (case-insensitive; matches "8Bitdo Zero GamePad")

[buttons]                          # evdev code → canonical button
BTN_A = "A"
BTN_B = "B"
BTN_X = "X"
BTN_Y = "Y"
BTN_TL = "ShoulderLeft"
BTN_TR = "ShoulderRight"
BTN_SELECT = "Select"
BTN_START = "Start"
BTN_MODE = "Guide"

[axes]                             # evdev abs → canonical (+ optional invert / deadzone)
# The 8BitDo Zero has no analog stick: its physical D-pad is reported on ABS_X/Y
# (0..255, centre 127), so fold those into the D-pad. Some modes expose the D-pad
# as a hat (ABS_HAT0X/Y) instead — fold those too; the unused pair sits centred.
ABS_X = { dpad = "x" }             # D-pad on stick axis → DPadLeft/Right
ABS_Y = { dpad = "y" }             # D-pad on stick axis → DPadUp/Down
ABS_HAT0X = { dpad = "x" }         # hat → DPadLeft/Right
ABS_HAT0Y = { dpad = "y" }         # hat → DPadUp/Down

[quirks]
dpad_from_stick_threshold = 0.5    # fold stick/hat axis into D-pad past this fraction of full-scale
default_deadzone = 0.08
```

What the profile owns (and `names.rs` does not, today): per-model **button code remap** (incl. A/B positional swap between Nintendo- and Xbox-layout pads), **axis assignment + inversion**, **hat-vs-button D-pad policy** moved out of the SDK and into normalization, and **per-model defaults** (deadzone, stick→D-pad threshold) that apps hardcode today.

**Axis range scaling** is part of tier-1 normalization (this work): read the device's reported `(min,max)` from `EVIOCGABS` at open and rescale each axis to signed full-scale — centre → 0, ends → ±32767 — so an 8BitDo Zero's `0..255` d-pad axis and a signed analog stick both reach apps consistently, and a real hat (`−1..1`) keeps its sign. The kernel reports the ranges, so the profile does not hand-author them; it adds **assignment, inversion, and per-axis deadzone** on top. (These exact cases — 8BitDo d-pad, signed stick, hat sign, missing/degenerate range = passthrough — are the behavioral spec for the normalizer; they were the discarded `reader.rs` hack's tests and move into the profile work.)

### Resolution order

For each discovered device: **VID:PID profile → name-glob profile → generic fallback**. The generic fallback is today's `names.rs` table promoted to a profile, trusting the Linux gamepad-API namespace (`BTN_A`/`ABS_X`/…), which the kernel HID layer already normalizes most modern pads into. Explicit profiles exist only to correct the pads it gets wrong — exactly the role SDL's `gamecontrollerdb.txt` plays, which is why the match key is GUID-shaped.

Concretely, `names.rs`'s global `code_to_name`/`name_to_code` become **profile-scoped lookups**, selected per device at grab time and carried alongside that device's reader.

## Multiplayer

### Slot model

The single-device discovery state machine becomes a **fixed array of `max_players` slots**, each either empty or owning one device:

```
slot[i] = { devnode, reader, grab, profile, vid_pid, hw_id, name, device_state }   // or empty
```

Each owned device runs its own reader task; every event it produces is tagged `player = i` before classification and routing. The `DeviceKeyState` (held buttons / axes for `input.snapshot`) becomes **per slot**.

**Roster identity: `vid_pid` names the model, `hw_id` names the device.** `vid_pid` identifies a controller *model* (the SDL-compatible match key for profiles, bindings, and slot seating). It is **not** unique when two pads of the same model are connected at once — both report the same `vid_pid`. To tell them apart, each seated controller also carries a stable per-*device* **`hw_id`**: the evdev `uniq` attribute (udev `UNIQ`), which for Bluetooth pads is typically the controller's HW (Bluetooth) address, falling back to the udev `ID_PATH` (the stable bus path) and then evdev `phys` for wired pads that expose no `uniq`. `hw_id` is **optional and additive** — `Option<String>`, `#[serde(default)]` on the wire — so clients that predate the field keep working and simply cannot distinguish identical-model pads.

### Slot assignment (persisted-preferred)

On udev `Add` (capability + policy pass): resolve the profile, then assign a slot —

1. If this VID:PID has a remembered slot and it is free, take it. (Stable couch seating.)
2. Otherwise take the lowest free slot.
3. If all slots are full, the pad is ignored (and logged).

The VID:PID → slot map persists in cubed's state (e.g. `/var/lib/cube/gamepad-slots.toml`). On `Remove`, the slot is freed but the VID:PID → slot memory is kept.

### Reserved keys (Player 1 only)

`classify(canonical, slot)` returns `Reserved(action)` **only when `slot == 0`**. Pads in slots 1–7 never trigger Home/Back/Power; those events forward to the app like any other button. This keeps a stray Player-2 button-mash from yanking everyone back to the launcher.

**Fire on release, and the menu chord.** Back and Home *arm on press and fire on release*. That makes room for a hold chord: holding **Select + Start** together for 2 s opens the on-cube **parameter overlay menu** for the focused app, and swallows both releases (no Back, no Home). If either key is released before the 2 s, the chord is cancelled and the keys act as normal Back/Home in release order. Power (Guide) is not part of any chord and still fires on press.

### Hotplug

Disconnect frees the slot and synthesizes releases for that player (the SDK already models focus-change release-all; this extends it to per-player disconnect). Reconnect prefers the remembered slot. A future "press Start to join" flow is just slot assignment driven by a button event instead of udev — the model already supports it.

### Seated controllers are re-announced on focus gain

`input.player_connected` is normally emitted on udev `Add` and delivered to the **then-focused** app. Couch co-op routinely plugs the pads in *before* launching the game, so the connect events fired while the launcher was focused — not the game. To close that gap, when an app gains focus (a switch **or** the moment a supervised launch registers its connection), `cubed` re-announces every currently-seated controller to it: `focus.gained`, then `input.snapshot`, then one `input.player_connected` per occupied slot. The result is that `Joystick(slot).isConnected()` is correct for a game launched onto already-connected pads, instead of stuck `false` (the "every player is AI" symptom). A supervised launch focuses the app *before* it has a control connection, so this re-delivery happens at name-bind time; the libcube consumer buffers any events that land mid-setup and replays them once its I/O loop starts, so none are lost in the window between register and the first poll.

## Wire-format changes (control plane)

All additive — apps that ignore the new field keep working, defaulting to player 0:

- `input.event` gains **`player`** (`u8`, slot index). `Event::InputEvent` and `patch_seq` (in `cubed/src/input_router/router.rs`) carry it through; `input_seq` stays **per connection** (unchanged backpressure semantics).
- `input.snapshot` and `input.dropped` become **per-player** (carry `player`), so resync targets the right player's state.
- New **`input.player_connected { player, name, vid_pid, hw_id }`** / **`input.player_disconnected { player }`** events, so apps can show "Player 2 joined" and drive join/leave UI. `hw_id` is the optional stable per-device id (`#[serde(default)]`) described under [Roster identity](#slot-model); it lets a client distinguish two connected pads of the same `vid_pid`. (`cubekit` already has `RawEvent::Connected(bool)` with nowhere to come from — this is its wire source.) These also back the companion's controller roster/selector.
- New **`input.binding_changed { vid_pid, scope, … , seq }`** / **`input.tuning_changed { vid_pid, … , seq }`** events — so the companion (and any client) reflects edits live. They carry a `seq` for **echo suppression**, exactly like `param.changed`, so the editing client ignores the echo of its own write.
- New opt-in **`input.capture`** subscription class (§5.13) streaming **`{ player, button, pressed }`** (plus optional `raw_type`/`raw_code`/`raw_value` for the underlying evdev event) — the live input tap behind the companion's *press-to-bind* and button-highlight. It is a **read-only observation tap**: events still route to the focused app as normal; subscribers merely also receive them. High-volume, so it is **on-demand** (subscribed only while a remap screen is listening), in the §5.13 expensive-class style alongside telemetry/journal.

## SDK changes

- **cubekit:** the runtime holds `Vec<Joystick>` indexed by player; apps reach a pad via e.g. `ctx.joystick(player)` (default `0`). `Button`/`Axis` enums expand to the canonical superset; `map_wire` reads `player`. The folded-D-pad logic that apps reimplement (cubeboy) is satisfied by the profile's `dpad_from_stick_threshold` + the existing `Joystick::dpad()`.
- **libcube:** `cube::Joystick` gains a player index — `Joystick(unsigned player = 0)` — reading a per-player `InputState`. Its `Btn` enum has the full canonical set, including `Start`, `Select` and `Guide` (wire names `btn_start`/`btn_select`/`btn_mode`); `Axis` is complete. `LocalBackend` routes by `player` and stops folding hats itself (the profile does it upstream).

## Configuration & shipping

- **Logic:** `cube-input` (profile parsing + per-device lookup), cubed `input_router` (discovery, slots, assignment, routing). Core repo.
- **Profile files:** shipped read-only under `/usr/share/cube/gamepad-profiles/*.toml` by a core `.deb`; local overrides in `/etc/cube/gamepad-profiles/` (same precedence pattern as `system.toml`). A `cube-input`-side loader merges them, local winning.
- **Slot persistence:** `/var/lib/cube/gamepad-slots.toml`, owned by cubed.

## Tier 2 — user bindings & the companion control-plane surface

Tier 2 is the user's per-controller overrides. It is **built**, daemon-side; the [companion app](companion-app.md) is meant to supply the UI (pending), and `cubectl`/`cube-mcp` drive it today. The cube-system stays usable without it: with no override, tier 2 is the profile's 1:1 default.

**Data model.** A *binding* remaps one canonical button to another canonical action (or *unbound*); the set is a permutation over the non-reserved canonical buttons (swap-A/B is two entries). *Tuning* overrides the profile defaults (per-stick dead zone, stick-as-D-pad threshold, axis inversion). Both are keyed by **VID:PID** — the same identity as slot persistence and profile match — and carry a **scope**: *global* (this controller everywhere) or *per-game* (only while app X is focused). Reserved keys are **never** bindable.

**Where it applies.** In the per-device pipeline, tier-2 runs **after** reserved-key classification and **only on forwarded events** — so a remap can never shadow Home/Back/Power. Per event, the daemon resolves: the focused app's per-game binding if present, else the controller's global binding, else the profile's 1:1 default.

**Persistence.** `/var/lib/cube/gamepad-bindings.toml` (override with `CUBED_GAMEPAD_BINDINGS_PATH`), owned by cubed, alongside `gamepad-slots.toml`. Hot-reloadable — never compiled in — so an edit is a write + reload, the same shape as `cube-bt`'s screen driving BlueZ.

**Admin verbs** — mirrored to the companion through the gateway's `/rpc` pass-through, so **no gateway change** is needed (matching the companion's "mirror, don't redesign" rule). Final wire names follow the daemon's serde convention (`get-all`/`set-many`/`preset.list` style); the capabilities are:

| Capability | Shape |
|---|---|
| list connected controllers | `input.controllers` → `[{ player, name, vid_pid, hw_id, profile: recognized\|generic, connected }]` (`hw_id` optional/additive — the stable per-device id) |
| read a controller's bindings + tuning | `input.bindings.get { vid_pid, scope }` |
| set one binding | `input.bindings.set { vid_pid, physical, action, scope }` |
| reset to profile default | `input.bindings.reset { vid_pid, scope }` |
| set tuning override | `input.tuning.set { vid_pid, dead_zone?, stick_dpad_threshold?, invert?, scope? }` |

Because these are plain admin verbs, `cubectl` and `cube-mcp` expose the same surface — `cubectl input controllers|bindings|tuning` and the MCP tools `cube_input_controllers`, `cube_input_bindings`, `cube_input_tuning`. `cubectl input watch [--snapshot]` is a live visualiser of the input stream — consistent with the project's "every capability has a CLI and an MCP twin" convention.

**Events.** Roster, profile, binding, and tuning changes surface on the §5.13 stream (`input.player_connected`/`_disconnected`, `input.binding_changed`, `input.tuning_changed`), and press-to-bind is the opt-in `input.capture` tap — all under [Wire-format changes](#wire-format-changes-control-plane). The gateway relays them like any §5.13 class; `cube-types` enumerates them (companion-side, in parallel).

**Composes by VID:PID.** Per-controller bindings, tuning, profile match, and slot seating all key off the same controller *model* identity (`vid_pid`), so they stay coherent across reconnects. The per-*device* `hw_id` is orthogonal to this keying — it does not scope bindings or tuning; it exists so the roster (and any UI over it) can label and disambiguate two connected pads that share a `vid_pid`.

## Open questions / deferred

- **`gamecontrollerdb.txt` import** — deferred; the match key is shaped to allow it. Revisit if hand-authored profiles become a maintenance burden.
- **Companion rebinding screen** — the daemon verbs, events and capture tap are built; the companion's MAPPING screen that will drive them is a placeholder today.
- **On-cube rebinding screen** — the companion is the intended rebinding UI; an *on-cube* launcher screen for the same edits stays deferred (sibling to `cube-bt`'s pairing screen), built later if wanted. It would reuse the same tier-2 verbs, already built.
- **Synthetic input** — the admin verb `input.inject { type, code, value, player }` feeds an evdev-style event through the normal routing path without a uinput device (used by the [cube simulator](cube-sim.md) and tests). The companion's phone gamepad instead creates a real uinput pad that identifies as an 8BitDo Zero, so it gets a normal player seat.
- **Per-app default profiles** (e.g. cubeboy wanting Start↔R aliasing) — today apps alias in code; whether that migrates into tier-2 bindings is a tier-2 question.

## Implementation order (as built)

1. **Canonical superset** — expand `cubekit` enums to match `Joystick.h`; grow `map_wire` + the wire vocabulary; recompile apps. (Isolated, mechanical.)
2. **Profile model in `cube-input`** — TOML schema, loader (shipped + local merge), generic fallback from today's `names.rs`; per-device lookup replacing the global table. Folds in **axis range-normalization** (read `EVIOCGABS`, rescale to signed full-scale; re-establish the 8BitDo-dpad / signed-stick / hat-sign / passthrough cases) plus inversion + per-axis deadzone. Reserved-key classification moves to canonical + slot.
3. **Discovery generalization** — capability match + allow/deny policy; deprecate `system_controller_name_pattern` to an alias.
4. **Multiplayer in the router** — slot array, persisted-preferred assignment, per-slot `DeviceKeyState`, `player` tag through `process_event`/`patch_seq`.
5. **Wire + SDK** — `player` on `input.event`/snapshot/dropped; `player_connected`/`disconnected`; per-player `Joystick` in both SDKs.
6. **Tier 2 + companion surface** — implement the bindings/tuning model + `gamepad-bindings.toml` persistence; the admin verbs (`input.controllers` / `input.bindings.*` / `input.tuning.*`); the `input.binding_changed` / `input.tuning_changed` events; and the opt-in `input.capture` tap. This is the surface the parallel companion build consumes — it ships with the rest, not as a stub.
