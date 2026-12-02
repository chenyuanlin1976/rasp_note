# Battery status on Android 14 (RK3566): from fuel gauge to BatteryService

How the battery level and charging state get from the hardware to `BatteryService`:
the fuel gauge and charger, the kernel `power_supply` class and its uevents, and the health HAL.
What `BatteryService` then does with the battery LED is in [battery_led.md](battery_led.md).

## 1. The path

```text
hardware: charger, fuel gauge (in the PMIC, e.g. RK817, or an external I2C gauge)
  |  IRQ, or the driver polls over I2C
  v
kernel: power_supply driver
  |  updates /sys/class/power_supply/<name>/{capacity,status,online,...}
  |  power_supply_changed() -> kobject_uevent(KOBJ_CHANGE)
  v
netlink uevent (NETLINK_KOBJECT_UEVENT): ACTION=change, SUBSYSTEM=power_supply, POWER_SUPPLY_*=...
  v
vendor: health HAL (android.hardware.health, AIDL IHealth/default)
  |  wakes on the uevent (or its periodic timer), re-reads the sysfs attributes
  |  IHealthInfoCallback.healthInfoChanged(HealthInfo)
  v
system_server: BatteryService
  |  sticky ACTION_BATTERY_CHANGED broadcast, status bar icon, low-battery warning and shutdown
  |  battery LED (battery_led.md)
  v
apps: BatteryManager, ACTION_BATTERY_CHANGED
```

## 2. Hardware: charger and fuel gauge

The **charger** controls the current into the battery. The **fuel gauge** (gas gauge) estimates what is in it.
Both are often inside the PMIC: on RK3566 boards the RK817 (or RK809) can include the charger and a coulomb-counting gauge.
Other boards use an external gauge on I²C, such as a CellWise CW2015 or a TI `bq27xxx`.

A fuel gauge measures cell voltage, charge/discharge current (across a small sense resistor), and temperature, and estimates:

+ **State of charge (SoC):** the remaining charge in percent. This becomes `capacity` in sysfs and `level` in Android.
+ **State of health (SoH):** how much of the design capacity is left after aging.
+ **Remaining capacity and time:** mAh or Wh left, and time to empty or full at the current load.

| Method | How | Trade-off |
| --- | --- | --- |
| Voltage lookup | Maps cell voltage to SoC with a table | Cheap, no sense resistor. Inaccurate under load, because the voltage sags |
| Coulomb counting | Integrates the current over time | Accurate short-term, drifts without recalibration at full or empty |
| Model-based (e.g. TI Impedance Track, Maxim ModelGauge m5) | Combines current, voltage, temperature, and a cell model | Most accurate over aging and temperature. Needs a cell profile |

| Chip | Maker | Notes |
| --- | --- | --- |
| BQ27441-G1 | Texas Instruments | 1-cell Li-ion, Impedance Track, I²C. Linux driver `bq27xxx_battery` |
| BQ34Z100 | Texas Instruments | Multi-cell, several chemistries (Li-ion, LiFePO4, lead-acid, NiMH) |
| MAX17048 / MAX17049 | Analog Devices (Maxim) | 1-cell / 2-cell, ModelGauge, no sense resistor, very low power |
| MAX17260 / MAX17261 | Analog Devices (Maxim) | ModelGauge m5 EZ: 1-cell / multi-cell, no full learning cycle needed |
| CW2015 | CellWise | 1-cell, voltage-based, common on Rockchip tablets. Linux driver `cw2015_battery` |

The gauge talks to the SoC over I²C (or SMBus), and the kernel driver exposes it as a `power_supply` device.

## 3. Kernel: `power_supply` class and uevents

Each charger, gauge, or power input registers a `power_supply` device under `/sys/class/power_supply/<name>/`.
Its `type` attribute (`Battery`, `Mains`, `USB`, `Wireless`, ...) tells the health HAL what it is.

| Attribute | Unit / values |
| --- | --- |
| `capacity` | % |
| `status` | `Charging`, `Discharging`, `Not charging`, `Full`, `Unknown` |
| `online` | `1` if the input (Mains, USB) supplies power |
| `voltage_now`, `current_now` | µV, µA (the current sign depends on the driver) |
| `temp` | Tenths of °C |
| `health`, `present`, `technology`, `charge_full`, `charge_counter`, `cycle_count` | As the driver supports them |

When a value changes, the driver calls `power_supply_changed()`.
The kernel then sends a **uevent**: a set of `KEY=VALUE` strings sent to user space over a netlink socket (`NETLINK_KOBJECT_UEVENT`).
Listeners sleep until a message arrives instead of polling. For a battery it looks like this (path and name depend on the driver):

```text
ACTION=change
DEVPATH=/devices/platform/<i2c-controller>/i2c-<n>/<n>-<addr>/power_supply/battery
SUBSYSTEM=power_supply
POWER_SUPPLY_NAME=battery
POWER_SUPPLY_TYPE=Battery
POWER_SUPPLY_STATUS=Discharging
POWER_SUPPLY_CAPACITY=84
```

On Android, 2 processes listen to uevents for different reasons:

| Listener | Reacts to | Does |
| --- | --- | --- |
| `ueventd` (part of `init`) | Mainly `add` / `remove` | Creates and removes `/dev` nodes, applies `ueventd.rc` owners, modes, and SELinux labels, loads firmware |
| Health HAL | `change` with `SUBSYSTEM=power_supply` | Re-reads the `power_supply` attributes and reports them to `BatteryService` |

More about sysfs and hotplug: [../../Linux/HW/sysfs_intro.md](../../Linux/HW/sysfs_intro.md#6-why-sysfs-exists).

## 4. Health HAL

Since Android 9, the health HAL provides the battery data to `BatteryService` (HIDL `health@2.0`, then the AIDL `android.hardware.health` HAL since Android 13).
It replaced the older standalone `healthd` daemon in that role.

+ It runs as a vendor service (`android.hardware.health-service.<impl>`) and registers `android.hardware.health.IHealth/default`.
+ The AOSP implementation (`libhealthloop`, `BatteryMonitor`) scans `/sys/class/power_supply/`, uses the `type` of each supply,
  and listens to `power_supply` uevents. It also polls on a timer (by default every minute while a charger is connected, every 10 minutes otherwise).
+ After each update it builds a `HealthInfo` (level, status, health, voltage, temperature, charger flags, ...) and calls `healthInfoChanged()` on the registered callbacks.
  `BatteryService` copies these fields into the `ACTION_BATTERY_CHANGED` extras: for example the `health` attribute becomes `EXTRA_HEALTH` and `status` becomes `EXTRA_STATUS`
  ([../Debug/check_peripherals.md](../Debug/check_peripherals.md#7-battery-and-charger)).
  A driver that doesn't report `health` gives `BATTERY_HEALTH_UNKNOWN` (or whatever the BSP fixes).
+ `BatteryService` registers through `HealthServiceWrapper`. It doesn't read the `power_supply` uevents itself.
+ A vendor can override how values are read (a different sysfs path, a custom gauge) in its own health HAL implementation.

## 5. Boards without a standard battery driver

Many RK3566 boards (kiosks, signage, industrial panels) run on DC or PoE without a battery or gauge.
`BatteryService` then shows whatever the health HAL reports, often fixed values from the BSP ([../Debug/check_peripherals.md](../Debug/check_peripherals.md#7-battery-and-charger)).

If the battery is managed by an MCU or a non-standard charger:

+ **Preferred:** write a kernel `power_supply` driver for it (for example over I²C or UART to the MCU) that calls `power_supply_changed()` on every change.
  The stock health HAL, `BatteryService`, and apps then work unchanged.
+ **Alternative:** implement your own health HAL that reads the MCU and fills `HealthInfo`. It must register as `IHealth/default`, with the VINTF and SELinux setup of any AIDL HAL ([../HAL/AIDL_HAL_impl.md](../HAL/AIDL_HAL_impl.md)).
+ A driver that doesn't call `power_supply_changed()` (or a node that never changes) gives updates only at the health HAL's polling interval.

## 6. Debug

Work from the bottom up. If sysfs doesn't change, the problem is in the kernel driver or the hardware (section 6.1).
If sysfs changes but `dumpsys battery` doesn't, it is in the health HAL (section 6.2).

### 6.1 Kernel: does the `power_supply` node exist and update?

Run as root (`adb root` on a userdebug build, or the serial console):

```shell
# 1. the node exists, with its type and current values
ls -l /sys/class/power_supply/
cat /sys/class/power_supply/<name>/uevent              # POWER_SUPPLY_NAME=..., STATUS, CAPACITY, VOLTAGE_NOW, ...

# 2. a driver is bound to the parent device (PMIC, gauge, or charger)
ls -l /sys/class/power_supply/<name>/device/driver     # symlink to the driver, e.g. .../drivers/rk817-charger

# 3. values follow the hardware: read, plug or unplug the charger, read again
cat /sys/class/power_supply/<name>/status /sys/class/power_supply/<name>/online 2>/dev/null

# 4. probe errors and kernel config
dmesg | grep -iE 'power_supply|battery|charger|rk8'
zcat /proc/config.gz | grep -E 'CONFIG_POWER_SUPPLY|CONFIG_BATTERY_|CONFIG_CHARGER_'   # needs CONFIG_IKCONFIG_PROC
```

+ Step 1 fails: the driver isn't built or didn't probe. Check the kernel options (`CONFIG_POWER_SUPPLY` and the driver's own option; Rockchip BSP names vary) and the device tree node.
+ Step 2 fails: the device tree node exists but no driver matched it (`compatible`), or the probe failed (step 4).
+ Step 3 shows frozen values: see the table below.

| Cause | What to check |
| --- | --- |
| No interrupt and no polling | Most charger and gauge drivers refresh on an IRQ (`interrupts` in the device tree) or a periodic work item, and then call `power_supply_changed()`. Check the IRQ in `/proc/interrupts`, and the driver's poll interval if it has one (e.g. `/sys/module/bq27xxx_battery/parameters/poll_interval`) |
| Stub or fixed values | BSP drivers for boards without a battery often report constants (for example `online=1`, `capacity=100`) |
| Bus errors | I²C read failures in `dmesg` (`-ENXIO`, `-EREMOTEIO`, timeouts): wrong address or bus, missing pull-ups, the gauge not powered |
| Missing resources at probe | Missing I²C, ADC (IIO), or GPIO resources, or a deferred probe that never completes (`/sys/kernel/debug/devices_deferred`, debugfs) |

### 6.2 Android: does the health HAL pass it on?

```shell
# what BatteryService has (fields: ../Debug/check_peripherals.md, section 7)
adb shell dumpsys battery

# is the health HAL running and registered?
adb shell ps -A | grep -i health
adb shell service list | grep -i health

# re-send a change uevent for a supply (root, userdebug), then check that dumpsys battery updates
adb root
adb shell 'echo change > /sys/class/power_supply/battery/uevent'
```

+ Android has no `udevadm monitor`. To watch updates, plug and unplug the charger and repeat `dumpsys battery`, or read the kernel log:
  on many builds `BatteryMonitor` logs a line like `battery l=84 v=3950 t=28.5 h=2 st=3 ...` (`adb shell dmesg | grep 'battery l='`, root).
+ If `dumpsys battery` doesn't follow sysfs, check that the health HAL is running and registered, and look for SELinux denials on `sysfs` reads.
+ `dumpsys battery set ...` only fakes the values in `BatteryService`; it doesn't touch the kernel or the health HAL. Run `dumpsys battery reset` afterwards.

## Related notes

+ [battery_led.md](battery_led.md): what `BatteryService` does with the battery LED
+ [../Debug/check_peripherals.md](../Debug/check_peripherals.md): `dumpsys battery` fields, reading the battery level from an app
+ [../IPC/AIDL_app_3rdParty_access.md](../IPC/AIDL_app_3rdParty_access.md): how apps reach `BatteryService` and other system services
+ [../../Linux/HW/sysfs_intro.md](../../Linux/HW/sysfs_intro.md): sysfs, uevents, and hotplug
+ [../../Linux/Kernel/typec_pd_driver.md](../../Linux/Kernel/typec_pd_driver.md): USB-C PD and its `power_supply` nodes

## Reference

+ [Health HAL (AOSP)](https://source.android.com/docs/core/perf/health)
+ [Linux power supply class (kernel docs)](https://docs.kernel.org/power/power_supply_class.html)
+ [`BatteryManager`](https://developer.android.com/reference/android/os/BatteryManager)
+ [`BatteryService.java` (AOSP)](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android14-release/services/core/java/com/android/server/BatteryService.java)
