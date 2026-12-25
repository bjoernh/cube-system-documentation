# The battery

`cubed` reports the charge of the cube's battery, the launcher and the companion
app show it, and the panels warn when it runs low. A cube without a battery simply
shows nothing.

## How it fits together

The kernel is the hardware abstraction. A battery driver exposes a standard Linux
[`power_supply`](https://docs.kernel.org/power/power_supply_class.html) device; the
measuring chip, the number of cells and the discharge curve stay inside the driver
and its device-tree overlay.

| Attribute | Required | Meaning |
|---|---|---|
| `type` | yes | `Battery` |
| `capacity` | yes | charge in percent, 0 to 100 |
| `scope` | no | `Device` marks a peripheral, such as a gamepad, and is ignored |
| `status` | no | charging state; missing or `Unknown` means unknown |
| `health` | no | condition reported by the battery's protection |
| `time_to_empty_now`, `time_to_full_now` | no | estimates in seconds |
| `voltage_now`, `current_now`, `temp` | no | pack voltage in µV, current in µA (positive while charging), temperature in 0.1 °C |
| `charge_full`, `charge_full_design` | no | capacity now and when new, in µAh |
| `cycle_count` | no | charge cycles |
| `cell1_voltage_now`, `cell2_voltage_now`, … | no | cell voltages in µV |

All are standard except the cell voltages: the kernel has no property for single
cells, so a driver adds them as extra attributes, numbered without gaps.

`cubed` reads the first matching device in `/sys/class/power_supply` every 30
seconds, whatever its name. Supporting another battery therefore only takes a kernel
driver that fills in this table.

## The driver package

`cube-battery-dkms` supports 4S lithium-ion packs measured by a TI ADS1000 on the
Raspberry Pi's I²C pins. It installs and enables the `cube-battery` device-tree
overlay; reboot once after installing it.

```sh
cat /sys/class/power_supply/cube_battery/capacity
```

The ADS1000 only measures voltage. The percentage is looked up in a discharge curve,
so it drops a little under bright content, and the charging state is unknown.

## Where it shows up

- **`cubectl status`** has a `battery` object with the level and state, and
  `battery_detail` with the measurements. Both are missing without a battery.
- **Admin clients** get it in the `power` section of the subscribe snapshot and as
  `power.battery` events; see
  [Event subscription & telemetry](cube-event-subscription.md#power).
- **The launcher** shows the percentage in its bottom row.
- **The companion app** shows a battery in the top bar: magenta at 20 % or less,
  green with a bolt while charging. Tapping it, or the battery box in the settings,
  opens a page with all readings, including each cell's voltage.

## Status fields

Available from admin protocol 1.3. Fields the hardware cannot measure are left out.

```jsonc
"battery": {
  "percent": 72,
  "state": "discharging",      // charging, discharging, not_charging, full, unknown
  "health": "good",            // good, overheat, cold, overcurrent, overvoltage, undervoltage, failure, unknown
  "time_to_empty_s": 7530      // time_to_full_s while charging
},
"battery_detail": {
  "voltage_mv": 15390,
  "current_ma": -1250,         // positive while charging
  "temperature_c": 31,
  "capacity_health_percent": 94, // full-charge capacity compared with a new pack
  "cycle_count": 37,
  "cells": [{ "voltage_mv": 3851 }, { "voltage_mv": 3846 }, { "voltage_mv": 3849 }, { "voltage_mv": 3844 }]
}
```

`power.battery` events carry `battery` only, and are sent when `percent`, `state` or
`health` changes. Poll `status` for the measurements. More states and conditions may
be added; treat an unfamiliar one as `unknown`.

## Low-battery warning

At 10 % and again at 5 % a box appears on every face for five seconds. Each warning
comes once, and only after two low readings in a row, so a short dip under full
brightness does not trigger it. It is armed again when the battery is charging or has
risen five points above the threshold. A warning that falls due while the display is
blanked waits until it wakes up.

The levels are set in `/etc/cube/system.toml`, one warning per entry; an empty list
turns the warning off:

```toml
[power]
low_battery_warn_percent = [10, 5]
```

`sudo systemctl kill -s HUP cubed` applies a change without a restart.

The cube does not shut itself down on an empty battery.
