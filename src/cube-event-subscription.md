# Event subscription & telemetry on the admin socket

> **Status:** implemented — **SDS v6 §5.13**, admin protocol **1.2**. This chapter
> doubles as the design record; the behaviour below is what `cubed` ships.
> **Depends on:** §5.12 (display power), the admin protocol in
> [Architecture](architecture.md#the-control-plane).
> **Used by:** the companion app's live NOW view, `cubectl watch --events`,
> `cube_watch`, and the MIDI bridge's LED feedback.

This chapter specifies the **event subscription** mechanism on the admin socket,
plus the **lifecycle**, **power**, **telemetry**, **brightness** and input
events built on it. Before it existed the only subscribable class was parameters,
so a companion app could not show a live "what's running / how is it doing" view
without polling. Subscriptions close that gap *at the daemon*, so every admin
client (`cubectl`, MCP, the MIDI bridge, the companion gateway) gets the same live
picture.

## Scope

**In scope:** a `subscribe`/`unsubscribe` command pair, per-connection
subscriptions, event-class filtering, an atomic subscribe-with-snapshot, the event
payload schemas for lifecycle/power/telemetry/brightness, and a small additive
extension to the `status` session shape (`pause_causes`, see
[Snapshot semantics](#snapshot-semantics)).

**Out of scope:** framebuffer capture is not an admin-socket concern. (Input
injection later gained its own admin verb, `input.inject`, independent of
subscriptions.) Peer authentication stays `SO_PEERCRED` + the `cubed` group (the system group
the admin socket is owned by; mode `0o660`); subscriptions add no new privilege
because they are strictly read-only. Remote transport, TLS, and
per-device auth are the gateway's job, not the daemon's.

## Design principles

These keep the extension consistent with the existing control plane rather than
bolting on a parallel one:

- **It is the existing protocol.** `subscribe`/`unsubscribe` are ordinary
  **requests** (carry an `id`, get a **response**); deliveries are ordinary
  **events** (no `id`). Three message kinds, JSON Lines, 64 KiB cap — all as in
  [§the control plane](architecture.md#the-control-plane). Nothing new on the wire
  shape.
- **Opt-in, never broadcast.** Events are delivered **only** to connections that
  subscribed to their class. A client that asks for nothing (today's MIDI bridge)
  sees no new traffic. This is what lets the spec ship without disturbing existing
  clients.
- **Per-connection, connection-scoped lifetime.** A subscription belongs to the
  admin connection that created it and is torn down automatically when that
  connection closes (exactly how `cubectl watch` ends on Ctrl-C today). No
  server-side subscription registry survives a disconnect.
- **Subscribe *with* snapshot.** A subscriber can request the current state of the
  classes it subscribes to, delivered **atomically with** the subscription, so
  there is no read-then-subscribe gap. This is the property the gateway needs to
  resync after a `cubed` restart.
- **Per-class delivery guarantees.** Discrete lifecycle events are
  **reliable and ordered**; high-rate telemetry/param/brightness events are
  **coalescible** (latest-wins) under backpressure. Defined precisely in
  [Delivery & backpressure](#delivery-ordering-and-backpressure).
- **Explicit selectors.** Every `subscribe` names its classes in `events` (an
  empty selector is rejected). `watch` / `cube_watch` are thin clients of
  `subscribe`. The admin **protocol version was bumped** so clients can
  feature-detect (see [Compatibility](#compatibility-and-migration)).

## Event classes

A subscription names one or more **classes**. Each class has a scope (global, or
per-app), a delivery guarantee, and a rate discipline:

| Class | Events | Scope | Guarantee | Rate |
|---|---|---|---|---|
| `param` | `param.changed`, `params.changed` | per app | coalesce per key | on change |
| `lifecycle` | `app.started`, `app.stopped`, `app.state`, `focus.changed` | global or per app | **reliable, ordered** | on change |
| `power` | `power.state`, `power.battery` | global | **reliable, ordered** | on change |
| `telemetry` | `app.stats` | focused app | coalesce | throttled (`interval_ms`) |
| `brightness` | `brightness.changed` | global | coalesce | on change |
| `input_bindings` | `input.binding_changed`, `input.tuning_changed` | global | **reliable** | on change |
| `input_capture` | `input.capture` | global | lossy | per input event (opt-in, see [Gamepad](cube-gamepad.md)) |
| `remote_render` | remote-frame diagnostics | global | **reliable** | on change (installed implicitly by `register {mode:"remote"}`) |

The `power` class is the admin-plane projection of the SDK's
`power.state {active|blanked}` edge (see [cubekit §3.2](reference/cubekit-spec-v1.md)) — it
**mirrors** that vocabulary rather than inventing a parallel `display.*` one, so a
UI and an app agree on what "blanked" means.

`focus.changed` is global within `lifecycle`.

> **Why `telemetry` is its own class and throttled.** FPS/drops update every
> frame (~60 Hz). Pushing them unconditionally would swamp the thread-per-connection
> daemon and the 64 KiB framing. `app.stats` is therefore sampled at a
> subscriber-chosen `interval_ms` (default **1000 ms**, floor **100 ms**) and is
> emitted only for the **focused** app — paused/resident apps draw nothing, so they
> have nothing to report.

## The commands

### `subscribe`

```jsonc
// request
{
  "id": 17,
  "cmd": "subscribe",
  "events": ["lifecycle", "telemetry", "brightness"],  // classes and/or specific event names
  "app": "*",            // "*" (all apps) or a specific app name; ignored by global classes
  "interval_ms": 1000,   // telemetry sample period; clamped to [100, 60000]
  "snapshot": true,      // deliver current state atomically with the subscription
  "max_events": null,    // optional bound: auto-unsubscribe after N events (MCP cube_watch)
  "timeout_ms": null     // optional bound: auto-unsubscribe after this long (MCP cube_watch)
}
```

```jsonc
// response
{
  "id": 17,
  "ok": true,
  "result": {
    "sub_id": "s-3",          // connection-local id, used to unsubscribe
    "event_seq": 5012,        // the current connection event sequence (see ordering)
    "snapshot": { /* see below, present iff snapshot:true */ }
  }
}
```

- **`events`** (required, non-empty) accepts class names (`"lifecycle"`) and/or
  individual event names (`"app.stats"`) for fine selection.
- **`app`** scopes the per-app classes (`param`, `lifecycle` when you want one
  app, `telemetry`). `"*"` means all apps. Global classes (`power`, `brightness`,
  `input_bindings`, `input_capture`, `remote_render`) ignore it.
- **`snapshot`** — when `true`, `result.snapshot` carries the current state for the
  subscribed classes (see [Snapshot](#snapshot-semantics)). The snapshot reflects
  daemon state at the instant the subscription was installed; **no event delivered
  after that instant is folded into the snapshot**, and none is dropped — so a
  client can apply snapshot-then-stream with no gap and no double-count.
- **`max_events` / `timeout_ms`** make a *bounded* subscription that auto-cancels,
  reproducing today's `cube_watch` semantics. Omit both for an open-ended live
  subscription (the gateway's case). When a bound fires, the daemon sends a final
  `subscription.ended { sub_id, reason: "max_events" | "timeout" }` event.

### `unsubscribe`

```jsonc
{ "id": 18, "cmd": "unsubscribe", "sub_id": "s-3" }     // one subscription
{ "id": 18, "cmd": "unsubscribe", "all": true }          // all on this connection
```

Responds `{ "id": 18, "ok": true }`. Unknown `sub_id` → `ok:false` with an error,
not a fault.

### `subscriptions`

```jsonc
{ "id": 19, "cmd": "subscriptions" }
// → result: [ { "sub_id": "s-3", "events": [...], "app": "*", "interval_ms": 1000 }, ... ]
```

Lists the subscriptions active **on this connection** (introspection/debugging).

## Event payloads

All are **events** (no `id`). Reliable classes carry `event_seq`, a per-connection
monotonic counter that lets a client detect a gap (and, after a reconnect, know it
must re-snapshot). Coalescible classes may skip intermediate values, so they are
**not** gap-checked.

### lifecycle

```jsonc
{ "event": "app.started", "app": "myapp", "event_seq": 5013 }

{ "event": "app.stopped", "app": "myapp",
  "reason": "evicted",          // present iff not a clean stop; daemon's open
                                // wire vocabulary (see note below)
  "event_seq": 5014 }

{ "event": "app.state", "app": "myapp",
  "from": "focused", "to": "paused",
  "cause": { "focus_lost": true, "blanked": false },   // present on focus/blank pauses
  "event_seq": 5015 }

{ "event": "focus.changed",
  "focused_app": "myapp", "previous": "launcher",
  "event_seq": 5016 }
```

`app.state.to` is one of the [lifecycle states](lifecycle.md#the-states)
(`starting` / `focused` / `paused` / `stopping`). The `cause` mirrors
`PauseCauses { focus_lost, blanked }`. **As implemented, `app.state` mirrors
*supervisor session* transitions, which are focus-driven only** — a session
moves `focused → paused` on focus loss, so the cause on a pause edge is always
`{ focus_lost: true, blanked: false }`. A display blank does **not** transition a
session (the focused session stays `focused`; §5.12), so `blanked` never appears
on an `app.state` edge: it is surfaced globally by `power.state` and, per-app, as
a *projection* in the snapshot/`status` (`sessions[].pause_causes.blanked` is true
for the focused app while the display is blanked — see
[Snapshot](#snapshot-semantics)). The wire `reason` on `app.stopped` is the
daemon's **open vocabulary** from `AppStopReason::wire_reason()`: a clean stop
omits `reason` entirely, otherwise it is one of `failed` (the app's unit failed —
the "crash" case), `register_timeout`, `replaced`, `evicted` (LRU eviction),
`pid_mismatch`, `control_lost`, `frame_stream_idle`, `frame_stream_lost`. There is
no distinct `app.crashed` event (open question 2, resolved: a crash is
`app.stopped { reason: "failed" }`).

> **`app.state` reports cause at the transition edge only.** Like the SDK
> ([cubekit §3.2](reference/cubekit-spec-v1.md)), this spec does **not** re-fire on a
> pause-cause change that does not change the state — e.g. a resident app already
> `paused` for `focus_lost` when the display then blanks. The global blank is still
> reported (via `power.state`), and the *current* per-app `PauseCauses` is always
> queryable in the lifecycle snapshot (`sessions[].pause_causes`, see
> [Snapshot](#snapshot-semantics)). Admin lifecycle events therefore mirror cause
> on edges, not every cause flip — by design, to avoid event spam for a fidelity no
> UI renders.

### power

```jsonc
{ "event": "power.state", "state": "blanked", "event_seq": 5017 }
{ "event": "power.state", "state": "active",  "event_seq": 5018 }
```

System-wide display power, per §5.12, named to match the SDK's
`power.state {active|blanked}` ([cubekit §3.2](reference/cubekit-spec-v1.md)) rather than a
parallel `display.*` vocabulary. A blank does not produce an `app.state` (the
focused session stays `focused`); `power.state` reports the *display* edge itself
so a UI can show a global "asleep" state, and the SDK reports it to the app as a
pause cause.

```jsonc
{ "event": "power.battery", "battery": { "percent": 75, "state": "charging", "time_to_full_s": 5400 }, "event_seq": 5019 }
{ "event": "power.battery", "battery": { "percent": 74, "state": "unknown" }, "event_seq": 5020 }  // the hardware cannot tell
{ "event": "power.battery", "event_seq": 5021 }                                // battery gone or unreadable
```

Since protocol 1.3. Sent when the level, state or health of the cube's [battery](battery.md) changes; its
measurements are only in `status`. Never sent on a cube without one.

### telemetry

```jsonc
{ "event": "app.stats", "app": "myapp",
  "fps": 59.7,
  "drops": 12,            // cumulative since the session started
  "drops_delta": 0,       // since the previous app.stats on this subscription
  "frame_seq": 218833 }   // latest presented frame sequence
```

Sampled at `interval_ms` for the focused app, drawn from the **same counters
`status` already reports** (state, FPS, drops). If no app is focused (launcher
only, or display blanked), `app.stats` is suppressed rather than sent as zeros.

### brightness

```jsonc
{ "event": "brightness.changed", "value": 200 }   // 0–255
```

Emitted whenever brightness changes from any source (`cubectl brightness`, MCP,
the launcher, the gateway), so every client's slider tracks truth —
the same multi-writer consistency `param.changed` gives parameters. The emit point
is the `BrightnessService` choke point all writers share (see
[Prerequisites](#implementation-prerequisites)); a no-op set (same value) emits
nothing.

### subscription.ended

```jsonc
{ "event": "subscription.ended", "sub_id": "s-3",
  "reason": "max_events" }   // "max_events" | "timeout" | "overflow"
```

Terminal for that `sub_id`: no further events are delivered for it, and the
subscription is removed server-side. It is a control notification rather than a
state edge, so it carries **no `event_seq`** and is not gap-checked. `max_events` /
`timeout` fire for bounded subscriptions and are delivered reliably (the path is
not under pressure). `overflow` is **best-effort**: it is attempted when a reliable
class could not be delivered to a slow subscriber, but the reliable signal of
overflow is the **connection close** that accompanies it, not this event — see
[Delivery](#delivery-ordering-and-backpressure).

### param (unchanged)

`param.changed` / `params.changed` keep their current shape and `seq` field (see
[Parameters & presets](parameters.md)). Listed here only so a single subscription
can include them alongside the new classes.

## Snapshot semantics

When `snapshot:true`, `result.snapshot` carries the current state for each
subscribed class. This is what the gateway requests on (re)connect so it never
shows a stale or half-built picture. The schema below is **normative** — clients
and the companion model bind to exactly this shape:

```jsonc
"snapshot": {
  "lifecycle": {                        // the `status` multi-app view
    "max_resident": 4,
    "resident_apps": 2,
    "focused_app": "myapp",
    "sessions": [
      { "app": "myapp",    "state": "focused", "pid": 5123, "last_focused": 42,
        "pause_causes": { "focus_lost": false, "blanked": false } },
      { "app": "launcher", "state": "paused",  "pid": 4001, "last_focused": 41,
        "pause_causes": { "focus_lost": true,  "blanked": false } }
    ]
  },
  "brightness": { "value": 200 },
  "power": { "state": "active",
             "battery": { "percent": 75, "state": "unknown" } } // omitted without a battery
}
```

Only subscribed classes appear. `last_focused` is a monotonic focus stamp (a
number), not a time. There is **no telemetry section** in the snapshot today — the
first `app.stats` arrives after one `interval_ms`. Three points pin the schema and
its size:

- **`status` is extended with `pause_causes`, additively.** The `lifecycle`
  snapshot carries the same per-session fields as `status` (which keys them by app
  in its `per_app` map), and this spec adds `pause_causes` to *both* — a new field on the session object that old
  clients (and `cubectl`) simply ignore. This is part of the §5.13 daemon change
  (see [Implementation prerequisites](#implementation-prerequisites)); it is the
  one place §5.13 touches an existing payload, and it does so additively so the
  "one model for `status` and snapshot" guarantee holds without forking the schema.
- **The snapshot is bounded by a small constant, not by schema size.** It carries
  only the bounded classes — the lifecycle session summary plus scalar telemetry /
  brightness / power — and **never `param`** (current values are read with
  `get-all`). The only growth axis is the session list, capped at `max_resident`,
  which is a small daemon-configured residency cap (the cube keeps "a few" apps
  resident — single digits; see [App lifecycle](lifecycle.md)). At a fixed
  per-session record of order ~100 bytes, the snapshot is `max_resident × O(100 B)`
  — kilobytes at most, orders of magnitude under the 64 KiB cap. No paging or
  "deliver as first stream events" escape hatch is needed, and none is permitted.
- **Cap behaviour is defined, not assumed.** If a snapshot would ever exceed 64 KiB
  (impossible under any sane `max_resident`, but stated so it is not undefined), the
  daemon **fails the `subscribe` with `ok:false` and an error** rather than
  truncating or paging; the client falls back to reading narrower state directly
  (`status`, `get-all`). The subscription is not installed in that case.

- **Snapshot-then-stream is convergent, not lock-atomic.** The implementable
  guarantee (and what `cubed` provides) is: the subscription is **installed
  first**, the `event_seq` baseline and the state snapshot are read **after**
  install, and the subscribe response carries that snapshot. Because the
  subscription is live before the read, any state change racing the read is also
  delivered as a stream event — so a client that applies *snapshot, then every
  event* always converges to the daemon's true state. An edge may be both in the
  snapshot and re-delivered as an event; this is harmless because the payloads are
  **state-carrying** (latest value wins) and the application is idempotent. The
  `event_seq` in the subscribe result marks the baseline the reliable stream
  counts up from. (A single global lock spanning install-and-read would make it
  strictly gap-and-dup-free, but is neither necessary nor what the daemon does.)

`sessions[].pause_causes` is what makes the current per-app cause set queryable
even though `app.state` only reports cause on transition edges (see the note under
[lifecycle](#lifecycle)).

## Delivery, ordering, and backpressure

A single admin connection can be slow (a laggy gateway, an SSH-forwarded link).
The daemon must not block its own reactor or grow an unbounded queue:

- **Ordering.** Events on one connection are delivered in the order the daemon
  produced them. `event_seq` increments per reliable event on that connection; a
  client seeing a jump knows it missed something and should re-snapshot.
- **Reliable classes (`lifecycle`, `power`) are never silently dropped.** They are
  discrete and meaningful. If a subscriber's send buffer would overflow even for
  these, the daemon **closes the connection** — and connection close is the
  **normative reliable signal** of overflow, *not* the `subscription.ended` event.
  The daemon emits `subscription.ended { reason: "overflow" }` **best-effort** first
  (it may not fit, precisely because the path is overflowing), but a client must not
  depend on receiving it: a dropped admin connection means "I may have missed a
  reliable edge," and the client re-snapshots on reconnect. This resolves the
  paradox of trying to reliably deliver a final event down a path that is by
  definition out of room — the dropped socket, which cannot be lost, carries the
  guarantee. (Bounded ends — `max_events` / `timeout` — are delivered normally, not
  under pressure, so their `subscription.ended` is reliable in the ordinary way.)
- **Coalescible classes (`param`, `telemetry`, `brightness`) collapse under
  pressure.** Only the latest value per key (param), per app (telemetry), or
  globally (brightness) need be delivered; intermediate values may be skipped.
  This matches how the MIDI bridge already coalesces CC and how the real display
  drops stale frames — latest-wins is the house style.
- **Telemetry rate.** `interval_ms` is clamped to `[100, 60000]`; the daemon emits
  at most one `app.stats` per interval per subscription regardless of frame rate.
- **Framing.** Every event fits the 64 KiB admin message cap. `params.changed`
  already carries only changed keys, and the subscribe snapshot is bounded by
  construction (lifecycle summary + scalar state, never `param`; see
  [Snapshot semantics](#snapshot-semantics)), so no message in this extension can
  approach the cap and no paging mechanism is required.

## State-machine mapping

The events are a faithful projection of the existing
[app lifecycle](lifecycle.md#the-states) — no new states, just observability:

```mermaid
stateDiagram-v2
    [*] --> Starting: launch → (emit nothing yet)
    Starting --> Focused: register → app.started + focus.changed + app.state(→focused)
    Focused --> Paused: focus.lost → app.state(→paused, cause)
    Paused --> Focused: focus.gained → app.state(→focused) [+ focus.changed if focus moved]
    Focused --> Stopping: stop / crash → app.state(→stopping)
    Paused --> Stopping: stop / crash / LRU evict → app.state(→stopping)
    Starting --> Stopping: register timeout → app.stopped(reason: register_timeout)
    Stopping --> [*]: app.stopped(reason)
```

`focus.changed` fires whenever the focused app changes (including launcher↔app
transitions cubed drives via the reserved Back/Home keys). `app.stats` is gated on
the `Focused` state: it starts when an app becomes focused and stops when it leaves
focus or the display blanks (a `power.state {blanked}` edge).

## Client surface (the twins)

Per the project's "everything has a CLI and an MCP twin" convention, the daemon
mechanism surfaces in both, mirroring the new command:

- **`cubectl`** — `watch` gains `--events <class,...>`, `--app <name|*>`,
  `--interval <dur>`, and `--snapshot`; with no flags (`cubectl watch APP`) it
  subscribes to `param` for that app. Everything runs over the admin socket
  (`/run/cube/admin`).
- **MCP (`cube-mcp`)** — `cube_watch` gains an `events` selector and the
  `interval_ms` / `snapshot` options; its existing `max_events` / `timeout_ms`
  bounds map straight onto the bounded-subscription fields above. Without
  `events` it subscribes to `param` for the given app.

Both twins reach the admin plane through a **shared client crate**
(`cube-admin-client`, extracted from the MIDI bridge): the JSON-Lines connect +
`hello`, id-matched request/response demux, the out-of-band event stream, and
`subscribe` / `subscribe_collect` helpers. It is published on crates.io as
part of [`cube-proto`](https://github.com/bjoernh/cube-proto).

## Compatibility and migration

- **Delivery is opt-in.** A connection that never sends `subscribe` (a plain
  `cubectl set`) sees no event traffic. The former auto-forward of remote-rendering
  diagnostics was removed; those events now ride the `remote_render` class, which a
  remote registration installs implicitly. **One consequence is not
  back-compatible by omission:** because the admin plane never auto-forwarded
  `param.changed` before this spec wired the subscription engine, the **MIDI
  bridge now sends an explicit `subscribe { events: ["param"], app: "*" }` after
  `hello`** to keep its bidirectional LED feedback — its only behavioural change.
- **`watch` / `cube_watch`** send `subscribe { events: ["param"], app }` (bounded
  form for MCP) when no other selector is given.
- **Protocol version bump.** `cubed` advertises the admin protocol version in the
  `hello` OK response (`HelloResult { protocol_version, surface }`) — there is **no
  separate `version` verb**. This spec bumps it to **`"1.2"`** (major 1, minor 2;
  from §5.12's `"1.1"`). This extension is a **hard dependency** of the companion
  gateway: the gateway reads the `hello` version at startup and
  **refuses to start** against a daemon that does not advertise this feature,
  failing with a clear message rather than silently degrading. There is no
  poll-`status` fallback — synthesising lifecycle/telemetry/brightness from
  `status` cannot reproduce reliable `event_seq`, atomic subscribe-with-snapshot,
  or a brightness source (`status` does not include brightness), so a "client can't
  tell push from poll" contract would be false. The extension is implemented before
  the gateway by design (this is its whole point), so the only daemon it ever meets
  already supports it.

## Implementation prerequisites

Three payload guarantees in this spec are **not** purely a projection of state
`cubed` already exposes; each needs a new internal hook or an additive payload
change. **Status of each, as built (this section now records the outcome):**

1. **A brightness-change emit point — done.** `brightness.changed` is published by
   a new `BrightnessService` choke point that every writer (admin/seqpacket
   `brightness.set`) goes through; it emits on every *effective*
   change (a no-op set is silent) and tracks the accepted value so `brightness.get`
   reads back the freshest target.
2. **An observable LRU-eviction hook — already satisfied.** The resident-apps
   eviction path already records `AppStopReason::Evicted`, so
   `app.stopped { reason: "evicted" }` falls straight out of `wire_reason()`; no
   new hook was needed.
3. **`pause_causes` on `status` sessions.** The lifecycle snapshot reuses the
   `status` session shape, extended with `pause_causes`
   ([Snapshot semantics](#snapshot-semantics)). This is an **additive** change to
   the `status` payload (a new field old clients ignore), and the `status`
   documentation in [cubectl](cubectl.md) is updated alongside it. Keeping the field
   on `status` itself — rather than only in the snapshot — is what lets the
   companion bind one model to both.

## Open questions / deviations

Track these alongside [the deviation report](reference/deviation-report.md):

1. **Stats cadence & fields.** Is a single `frame_seq` + cumulative/delta `drops`
   enough, or does the companion want jitter / submit-latency too (the counters
   `cube::publishStats(true)` already exposes on the remote backend)? Default here
   is the minimal `status`-equivalent set.
2. **`app.crashed` as a distinct event vs `app.stopped{reason:…}`.** *Resolved:*
   this spec folds a crash into `app.stopped { reason: "failed" }` (the daemon's
   actual wire reason for a unit failure) to keep the discrete set small; revisit
   only if a UI needs to react to crashes specifically.
