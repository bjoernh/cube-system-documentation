# Packaging & installing apps

An app becomes part of the cube as a Debian package that drops three things into
place and lets `cubed` discover it. This works the same way whichever SDK the app
uses; only the *build* differs (cubekit, ledcube and cubego apps emit their
metadata, libcube apps ship it by hand).

## What an installed app looks like

A packaged app installs exactly three pieces:

| Path | What |
|---|---|
| `/usr/libexec/cube/apps/<name>` | the app **binary** |
| `/usr/share/cube/apps/<name>/manifest.toml` | identity & requirements |
| `/usr/share/cube/apps/<name>/schema.toml` | the parameter schema (may be empty) |

There is no per-app systemd unit; an app that needs more than the default sandbox adds
a [drop-in](#granting-an-app-extra-permissions). Every app runs under the shared template
`cube-app@<name>.service`, whose `ExecStart` is `/usr/libexec/cube/apps/%i` — so the
**directory name, the binary name, and the manifest `name` must all match**. At
startup and on `SIGHUP` (not automatically on install) `cubed` scans
`/usr/share/cube/apps/*`, validates each `manifest.toml`, and the valid ones appear
in `cubectl ls`. After installing a new app run
`sudo systemctl kill -s HUP cubed`.

```mermaid
flowchart LR
    Src["app source"] --> Deb["dpkg-buildpackage → .deb"]
    Deb --> Apt["apt install on the Pi"]
    Apt --> Files["/usr/libexec/cube/apps/&lt;name&gt;<br/>/usr/share/cube/apps/&lt;name&gt;/*.toml"]
    Files --> Scan["cubed app-registry scan (SIGHUP)"]
    Scan --> Ls["cubectl ls → launchable"]
```

## The manifest

`manifest.toml` is small but validated — a malformed one is **skipped** (the app
silently won't appear), so it's worth getting right:

```toml
[app]
name = "snake"            # must match the dir and binary name
display_name = "Snake"
version = "2.0.0"
category = "game"

description = "Classic snake on all six faces."   # optional catalog fields:
accent = "green"          # red, amber, yellow, green, cyan, blue, violet, magenta
players = { min = 1, max = 2 }

[requires]                # optional; if present, see the rules below
cubekit = "^0.5"
inputs = ["joystick"]
sensors = ["imu"]
```

`version` must be valid semver. Other optional fields: `icon` and `preview` in
`[app]`, `[power] idle_blank`, and `[overlay] provides`.

Two gotchas worth knowing, both learned the hard way:

- **`category` must be one of** `game`, `visualizer`, `utility`, `demo`, `system`, `wellness`.
  Anything else (`"tool"`, `"visualisation"`, …) fails validation and the app is
  skipped.
- **Use a plain lowercase alphanumeric name, without hyphens or underscores** (`lcprobe`, not
  `lc-probe`). The manifest validator accepts `[A-Za-z0-9._-]`, but
  the name doubles as a systemd instance name, where `cubed` escapes everything except
  letters and digits (`lc-probe` → `lc\x2dprobe`). systemd then refuses to start the unit
  (`Executable path contains special characters`).

The `[requires]` table is optional, but **if you include it you must declare exactly
one** of `libcube`, `cubekit` or `cubego` (the SDK the app links), as a version
requirement. (ledcube apps declare `cubekit`; the `cubego` key needs cubed ≥ 3.3.0.)
You can also declare `network = true`; it goes together with a systemd drop-in that
opens the sandbox. See [Granting an app extra permissions](#granting-an-app-extra-permissions).

## Granting an app extra permissions

Every app starts in the same tight sandbox (see
[App lifecycle](lifecycle.md#apps-are-systemd-services)): audio and IIO sensors, but
no network, I²C, SPI or GPIO. An app that needs more ships a systemd **drop-in** in
its package:

```text
/usr/lib/systemd/system/cube-app@<name>.service.d/<NN>-<topic>.conf
```

systemd merges it over the shared `cube-app@.service` for that one app only. Never
edit the shared unit: that would widen the sandbox for every app, and the next
`cubed` upgrade would overwrite it.

List settings such as `DeviceAllow=`, `SupplementaryGroups=` and
`RestrictAddressFamilies=` **add to** the template's values; single values such as
`MemoryMax=` **replace** them. So a drop-in contains only what the app needs on top.

### Network

Declare the need in `manifest.toml`:

```toml
[requires]
libcube = "^3.0"          # or cubekit / cubego
network = true
```

and ship `50-network.conf`:

```ini
[Service]
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
```

This covers outgoing connections and listening on ports from 1024 up. The file name
matters: `cubectl doctor` fails if an app has only one of the manifest flag and
`50-network.conf`. cubekit, cubego and ledcube apps get both from their `network`
declaration; in a libcube app you write both by hand.

To listen on a port below 1024, add a second drop-in, e.g. `60-low-ports.conf`:

```ini
[Service]
AmbientCapabilities=CAP_NET_BIND_SERVICE
```

### I²C, SPI and GPIO

Device access needs two things: the sandbox must allow the device, and the
`cube-app` user must have permission on the device node, normally through its group.
For I²C, ship e.g. `60-i2c.conf`:

```ini
[Service]
DeviceAllow=char-i2c rw
SupplementaryGroups=i2c
```

| Bus | `DeviceAllow=` | `SupplementaryGroups=` |
|---|---|---|
| I²C (`/dev/i2c-*`) | `char-i2c rw` | `i2c` |
| SPI (`/dev/spidev*`) | `char-spi rw` | `spi` |
| GPIO (`/dev/gpiochip*`) | `char-gpiochip rw` | `gpio` |

- The bus must be enabled on the Pi and the device node must exist. The groups are the
  Raspberry Pi OS ones; check with `ls -l /dev/i2c-*`.
- If a listed group does not exist, the app does not start (`status=216/GROUP` in the
  journal).
- Use the `char-…` names (as listed in `/proc/devices`), not path globs such as `/dev/i2c-*`, which grant nothing.
- This opens every bus of that kind, including devices the cube itself uses. The IMU
  needs none of it: read it through the SDK or IIO.

### Shipping the drop-in

In a libcube app, install it from `CMakeLists.txt`:

```cmake
install(FILES systemd/60-i2c.conf
        DESTINATION lib/systemd/system/cube-app@<name>.service.d)
```

In a cubekit app based on the template, add it to `override_dh_auto_install` in
`debian/rules`, which already defines `DROPINDIR`:

```make
	install -d $(DROPINDIR)
	install -m0644 systemd/60-i2c.conf $(DROPINDIR)/60-i2c.conf
```

`python -m ledcube package` ships the network drop-in itself, but has no option for
others. For a Python app that needs one, add the file to the finished package:

```sh
dpkg-deb -R cube-app-<name>_<version>_all.deb pkg
install -D -m0644 60-i2c.conf \
  "pkg/usr/lib/systemd/system/cube-app@<name>.service.d/60-i2c.conf"
dpkg-deb --root-owner-group -b pkg cube-app-<name>_<version>_all.deb
```

### Trying it on a cube

To experiment, or to grant a permission as the cube's owner without rebuilding the
package, create a local override under `/etc`:

```sh
sudo systemctl edit cube-app@<name>.service   # opens an editor, reloads systemd
systemctl cat cube-app@<name>.service         # shows the merged result
```

Then stop and relaunch the app. If you copy or change drop-in files by hand, run
`sudo systemctl daemon-reload` first. A file in `/etc` replaces a packaged drop-in of
the same name.

### Keep it minimal

`cubed` does not review or ask about these permissions: installing the package grants
them. `cubectl doctor` checks only the network drop-in. Grant just what the app uses,
say so in its README, and look at the drop-ins of third-party packages before
installing them.

## Building a cubekit app

cubekit apps **emit their own** `manifest.toml` and `schema.toml` from the binary,
so they can never drift from the code. The repo's `templates/cubekit-app/` is a
copy-me Debian package; its `debian/rules` runs the two stages cubekit expects
(cubekit-spec §9.4, §11.2):

```mermaid
flowchart TD
    subgraph host["1 · host build"]
        Emit["run binary with<br/>--cubekit-emit-{schema,manifest,systemd}<br/>(no qemu, no backend)"]
        Emit --> Meta["schema.toml · manifest.toml · drop-ins"]
    end
    subgraph cross["2 · arm64 cross-build"]
        Bin["cargo build --target aarch64-…"]
    end
    Meta --> Pkg["assemble .deb"]
    Bin --> Pkg
```

The emit step is pure `const` data, so it runs on the build host without a cube. See
[Building apps with cubekit → Packaging](cubekit.md#packaging-an-app-for-the-cube)
for the details. cubekit itself ships no `.deb` — it's a Cargo dependency your app
statically links — so `scripts/build.sh` skips it; your *app* package is what
builds and installs.

## Building a libcube app

A libcube app is an ordinary C++ Debian package: it links `libcube` (build-depends
on `libcube-dev`), installs its binary to `/usr/libexec/cube/apps/<name>`, and
ships a hand-written `manifest.toml` + `schema.toml` to
`/usr/share/cube/apps/<name>/`. The
[app template](https://github.com/bjoernh/cube-app-cpp-template) is the reference
scaffold to copy; its `scripts/build-deb.sh` builds the `.deb` (and can deploy it
to a cube).

## Building a Python app

`python -m ledcube package` builds an `Architecture: all` package with `dpkg-deb`
— no compiler involved. See
[Building apps with ledcube → Packaging](ledcube-py.md#packaging-an-app-for-the-cube).

## Building a Go app

cubego apps cross-compile with plain `go build` and emit their metadata from the
binary; see [Building apps with cubego](cubego.md#metadata-emission-and-packaging).

### Vendored-engine & copyleft (EUPL/GPL) apps

Some apps embed a third-party engine rather than writing effects from scratch —
`cube-wled` vendors the **WLED v16** effect engine. The packaging pattern:

- **Vendor upstream as a submodule** of the app repo (`vendor/WLED`), pointing at
  a mirror you control. Keep the upstream source *pristine*: adapt it in a
  `shim/` layer (fake platform headers) rather than patching vendored files, so
  submodule bumps are plain pointer moves. cube-wled compiles a curated subset of
  the engine as a static lib and reads its output buffers directly — never using
  the upstream's own I/O path.
- **License propagates.** WLED ≥ 0.15 is **EUPL-1.2**, so cube-wled is EUPL-1.2
  too; keep `debian/copyright` and any vendored third-party notices (e.g. the
  MIT `fastled_slim`) accurate. An app's license need not match libcube's.
- **Generate, don't hand-write, large schemas.** cube-wled's effect enum in
  `schema.toml` is generated from a curation table (`effects.toml`) by a script;
  the table is the source of truth and the generated files are committed
  alongside it.
- **Ship presets as data.** Drop `presets/*.toml` (SDS §5.5 format) and install
  them to `/usr/share/cube/apps/<name>/presets/` via a CMake
  `install(DIRECTORY …)` rule — `cubed` discovers them as read-only `BuiltIn`
  presets with no daemon change (see *Parameters & presets*).
- **Audio needs no special packaging.** The `cube-app@.service` sandbox already
  grants `char-alsa`; an app that wants to react to on-cube playback ships a
  loopback-setup script (`snd-aloop` + an ALSA `asym` default routing capture to
  the loopback) rather than relying on `AUDIODEV` (SDL ignores it).

Being an out-of-tree app (below), cube-wled pins its SDK via a `libcube-dev`
build-dependency and releases on its own tag.

## Core vs. out-of-tree apps

The project's release meta-repo pins **core only**: gateware, drivers, `cubed`,
the SDKs, the companion, plus the **launcher** (system infrastructure) and the
**template** (the app-authoring scaffold), and releases them together.

Game and visualizer apps (Voxel Sand, CubeBoy, BSOD, the examples, …) live in
their own repositories. Each app repo:

- carries its own `debian/` packaging and builds its own `.deb`,
- pins its SDK itself — cubekit apps via a `cubekit = "x.y"` crates.io
  dependency, libcube apps via a `libcube-dev` build-dependency, Python apps via
  `Depends: python3-ledcube`, Go apps in `go.mod`,
- releases independently of the core.

Installing on a cube is `apt install` of the `.deb` in either case, which
resolves runtime dependencies; a `SIGHUP` to `cubed` then makes the app known.

## How the system is released

The core packages (`cubed`, the drivers, the SDK packages, the launcher, the
companion) are built and released together from the project's release meta-repo,
which pins every component to an exact revision, and are published to the apt
repository (see [Installing the cube system](installing.md)). Pre-releases carry a
`~betaN` version suffix so apt sorts them before the final release
(`2.1.0~beta1 < 2.1.0`).

Apps release on their own cadence. The app template's CI builds the arm64 `.deb`
with `scripts/build-deb.sh`; publish the result however suits you — attach it to a
release, or host your own apt repository.
