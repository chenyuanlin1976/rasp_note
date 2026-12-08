# Standby, reboot, and power off for a customer app (Android 14, RK3566)

A customer's app, signed with **their own key**, can't put the device to sleep, reboot it, or power it off.
The calls need `DEVICE_POWER` or `REBOOT`, which are signature permissions of the platform.
The standard solution is the proxy pattern from [AIDL_app_3rdParty_access.md](AIDL_app_3rdParty_access.md):
a platform-signed priv-app exposes a small bound service, checks the caller, and calls `PowerManager` itself.

```text
customer APK (customer's key)
   |  bindService(), IPowerControl (Binder)
   v
com.vendor.powerproxy (priv-app, platform key)
   |  caller check (signing certificate)
   |  PowerManager.goToSleep() / reboot() / shutdown()   (Binder)
   v
PowerManagerService (system_server) -> sleep / ShutdownThread
```

Section 5 follows each action down to the kernel, TF-A, and the PMIC.
An overview of all power states and how to enter them is in [power_states.md](../AOSP_cfg/power_states.md).

Alternative without a proxy: if the customer's app is the **device owner** (a kiosk setup), it can call `DevicePolicyManager.lockNow()` and `DevicePolicyManager.reboot()` itself.
There is no device-owner call for power off.

## 1. What the proxy app needs

| Action | Call in the proxy | Permission |
| --- | --- | --- |
| Standby (screen off, then kernel suspend) | `PowerManager.goToSleep(long)` (`@hide`) | `DEVICE_POWER` |
| Reboot | `PowerManager.reboot(String)` | `REBOOT` |
| Power off | `PowerManager.shutdown(boolean, String, boolean)` (`@hide`) | `REBOOT` |

Requirements:

1. **Platform key** (`certificate: "platform"`): grants the signature permissions above.
2. **Privileged app** (`privileged: true`) with a `privapp-permissions` allowlist on the same partition, covering every permission with the `privileged` flag that the app requests.
   With `ro.control_privapp_permissions=enforce` (the default), a missing entry stops the device from booting.
   The protection level of each permission is in `frameworks/base/core/res/AndroidManifest.xml`; `REBOOT` is `signature|privileged`.
   Details: [../Signing/signature_vs_privileged.md](../Signing/signature_vs_privileged.md), [../AOSP_cfg/AOSP_preinstalled_apps.md](../AOSP_cfg/AOSP_preinstalled_apps.md#23-privileged-permissions-allowlist).
3. **Hidden APIs**: build with `platform_apis: true` to compile against `goToSleep()` and `shutdown()`.
   At run time, apps signed with the platform key are exempt from the hidden-API restrictions, so no reflection is needed.

```bp
android_app {
    name: "PowerProxy",
    srcs: [
        "src/**/*.kt",
        "aidl/**/*.aidl",
    ],
    aidl: {
        local_include_dirs: ["aidl"],
    },
    certificate: "platform",
    privileged: true,
    platform_apis: true,
    system_ext_specific: true,          // -> /system_ext/priv-app/PowerProxy/
    required: ["privapp-permissions-com.vendor.powerproxy.xml"],
}

prebuilt_etc {
    name: "privapp-permissions-com.vendor.powerproxy.xml",
    src: "privapp-permissions-com.vendor.powerproxy.xml",
    sub_dir: "permissions",             // -> /system_ext/etc/permissions/
    system_ext_specific: true,          // same partition as the app
}
```

```xml
<!-- privapp-permissions-com.vendor.powerproxy.xml -->
<permissions>
    <privapp-permissions package="com.vendor.powerproxy">
        <permission name="android.permission.DEVICE_POWER" />
        <permission name="android.permission.REBOOT" />
    </privapp-permissions>
</permissions>
```

## 2. The public interface

Keep it small and give the customer only what they need.
Here, reboot takes no argument, so the customer can't reboot into recovery or the bootloader.

```java
// aidl/com/vendor/powerproxy/IPowerControl.aidl: shared with the customer
package com.vendor.powerproxy;

interface IPowerControl {
    /** Turns the screen off. The kernel suspends once no wake lock is held. */
    boolean goToSleep();
    /** Starts a reboot. Returns false if the caller isn't allowed. */
    boolean reboot();
    /** Starts a power off. Returns false if the caller isn't allowed. */
    boolean shutdown();
}
```

Add new methods only at the end of the interface, because transaction codes are assigned by position.

## 3. Proxy app

### 3.1 Manifest

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.vendor.powerproxy">

    <uses-permission android:name="android.permission.DEVICE_POWER" />
    <uses-permission android:name="android.permission.REBOOT" />

    <application android:label="PowerProxy">
        <service
            android:name=".PowerControlService"
            android:exported="true">
            <intent-filter>
                <action android:name="com.vendor.powerproxy.action.POWER_CONTROL" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

`android:exported="true"` lets **any** app bind to the service, so the service must check every caller (section 3.2).
A `signature` permission on the `<service>` doesn't help here: the customer's app is signed with a different key, so it can never be granted.

### 3.2 Service

```kotlin
package com.vendor.powerproxy

import android.app.Service
import android.content.Intent
import android.content.pm.PackageManager
import android.os.Binder
import android.os.IBinder
import android.os.PowerManager
import android.os.SystemClock
import java.util.concurrent.Executors

class PowerControlService : Service() {

    // SHA-256 digests of the customer's signing certificates (apksigner verify --print-certs), no colons.
    private val allowedCerts: List<ByteArray> = listOf(
        "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
    ).map { hex -> hex.chunked(2).map { it.toInt(16).toByte() }.toByteArray() }

    private val worker = Executors.newSingleThreadExecutor()
    private lateinit var pm: PowerManager

    override fun onCreate() {
        super.onCreate()
        pm = getSystemService(PowerManager::class.java)
    }

    private fun isAllowedCaller(): Boolean {
        val uid = Binder.getCallingUid()          // the customer app's UID during the call
        return allowedCerts.any { cert ->
            packageManager.hasSigningCertificate(uid, cert, PackageManager.CERT_INPUT_SHA256)
        }
    }

    private val binder = object : IPowerControl.Stub() {
        override fun goToSleep(): Boolean {
            if (!isAllowedCaller()) return false
            pm.goToSleep(SystemClock.uptimeMillis())          // returns at once
            return true
        }

        override fun reboot(): Boolean {
            if (!isAllowedCaller()) return false
            worker.execute { pm.reboot(null) }                // doesn't return
            return true
        }

        override fun shutdown(): Boolean {
            if (!isAllowedCaller()) return false
            worker.execute {
                pm.shutdown(/* confirm = */ false, PowerManager.SHUTDOWN_USER_REQUESTED, /* wait = */ false)
            }
            return true
        }
    }

    override fun onBind(intent: Intent): IBinder = binder
}
```

+ **Check the caller in each method**, not in `onBind()`. The reasons and more options (package-name allowlist, `knownSigner`) are in [../Signing/signature_permission.md](../Signing/signature_permission.md#3-caller-check-inside-the-service).
+ **Run reboot on a worker thread.** `PowerManager.reboot()` waits for the reboot and never returns. Called directly, it would block the customer's Binder call until the device goes down.
+ **No `Binder.clearCallingIdentity()` is needed.** The calling identity doesn't travel across processes: when the proxy calls `PowerManagerService`, `system_server` sees the **proxy's** UID, whatever the customer's UID was.
  `clearCallingIdentity()` matters only for permission checks inside the proxy's own process, such as `checkCallingOrSelfPermission()`.
+ **Shutdown intent (alternative):** starting `Intent.ACTION_REQUEST_SHUTDOWN` (`com.android.internal.intent.action.REQUEST_SHUTDOWN`, `@hide`) opens the framework's shutdown activity and needs the `SHUTDOWN` permission.
  Started from a service, it is also subject to the background-activity-start restrictions ([../App/app_background_limits.md](../App/app_background_limits.md#6-starting-an-activity-from-the-background)). `PowerManager.shutdown()` avoids both.

### 3.3 SELinux

A platform-signed app normally runs in the `platform_app` domain, and `power_service` is an `app_api_service`.
The proxy can reach `PowerManagerService` without new policy.
Don't add rules for `untrusted_app`: the customer's app only talks to the proxy, through a normal `bindService()`.

## 4. Customer app

The customer needs a copy of `IPowerControl.aidl` (or an AAR with the generated stubs, see [AIDL_app_3rdParty_access.md](AIDL_app_3rdParty_access.md#5-how-to-deliver-the-interface-to-the-app-developer)).

```xml
<!-- Customer's AndroidManifest.xml: Android 11+ package visibility -->
<queries>
    <package android:name="com.vendor.powerproxy" />
</queries>
```

```kotlin
private var power: IPowerControl? = null

private val connection = object : ServiceConnection {
    override fun onServiceConnected(name: ComponentName, service: IBinder) {
        power = IPowerControl.Stub.asInterface(service)
    }
    override fun onServiceDisconnected(name: ComponentName) {
        power = null
    }
}

fun bindPowerControl(context: Context): Boolean {
    val intent = Intent("com.vendor.powerproxy.action.POWER_CONTROL")
        .setPackage("com.vendor.powerproxy")       // explicit intent is mandatory
    return context.bindService(intent, connection, Context.BIND_AUTO_CREATE)
}

fun standby(): Boolean = try {
    power?.goToSleep() ?: false
} catch (e: RemoteException) {
    false
}
```

+ Without the `<queries>` entry, the proxy is invisible to an app targeting API 30+, and `bindService()` returns `false`.
+ After `goToSleep()`, the device wakes on the power key or on a wake-up alarm the customer's app sets itself (`AlarmManager.RTC_WAKEUP`, see [../App/app_background_limits.md](../App/app_background_limits.md#4-wake-up-alarms)).
+ The board suspends only if nothing else holds a wake lock. A USB cable with ADB often keeps it awake ([../Debug/suspend_blockers.md](../Debug/suspend_blockers.md)).

## 5. From the customer app to the PMIC

### 5.1 The three paths

```text
+----------------------------------------------------------------------------+
| Customer app (untrusted_app, signed with the customer's key)               |
|   <queries> com.vendor.powerproxy; bindService() -> IPowerControl          |
+-------------------------------------+--------------------------------------+
                                      | Binder (calling UID = customer app)
                                      v
+----------------------------------------------------------------------------+
| PowerProxy (/system_ext/priv-app, platform key, privapp allowlist)         |
|   caller check (signing certificate)                                       |
|   standby:   PowerManager.goToSleep()         [DEVICE_POWER]               |
|   reboot:    PowerManager.reboot(null)        [REBOOT]                     |
|   power off: PowerManager.shutdown(...)       [REBOOT]                     |
+-------------------------------------+--------------------------------------+
                                      | Binder (calling UID = PowerProxy)
                                      v
+----------------------------------------------------------------------------+
| PowerManagerService (system_server)                                        |
+------------------+---------------------------------------+-----------------+
                   | standby                               | reboot / power off
                   v                                       v
+-------------------------------------+ +------------------------------------+
| PMS: display off, ASLEEP            | | ShutdownThread: ACTION_SHUTDOWN,   |
| system_suspend: no wake lock left,  | |   save state, radios off           |
|   wakeup_count handshake,           | | sys.powerctl -> init: stop         |
|   "mem" to /sys/power/state         | |   services, unmount, sync,         |
|                                     | |   reboot() system call             |
+------------------+------------------+ +------------------+-----------------+
                   |                                       |
                   v                                       v
+----------------------------------------------------------------------------+
| Linux kernel (RK3566)                                                      |
|   standby:   pm_suspend(): freeze tasks, suspend drivers, arm wakeup IRQs  |
|   reboot:    device_shutdown() -> restart handler                          |
|   power off: device_shutdown() -> power-off handler                        |
+-------------------------------------+--------------------------------------+
                                      | SMC (PSCI) or I2C (RK809 driver)
                                      v
+----------------------------------------------------------------------------+
| TF-A (BL31) and PMIC (RK809)                                               |
|   standby, deep:   PSCI SYSTEM_SUSPEND -> DDR self-refresh, PLLs and       |
|                    logic off, PMIC sleep pin -> rails to sleep state       |
|   standby, s2idle: no system call to TF-A; CPUs only enter idle states     |
|   reboot:          PSCI SYSTEM_RESET -> SoC reset                          |
|   power off:       RK809 driver over I2C (or PSCI SYSTEM_OFF) -> rails     |
|                    off; RTC and power-key detection stay powered           |
+----------------------------------------------------------------------------+
```

+ The calling UID changes at each Binder hop. `PowerManagerService` checks the proxy's permissions, never the customer's (section 3.2).
+ Standby and the other two paths split in `system_server`: standby ends in a suspend that the kernel resumes from; reboot and power off go through init and don't come back.
+ Details: [../AOSP_cfg/sleep_flow.md](../AOSP_cfg/sleep_flow.md) (standby), [../AOSP_cfg/shutdown_flow.md](../AOSP_cfg/shutdown_flow.md) (reboot and power off), [../../Linux/Power/rk3566_suspend.md](../../Linux/Power/rk3566_suspend.md) (deep suspend on RK3566).

### 5.2 Standby and wakeup, step by step

The sequence for `goToSleep()` with `mem_sleep` set to `deep`, followed by a power-key wakeup.
`PMS` is `PowerManagerService` and `suspend` is the `system_suspend` service; `*` marks a step inside one component, dotted arrows are returns.

```text
 app     proxy     PMS    suspend  kernel TF-A/RK809
  |        |        |        |        |        |
  |------->|        |        |        |        |        goToSleep()  (Binder)
  |        *        |        |        |        |        caller check
  |        |------->|        |        |        |        goToSleep()  [DEVICE_POWER]
  |<.......|        |        |        |        |        returns true
  |        |        *        |        |        |        display off, wakefulness ASLEEP
  |        |        |------->|        |        |        enable autosuspend
  |        |        |        *        |        |        wait until no wake lock is held
  |        |        |        *        |        |        wakeup_count handshake
  |        |        |        |------->|        |        write "mem" to /sys/power/state
  |        |        |        |        *        |        freeze tasks, suspend drivers
  |        |        |        |        *        |        arm wakeup IRQs (enable_irq_wake)
  |        |        |        |        |------->|        PSCI SYSTEM_SUSPEND (SMC), deep only
  |        |        |        |        |        *        DDR self-refresh, PLLs/logic off
  |        |        |        |        |        *        PMIC sleep pin: rails to sleep state
  |        |        |        |        |        |
  ... suspended ...   power key pressed: RK809 IRQ on GPIO0 wakes the SoC
  |        |        |        |        |        |
  |        |        |        |        |        *        rails back, DDR out of self-refresh
  |        |        |        |        |<-------|        jump to the kernel resume entry
  |        |        |        |        *        |        resume drivers, thaw tasks
  |        |        |        |<.......|        |        write to /sys/power/state returns
  |        |        |<----------------|        |        KEY_POWER input event
  |        |        *        |        |        |        PhoneWindowManager -> wakeUp()
  |        |        *        |        |        |        wakefulness AWAKE, display on
```

+ **The customer's call returns at once.** Everything after `goToSleep()` happens asynchronously. The customer's app is frozen with the rest of user space a moment later.
+ **Screen off isn't suspend.** `system_suspend`, not PMS, decides when to write `mem`: only when no wake lock is held and no kernel wakeup event is pending ([../../Linux/Power/wakeup_count.md](../../Linux/Power/wakeup_count.md)). Until then the board is asleep but running.
+ **Wakeup sources are armed before the SMC.** Drivers call `enable_irq_wake()` during their suspend callbacks (DT `wakeup-source`). On the Rockchip BSP, the source must also be allowed by `rockchip,wakeup-config`, and it should sit on GPIO0, which stays powered ([rk3566_suspend.md](../../Linux/Power/rk3566_suspend.md#6-wakeup-sources)).
+ **Resume doesn't return from the SMC.** After deep, the CPU restarts in the kernel's resume entry point, which restores the saved context; then drivers resume in reverse order.
+ **Only some wakeups turn the screen on.** The power key reaches `PhoneWindowManager`, which calls `wakeUp()`. An RTC alarm or a network packet resumes the kernel, but the screen stays off, and the board suspends again when the last wake lock is released.

## 6. Verify on the board

| Step | Check |
| --- | --- |
| Install location | `adb shell pm path com.vendor.powerproxy` shows `/system_ext/priv-app/PowerProxy/` |
| Permissions | `adb shell dumpsys package com.vendor.powerproxy \| grep -E "DEVICE_POWER\|REBOOT"` shows `granted=true` under `install permissions:` |
| Caller check | A test APK signed with a debug key (not in `allowedCerts`) gets `false` from every method |
| Standby | After `goToSleep()`, `adb shell dumpsys power \| grep mWakefulness` shows `Asleep` |
| Power off and reboot | After the next boot, `adb shell getprop sys.boot.reason` shows `shutdown,userrequested` or a `reboot` reason |
| SELinux | Image in `enforcing` mode; no `avc: denied` for `com.vendor.powerproxy` in `adb logcat` or `dmesg` |

## Related notes

+ [AIDL_app_3rdParty_access.md](AIDL_app_3rdParty_access.md): the proxy pattern for customer apps in general
+ [AIDL_app_bound_svc.md](AIDL_app_bound_svc.md): bound-service basics
+ [../AOSP_cfg/power_states.md](../AOSP_cfg/power_states.md): power states and how each one is entered
+ [../AOSP_cfg/sleep_flow.md](../AOSP_cfg/sleep_flow.md), [../AOSP_cfg/shutdown_flow.md](../AOSP_cfg/shutdown_flow.md): what happens after the proxy's call
+ [../Signing/signature_permission.md](../Signing/signature_permission.md): caller checks by signing certificate
+ [../Signing/signature_vs_privileged.md](../Signing/signature_vs_privileged.md): platform key, priv-app, allowlist
+ [../AOSP_cfg/AOSP_preinstalled_apps.md](../AOSP_cfg/AOSP_preinstalled_apps.md): adding a priv-app to the build
+ [../HW/rgb_led_customer_app.md](../HW/rgb_led_customer_app.md): the same pattern for an RGB LED

## Reference

+ [`PowerManager` (developer.android.com)](https://developer.android.com/reference/android/os/PowerManager)
+ [Privileged permission allowlisting (source.android.com)](https://source.android.com/docs/core/permissions/perms-allowlist)
+ [Package visibility (developer.android.com)](https://developer.android.com/training/package-visibility)
+ [Bound services (developer.android.com)](https://developer.android.com/develop/background-work/services/bound-services)
+ [`DevicePolicyManager` (developer.android.com)](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
