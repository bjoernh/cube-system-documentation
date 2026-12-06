# The display driver

The cube's panels are driven by an FPGA that the Raspberry Pi talks to over SPI.
On the Pi side, a small kernel driver — **`cube-fpga-rpispi.ko`**, shipped as a
DKMS package (`cube-fpga-rpispi-dkms`, currently 1.1.1) — presents that FPGA to
userspace as a standard **DRM/KMS** device. That is what lets `cubed` use ordinary
kernel display APIs instead of bespoke code.

There is also an FPGA-less sibling, **`cube-hub75-gpio`**
(`cube-hub75-gpio-dkms`), which bit-bangs the HUB75 panels directly from the Pi's
GPIO and presents the *same* 384×64 DRM device; see
[Provisioning a HUB75-GPIO cube](hub75-gpio-provisioning.md). Everything above the
kernel — `cubed`, the SDKs, the apps — is identical on both variants.

This chapter is an orientation, not a driver-development guide. For the original
design rationale see [DRM/KMS driver concerns](reference/drm-kms-driver-concerns-v2.md)
and §4.4 of the [System Design Spec](reference/system-design-spec-v5.md) — note
that the shipped driver is simpler than that design in a few places (called out
below).

## A push display, not a scanout display

A normal display controller *scans out* continuously: it reads a framebuffer 60
times a second whether or not anything changed. The cube's FPGA is different — it
is a **push** device. The Pi pushes a complete frame over SPI; the FPGA latches it
and holds it on the LEDs until the next push arrives. Nothing is read back; there
is no continuous scanout.

The driver models this honestly rather than pretending to be a scanout controller:

- An atomic commit stores the new framebuffer in a single **pending slot** and
  queues work on a dedicated kernel worker thread (`cube_fpga_worker`).
- The worker **waits for the FPGA's vsync** (it polls the FPGA's status register,
  with a 20 ms timeout), then sends the frame with a synchronous SPI transfer.
- The **page-flip / vblank event** is delivered once the transfer has completed —
  the app's "your frame is now on the LEDs" signal. Frame pacing therefore comes
  from the FPGA's own refresh, not from a timer in the kernel.

## Latest-frame-wins

Because pushing a frame takes real time over SPI, a new commit can arrive while one
is still waiting or transferring. The driver does **not** queue them up — the newer
frame replaces the pending one, and the superseded frame's event is completed
immediately so no client waits forever. A `CUBE_LAST_FRAME_REPLACED` CRTC property
tells `cubed` whether the last frame had been superseded, so the compositor can
account for dropped frames accurately. SPI bus errors are surfaced through a
`CUBE_SPI_ERROR_COUNT` connector property.

## Pixel formats and modes

- The primary plane accepts **XRGB8888** and **RGB565**; the driver converts to
  the FPGA's wire format in the kernel. `cubed` commits XRGB8888 dumb buffers
  (it expands RGB565 client frames itself before committing).
- A single CRTC and a single connector with two modes:
  - **384×64** (preferred) — the full strip of six 64×64 faces.
  - **256×64** — a crop to the four side panels, used for the text console.
- No hardware blending and no imported dma-bufs.

## Panel mapping and brightness

- Module parameters **`panel_map`** and **`panel_rot`** (six values each) map the
  physical panel chain onto the six DRM face slots and rotate each face by
  0/90/180/270°, so a cube wired in a different order still presents the canonical
  strip layout. Set them in `/etc/modprobe.d/`.
- A backlight device at **`/sys/class/backlight/cube`** (0–255) scales brightness
  in the kernel and blanks the display; `cubed` drives it for the global
  brightness setting.
- fbdev emulation is enabled, so the kernel console appears on the cube before
  `cubed` starts.

## Installation

The `.deb` builds the module with DKMS and its `postinst` prepares the boot setup:

- installs the device-tree overlay `cube-fpga.dtbo` (SPI0 CS0, 35 MHz,
  `compatible = "cube,fpga-rpispi"`) and adds `dtoverlay=cube-fpga` to
  `/boot/firmware/config.txt`;
- blacklists `spidev` and autoloads `cube_fpga_rpispi`;
- appends `fbcon=map:1 video=SPI-1:256x64` to `cmdline.txt` (console on the cube,
  in the four-panel crop mode);
- disables the Cube 1.x `matrix_server` service if present.

A reboot is required after the first install.

## Bitstream version

The driver exposes a read-only `BITSTREAM_VERSION` property. It currently always
reports `1`: querying the real version from the FPGA, and refusing to bind to an
incompatible bitstream at probe time (as the design document describes), is
**not implemented yet**. Keep the gateware and the driver package at the versions
shipped together in a release.

## Development without the hardware

You do not need the FPGA to develop. On a Linux dev machine, the kernel's
**`vkms`** (virtual KMS) driver provides a DRM device that `cubed` can drive
exactly as it would the real one. Without any Linux kernel at all, `cubed` can
render to the [cube simulator](cube-sim.md) instead (`--drm-backend sim`). App
developers usually go one level higher and use the SDKs' desktop fallback — see
[Running apps on your dev machine](dev-rendering.md).
