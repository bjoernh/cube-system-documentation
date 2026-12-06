# Cube 2.0 — System Design Specification, v7.1 (errata)

**Status:** Errata edition to SDS v7.
**Author:** Björn Hauffe (compositor remediation, drafted with Claude)
**Date:** 2026-07-02
**Base:** *Cube 2.0 — System Design Specification, v7* (2026-06-25). This edition
does **not** restate v7; it records the **decisions** the 2026-07-02 compositor
architecture review forced where v7 and the shipped code disagreed. v7 is left
**unedited** — read it as normative except on the points enumerated below, where
this edition supersedes it. Each item is a decision (D1–D9) from the compositor
remediation plan (`docs/compositor-plan.md`, §R0).

This edition additionally records one **feature** decision outside the compositor
review — **App catalog metadata (§7.2, §6.1)**, the manifest + `list`-verb changes
needed so the companion app can list installed apps by category with their packaged
metadata (LEDCube/cube#31, discovered
from LEDCube/cube-companion#5).
It is a separate section below the errata.

Scope of the review: SDS v7 §5.13 (compositor), §5.7.1 (modal input grab), §6.1
(wire verbs & events), §11.1 (`cubectl status`). The corresponding component PRs
are LEDCube/cube#32,
LEDCube/libcube#7,
LEDCube/cubekit#5.

---

## Errata

### D1 — Paused / unfocused presents: retain, do not drop (§5.1)

A base present from a **non-visible** (paused / unfocused) connection updates that
connection's **retained** layer content, is released `focus_lost`, and triggers
**no commit** and no visibility change. v7 §5.1 is correct; the reviewed code
dropped such presents. **Decision: implement retention** — a resumed app then
composes its *freshest* retained frame, not a stale one. (Remediation R1.5, atop
the per-layer submit ledger of R1.)

### D2 — Overlay memory bound and layer size (§5.13)

v7 stated overlay layers at **48 KiB**; that is the RGB565 *base* size. An overlay
layer is **ARGB8888 = 96 KiB** (384×64×4). **Errata: overlay layers are 96 KiB.**

Client overlays are **capped**: **4 per connection, 16 global**. An `overlay.acquire`
beyond either cap returns **`EBUSY`**. The DRM-side overlay store is thereby bounded
at 16 × 96 KiB worst case, and `compose()`'s per-frame layer walk is bounded with it.
(Remediation R2.6.)

### D3 — Launcher residency and eviction exemption (§5.13)

The launcher's base layer is **never evicted and not counted** against
`max_resident`. **Decision:** size the `LayerStore` at `max_resident + 1` and exempt
from LRU victim selection: the launcher's connection, the current `visible_base`,
and any in-flight `transition.to_conn`. `free()` clears `visible_base` when it frees
the visible connection so no dangling id blocks the self-restore (I5) guard.
(Remediation R3.1.)

### D4 — Transition "from" image = base-layer snapshot (§5.13)

v7 implied a transition blends *from* the composed output. The shipped code
snapshots the **visible base layer** (RGB565) as the "from" image. **Errata to match
the code:** the transition "from" is the outgoing **base-layer** snapshot in RGB565.
Screen-snapshot–style kinds (e.g. a future zoom) that must include overlays will need
a composed-output snapshot; that is deferred and noted here so the distinction is not
lost.

### D5 — Alpha model: straight (non-premultiplied) (§5.13)

**Errata:** overlay compositing uses **straight (non-premultiplied) alpha**. The
effective per-pixel alpha is `(source_pixel_alpha × layer_alpha)` with integer
division by `255`; the `over` operator is applied with that effective alpha. This is
pinned now, before any remote-path overlay exists, so producers and the compositor
never disagree on the blend.

### D6 — `present.displayed` during a transition (§6.1)

"Displayed" keeps its **LEDs-latched** meaning. During a transition, an accepted
present is acked **after the tick commit that first composes it** into the blend.
**Errata:** while a blend is in flight, "displayed" means "composed into the committed
blend". Presents from connections other than `transition.to_conn` and the visible base
are released `focus_lost` (they are not displayed). (Remediation R3.3.)

### D7 — `buffer.release` layer disambiguation (§6.1)

`buffer.release` gains an **optional `layer` field** (additive,
`skip_serializing_if`; absent ⇒ the base layer). SDKs route a release to the right
buffer pool by it, so an overlay release can never free a base-pool slot. Old clients
that omit / ignore the field keep working. (Remediation R4.1, consumed by R5/R6.)

### D8 — Transition-kind evolvability: lenient decode + capability discovery (§6.1)

The daemon decodes an **unknown** `transition.kind` token to **`cut`** (warn-logged)
rather than hard-failing a `launch`/`focus`. The `hello` response carries
`capabilities: { transition_kinds: [...], overlay: true }` so a client can degrade
deliberately. The shipped set is the **six** kinds: `cut`, `crossfade`, `dissolve`,
`dip_to_black`, `particle_dissolve`, `push`. (Remediation R4.2; both SDKs expose all
six — R5.8 / R6.3.)

### D9 — Launcher identity for the overlay capability (§5.3, §5.7.1)

The launcher is a supervised unit `cubed` starts itself. `register {name:"launcher"}`
is **enforced by MainPID-vs-`SO_PEERCRED`** exactly as for every other supervised app;
the previous unconditional-`Ok` special case is dropped. An impostor registering as
`launcher` gets **`EPERM`**, closing the modal-grab input-hijack path. (Remediation
R2.5.)

---

## App catalog metadata — enriched `list` (§7.2, §6.1)

*New in this edition (not part of the compositor review). Rationale:
LEDCube/cube#31.*

The companion app browses installed apps in two buckets (**Animations** = visualizer +
wellness scenes; **Arcade** = games) and renders each with its packaged metadata. Today
`cubed`'s `list` verb returns only `{name, status}` (`Request::List` in
`cubed/src/control_plane/admin/connection.rs`), so every entry deserializes with
`category: unknown` and both buckets are always empty — regardless of what is installed.
This is a `cubed`-side wire gap, **not** a category-token mismatch (companion's `Category`
and `cube-config::ManifestCategory` already agree on identical lowercase tokens). The
decisions below close it.

### A1 — `[app]` manifest gains four metadata fields (§7.2)

The §7.2 `[app]` table adds four **optional** fields alongside the existing
`name`/`display_name`/`version`/`category`/`icon`:

```toml
[app]
name = "snake"
display_name = "Snake"
version = "2.0.0"
category = "game"
icon = "icon.png"
accent = "green"                 # optional. Closed set — see A2. Absent ⇒ companion default.
description = "Classic snake, six faces"  # optional. Short blurb (Arcade sub-line).
preview = "preview.gif"          # optional. Preview image/gif filename — see A3.
players = { min = 1, max = 1 }   # optional. Structured player count; min ≤ max, min ≥ 1.
                                 #   Omit for non-player apps (visualizers/utilities).
```

Loader (`cube-config`) validates `accent` against the closed set (A2) and `players`
as `min ≤ max, min ≥ 1`; `cubectl doctor` surfaces violations (§11.1). The
`manifest_to_toml` emitter and cubekit's manifest generator learn the four fields too,
so emitter and loader stay agree-by-construction. All four are omitted from emitted TOML
when unset.

### A2 — `accent` is a core-owned canonical palette, with headroom

`accent` is a closed set of **palette-neutral colour tokens the core owns** — deliberately
decoupled from the companion's internal theme/css-var naming so the schema does not track
companion churn:

```
red · amber · yellow · green · cyan · blue · violet · magenta
```

The companion maps the subset it themes to its accent variables and **degrades any token it
does not theme to a fallback accent** (so adding a palette entry later is an additive,
non-breaking change on both sides). New tokens may be appended to this set without a schema
version bump.

### A3 — Asset packaging contract (icon/preview)

`icon` and `preview` are **bare filenames resolved flat in the app's install directory**,
`/usr/share/cube/apps/<app>/<file>`, alongside `manifest.toml` (§7.1). No subdirectory. This
is already what the companion gateway serves: `cube-gateway`'s app-asset route reads
`<apps_root>/<app>/<file>` (default `apps_root = /usr/share/cube/apps`) at
`/apps/<app>/asset/<file>`. The only new obligation is on the **app package**: ship the
icon/preview files into the app dir next to the manifest. No gateway or URL-builder change.

### A4 — `list` joins metadata; always-present fields; admin surface

`cubed` performs the join (single source of truth): it already parses every
`<app>/manifest.toml` at startup and holds each app's directory, so `list` enriches each
entry from the in-memory registry. Two rules:

- **Enrichment targets the admin-socket `list` — the companion surface.** The companion
  reaches `cubed` through `cube-gateway`, which speaks the **admin socket**; that is the
  surface whose `list` carries the catalog metadata (the `AppListEntry` shape below).
  *Correction (2026-07-04, from the implementation review):* an earlier draft of this
  decision said the enriched shape applies to **both** the admin socket **and** the client
  SEQPACKET `list`. That was written on the false premise that the two `list` surfaces share
  a `{name,status}` shape. They do not: the SEQPACKET twin (`cubectl`'s `list`, handled in
  `packet_dispatch.rs`) is a distinct **v5-compatible** shape — `{ apps: [names], sessions:
  [...] }`, with `apps` deliberately kept as bare names for `cubectl __complete-apps` and v5
  clients — and carries no per-app catalog metadata. No consumer needs metadata on that
  surface (`cubectl` does not render categories/accents; the companion uses the admin
  socket). The SEQPACKET `list` therefore **stays v5-compat by design** and is *not*
  enriched. What the two surfaces still share is the **canonical enumeration** (the installed
  app set ∪ live sessions, and each app's status); the admin↔SEQPACKET parity test asserts
  agreement on *that* (name + status), exercising the real SEQPACKET handler — not identical
  wire shapes.
- **Always-present fields** (admin `list`). Every entry emits **every** key; a value absent from the
  manifest serializes as JSON `null` (`accent`/`description`/`icon`/`preview`) or `null` for
  `players`. `name`/`status`/`display_name`/`category` are always populated. This gives
  consumers one fixed, self-describing shape (no "is the key there?" ambiguity).

`players` is carried **structured all the way to the wire** — `{ "min": N, "max": M }` — not
a pre-formatted display string; the client formats the label. Example entry:

```json
{
  "name": "snake",
  "status": "stopped",
  "display_name": "Snake",
  "category": "game",
  "accent": "green",
  "description": "Classic snake, six faces",
  "icon": "icon.png",
  "preview": "preview.gif",
  "players": { "min": 1, "max": 1 }
}
```

A visualizer with no accent/preview/players emits those keys as `null`.

### A5 — Coordinated fan-out

Implementation spans repos and must land in lockstep:

- **`cube-config`** — schema + loader validation (A1/A2); `manifest_to_toml` emitter.
- **cubekit** — manifest generator learns the four fields.
- **`cubed`** — enrich the **admin** `list` (`connection.rs`) with the `AppListEntry` shape;
  update the supervisor-`list` test doubles to it. The SEQPACKET `list` (`packet_dispatch.rs`)
  keeps its v5-compat `{apps,sessions}` shape (see A4); the admin↔SEQPACKET parity test
  asserts name+status agreement against the **real** SEQPACKET handler.
- **`cubectl doctor`** — validation rules for `accent` (closed set) and `players` (`min ≤ max`).
- **companion (`cube-companion`, linked follow-up)** — `AppInfo.players` moves
  `Option<String>` → a `{min,max}` struct (consequence of "structured all the way to the
  wire"), and its `Accent` enum gains a **fallback for unthemed palette tokens** (A2). Tracked
  as a linked cube-companion issue so it ships in step with the core wire change.

---

## Vocabulary and status corrections

- **Transition status casing.** The `cubectl status` / `CompositorStatus`
  `transition` string uses the **lowercase wire tokens** (`cut`, `crossfade`, …),
  never Rust `Debug` casing. (Remediation R3.6.)
- **Modal grab is layer-addressed in status.** `input_grab` reports `overlay:<layer>`
  (the acquired overlay layer id) or `base`, never the connection id. (SDS v7 §11.1;
  ARCH v2 §0.1.)
- **§15 implementation status.** v7 §15 marks the compositor **"IMPLEMENTED"**. Until
  the R7 cross-repo verification gates (contract CI, vkms pixel-capture harness,
  on-device acceptance) pass, the accurate status is **"implemented, remediation in
  progress."** Only when those gates are green may this be re-stated as IMPLEMENTED.

---

## Non-goals of this edition

This errata does not re-issue v7 or renumber its sections. It records the nine
compositor decisions, the app-catalog-metadata feature decision (A1–A5), and the
vocabulary/status corrections above. For everything else, v7 (and
the *cubed and cubectl — Internal Architecture v2* companion, as reconciled in the
remediation R8 pass) remains the reference.
