# The cube simulator (cube-sim)

> **Availability:** `cube-sim` is a project development tool and is **not publicly
> available yet**. For a desktop preview of your own app, use the SDKs' built-in
> windows (libcube's 3D simulator, cubekit/ledcube's fallback window — see
> [Running apps on your dev machine](dev-rendering.md)).

`cube-sim` is a hardware-free virtual LED Cube: a desktop viewer that renders the 384×64 face strip onto a rotatable 3D cube, fed over the **real** CUBH/CUBF UDP frame protocol. It exists so that the everyday develop–run–look loop no longer has to end on the physical cube — but it is a development tool, not a release gate: **the sim never replaces on-hardware verification** (see the caveat at the end).

It is a host tool, not a cube package: there is no `.deb`; it is installed on the
dev machine with `cargo install` from its repository.

## Two modes, one binary

```text
Mode A — lite-sim (default)                Mode B — full-sim (`cube-sim display`)

 unmodified app (cubekit/libcube)           unmodified app        launcher, supervisor,
        │  admin JSON + CUBF/RGB565                │              params, presets, …
        ▼                                          ▼
 ┌──────────────┐                           ┌────────────┐  real cubed, unmodified
 │  cube-sim    │ fake-cubed:               │   cubed    │  except --drm-backend sim
 │  (viewer +   │ hello/register/acks,      └─────┬──────┘
 │  fake cubed) │ focus, input, params            │ SimDrmDevice: composed
 └──────────────┘                                 │ XRGB8888, CUBF tag 2
                                                  ▼
                                           ┌──────────────┐   input back via the
                                           │  cube-sim    │──▶ `input.inject` admin
                                           │  display     │    verb (production
                                           └──────────────┘    classify→route→deliver)
```

**lite-sim (Mode A)** impersonates exactly the remote surface cubed exposes to an app — admin socket lifecycle (`hello`/`register`/`frame_stream.bound`/`present.displayed` acks), input events, and an in-memory param store — so *unmodified* SDK apps render into the viewer and receive gamepad/keyboard input. No cubed, no Linux, no root required; this is the mode app authors want.

**full-sim (Mode B)** keeps the *real* `cubed` in the loop: cubed runs with `--drm-backend sim` and its `SimDrmDevice` streams the composed output (base + overlays, XRGB8888) to `cube-sim display` over UDP; pads and keyboard travel back through the `input.inject` admin verb and take cubed's production input path. You get the launcher, supervised app lifecycle, params/presets, `cubectl` — everything except photons. On macOS this runs cubed in a Lima VM; on a Linux host no VM is needed.

Full-sim needs **cubed ≥ 3.3.0** (the release that added the sim display backend, the `input.inject` verb, and event delivery to remote apps).

## lite-sim: running an app against the viewer

Start the viewer (window; or `--headless --screenshot strip.png` for CI/agents):

```sh
cube-sim        # admin socket /tmp/cube-sim/ctl, frame listener 127.0.0.1:2323
```

Then point an unmodified app at it. cubekit apps use the standard remote flow:

```sh
CUBE_HOST=/tmp/cube-sim/ctl CUBE_FRAME_HOST=127.0.0.1:2323 cargo run
```

libcube apps additionally force the remote backend (otherwise `selectBackend()` may pick the SDL window):

```sh
CUBE_BACKEND=remote CUBE_HOST=/tmp/cube-sim/ctl CUBE_FRAME_HOST=127.0.0.1:2323 ./build/my-app
```

The app registers, gets `frame_stream.bound` → `focus.gained` → an initial `input.snapshot`, and paces at full frame rate off the per-frame `present.displayed` acks (not the 4 fps no-ack fallback). A second `register` replaces the first (the old app gets `app.stopped` + EOF). `cubectl --host unix:/tmp/cube-sim/ctl get/set/describe/watch` works against the same socket for param tweaking while the app runs.

Viewer keys: `1` 3D cube · `2` flat strip · `3` unfolded cross · drag = orbit, wheel = zoom · `R` reset camera · `P` dump strip PNG · `H` HUD (app name, fps in/out, drops, pads, input target).

## full-sim on a native Linux host (no VM)

cubed runs natively with the mock lifecycle (no systemd/D-Bus needed); this is also what headless CI-style verification uses:

```sh
# 1. cubed with the sim display backend
CUBED_SIM_TARGET=127.0.0.1:2323 CUBED_SYSTEM_TOML=./system.toml \
cubed --lifecycle mock --drm-backend sim --input-backend mock \
      --control-socket /tmp/cube/ctl --admin-socket /tmp/cube/admin \
      --apps-dir ./apps --apps-var-dir ./var

# 2. the viewer, connected to the same admin socket
cube-sim display --connect unix:/tmp/cube/admin --frame-listen 127.0.0.1:2323

# 3. anything admin-plane, over the same socket
cubectl --host unix:/tmp/cube/admin status
```

Equivalent config-file form: `[display] sim_target = "127.0.0.1:2323"` in `system.toml` instead of `CUBED_SIM_TARGET`; `CUBED_DRM_BACKEND=sim` instead of the `--drm-backend sim` flag.

One dev-mode gotcha: a native (non-systemd) cubed cannot verify peer credentials on the SEQPACKET control socket, so local apps registering in dev mode need `CUBED_TEST_PEER_CRED_APP=1` in cubed's environment.

## full-sim on macOS: the Lima VM

Prereqs: [Lima](https://lima-vm.io) (`brew install lima`) and a directory of
arm64 cube `.deb`s (cross-built, or downloaded from the apt repository).

```sh
# in the cube-sim checkout
scripts/sim-up.sh --dist <dir-with-arm64-debs>
```

`sim/lima.yaml` provisions a Debian trixie arm64 guest with systemd, installs the cube debs from the read-only-mounted dist dir, points cubed at the host viewer via a systemd drop-in (`CUBED_DRM_BACKEND=sim`, `CUBED_SIM_TARGET=host.lima.internal:2323`), disables the hardware-bound `cube-gateway`/`cube-bt` units, and forwards the guest's `/run/cube/admin` unix socket to `<instance-dir>/sock/cube-admin` on the host. The viewer connects to that forward for `input.inject`; the same forward serves `cubectl --host unix:<sock>`, `cube-mcp`, and the companion from the Mac. Re-running `sim-up.sh` re-installs freshly built debs and restarts cubed — the full-sim replacement for installing on a real cube in daily work.

If the Lima network path proves lossy for the ~49 KB frame datagrams, the documented fallback is to run the viewer's frame listener on the guest's loopback and forward the UDP port instead (see the cube-sim README).

## The `display` subcommand

`cube-sim display` is the Mode B personality: it connects to cubed's admin socket as an admin peer (`hello` only, no `register`), listens for the SimDrmDevice's tag-2 frame stream (accept-any-token — the listener binds loopback/VM-internal, it is a peer filter, not auth), and forwards captured input as `input.inject` requests. `--headless`, `--screenshot`, and `--exit-after-frames` work the same as in Mode A, so the framebuffer-capture habits (and agents) transfer.

## Input

- **Gamepads** (gilrs, hotplug): mapped to the canonical wire vocabulary (`key`/`abs`, evdev-scale integers); per-player slots with `input.player_connected`/`input.player_disconnected` + `input.snapshot` resync, and focus-gain re-announce of seated pads (as `cubed` does).
- **Keyboard fallback**: WASD/arrows → D-pad, `z`/`x` → A/B, Enter → Start, Shift → Select.
- **Reserved keys**: on real hardware, Player-1 Select/Start/Guide are consumed by cubed as Back/Home/Power (Back/Home on release, Power on press; Select+Start held opens the param menu) and never reach apps. lite-sim *forwards* them by default (app authors testing pause menus want Start); `--reserved-keys` opts into cubed-faithful consumption, and `--no-input-events` mimics a `cubed` older than 3.3.0, which sent no `input.event` to remote apps.
- **`input.inject`** (full-sim): the viewer translates pads/keyboard into `input.inject` admin requests, which flow through cubed's production classify→route→deliver path — reserved keys, focus seams, and snapshots behave exactly as on hardware.

Two `input.inject` gotchas for anyone scripting it directly with a raw admin request (`cubectl` has no inject command):

1. **Hats must be injected at full scale (±32767).** Injected events skip cubed's evdev range grab, so the generic profile treats raw values as full-scale — an `abs_hat0x=±1` never latches the D-pad fold. The viewer already rescales its hat events; your scripts must do the same.
2. **Injected input reaches remote apps only via normal focus.** The admin `focus` verb rejects remote sessions (`ENOAPP`); a remote-registered app gets injected input only when it holds focus through the ordinary launcher/supervised path.

## Deviations from the design doc

The cube-sim design document (kept with the project's internal notes) defines the lite-sim emulation contract. Implementation corrected or refined the following:

| Area | Design doc said | What shipped |
|---|---|---|
| tag-2 frame transport (§5.3/§6.1/§6.4/§9.1) | one 98 304 B CUBF datagram per XRGB8888 frame | impossible — UDP/IPv4 payload caps at 65 507 B. Shipped: **2 CUBF fragments of 49 152 B** per frame, `reserved2 = (frag_count<<8) \| frag_index`; per-`seq` reassembly, latest-wins across partials. Real cubed rejects tag 2 / non-zero `reserved2`, so no production leakage. Doc corrected in place. |
| params (§5.5) | `describe` returns what the app registered | remote apps have no wire path to install a schema, so the store is **schemaless**: `set` creates keys, `describe` synthesizes a schema from stored values; `param.changed` also fans out to the owning app (mirroring cubed's register-time subscription) |
| CUBH handshake (§5.3) | one handshake per stream | SimDrmDevice re-sends its CUBH ~1 Hz; an identical handshake is idempotent — it neither resets the SeqGuard nor re-fires `frame_stream.bound` |
| `input.inject` scaling (§6.2) | events flow through the production path (implied: same values as evdev) | injected events skip the evdev range grab; hats must be sent at ±32767 (see above) |
| injected input to remote apps (§6.2/§6.3) | not specified | admin `focus` rejects remote sessions (`ENOAPP`); remote apps receive injected input only while focused via the normal launcher/supervised path |

## The caveat

The sim is wire-faithful, not silicon-faithful: no panel gamma/brightness behaviour, no real timing pressure, no DKMS/FPGA path, no Bluetooth stack, no audio/IMU. The release gate is unchanged — **anything that ships still gets verified on the physical cube** (see [Reviewing a PR on the cube](on-device-pr-review.md) and [The E2E test environment](e2e-test-environment.md)); cube-sim exists to make the hundred iterations *before* that verification cheap.
