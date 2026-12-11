# Default USB mode (RK3566, Android 14)

When the board's device-role USB port is plugged into a PC, the USB gadget exposes a set of **functions**:
a data function (`mtp`, `ptp`, `rndis` for tethering, `midi`, or none for "charging only"), plus `adb` if USB debugging is on.
This note shows where the default comes from and how to change it, from a one-off change to a firmware default.

| Method | Build type | Lasts | Section |
| --- | --- | --- | --- |
| USB notification → **USB Preferences** | any | This connection | [../Debug/adb_usb_detection.md](../Debug/adb_usb_detection.md#21-change-the-usb-mode-on-the-device) |
| `adb shell svc usb setFunctions <f>` | any | Until unplug or reboot | 1.2 |
| Developer options → **Default USB configuration** | any | Saved on the device (`/data`) | 1.1 |
| `setprop persist.sys.usb.config` as root | userdebug / eng only | Saved on the device (`/data`) | 1.3 |
| Property and `init` rules in the source tree | any, after rebuild and flash | Every freshly flashed board | 3 |

USB debugging (adb) is a separate switch: the `adb_enabled` global setting (Developer options → USB debugging).
None of the data-function settings turns adb on or off.

## 1. On a running device

### 1.1 Developer options

1. **Settings → About tablet** (or About phone) → tap **Build number** 7 times.
2. **Settings → System → Developer options → Default USB configuration**.
3. Pick **File transfer**, **USB tethering**, **MIDI**, **PTP**, or **No data transfer**.
4. Unplug and plug the cable in again; the PC sees the chosen mode.

The choice is stored per user and applies while the device is **unlocked**.
On a locked device Android falls back to charging only (plus adb, if enabled), so the PC can't browse files of a locked device.
Some RK3566 product builds hide Developer options; then use section 3.

### 1.2 `svc usb` (no root)

```shell
adb shell svc usb getFunctions            # current data function
adb shell svc usb setFunctions mtp        # mtp, ptp, rndis, midi, ...; no argument = charging only
```

This changes the current connection only. The port re-enumerates, so the adb connection drops briefly.

### 1.3 `persist.sys.usb.config` (userdebug / eng)

```shell
adb shell getprop persist.sys.usb.config  # e.g. mtp,adb or adb
adb shell getprop sys.usb.config          # the configuration requested now
adb root
adb shell setprop persist.sys.usb.config adb      # ADB only, no storage device on the PC
adb reboot
```

+ On recent releases `UsbDeviceManager` and the USB gadget HAL own this property, and may rewrite it.
  Prefer 1.1 or 1.2, see [../Debug/adb_shell_cmds.md §7](../Debug/adb_shell_cmds.md#7-properties).
+ `AdbService` reads the property at boot to decide whether USB debugging is on, so leaving out `adb` can turn adb off.

## 2. On a `user` build

A user build has `ro.debuggable=0`: `adb root` fails, and SELinux doesn't let the `shell` user set `persist.sys.usb.*`.
That leaves two ways:

+ Developer options (1.1), if the build shows them. `svc usb setFunctions` (1.2) also works, but doesn't last.
+ A firmware default (section 3), then rebuild and flash.

## 3. In the firmware source

### 3.1 The property in the product makefile

Find where the BSP already sets it, so your value isn't overridden later in the build:

```shell
grep -rn "persist.sys.usb.config" device/rockchip/ vendor/rockchip/ 2>/dev/null
```

```shell
# device/rockchip/rk356x/<product>/<product>.mk
PRODUCT_PRODUCT_PROPERTIES += \
    persist.sys.usb.config=mtp
```

+ `persist.sys.usb.config` is a system property.
  If the BSP sets it through the old `PRODUCT_PROPERTY_OVERRIDES` (which goes to `/vendor/build.prop`), keep it there, or move it to a system-side list as above.
  Check after boot that init accepted it (`getprop`; permission errors are in `dmesg`), like [timezone_default.md](timezone_default.md#1-set-the-default-in-the-product-makefile).
+ On userdebug and eng builds, `build/make/tools/post_process_props.py` appends `adb` to the value automatically (`mtp` becomes `mtp,adb`).
  On a user build you get exactly what you wrote. Putting `adb` in a user build's default turns USB debugging on out of the box;
  adb still asks for RSA authorization unless `ro.adb.secure=0`. Don't ship that.
+ A `persist.*` value from `build.prop` is only the initial value. Once the device stores its own value in `/data/property`, that wins, so test on a board flashed with data wiped.
+ Which code turns the property into gadget functions depends on the release and the BSP (USB gadget HAL, or only `init` triggers).
  Always verify on the board (section 4).

### 3.2 The `init` USB rules

The gadget is set up through configfs by `.rc` files: AOSP's generic `init.usb.configfs.rc`, plus the vendor's file (on Rockchip BSPs usually `init.rk30board.usb.rc`; find it with `grep -rln "sys.usb.config" device/rockchip/`).
They contain one trigger per function combination, of this shape:

```text
on property:sys.usb.config=mtp,adb && property:sys.usb.configfs=1
    # link the mtp and adb functions into the configuration, bind the UDC, then
    setprop sys.usb.state ${sys.usb.config}
```

Make sure the mode you choose (`adb`, `mtp`, `mtp,adb`, `none`, ...) has a matching trigger. Without one, `sys.usb.state` never follows `sys.usb.config` and the PC sees nothing.

### 3.3 The port must be in device role

On RK3566 boards the OTG port's role is set in the device tree (`dr_mode` in the `&usbdrd_dwc3` node: `"otg"`, `"peripheral"`, or `"host"`).
A port in host role never shows adb or MTP. Details: [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md#33-rk3566-with-the-rockchip-bsp-kernel).

Rebuild, then flash `update.img` (or the changed partition images: `super.img` for properties and `.rc` files, `boot.img` / `resource.img` for the device tree, depending on the BSP).

## 4. Verify

```shell
adb shell getprop ro.build.type              # user / userdebug / eng
adb shell getprop persist.sys.usb.config     # the default
adb shell getprop sys.usb.config             # requested now
adb shell getprop sys.usb.state              # active now; should equal sys.usb.config
adb shell svc usb getFunctions
adb shell dumpsys usb | grep -iE 'function|state'
```

On the PC, check the file manager (MTP device shown or not) and `adb devices`.

## Related notes

+ [../Debug/adb_usb_detection.md](../Debug/adb_usb_detection.md): board not detected, or shown as storage instead of adb
+ [../Debug/adb_shell_cmds.md](../Debug/adb_shell_cmds.md): `svc usb`, properties
+ [../Debug/adb_headless_enable.md](../Debug/adb_headless_enable.md): keep adb off by default and turn it on without a screen
+ [system_properties.md](system_properties.md): property prefixes and where build properties go
+ [timezone_default.md](timezone_default.md): same pattern for another `persist.sys.*` default
+ [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md), [../../Comm/USB_CDC.md](../../Comm/USB_CDC.md): port roles, configfs gadgets

## Reference

+ [Configure on-device developer options](https://developer.android.com/studio/debug/dev-options)
+ [`init.usb.configfs.rc` (AOSP)](https://android.googlesource.com/platform/system/core/+/main/rootdir/init.usb.configfs.rc)
+ [`post_process_props.py` (AOSP)](https://android.googlesource.com/platform/build/+/main/tools/post_process_props.py)
+ [Linux USB gadget configfs (kernel docs)](https://docs.kernel.org/usb/gadget_configfs.html)
