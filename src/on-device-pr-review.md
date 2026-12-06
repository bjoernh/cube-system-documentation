# Reviewing a PR on the cube

> **Project-internal tooling.** This chapter describes the maintainers' review
> workflow, built on scripts in the project's release meta-repo
> (`scripts/pr-deploy.sh`), which is not public. It is included to document how
> changes are verified on hardware.

Some changes can only be judged on real hardware: does the panel actually light the way the PR claims, does a focus switch look right, does the launcher still feel responsive, does a driver tweak survive a live `cubed`? Unit tests and the [E2E environment](e2e-test-environment.md) cover the seams they can reach, but the LEDs themselves — and the timing, brightness, and feel of the physical cube — are outside them. This chapter is the workflow for putting a specific pull request's build onto the cube and reviewing it there, then rolling back cleanly.

Two roles use it. A **maintainer** deploys a PR, looks at the cube, and records a verdict. An **agent** validates its *own* PR on hardware autonomously — driving the affected flow, capturing frames, and posting an evidence report — so a green PR arrives already proven on the device. An agent skill (`review-on-device`) wraps both; `scripts/pr-deploy.sh` is the mechanical core underneath.

## Quick start

```sh
# Deploy PR #42 of the core (cubed) repo onto the cube and restart services:
scripts/pr-deploy.sh --local core 42

# A PR in an app repo that is not pinned by the meta-repo:
scripts/pr-deploy.sh --local --repo <owner>/<app-repo> 7

# Preview everything without touching anything:
scripts/pr-deploy.sh -n core 42

# Roll the cube back to the manifest-pinned release:
scripts/pr-deploy.sh --restore core
```

The target cube is `--host`, else `$PI`, else `$CUBE_HOST`, else a built-in default. Further options: `--arch`, `--no-restart` (install only), `--keep-worktree` (keep the build checkout for inspection).

## What `pr-deploy.sh` does

1. **Resolves the repo.** For a manifest component the repo comes from `manifest.toml`; for an external app pass `--repo owner/name`.
2. **Fetches the PR head** by number — `git fetch origin refs/pull/<n>/head` — and reads the short SHA from it. No dependency on the PR's branch name; the PR title is looked up best-effort for the summary only.
3. **Builds without disturbing the manifest.** The PR head is checked out in a throwaway **git worktree** (a fresh clone for external repos), never by moving the submodule gitlink, so `scripts/check-manifest.sh` stays green throughout. The worktree is built via `scripts/build.sh --src <dir>`.
4. **Version-stamps the build.** `DEB_VERSION_SUFFIX=+pr<n>-v<N>.g<sha>` is injected as a synthetic changelog entry, so the `.deb` carries e.g. `cubed 3.3.0+pr42-v1.gdeadbee`. `<N>` is a per-PR redeploy counter kept on the cube, so redeploying a later commit of the same PR is never mistaken for a downgrade. The version sorts **higher** than the release, so apt installs it as an upgrade and `dpkg -l` on the cube tells you at a glance that a PR build — and exactly which one — is running.
5. **Installs the exact debs** produced (matched by the suffix, `*-dbgsym*` excluded — never a version-ambiguous glob) and **restarts the affected services**.
6. **Prints what is running** and the one-line rollback command.

### The restart matrix

Installing a `.deb` is not enough; the right units must bounce. `pr-deploy.sh` encodes this rather than guessing:

| installed package | restarted |
|---|---|
| `cubed` | `cubed.service` **and** `cube-gateway.service` |
| `cube-gateway` | `cube-gateway.service` |
| `libcube2` | `cubed.service` |
| `cube-app-launcher` | `cube-app@launcher.service` |
| other `cube-app-*` | nothing (a *new* app needs `sudo systemctl kill -s HUP cubed` to be known) |
| any `*-dkms` | **nothing** — warns; a module reload/reboot is your call |

The `cube-gateway` restart is the important one: the companion relay does **not** reconnect on its own after `cubed` is replaced, so without it the companion app silently shows no apps.

## Rollback

`scripts/pr-deploy.sh --restore <component>` puts the manifest-pinned release back. Because the PR build sorts *higher*, this is a **downgrade**, which apt refuses by default — so restore uses `apt-get install --allow-downgrades`. Restore reuses the release `.deb`s already in `dist/` when present, and rebuilds the pinned revision only if they are missing. (External-app PRs have no manifest pin; roll those back by reinstalling the release `.deb` or `apt-get install --allow-downgrades <pkg>=<version>`.)

## The two review modes

Both modes share a core: take an advisory lock so the cube is not hijacked mid-session, run `pr-deploy.sh`, smoke-check the daemon (`cubectl doctor` / `cubectl status`), and capture a baseline frame with `cubed --capture-on-present` (which needs a focused, presenting app — capture only fires on a present).

- **Human-assisted.** The agent surfaces the running version, the `cubed`/`cube-gateway` journal, the doctor output, and the captured PNG, then asks the maintainer for the visual verdict. On an explicit go it drafts a PR comment. A formal approve and any **merge** stay a deliberate human action — the agent never merges.
- **Agent-only.** The agent drives the affected flow with a virtual uinput gamepad, captures before/after frames, and asserts the expected change without brittle golden-image matching: a well-formed non-empty frame, `focused_app` matching in `cubectl status`, and a clearly non-zero `cmp -l before.bin after.bin` on the deliberate action. It posts a structured evidence report (deb version, SHA, scenario, each assertion with its measured value) as a PR comment, and **never merges**.

## Continuous integration (packaging workflow)

Consistent with "packaging is centralised in cube-system," a manually dispatched CI workflow builds any component or external repo at a PR head with the same `build.sh --src` + `DEB_VERSION_SUFFIX` machinery and publishes the `.deb` to a package registry. `scripts/pr-deploy.sh --ci` is meant to dispatch that workflow and pull the published `.deb` instead of building locally. It is **not usable yet**: the workflow still stamps the older `+pr<n>.g<sha>` suffix, so `--ci` cannot find the package it expects. Use `--local` (the default).
