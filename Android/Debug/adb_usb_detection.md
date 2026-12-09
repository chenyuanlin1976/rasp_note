# adb device not detected over USB (host PC side)

This note covers two common problems when an Android board (here an RK3566 with Android 14) is plugged into a PC:

+ The board shows up on one USB port of the PC but not on another.
+ The board shows up as a storage device in the file manager, but `adb devices` doesn't list it.

Problems on the device side (udev rules, "unauthorized", "no permissions") are in [adb_intro.md](adb_intro.md#2-connect-a-device).

## 1. Works on one PC port but not another

### 1.1 Common causes

| Cause | Why it matters |
| --- | --- |
| Different host controllers | Front-panel ports, rear motherboard ports, and USB-C ports often sit on different controllers or internal hubs, with different drivers and power management |
| USB 3.x port | Some embedded USB device controllers enumerate less reliably on a USB 3.x port (link power management, signal quality). USB 2.0 ports are often more reliable for adb |
| Hubs and long cables | An unpowered hub, front-panel wiring, or a long or charge-only cable can cause enumeration errors |
| Stale port state (Windows) | Windows may remember a failed enumeration on that port, or suspend the port (USB selective suspend) |

### 1.2 What to try

1. **Direct port, known-good cable**: plug the board straight into a rear motherboard port (USB 2.0 if there is one), with a short data cable.
   Check with `adb devices`.
2. **See what the PC sees** when you plug the board into the failing port.

   On a Linux host:

   ```shell
   sudo dmesg -w            # plug in; look for "new high-speed USB device" or "device descriptor read/64, error -71"
   lsusb                    # the board's vendor:product ID (2207 = Rockchip)
   ```

   On Windows: open **Device Manager** (`Win + X` → Device Manager) and look under **Universal Serial Bus controllers**,
   **Universal Serial Bus devices**, **Android Device**, and **Other devices**.
   Note whether a device appears with a yellow warning icon, as an unknown device, or not at all.
3. **Turn off USB selective suspend (Windows)**: **Control Panel → Power Options → Change plan settings → Change advanced power settings → USB settings → USB selective suspend setting → Disabled**.
   Some Windows 11 power plans hide this setting.
4. **Reset the port state (Windows)**: in Device Manager, right-click the failed entry → **Uninstall device**, unplug, plug in again, or use **Action → Scan for hardware changes**. Reboot the PC if the port stays dead.

When it works, the board enumerates without an error and `adb devices` lists its serial number.

## 2. Shows up as a storage device instead of adb

The board's USB gadget has the **MTP** (file transfer) or **PTP** function enabled.
That is normal: the PC's file manager shows MTP devices as a portable device (on Windows, under **This PC**, without a drive letter).
Android stopped offering USB mass storage (a real drive letter) many releases ago, so a drive letter usually means a different gadget configuration in the BSP.

MTP and adb are separate functions on the same USB device. adb is only there when USB debugging is on:

```shell
adb shell svc usb getFunctions            # current data function: mtp, ptp, rndis, ... (empty = charging only)
adb shell getprop sys.usb.state           # active gadget functions, e.g. mtp,adb
adb shell settings get global adb_enabled # 1 = USB debugging on
```

(These need a working adb connection, for example over the network or the UART console, see [adb_intro.md](adb_intro.md).)

| What you see | Likely cause | Fix |
| --- | --- | --- |
| Storage device, no adb | USB debugging off | **Settings → System → Developer options → USB debugging** |
| Storage device, adb "unauthorized" | Host key not accepted | Accept the prompt; headless board: [adb_intro.md §2.2](adb_intro.md#22-unauthorized-on-a-board-without-a-screen) |
| Storage device, adb never appears, USB debugging on | The BSP's gadget setup has no `adb` combination for this function | Check the board's `init.*.usb.rc`, see [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md) |
| Nothing at all | Port is in host role, or the cable is charge-only | [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md) |

### 2.1 Change the USB mode on the device

1. Pull down the notification shade and tap the **Android System** notification ("Charging this device via USB" or "File transfer turned on").
2. Under **USB Preferences → Use USB for**, pick **No data transfer** (no storage device on the PC) or **File transfer** / **PTP**.

USB debugging is independent of this choice. The default for every connection is set in Developer options, see [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md).

## Related notes

+ [adb_intro.md](adb_intro.md): install adb, connect, "unauthorized" and "no permissions"
+ [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md): default USB mode, at runtime and in the firmware
+ [check_peripherals.md](check_peripherals.md): USB gadget state on the board
+ [USB_port_speed.md](USB_port_speed.md): USB 2.0 vs 3.0 controllers
+ [USB_typec_adb.md](USB_typec_adb.md): Type-C vs Type-A on RK3566, Type-C problems that break adb
+ [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md): host, device, and dual-role ports

## Reference

+ [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
+ [Run apps on a hardware device (USB drivers, USB debugging)](https://developer.android.com/studio/run/device)
+ [Install OEM USB drivers (Windows)](https://developer.android.com/studio/run/oem-usb)
