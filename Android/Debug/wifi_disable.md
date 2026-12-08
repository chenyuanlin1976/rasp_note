# Turning Wi-Fi off from adb (RK3566, Android 14)

There are two levels of "Wi-Fi off" on an Android board:

| Level | Command | Persists after reboot | Who sees it |
| --- | --- | --- | --- |
| Framework | `cmd wifi set-wifi-enabled disabled` or `svc wifi disable` | Yes (`wifi_on` global setting = 0) | Settings UI, apps, the Wi-Fi service |
| Network interface | `ip link set wlan0 down` (root) | No | Kernel only. The framework doesn't know, and may bring the interface up again |

Use the framework level for normal tests. Use the interface level only for driver or RF debugging.

If adb runs **over Wi-Fi**, turning Wi-Fi off drops the adb connection. Use USB (or the [UART console](uart_console.md)) for these tests.

## 1. Framework level

```shell
adb shell cmd wifi set-wifi-enabled disabled   # Android 11+; "enabled" to turn it back on
adb shell svc wifi disable                     # older releases too; "enable" to turn it back on
```

+ Both commands work as the `shell` user. No `adb root` is needed.
+ Both write the `wifi_on` global setting, so Wi-Fi stays off after a reboot.
  The first-boot default of that setting: [../AOSP_cfg/wifi_default.md](../AOSP_cfg/wifi_default.md).
+ Wi-Fi scanning for location ("Wi-Fi scanning" in Location settings) can keep the radio in use while Wi-Fi looks off.
  Check it with `adb shell settings get global wifi_scan_always_enabled` (1 = on).

Check the result:

```shell
adb shell cmd wifi status                      # "Wifi is disabled"
adb shell settings get global wifi_on          # 0
adb shell ip addr show wlan0                   # no inet address (the interface may be gone or down)
```

## 2. Interface level (driver and RF debugging)

Only for debugging the Wi-Fi driver itself (for example AP6256 with `bcmdhd`, or AIC8800 or Realtek modules on RK3566 boards).
This needs root, so a userdebug or eng build:

```shell
adb root
adb shell ip link set wlan0 down               # "up" to restore; ifconfig wlan0 down also works
adb shell ip link show wlan0                   # state DOWN, no UP in the flags
```

+ `wpa_supplicant` and the Wi-Fi service still think Wi-Fi is on, and may bring the interface up again or report errors.
  Turn Wi-Fi off at the framework level first if you need the interface to stay down.
+ To power the chip off completely, unload the driver module (`rmmod`, if it is a module) or use the board's Wi-Fi power GPIO / regulator. Both are board specific.

## Related notes

+ [check_peripherals.md](check_peripherals.md): Wi-Fi status, scan, and connect commands
+ [adb_shell_cmds.md](adb_shell_cmds.md): `cmd`, `svc`, `settings`
+ [adb_intro.md](adb_intro.md): adb over USB and over the network
+ [../AOSP_cfg/wifi_default.md](../AOSP_cfg/wifi_default.md): Wi-Fi on or off after a factory reset

## Reference

+ [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
+ [`Settings.Global.WIFI_ON`](https://developer.android.com/reference/android/provider/Settings.Global#WIFI_ON)
+ [Wi-Fi overview (AOSP)](https://source.android.com/docs/core/connect/wifi-overview)
