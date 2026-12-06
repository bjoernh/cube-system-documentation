# The E2E test environment

> **Project-internal tooling.** This chapter describes the end-to-end test harness
> in the project's release meta-repo (`scripts/e2e.sh`), which is not public. It is
> included to document how the system is tested.

The cube's nastiest bugs do not live in any one binary — they live in the *seam* between `cubed`, the systemd unit topology, evdev input, polkit/udev, and the app lifecycle. The *coldplug gamepad fold* (a game launched onto already-connected pads saw no controllers) and stale-controller-roster bugs are only reproducible with a *running* `cubed`, the real users and groups, the real units, and a controller that connects at the wrong moment. Unit tests cannot reach that seam, and a developer laptop cannot reproduce it.

The E2E test environment is a Docker image that **behaves like a real cube**: it boots `cubed` under real systemd (PID 1) from the **real `.debs`**, so the runtime identity — the `cubed` group, the `cube-daemon`/`cube-app` users, the `cubed.service` / `cube-app@.service` units, the polkit rule, the udev rules — is reproduced exactly, because it is all created by `cubed.postinst` rather than hand-faked. The hardware-coupled bits (the FPGA-over-SPI DRM panel, physical gamepads) are stubbed. An agent or CI can then start `cubed`, `cubectl launch` an app, inject a synthetic gamepad, and assert on the journal or the framebuffer — all in a container.

## Quick start

```sh
scripts/build.sh --arch amd64 all      # produce the cube .debs in dist/amd64/
scripts/e2e.sh   --arch amd64 build    # build the cube-e2e:amd64 image
scripts/e2e.sh   --arch amd64 run smoke          # boot the cube, reach cubectl
scripts/e2e.sh   --arch amd64 run coldplug-fold  # the coldplug-fold regression test
```

`scripts/e2e.sh scenarios` lists what is available. `scripts/e2e.sh --arch amd64 shell` drops you into a booted container for interactive poking.

A stock `build.sh` run yields the core packages (`cubed`, `cubectl`, …), the launcher and the app template; the companion is arm64-only and is skipped on amd64.

`amd64` is the default and the fast path — it runs natively on a dev box or CI runner with vkms and `/dev/uinput`. `--arch arm64` produces the real-target image; run it on a native arm64 host (running an arm64 image on an amd64 host needs qemu binfmt and is slow and flaky).

## How fidelity is achieved

Two principles keep this honest:

**Install the real `.debs`.** `scripts/e2e.sh build` stages every `dist/<arch>/*.deb` (except debug symbols) into the image and installs them with `apt-get`, exactly as on a real cube. The users, groups, units, polkit rule and udev rules all come from the package maintainer scripts — nothing about the cube's identity is reconstructed by hand, so the packaging seam itself is under test.

**Never edit the shipped unit.** Test configuration is layered on with systemd **drop-ins** under `/etc/systemd/system/cubed.service.d/`, the same mechanism used on a real cube to enable `--capture-on-present` for framebuffer captures. The shipped `cubed.service` is untouched.

`cubed.service` is shipped *disabled* in the image: with no drop-in it defaults to real DRM and would crash-loop with no `/dev/dri`. Each scenario starts `cubed` deliberately, after writing the drop-in that selects the display backend.

## The display split

Most control-plane and input bugs need a real lifecycle — real D-Bus app spawning, real udev input — but no pixels. The default drop-in gives exactly that:

```ini
[Service]
Environment=CUBED_DRM_BACKEND=mock
Environment=CUBED_INPUT_DEBUG=true
Environment=RUST_LOG=cubed=debug,cube_input=debug,info
```

Mock DRM is an in-memory framebuffer, so no `/dev/dri` is required. The `RUST_LOG=…debug` line matters: the coldplug-fold marker is a `tracing::debug!`, EnvFilter-gated, so without it the journal stays silent.

For pixel assertions, `--vkms` swaps in a real-DRM drop-in that points `cubed` at the host's vkms card and enables `--capture-on-present` (capture only fires on the real backend). The host must have vkms loaded; the harness passes the card in and decodes the captured frame with `decode_fb.py`.

```sh
scripts/e2e.sh --arch amd64 run coldplug-fold --vkms   # auto-detects /dev/dri/cardN
scripts/e2e.sh --arch amd64 run <scenario> --vkms --drm-card /dev/dri/card1
```

## Input modes — `--mode udev | direct`

A virtual 8BitDo pad (`cube_virtpad.py`, a small uinput gamepad emulator) is created with `uinput`. Both modes have to materialise the device node and ACL themselves, because the container's `/dev` is a plain tmpfs — not devtmpfs — so neither the kernel nor udev ever creates a node for an in-container uinput device. `/sys`, however, is the host's live sysfs, so the harness reads the device's major:minor from `/sys/class/input/eventN/dev`, `mknod`s the node, and `setfacl`s `cube-daemon` onto it.

- **udev (default)** — drives cubed's *real* discovery → assign → grab → **roster** path. After provisioning the node, the harness re-emits the device's `add` uevent with `udevadm trigger`; cubed's `UdevMonitor` (reached because the container shares the host net namespace, `--network host`) then runs the genuine assignment logic and the pad lands in the connected-controller roster (verify: `cubectl input controllers` shows it as `P0`). **This is the only mode that populates the roster** that the focus-gain re-announce reads, so it is the one `coldplug-fold` needs.
- **direct** — points cubed at the node with `--input-device` (a debug-gated flag). Deterministic and netns-independent, but the debug adoption path deliberately *bypasses* the roster, so `coldplug-fold` under `--mode direct` reports `roster_len=0` and fails by design. Use direct mode to prove input *adoption*, not the roster behaviour.

**Verdict (reference amd64 host, kernel 6.17):** udev mode is the default and the one that exercises the coldplug fold end-to-end. The earlier worry that container netns would block udev discovery was half-right — uevents *do* reach cubed's monitor under `--network host`; what the container can't do is create the device node, which the harness handles. Both modes seat the controller *before* the app is launched (the coldplug precondition).

## What a scenario looks like

Scenarios live in `scripts/e2e-scenarios/*.sh`, are bind-mounted into the container (so editing one needs no rebuild), and `source /opt/cube-e2e/scripts/e2e-lib.sh` for the helpers: `apply_default_dropin`, `restart_cubed`, `wait_cubed_ready`, `boot_cubed_with_pad`, `pad_send`, `journal_has`, `wait_journal`, and `e2e_pass` / `e2e_fail`. A scenario prints `[scenario] PASS|FAIL: …` and exits 0/1.

`coldplug-fold.sh` is the worked example: it coldplugs the pad, launches a *supervised* app (`apptemplate` by default, override with `E2E_APP`; a launcher would be immune because it registers before focus is committed), and asserts the producer-side fix fired —

```
focus-gain on register: delivering focus.gained + snapshot + controller re-announce   (roster_len >= 1)
```

— treating the `focus-gain on register skipped` line as the regression signature. The marker strings come straight from `cubed`'s focus handling; the fix is described in the `cubed` changelog entry for 2.4.1.

To add a scenario, drop a new `*.sh` in `scripts/e2e-scenarios/`, source the lib, and assert. It is immediately runnable with `scripts/e2e.sh run <name>`.

## Exit codes & artifacts

`scripts/e2e.sh run` exits **0** (PASS), **1** (scenario FAIL), **2** (usage), or **3** (infrastructure — debs missing and the build failed, image build failed, or systemd never booted). Every run drops artifacts under `dist/e2e/<arch>/<scenario>-<timestamp>/`: `journal-cubed.txt`, `journal-app.txt`, `status.json`, `result.txt`, and for `--vkms` the captured `fb.bin` / `fb.png`.

## Image caching

The Dockerfile is layered so the expensive apt-dependency layer is cached and only the thin cube-`.deb` layer rebuilds on a routine `build`:

1. base image + apt dependencies + systemd container hardening — **cached**, heavy;
2. baked helper scripts — **cached**, rarely changes;
3. the cube `.deb` snapshot — **thin**, rebuilt whenever `build.sh` produces new debs.

The apt index is kept after layer 1, so installing the local `.debs` in layer 3 needs no network when their dependencies are already satisfied above. A fully fresh build — re-fetching apt dependencies and the base image — is only needed when the dependency set or base image changes (roughly monthly):

```sh
scripts/e2e.sh --arch amd64 build --no-cache
```

If a freshly built deb pulls in a shared library that layer 3 has to download, add that library to the layer-1 apt list so the frequent rebuild stays download-free.

## CI gate

A CI workflow runs the amd64 build plus the `smoke` and `coldplug-fold` scenarios on pull requests and on pushes to `main` (documentation-only changes are skipped; it can also be started by hand), and uploads the artifacts.

**Runner prerequisite:** the runner must be able to launch **privileged** Docker containers and expose `/dev/uinput` — systemd as PID 1 needs a writable cgroup mount and broad device access, which cloud runners that forbid `--privileged` will not provide. It also needs network access to the project's git server (submodule checkout, build image) and to the Debian/crates mirrors.

## Limitations

- The arm64 image is identical apart from the architecture of the `.debs`; build and run it on a native arm64 host for true-target fidelity.
- `--vkms` requires vkms loaded on the host; without it, stay on the default mock-DRM path (no pixel assertions).
- `coldplug-fold` is a *regression detector*: it passes only against a `cubed` that contains the producer-side fix (≥ 2.4.1) **and** a `cubed.postinst` that provisions the `cube-daemon` group (so `cube-app` exists). Building this env surfaced that the group was missing on Debian trixie's `adduser` — without it `cube-app` is never created and every `cube-app@` unit dies `217/USER`. That is exactly the packaging-seam class of bug this environment exists to catch.
