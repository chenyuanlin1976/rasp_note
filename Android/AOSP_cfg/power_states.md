# Power states on Android 14 (RK3566): overview and how to enter them

An Android device has two views of its power state:

+ **Framework view**: what `PowerManagerService` (PMS) and apps see: awake, asleep, shutting down.
+ **Kernel and hardware view**: what the CPUs, DDR, and PMIC rails actually do: running, suspended, off.

This note maps one view to the other and lists how to enter each state from an app, from adb, and from the kernel.
Each step is described in detail in the flow notes linked from the tables.

## 1. States

| State | Framework (PMS) | Kernel and hardware (RK3566 + RK809) | Details |
| --- | --- | --- | --- |
| Awake | Wakefulness `AWAKE`, display on, `isInteractive()` returns true | CPUs run at their DVFS operating points; clocks and peripherals are on | |
| Asleep | Wakefulness `DOZING` → `ASLEEP`, display off | CPUs still run while any wake lock is held; idle CPUs enter their cpuidle states (WFI and deeper) | [sleep_flow.md](sleep_flow.md) |
| Suspended | Still `ASLEEP`; the framework doesn't see the suspend | `system_suspend` wrote `mem` to `/sys/power/state`: tasks frozen, drivers suspended. Then, depending on `/sys/power/mem_sleep`: **s2idle** (CPUs in their deepest idle state) or **deep** (PSCI `SYSTEM_SUSPEND` to TF-A, DDR in self-refresh, PMIC rails in their sleep state) | [rk3566_suspend.md](../../Linux/Power/rk3566_suspend.md) |
| Off | `ShutdownThread`, then `sys.powerctl` = `shutdown,<reason>` | init stops services and unmounts, then the `reboot` system call; the RK809 driver (or PSCI `SYSTEM_OFF`) switches the rails off. The PMIC keeps the RTC and power-key detection powered | [shutdown_flow.md](shutdown_flow.md) |
| Reboot | `ShutdownThread`, then `sys.powerctl` = `reboot,<reason>` | Same as off up to the kernel; then the restart handler (PSCI `SYSTEM_RESET` or a reset driver) resets the SoC | [shutdown_flow.md](shutdown_flow.md#6-shutdown-vs-reboot) |

**Asleep is not suspended.** The device is asleep whenever the screen is off for good.
It is suspended only while no wake lock is held, and it resumes and suspends again many times while it stays asleep.

**Doze, App Standby, and Battery Saver are not power states.** They are framework policies that restrict apps, so that the kernel can stay suspended longer.
See [power_saving.md](power_saving.md#7-android-framework-power-modes).

**`mem` covers both suspend modes.** `/sys/power/state` lists the generic Linux states (`freeze`, `mem`, `disk`, ...).
Android always writes `mem`, and `/sys/power/mem_sleep` selects whether that means `s2idle` or `deep` on the board.
See [power_saving.md](power_saving.md#2-linux-system-sleep-states).

## 2. How to enter each state

### 2.1 Framework APIs and adb

| Target | Java API | Permission | adb |
| --- | --- | --- | --- |
| Asleep (then suspend) | `PowerManager.goToSleep(SystemClock.uptimeMillis())` (`@hide`) | `DEVICE_POWER` | `adb shell input keyevent KEYCODE_SLEEP` |
| Awake | `PowerManager.wakeUp(SystemClock.uptimeMillis(), reason, details)` (`@hide`) | `DEVICE_POWER` | `adb shell input keyevent KEYCODE_WAKEUP` |
| Off | `PowerManager.shutdown(false, reason, false)` (`@hide`) | `REBOOT` | `adb shell svc power shutdown` |
| Reboot | `PowerManager.reboot(reason)`; `reason` is `null`, `"recovery"`, `"bootloader"`, ... | `REBOOT` | `adb shell svc power reboot` |

+ `KEYCODE_POWER` toggles between asleep and awake; `KEYCODE_SLEEP` and `KEYCODE_WAKEUP` go one way only.
+ `goToSleep()` turns the screen off. The kernel suspends only later, once no wake lock is held (see [suspend_blockers.md](../Debug/suspend_blockers.md) if it never does).
+ `reboot()` is in the public SDK, but `REBOOT` and `DEVICE_POWER` are signature permissions, so only platform-signed system apps can use these calls.
  A normal app (signed with its own key) needs a system app as a proxy: [power_control_customer_app.md](../IPC/power_control_customer_app.md).
+ The framework path runs `ShutdownThread`, which sends `ACTION_SHUTDOWN` to apps and saves system state before init takes over.

### 2.2 Shortcuts that skip the framework

These are for development and bring-up, not for product code:

```shell
# Straight to init through sys.powerctl: no ShutdownThread, no ACTION_SHUTDOWN broadcast
adb reboot                              # also: adb reboot recovery | bootloader
adb shell reboot -p                     # power off
adb shell setprop sys.powerctl reboot   # what both of the above do

# Kernel only (root, userdebug/eng build)
adb root
adb shell "echo mem > /sys/power/state"     # suspend now, ignoring wake locks and system_suspend
adb shell "echo b > /proc/sysrq-trigger"    # reboot at once: no sync, no unmount
adb shell "echo o > /proc/sysrq-trigger"    # power off at once: no sync, no unmount
```

+ A direct write to `/sys/power/state` bypasses PMS and the wake-lock accounting. It is useful to test driver suspend and resume in isolation ([suspend_blockers.md](../Debug/suspend_blockers.md#5-suspending-by-hand-to-isolate-a-driver)).
+ The sysrq triggers skip init's unmount and sync, so they can corrupt `/data`. Use them only when the system hangs.
  They need `CONFIG_MAGIC_SYSRQ`; the `/proc/sys/kernel/sysrq` mask only limits the keyboard, not writes to `/proc/sysrq-trigger`.

## 3. How the layers connect

```text
app / system app / adb
   |  PowerManager (Binder)
   v
PowerManagerService (system_server)
   |
   +- goToSleep(): wakefulness ASLEEP, display off (DisplayPowerController),
   |    enables autosuspend
   |      v
   |    system_suspend (android.system.suspend): waits until no wake lock is held
   |      -> wakeup_count handshake -> writes "mem" to /sys/power/state
   |      v
   |    kernel: freeze tasks, suspend drivers
   |      -> s2idle: CPUs idle
   |      -> deep:   PSCI SYSTEM_SUSPEND -> TF-A (BL31): DDR self-refresh,
   |                 PMIC sleep pin -> rails to their sleep state
   |
   +- shutdown() / reboot(): ShutdownThread -> lowLevelShutdown() / lowLevelReboot()
        |  sys.powerctl = "shutdown,<reason>" / "reboot,<reason>"
        v
      init: stop services, unmount, sync, reboot() system call
        v
      kernel: device_shutdown()
        -> off:    power-off handler (RK809 driver over I2C, or PSCI SYSTEM_OFF)
        -> reboot: restart handler (PSCI SYSTEM_RESET or a reset driver)
```

+ The **Power HAL** (`android.hardware.power`) isn't on either path. PMS sends it performance hints (boosts, interactive and launch modes); it doesn't suspend or power off anything.
+ The `system_suspend` service writes `/sys/power/state`, not `system_server`. Older releases did this with `libsuspend` inside `system_server`.
+ On Rockchip boards, the reboot argument (`recovery`, `bootloader`, `loader`) is usually stored by the kernel's `reboot-mode` driver in a register that survives the reset, and the bootloader reads it on the next boot. Check the `reboot-mode` node in your board's device tree.

## 4. Check the current state

```shell
adb shell dumpsys power | grep -i -E "mWakefulness|mIsPowered|wake lock|suspend blocker"
adb shell dumpsys suspend_control_internal          # native wake locks, suspend stats (recent releases)
adb shell cat /sys/power/mem_sleep                  # s2idle [deep]
adb shell cat /sys/power/suspend_stats/success      # number of successful suspends
adb shell cat /sys/kernel/wakeup_reasons/last_resume_reason   # Android common kernel
adb shell dmesg | grep -i -E "PM:|suspend|resume|wakeup"
adb shell getprop sys.boot.reason                   # after a boot: why the device last went down
```

## Related notes

+ [sleep_flow.md](sleep_flow.md): from screen off to `/sys/power/state`, wake locks, waking up
+ [shutdown_flow.md](shutdown_flow.md): power off and reboot, from `ShutdownThread` to the PMIC
+ [power_saving.md](power_saving.md): s2idle vs. deep, Doze, App Standby, Battery Saver
+ [../../Linux/Power/suspend_resume_flow.md](../../Linux/Power/suspend_resume_flow.md): kernel suspend and resume, step by step
+ [../../Linux/Power/rk3566_suspend.md](../../Linux/Power/rk3566_suspend.md): RK3566 deep suspend, RK809, wakeup sources
+ [../../Linux/Power/tf-a_psci.md](../../Linux/Power/tf-a_psci.md): TF-A and the PSCI calls
+ [../Debug/suspend_blockers.md](../Debug/suspend_blockers.md): when the board doesn't suspend
+ [../IPC/power_control_customer_app.md](../IPC/power_control_customer_app.md): standby, reboot, and power off for a customer app

## Reference

+ [Power management (source.android.com)](https://source.android.com/docs/core/power)
+ [`PowerManager` (developer.android.com)](https://developer.android.com/reference/android/os/PowerManager)
+ [System sleep states (docs.kernel.org)](https://docs.kernel.org/admin-guide/pm/sleep-states.html)
+ [Linux Magic System Request Key Hacks (docs.kernel.org)](https://docs.kernel.org/admin-guide/sysrq.html)
