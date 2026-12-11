# Enable adb on a headless board (RK3566, Android 14)

A product board without a display should ship with adb **off**, yet field engineers need a way to turn it on without a screen to tap **Build number** or **USB debugging**.
This note shows which switches control adb on Android 14, how to keep them off in the firmware, and how to build a screen-less trigger (button, USB stick, UART, network) that turns adb on.

## 1. What switches adb on

| Switch | Kind | What it does |
| --- | --- | --- |
| `adb_enabled` | `Settings.Global` | The **USB debugging** switch. `AdbService` watches it and starts or stops `adbd` (`ctl.start adbd`); `UsbDeviceManager` adds or removes the `adb` gadget function |
| `persist.sys.usb.config` | Property | At boot, `AdbService` sets `adb_enabled` from whether this value contains `adb`, see [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md#13-persistsysusbconfig-userdebug--eng) |
| `ro.adb.secure` | Property | `1`: a host must be authorized (RSA key in `adb_keys`) before it gets a shell. It doesn't turn adb off |
| `service.adb.tcp.port`, `persist.adb.tcp.port` | Property | If set when `adbd` starts, `adbd` also listens on that TCP port |
| `adb_wifi_enabled` | `Settings.Global` | **Wireless debugging** (Android 11+), which pairs with a code shown on the screen, so it's not usable on a headless board |

+ Turn adb on and off through `adb_enabled`, the way the Settings app does.
  Running `start adbd` or `setprop sys.usb.config ...,adb` behind the framework's back doesn't last: `AdbService`, `UsbDeviceManager` and the USB gadget HAL own those and change them back.
+ `adb_enabled` and `persist.sys.usb.config` are stored on `/data`, so they survive a reboot but not a factory reset.

## 2. Ship with adb off

1. **Build type.** On a `user` build, `persist.sys.usb.config` is exactly what the product makefile sets, so leave `adb` out of it.
   On `userdebug` and `eng` builds, `post_process_props.py` appends `adb` automatically, so those builds always start with adb on.
   Test the "off by default" behavior on a user build.
2. **Authentication.** The build system sets `ro.adb.secure=1` on user builds. On other build types, check `getprop ro.adb.secure` and set it in the product makefile if it's empty.
3. **Vendor `init` rules.** Rockchip BSPs carry their own USB and debug `.rc` files. Look for anything that starts `adbd` or sets a TCP port unconditionally:

   ```shell
   grep -rnE "start adbd|sys.usb.config=.*adb|adb.tcp.port" device/rockchip/ vendor/rockchip/ 2>/dev/null
   ```

4. **TCP off.** Don't set `service.adb.tcp.port` or `persist.adb.tcp.port` in any makefile or `.rc` file.
5. **Test on a wiped board.** `persist.*` values already on `/data` win over `build.prop`, so flash with data wiped (section 8).

## 3. USB or TCP

| Transport | Best when | Trade-offs |
| --- | --- | --- |
| **USB gadget** | A laptop can be plugged into the board's device-role (OTG) port | Doesn't depend on DHCP, IP discovery or a working network. Shares the gadget with other functions (MTP, RNDIS) |
| **TCP** | The board sits in an enclosure or rack, but is on Ethernet or Wi-Fi | You need the board's IP. Opens a port on the network, so it must be closed after service |
| **Both, gated separately** | Engineers sometimes plug in locally and sometimes work over the LAN | Most flexible, but two paths to turn on and off |

Start with USB as the main path; it still works when the network is down or misconfigured.
Add TCP only if the USB port is hard to reach or remote support is a requirement.

## 4. Choose a trigger

| Trigger | Needs | Good for | Watch out for |
| --- | --- | --- | --- |
| **Button / GPIO** | A spare button wired to a GPIO | Field hardware with a service button | Accidental presses: require a long hold |
| **Flag file on a USB stick or SD card** | A USB host port or SD slot | Technicians without tools; no opening the case | Anyone can copy a plain file: require a signed token |
| **UART console** | An accessible debug UART header, a debuggable build | Development and factory | Usually log-only on user builds ([uart_console.md](uart_console.md)) |
| **Network command** | Network connection, an admin endpoint | Remote support | Must be authenticated; it's a remote way to open a shell |

Whatever the trigger, `ro.adb.secure=1` stays on: the trigger opens the door, and only hosts whose keys are authorized get in (section 6).

## 5. Implementation

```text
trigger                        enabler                                framework
button (HAL)       --Binder-->
USB stick mounted  ----------> privileged system app -- adb_enabled=1 --> AdbService: ctl.start adbd
admin command      ----------> (WRITE_SECURE_SETTINGS)                   UsbDeviceManager: gadget += adb
```

### 5.1 The enabler: a privileged system app

Put the decision in one place: a platform-signed or privileged system app that holds `WRITE_SECURE_SETTINGS`, allowlisted in `privapp-permissions` ([../Signing/signature_vs_privileged.md](../Signing/signature_vs_privileged.md), [../App/app_permissions.md](../App/app_permissions.md)).

```kotlin
import android.content.Context
import android.provider.Settings

fun setAdbEnabled(context: Context, on: Boolean) {
    Settings.Global.putInt(context.contentResolver, Settings.Global.ADB_ENABLED, if (on) 1 else 0)
}
```

+ Log every change (who triggered it, when), so service visits are traceable.
+ TCP: the simplest path is to turn on USB adb, then run `adb tcpip 5555` from the laptop.
  A TCP-only path needs an `init` rule (`on property:...`) that sets `service.adb.tcp.port` and restarts `adbd`, triggered by a property the enabler is allowed to set; see [../AOSP_cfg/system_properties.md §4](../AOSP_cfg/system_properties.md#4-starting-a-native-service-when-a-property-changes) for the `.rc` and SELinux pattern.

### 5.2 Trigger: flag file on a USB stick or SD card

1. **Detect the volume.** Listen for `Intent.ACTION_MEDIA_MOUNTED` (data scheme `file`) or register a `StorageManager.StorageVolumeCallback`, then look for a fixed file name at the volume root, for example `enable_adb.token`.
2. **Check the token, not just the file.** A plain flag file lets anyone with a USB stick turn adb on.
   Put a signed token in the file, for example the board serial number and an expiry time, signed with your service key; the app verifies it with the public key built into the image.
   Binding it to the serial number keeps one leaked token from unlocking the whole fleet.
3. **Enable** through 5.1.

+ The app needs read access to the removable volume. Check which storage permission your build grants to the enabler (for a privileged app, for example, `MANAGE_EXTERNAL_STORAGE` or `WRITE_MEDIA_STORAGE`).
+ The USB stick goes into a **host** port and adb uses the **device** (OTG) port.
  If the board's only port is the OTG port, it can't do both at once; use the SD slot or another trigger.
+ Verify the volume mounts on the board first (`/mnt/media_rw/<uuid>`, `/storage/<uuid>`; `sm list-volumes`).

### 5.3 Trigger: button or GPIO

1. **Check the input.** Find the button's GPIO in the device tree and watch it change: `getevent -l` for a `gpio-keys` key, or `gpioget` / `gpiomon` for a plain GPIO line. RK3566 pin math and libgpiod: [../HW/libgpiod_android.md](../HW/libgpiod_android.md).
2. **Require a deliberate action.** For example, a hold of 3 to 5 seconds, optionally only in the first minutes after boot. A short tap must not change anything.
3. **Pass the event to the enabler**, through one of these:
   + A vendor AIDL HAL that reads the GPIO with libgpiod and reports the long press to the app over Binder ([../HAL/AIDL_HAL_gpio.md](../HAL/AIDL_HAL_gpio.md)).
   + A `gpio-keys` key handled in the framework's window manager policy (`PhoneWindowManager`), because a headless device has no focused window to deliver the key to ([../HW/input_key_flow.md §3.4](../HW/input_key_flow.md#34-inputdispatcher-and-the-window-manager-policy)).

Don't give the app direct access to `/dev/input/*` or `/dev/gpiochip*`.

### 5.4 Trigger: UART console

On a userdebug or eng build, the console shell can turn adb on directly:

```shell
settings put global adb_enabled 1        # the shell user holds WRITE_SECURE_SETTINGS
settings get global adb_enabled
```

The same console can also add the laptop's key to `/data/misc/adb/adb_keys`, see [adb_intro.md §2.2](adb_intro.md#22-unauthorized-on-a-board-without-a-screen).
On user builds the console usually gives no shell, so it's no trigger there.

### 5.5 Trigger: network command

An admin endpoint on the board (or a command from a companion app) asks the enabler to turn adb on.
Require authentication (TLS with client certificates, or signed requests like the token in 5.2), accept it only from the local network, and rate-limit it.
Never expose an unauthenticated "enable adb" endpoint.

## 6. Authorize the host without a screen

With `ro.adb.secure=1`, a new host shows as `unauthorized` until someone taps **Allow** on the RSA prompt, and a headless board has no one to tap it.
`adbd` accepts a host whose public key is in `/adb_keys` (built into the image) or `/data/misc/adb/adb_keys`.

| Way | Build type | Notes |
| --- | --- | --- |
| `PRODUCT_ADB_KEYS` in the product makefile | userdebug / eng | The build installs the key file only on those build types; check in your tree |
| Write `/data/misc/adb/adb_keys` during factory provisioning | any | Lost on factory reset; needs a privileged provisioning step |
| From the UART console | userdebug / eng | [adb_intro.md §2.2](adb_intro.md#22-unauthorized-on-a-board-without-a-screen) |
| Replace the confirmation dialog | any | The framework shows the prompt through the component in `config_customAdbPublicKeyConfirmationComponent`. A headless replacement can check the key against your allowlist and approve it. Read `AdbDebuggingManager.java` in your source tree first: this is hidden API |

Use keys for your service team, not one shared key for everyone, so a leaked key can be removed.

## 7. Turn it off again

+ Check what happens after a reboot: enabling adb can store `adb` in `persist.sys.usb.config`, and `AdbService` then turns it on again at boot.
+ For temporary access, let the enabler set `adb_enabled` to `0` at boot ([../App/boot_completed_receiver.md](../App/boot_completed_receiver.md)) unless a valid token is still present, or after a timeout.
+ Clear any TCP port the trigger set.

## 8. Verify

```shell
# on the board (UART) or over adb while it's on
getprop ro.build.type                    # user / userdebug / eng
getprop ro.adb.secure                    # 1
getprop persist.sys.usb.config           # no "adb" in the shipped default
settings get global adb_enabled          # 0 by default, 1 after the trigger
getprop init.svc.adbd                    # stopped / running
getprop sys.usb.state                    # contains adb after the trigger
getprop service.adb.tcp.port             # empty unless TCP was requested
```

On the laptop, `adb devices` should list the board as `device` after the trigger (not `unauthorized`), and show nothing before it.
Reboot and check that the state is the one you intended (section 7).

## Related notes

+ [adb_intro.md](adb_intro.md): host side, `adb_keys` on a board without a screen, adb over TCP
+ [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md): `persist.sys.usb.config`, `init` USB rules, port role
+ [adb_usb_detection.md](adb_usb_detection.md), [USB_typec_adb.md](USB_typec_adb.md): the board doesn't show up over USB
+ [uart_console.md](uart_console.md): the debug UART
+ [../AOSP_cfg/SettingsProvider_intro.md](../AOSP_cfg/SettingsProvider_intro.md): `Settings.Global` and `WRITE_SECURE_SETTINGS`
+ [../AOSP_cfg/system_properties.md](../AOSP_cfg/system_properties.md): properties, `on property:` triggers and their SELinux policy
+ [../HW/input_key_flow.md](../HW/input_key_flow.md), [../HAL/AIDL_HAL_gpio.md](../HAL/AIDL_HAL_gpio.md): button and GPIO input

## Reference

+ [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
+ [`Settings.Global.ADB_ENABLED`](https://developer.android.com/reference/android/provider/Settings.Global#ADB_ENABLED)
+ [Privileged permission allowlisting](https://source.android.com/docs/core/permissions/perms-allowlist)
+ [`AdbService.java` (AOSP)](https://android.googlesource.com/platform/frameworks/base/+/main/services/core/java/com/android/server/adb/AdbService.java)
+ [`post_process_props.py` (AOSP)](https://android.googlesource.com/platform/build/+/main/tools/post_process_props.py)
