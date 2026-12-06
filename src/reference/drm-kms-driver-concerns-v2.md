# 3. DRM/KMS driver concerns
## 3.1 SPI push-display semantics are not normal scanout semantics

The FPGA-over-SPI device is not a conventional display controller continuously scanning out a framebuffer. It is closer to a push framebuffer device: userspace gives a buffer, and the kernel pushes it over SPI.

That can still be modeled with KMS, but the semantics need to be precise.

The spec says:

> Atomic commit returns immediately. Scanout proceeds asynchronously over SPI. `DRM_MODE_PAGE_FLIP_EVENT` is delivered when DMA-out completes. vblank synthesized via hrtimer at 60 Hz.

This needs a concrete state machine.

Questions to answer:

- What happens if `cubed` submits a new atomic commit while the previous SPI transfer is still active?
- Is there one pending framebuffer slot?
- Does the driver return `-EBUSY`, replace the pending frame, or queue?
- Is the page-flip event tied to “transfer started” or “transfer finished”?
- What happens if SPI transfer fails?
- Does `cubed` use `DRM_MODE_ATOMIC_NONBLOCK`?

Recommendation:

For v1, keep the kernel side simple:

```text
idle
  └── commit accepted → pending fb

timer/vblank tick
  └── if pending and not transferring:
          start SPI transfer
          pending becomes active transfer

transfer complete
  └── emit page-flip event
      release fb
      return to idle
```

If another commit arrives while one is pending, either:

- replace pending with latest, or
- return `EBUSY` and let `cubed` handle latest-frame-wins.

Do not allow unbounded queuing in the driver.

## 3.2 Device selection should not rely on `/dev/dri/cardN`

The spec repeatedly says `/dev/dri/cardN`. On Raspberry Pi there may be multiple DRM devices: vc4, vkms, the cube FPGA driver, etc.

Recommendation:

Add explicit device selection rules:

- config option: `display.device = "/dev/dri/by-path/..."`;
- fallback: enumerate DRM devices and choose by driver name, e.g. `cube-fpga-rpispi` or `vkms`;
- fail loudly if multiple candidates exist.

## 3.3 Consider dropping XRGB8888 support from the production driver v1

The spec says the driver accepts `DRM_FORMAT_XRGB8888` and converts to RGB565 in the kernel.

Since `cubed` is the only DRM client, the driver does not need to be broadly compatible with arbitrary apps. `cubed` can convert before commit.

Recommendation:

For v1, the production driver should probably expose/accept only RGB565 unless XRGB8888 support is trivial via standard DRM helpers.

This keeps the kernel module smaller and less risky.

## 3.4 Bitstream version property needs a precise ABI

The spec says the driver exposes `BITSTREAM_VERSION` as a DRM device property. DRM properties are usually attached to connectors, CRTCs, or planes, not generically to the device in the way userspace often expects.

Recommendation:

Define exactly where this property lives, likely connector property:

```text
connector property: CUBE_BITSTREAM_VERSION
```

Also resolve the policy before implementation:

- minimum compatible version;
- maximum known version;
- whether newer bitstreams are accepted;
- how incompatible versions are reported in `cubectl status`
