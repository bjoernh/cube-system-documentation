# Resident apps & focus

The cube shows one app at a time, but SDS v6 lets several stay **resident** —
loaded and running in the background, paused, ready to resume the instant you switch
back. This chapter covers the multi-app side of the
[lifecycle](lifecycle.md): how many apps stay resident, what "resident" costs, and
which one is evicted when you launch one too many.

## Focused, paused, resident

At any moment each running app is in one state:

- **Focused** — the one app on screen. Exactly one app is focused; it gets the
  display and the gamepad.
- **Paused** — registered and still running, but not on screen. It receives no
  input and its frames are dropped. It is **resident**.
- **Starting / Stopping** — transient: coming up, or going away.

> **Resident** = focused *or* paused (loaded in memory, a live process). A paused
> app is *softly* paused: the process keeps running and its parameters stay applied;
> it simply isn't drawn and gets no input. Resuming is instant because nothing was
> torn down.

```mermaid
flowchart LR
    subgraph Resident["resident&nbsp;(≤ max_resident)"]
        F["app A — Focused (on screen)"]
        P1["app B — Paused"]
        P2["app C — Paused"]
    end
    Disk["app D — on disk, not running"]
    P2 -. "evicted (LRU) when a new app needs the slot" .-> Disk
    Disk -. "launch" .-> F
```

The **launcher** is special: it is always available and does **not** count against
the resident cap.

## The resident cap: `max_resident`

How many non-launcher apps may be resident at once is set by `[apps] max_resident`
in the system config. The built-in default is `1` — the classic Cube 1.x / v5
"one app at a time" behaviour, where launching a second app stops the first — but
the **packaged `/etc/cube/system.toml` ships `max_resident = 2`**. Raise it to keep
more apps warm:

```toml
# /etc/cube/system.toml
[apps]
max_resident = 3
```

`cubectl status` reports the live picture — `focused_app`, the current
`resident_apps` count and `max_resident`, plus a `per_app` map with each running
app's `state`, `pid`, last-focused stamp and pause causes. `cubectl ls` lists the
installed apps, each with a `status` (focused / paused / starting / stopping /
stopped).

## Switching focus

Several commands move focus; they differ in whether they *restart* anything:

| Command | If the target is already resident | If it isn't |
|---|---|---|
| `cubectl focus APP` | **resumes** it (no restart) | starts it |
| `cubectl launch APP` | **resumes** it (no restart) | starts it (alias: `start`) |
| `cubectl switch APP` | same as `launch` (an alias) | starts it |
| `cubectl focus launcher` | returns to the launcher; the app stays resident, paused | — |

`launch`, `focus` and `switch` take an optional `--transition EFFECT` (see
[cubectl](cubectl.md)); the effect is animated when the target is already
resident.

So with `max_resident > 1`, `focus`/`launch` between warm apps is a cheap
resume — the paused app gets `on_resume` and is back on screen in a frame, with no
`init()`/`onStart()` and no reload.

## Eviction: who gets dropped

When you launch a *new* app and the resident cap is already full, `cubed` must free
a slot. It evicts the **least-recently-focused paused app**:

- only **Paused** apps are eligible — the Focused, Starting, and Stopping ones are
  never evicted;
- apps that have **never** been focused (e.g. something that registered but was
  immediately backgrounded) are dropped first;
- otherwise the one focused longest ago goes.

Eviction happens **before** the new unit is started, so the cap is never even
briefly exceeded. With `max_resident = 1`, the "least-recently-focused
paused app" is simply the app you just had open — which is why a launch there reads
as a plain swap.

```mermaid
sequenceDiagram
    participant Op as operator
    participant Cubed as cubed
    participant Old as LRU paused app
    participant New as new app
    Note over Cubed: max_resident is full
    Op->>Cubed: launch New
    Cubed->>Old: StopUnit (evict)
    Cubed->>New: StartUnit → focus
    New-->>Cubed: register → Focused
```

## How blank/wake fits in

Blanking the display ([`cubectl blank`](cubectl.md)) is a **system-wide power**
state, independent of focus. `cubed`'s session states don't change, but the SDK
pauses the *focused* app with cause `blanked: true`; the already-paused resident apps were paused for a different
reason (`focus_lost: true`) and stay as they are. `cubectl wake` resumes the focused
app. Because pause has these [two independent axes](lifecycle.md#pause-has-two-axes),
an app knows *why* it was paused and can react differently to "someone else is on
screen" versus "the whole cube went dark".
