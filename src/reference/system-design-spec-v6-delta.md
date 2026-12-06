# Cube 2.0 — System Design Specification, v6 Delta

**Status:** Draft for review
**Author:** Björn Hauffe (drafted in design dialogue with Claude)
**Date:** 2026-06-10
**Base document:** `System Design Specification — Final v5` (2026-05-25)
**Companion document:** `cubekit — Rust SDK Specification v1`

This document specifies **only the v5 → v6 changes**. Everything not named here is
unchanged from v5. Once the changes are implemented and validated, this delta is
merged into a full SDS v6; until then, v5 + this delta together are the system
specification.

---

## 0. Why v6

The cubekit SDK effort (see companion document) defines a five-hook app lifecycle:
`init → frame* → on_pause / on_resume → on_stop`. Under v5's strict
single-foreground model, `on_pause` / `on_resume` have nothing real to fire on:
`launch(new)` *stops* the previous app, and idle blanking exists only while the
launcher is focused. v6 closes that gap, and resolves a v5 ambiguity along the way
(what the Home key actually does to a running app — v5 left the app in a
half-specified "active but unfocused" limbo).

v6 changes exactly four things:

1. **Resident apps.** The single-foreground model becomes *single-focused,
   N-resident*: apps survive focus loss as paused processes, capped by config.
2. **Focus lifecycle events.** Apps are told, on their own control connection,
   when they lose and regain focus.
3. **Extended blanking.** Idle blanking can apply to opted-in apps, and
   blank/wake become explicit admin commands so display policy can live outside
   `cubed` (Home Assistant, cron, scripts).
4. **App network capability.** Network access becomes a declared manifest
   capability, materialised as a vendor systemd drop-in — instead of being
   silently impossible under the blanket `RestrictAddressFamilies=AF_UNIX`
   sandbox while the SDK advertises dashboard apps.

Everything else — frame paths, buffer state machine, parameter/preset system,
input routing, persistence, the remote frame-stream wire format — is untouched
(the remote path's session-lifecycle changes are in §1.5). The app sandbox's
*default* also remains untouched (AF_UNIX-only); §3 adds a declared, per-app,
package-shipped exception.

### Summary of changes

| Area | v5 | v6 |
|---|---|---|
| Foreground model | Single foreground app; `launch(new)` implicitly stops the previous app | Single **focused** app; previously focused app becomes **paused** (resident). Resident count capped by `[apps] max_resident` (default **1**, which reproduces v5 eviction behaviour). |
| `launch` of a running app | `EEXIST` | Equivalent to `focus` — resumes the resident instance. |
| Home key / `focus launcher` | App left "active but unfocused" (under-specified) | App is formally **paused**; stays resident subject to the cap. |
| Reserved `keep_previous` launch flag | Reserved, unimplemented | **Retired.** Subsumed by the residency model — no per-call flag. |
| Focus notification to apps | None (apps inferred focus loss from `buffer.release {reason:"focus_lost"}`) | New reliable events `focus.lost {reason}` / `focus.gained` on the app's own connection. |
| Resume visuals | n/a (apps did not survive focus loss) | `cubed` retains each resident app's last displayed frame (48 KiB each) and re-commits it on `focus.gained`, so resume is visually instant. |
| Idle blanking scope | Launcher-focused only | Launcher **or a focused app that opts in** via manifest `[power] idle_blank = true`. |
| Blank/wake control | Implicit only (idle timer, input wake) | New admin commands `power.blank` / `power.wake`; `cubectl blank` / `cubectl wake`. Policy (night hours, presence) stays **outside** `cubed`. |
| `present.dropped` reasons (remote) | `too_late`, `fragmented` | Adds `focus_lost` (frames from an unfocused remote app). |
| Remote `frame_stream_idle` teardown (30 s without UDP datagrams) | Unconditional while the admin connection is open | Runs only while the session is focused or starting; **suspended while paused** (a paused app is expected to stop rendering), re-armed on `focus.gained`. Paused liveness = the control connection (§1.5). |
| `cubectl ls` / `status` | running/not running | Per-app `state ∈ starting · focused · paused · stopping`, `last_focused`, resident count. |
| System config | — | New `[apps] max_resident = 1`. |
| App manifest | — | New optional `[power] idle_blank = false`. |
| App network access | Denied for every app: `RestrictAddressFamilies=AF_UNIX` on all `cube-app@.service` instances | Declared capability: manifest `[requires] network = true` → the app package ships a per-instance systemd drop-in widening the unit to `AF_UNIX AF_INET AF_INET6`. Default unchanged (no network). |
| Manifest `[requires]` SDK field | `libcube = ">= 2.0"` only | `libcube` **or** `cubekit` — alternative SDK-compatibility fields; an app declares exactly one, matching the SDK it links. |

---

## 1. Resident apps (§5.2 revision)

### 1.1 App states

Each non-launcher app session is in exactly one state:

```
            launch
              │
              ▼
          starting ── register + first present ──▶ focused
                                                    │  ▲
                                       focus.lost   │  │  focus.gained
                                                    ▼  │
                                                   paused
                                                    │
                       stop / eviction / crash      │      (also from focused)
                                                    ▼
                                                 stopping ──▶ stopped
```

- **focused** — receives display submissions and input. At most one non-launcher
  app is focused at a time (unchanged).
- **paused** — process running and connected, but: `present`s are released
  immediately with `buffer.release {reason:"focus_lost"}` (local) or dropped with
  `present.dropped {reason:"focus_lost"}` (remote); no `input.event`s are
  delivered; parameter commands (`set`, `set-many`, `preset.load`) **are still
  accepted and applied** — tweaking a paused app (e.g. via MIDI) before switching
  to it is a supported use case.
- The **launcher is special**: always resident, never paused in the
  resident-cap sense, never evicted, not counted against `max_resident`.

**Pause is soft.** A paused app keeps running under its unchanged systemd unit:
no `SIGSTOP`, no cgroup freezer, no resource-limit changes. A paused app that
wants to save CPU stops rendering voluntarily (cubekit does this by default);
its background work (data fetching, network subscriptions) continues so that
resume is instant and fresh. Per-state resource throttling (e.g. lowering
`CPUQuota=` while paused) is noted as future work, not v6.

### 1.2 Residency cap and eviction

```toml
# /etc/cube/system.toml
[apps]
max_resident = 1     # maximum concurrently running non-launcher apps (focused + paused)
```

- `max_resident` counts **all running non-launcher app sessions**, focused and
  paused. Default **1**.
- When a `launch` would exceed the cap, `cubed` evicts the
  **least-recently-focused paused app** using the normal stop sequence
  (focus is not touched; the evicted app gets `focus.lost {reason:"stopping"}`
  only if it was somehow focused, otherwise just the stop path). Eviction is
  ordered **before** the new unit starts, so the cap is never exceeded.
- With the default `max_resident = 1`, `launch(B)` while `A` is focused works
  out to: pause `A` → `A` is now the LRU paused app and the cap is exceeded →
  stop `A` → start `B`. Net effect identical to v5's implicit stop. **The
  default configuration reproduces v5 behaviour**; residency is opt-in.
- `launch` of an app that is already resident does **not** return `EEXIST`
  anymore; it behaves exactly like `focus <app>` (resume). `EEXIST` remains the
  answer only for a `launch` racing a `starting` instance of the same name.
  Multi-instance remains unsupported (unchanged).
- `stop <app>` works on paused apps too and removes them from the resident set.
- Crash of a paused app (control-connection EOF) follows the v5 crash path:
  `StopUnit` (idempotent), `app.stopped`, removed from the resident set. Focus
  is unaffected (it wasn't focused).

### 1.3 Focus transitions

Triggers for a focus change: `launch`, `focus`, `switch`, the Home reserved key
(focus launcher), the Back reserved key (stop focused app → launcher), app exit.

On **focus loss** (app remains resident):

1. `cubed` synthesises release events for held keys/buttons and stops
   forwarding input (existing §5.7.1 behaviour, unchanged).
2. `cubed` emits **`focus.lost {reason}`** on the app's control connection.
   `reason ∈ "app_switch" | "home" | "stopping"`. `"stopping"` is emitted on
   the stop path so that the ordering guarantee *pause-before-stop* holds for
   app-side SDKs.
3. In-flight `present`s are released with `reason:"focus_lost"` (existing).
4. `cubed` retains a copy of the app's **last displayed frame** (48 KiB per
   resident app, bounded by `max_resident`).

On **focus gain** (resumed resident app):

1. `cubed` re-commits the retained last frame — the user sees the app
   instantly, before its render loop produces a fresh frame.
2. `cubed` emits **`focus.gained`** followed by an `input.snapshot` of current
   controller state (existing §5.7.1 behaviour).
3. The app's next `present` resumes the normal flow.

Both `focus.lost` and `focus.gained` are **reliable-tier** events (§5.3
classification): dropping them would desynchronise the app's lifecycle, so a
non-reading app trips the existing fail-loud disconnect policy.

### 1.4 Interaction with transitions

`cubectl switch <app> [transition]` now means: *focus* the resident instance if
one exists, else *launch*; apply the configured transition to the focus change.
Hard cut remains the only v1/v6 transition mode.

### 1.5 Remote (dev) apps

Residency semantics apply unchanged to `mode:"remote"` and `mode:"dev"` apps —
they are sessions like any other. A paused remote app's UDP frames are counted
and reported via `present.dropped {seq, reason:"focus_lost"}` on its control
connection (new reason; sender keeps its loop gated on acks as before, so a
paused remote app naturally throttles itself if it keeps rendering).

The v5 §6.2 `frame_stream_idle` teardown (30 s without UDP datagrams while the
admin connection is open) is **scoped to focused/starting sessions** in v6:
the timer is suspended while a remote session is paused — a paused app is
expected to stop rendering (an SDK like cubekit does so by default), so UDP
silence carries no liveness signal there — and re-arms from zero on
`focus.gained`. While paused, session liveness is judged by the admin control
connection alone (EOF still tears down, unchanged). Without this exemption,
every resident remote app paused for more than 30 seconds would be stopped,
defeating residency for the remote path.

---

## 2. Extended blanking and power commands (§5.12 revision)

Blanking remains what it was: **display off, system on** — a single black
framebuffer committed by `cubed`, no process state changes, focus unchanged.
v6 widens *when* it can happen and *who* can ask for it.

### 2.1 Idle policy extension

The idle timer now runs when the focused entity is:

- the **launcher** (as in v5), or
- an app whose manifest declares **`[power] idle_blank = true`**.

For all other focused apps the timer is inert — animations and games render
continuously by design and are never idle-blanked. The intended opt-in audience
is the dashboard/info app class, where "no input for N minutes" reliably means
"nobody is watching".

Timer reset rules, wake-on-input (first event swallowed), wake on
focus/parameter-touching commands, `power.state` event fan-out, and
`buffer.release {reason:"blanked"}` for presents while blanked: all unchanged
from v5 §5.12.

### 2.2 Explicit blank/wake (mechanism in `cubed`, policy outside)

Two new commands, valid on admin connections (`/run/cube/admin`, or local admin
peers on `/run/cube/ctl`):

| Command | Effect |
|---|---|
| `power.blank` | Immediately blank the display (idempotent). Emits `power.state {state:"blanked"}`. |
| `power.wake` | Immediately wake (idempotent). Re-commits the focused session's last frame, emits `power.state {state:"active"}`. |

`cubectl blank` / `cubectl wake` are thin wrappers.

Apps **cannot** call `power.blank` (rejected with `EBADREQ` on app
connections). Schedules ("blank 23:00–07:00"), presence-based policies, and
similar automation are deliberately **not** implemented inside `cubed`; they
are external clients of these commands (Home Assistant, cron + `cubectl`).
This keeps `cubed` free of scheduling code and lets policy evolve without
daemon releases. App-initiated blanking is out of scope (an app that wants the
display off exposes a parameter and lets external policy act on it).

A `power.blank`-initiated blank obeys the same wake rules as an idle blank,
**plus** `power.wake`. There is exactly one blanked state, not two.

### 2.3 Relationship to app lifecycle

Blanking still does not change focus. The focused app keeps its focus while
blanked; its presents are dropped with `reason:"blanked"`. App-side SDKs are
expected (cubekit does this) to treat `power.state {state:"blanked"}` as a
pause trigger — stop rendering, keep background work — and
`power.state {state:"active"}` as resume. From `cubed`'s perspective this is
purely advisory: a focused app that keeps presenting while blanked is merely
wasting its own CPU.

Brightness (§5.10) is unaffected and remains a separate, non-binary control.

---

## 3. App network capability (§5.2 / §7.2 revision)

v5's app sandbox sets `RestrictAddressFamilies=AF_UNIX` on every
`cube-app@.service` instance, with the rationale that apps no longer need
`AF_INET`. That rationale holds for animations and games — but the
dashboard/info app class that cubekit targets (Home Assistant panels, weather,
energy monitors) is *defined* by outbound HTTP/MQTT/WebSocket/DNS traffic. v6
reconciles the two as a **declared capability**:

- **Default unchanged.** The vendor unit template keeps
  `RestrictAddressFamilies=AF_UNIX`. An app that declares nothing gets no
  network, exactly as in v5.
- **Manifest declaration.** `[requires] network = true` in the app's
  `manifest.toml` (default `false`). The field is a capability requirement in
  the same class as `inputs` and `sensors` — not a tuning knob. This is why it
  lives in the manifest rather than in v5's "admin drop-in" territory: the
  manifest declares it, packaging materialises it, and the admin can still
  override either way under `/etc/systemd/system/`.
- **Mechanism.** The app **package** ships a vendor drop-in, generated at
  package build time from the same source as the manifest (cubekit's metadata
  emitter produces it; libcube apps write it by hand):

  ```
  /usr/lib/systemd/system/cube-app@<name>.service.d/50-network.conf

      [Service]
      RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
  ```

  systemd applies per-instance drop-in directories to that instance only, so
  the widening is scoped to the declaring app.
- **What the grant means.** The app can open IPv4/IPv6 sockets. No inbound
  port is implied, and no firewalling or egress filtering is provided (out of
  scope, §9). DNS resolution works through the standard NSS paths. Threat
  model: a network-enabled app can reach the LAN; the capability is declared
  in the manifest and surfaced by `cubectl ls` / `describe`, so it is
  auditable before install and at runtime.
- **Validation.** `cubectl doctor` checks, for every installed app, that
  `requires.network` and the presence of the drop-in agree. A manifest that
  requires network without the drop-in (the app would fail mysteriously at
  runtime) and a drop-in without the manifest flag (a silent over-grant) are
  both reported.
- **Remote/dev unaffected.** The sandbox applies to supervised units on the
  Pi; a dev process on the developer's own machine was never restricted.

---

## 4. Protocol changes (§6.1 additions)

New events (`cubed` → app, reliable tier):

```json
{"event":"focus.lost",  "reason":"app_switch"}   // reason ∈ app_switch | home | stopping
{"event":"focus.gained"}
```

Ordering guarantees:

- `focus.lost {reason:"stopping"}` is emitted before the stop sequence
  proceeds (best-effort before SIGTERM; an app must still tolerate SIGTERM
  without it, e.g. on `cubed` restart).
- `focus.gained` is always followed by `input.snapshot` before any
  `input.event`.

New commands (admin peers only): `power.blank`, `power.wake` (§2.2).

Changed semantics:

- `launch` of a resident app → `focus` (no `EEXIST`), §1.2.
- `present.dropped` gains `reason:"focus_lost"` on the remote path, §1.5.
- The `frame_stream_idle` teardown applies only to focused/starting remote
  sessions; suspended while paused, re-armed on `focus.gained`, §1.5.

No wire-format, framing, transport, or error-code-vocabulary changes.

---

## 5. Configuration and manifest changes

### `/etc/cube/system.toml` (§6.4)

```toml
[apps]
max_resident = 1          # ≥1. Running non-launcher apps (focused + paused).
                          # 1 = v5-equivalent behaviour (launch evicts previous).
```

### App `manifest.toml` (§7.2)

```toml
[requires]
cubekit = ">= 1.0"        # OR libcube = ">= 2.0" — alternative SDK-compatibility
                          # fields; an app declares exactly one, matching the SDK
                          # it links.
inputs  = ["joystick"]
sensors = ["imu"]
network = false           # optional, default false. true = the app package ships
                          # the systemd network drop-in (§3).

[power]
idle_blank = false        # optional, default false. true = the system idle-blank
                          # timer also runs while this app is focused (§2.1).
```

`cubed` treats a missing `[power]` table as `idle_blank = false` and a missing
`network` key as `false`. `cubectl doctor`'s manifest validation accepts the
new table and fields.

---

## 6. Observability (§11.1 additions)

`cubectl ls` and `cubectl status` gain, per app session:

```text
state                # starting | focused | paused | stopping
last_focused         # monotonic timestamp; eviction order is by this value
resident apps        # current count vs [apps].max_resident   (status, cubed section)
blank source         # idle | command | none                  (status, display section)
```

New journal-visible decisions: every eviction logs evicted app + trigger;
`power.blank`/`power.wake` log the requesting peer.

`cubectl doctor` gains one check: for every installed app, manifest
`requires.network` ⟷ presence of the per-instance network drop-in must agree
(§3); a mismatch in either direction is reported.

---

## 7. Compatibility and migration

- **Default config is v5-compatible.** `max_resident = 1` and no manifest
  opt-ins yield v5-observable behaviour, with two deliberate refinements:
  `launch` of the running app resumes instead of `EEXIST`, and the Home key's
  effect on the running app is now *specified* (paused, then evicted on the
  next launch) instead of ambiguous.
- **libcube (C++) apps need no changes.** `focus.lost`/`focus.gained` are new
  events; v5-era clients that ignore unknown events remain correct (paused
  apps already experienced `buffer.release {reason:"focus_lost"}` and resumed
  presenting on their own). libcube may add lifecycle callbacks later;
  nothing breaks if it does not.
- **cubekit requires v6, exclusively.** Its pause/resume lifecycle hooks are
  wired to the new events, its manifests may declare `[requires] network` and
  `cubekit`, and its `hello` handshake refuses anything below the v6 protocol
  surface with a precise startup error. There is **no degraded v5 mode** —
  backward compatibility is explicitly not a cubekit goal (that is libcube's
  scope), and no fallback behaviour exists to test or maintain.

---

## 8. Implementation notes (cubed)

- Resident-set bookkeeping lives in `app_registry` / `focus_manager`; the
  retained last-frame copies live beside the existing per-session scratch in
  `frame_pipeline` (bounded: `max_resident × 48 KiB`).
- Eviction reuses the existing stop sequence verbatim (§5.2 stop steps 2–6).
- `focus.lost` / `focus.gained` emission points already exist as internal
  focus transitions; v6 adds the app-directed events at those points.
- `power.blank` / `power.wake` reuse the §5.12 blank/wake paths; the only new
  state is the `blank source` annotation for `status`.
- The §5.2 launch sequence changes in exactly one step: step 3 ("stops it
  first") becomes "pauses it (and evicts the LRU paused app if the cap is
  exceeded)".
- The network capability needs **no `cubed` code** — enforcement is systemd's
  (`RestrictAddressFamilies` plus the per-instance drop-in). `cubed` only
  parses the new manifest fields; `cubectl doctor` gains the consistency
  check (§6).

## 9. Out of scope for v6 (unchanged stance, restated)

- Hard pause (cgroup freezer) and per-state resource throttling.
- Overlay planes / compositor-level notifications (still §11.2 future work;
  the in-app toast pattern in cubekit covers the near-term need).
- App-initiated blanking; blank schedules inside `cubed`.
- Per-app firewalling / egress filtering. The §3 network capability is binary
  (AF_INET/AF_INET6 on or off); finer-grained network policy is not designed.
- Multi-instance apps; more than one *focused* app.
