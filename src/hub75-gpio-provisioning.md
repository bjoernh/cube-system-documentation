# Provisioning a HUB75-GPIO cube

The HUB75-GPIO cube is the FPGA-less variant: instead of an FPGA driving the panels over SPI, a Raspberry Pi 4 bit-bangs the six HUB75 panels directly from GPIO. The kernel driver is [`cube-hub75-gpio`](https://github.com/bjoernh/cube-hub75-gpio-drm) (package `cube-hub75-gpio-dkms`, currently 0.3.0), and it presents the same 384×64 DRM device as the FPGA driver, so `cubed` and everything above it are unchanged.

Two extra provisioning steps are needed compared to an FPGA cube, both because the Pi itself is now the display engine: a flicker-optimized kernel, and per-panel calibration. Neither is part of the normal `.deb` install flow.

## What the package sets up

Installing `cube-hub75-gpio-dkms` builds the module with DKMS and prepares the boot
setup:

- installs the device-tree overlay `cube-hub75.dtbo` and adds
  `dtoverlay=cube-hub75` to `/boot/firmware/config.txt`;
- autoloads the module (`/etc/modules-load.d/cube-hub75.conf`);
- reserves CPU core 3 for the refresh thread and maps the console onto the cube by
  appending `isolcpus=3 nohz_full=3 rcu_nocbs=3 irqaffinity=0-2 fbcon=map:1
  video=DPI-1:384x64` to `cmdline.txt`;
- disables the Cube 1.x `matrix-server` service if present.

Reboot after the first install.

## Module parameters

Besides `panel_map`/`panel_rot` (see calibration below), the driver takes:

| Parameter | Default | Meaning |
|---|---|---|
| `pwm_bits` | 6 | colour bit depth (1–11): more colour, lower refresh |
| `pwm_lsb_ns` | 600 | OE on-time of the least-significant bit plane |
| `gamma_on` | 1 | apply gamma/luminance correction |
| `nop_delay` | 8 | GPIO settle time per edge (busy-wait iterations); writable at runtime |
| `chain_len` | 6 | panels per chain |
| `refresh_cpu` | 3 | the (isolated) core the refresh thread is pinned to |
| `pin_*` | Adafruit-bonnet wiring | BCM GPIO for each HUB75 signal (`pin_r1`, `pin_clk`, `pin_oe`, …) |

The measured refresh rate is exposed in debugfs:
`/sys/kernel/debug/cube_hub75/fps` (and `refresh_frames`). With the optimized
kernel and 6-bit colour expect roughly 90–100 fps.

## The optimized kernel

Bit-banging HUB75 is timing-sensitive: any interruption of the refresh core shows up as flicker. The cube therefore runs a tickless, debug-stripped kernel built from hzeller's [optimized-kernel](https://github.com/hzeller/rpi-rgb-led-matrix/tree/master/optimized-kernel) recipe (`bcm2711_defconfig` + about 35 debug/tracing disables + `NO_HZ_FULL`; `DEBUG_FS` stays on for the counters above), with the refresh kthread pinned to an isolated, tickless core.

Build it **from source**, never from a precompiled binary: the kernel sets `CONFIG_MODVERSIONS`, so the `cube-hub75-gpio` module only loads if its symbol CRCs byte-match the running kernel. Building the kernel yourself means the driver is compiled against the same `Module.symvers` and the CRCs match by construction. A prebuilt kernel ships no headers to match against, and you cannot reconstruct matching CRCs from its opaque config.

The project automates this with two scripts (in its release meta-repo, not public): one cross-builds the kernel (Raspberry Pi `rpi-6.18.y` branch) on an x86 host, the other ships the kernel image, modules, and the cross-built driver `.ko` to the cube. Things worth knowing if you do it yourself: an initramfs mismatch warning is harmless; `cpufreq-dt` caps the clock at 1.5 GHz; pin the `performance` governor; keep a backup of the previous `kernel8.img` for recovery.

Because DKMS has no headers for this custom kernel on-device, driver updates are redeployed by cross-building the `.ko` again — not through the `.deb` + DKMS.

## Panel calibration

The driver places each chain position into the 384-wide framebuffer with two arrays: `panel_map` (which chain position shows which face) and `panel_rot` (each panel's rotation, one of 0/90/180/270). The correct values depend entirely on how the panels are physically wired and mounted, so every new build — or any rewire — needs calibration.

The wizard lives in the driver repo under [`tools/calibrate/`](https://github.com/bjoernh/cube-hub75-gpio-drm/tree/main/tools/calibrate). It shows a test pattern where each chain position has a unique colour, its number, and a white "up" bar, asks you what you see on each face, derives `panel_map`/`panel_rot`, and persists them to `/etc/modprobe.d/cube-hub75-gpio.conf`. It paints the pattern with a small libdrm committer (`cube-show-image`) rather than `fbi`, because this driver's fbdev path does not commit reliably. See that directory's `README.md`.

```sh
git clone https://github.com/bjoernh/cube-hub75-gpio-drm
scp -r cube-hub75-gpio-drm/tools/calibrate/ cube@<cube>:~/
ssh cube@<cube>
cd ~/calibrate
cc -O2 -o cube-show-image cube-show-image.c $(pkg-config --cflags --libs libdrm)
sudo python3 calibrate-cube.py
```

Per-face uprightness is necessary but not sufficient for 3D continuity across edges — sanity-check the final mapping with an edge-continuous app or the SDK `cube_test`, not just desk-uprightness.

### Reference: an example build

One FPGA-less development cube runs kernel `6.18.36-v8+` with:

```ini
options cube_hub75_gpio panel_map=4,3,0,1,2,5 panel_rot=90,0,270,180,90,270
```

These values are specific to that cube's wiring and mounting; recalibrate for any other build.
