# SELinux modes: enforcing vs permissive (RK3566, Android 14)

SELinux runs in one of two modes on Android.
On an RK3566 board with Android 14, the mode decides whether the policy (`sepolicy`) actually blocks the kernel, native daemons, HAL services, and apps, or only logs what it would block.

+ **Enforcing**: an access that the policy does not allow is **blocked** (the syscall usually fails with `EACCES`) and logged as `avc: denied ... permissive=0`.
  This is the only mode allowed on production (user) builds.
+ **Permissive**: the access is **allowed**, but still logged as `avc: denied ... permissive=1`.
  It shows what *would* have been blocked. Use it for bring-up and debugging only.

The basics (labels, domains, rules) are in [SELinux_intro.md](SELinux_intro.md).

## 1. Comparison

| Aspect | Enforcing | Permissive |
| --- | --- | --- |
| Access control | Denied accesses fail (usually `EACCES`) | Denied accesses succeed |
| Audit log | `avc: denied ... permissive=0` | `avc: denied ... permissive=1` |
| Security | Domains are isolated; a compromised daemon or HAL stays inside its domain | Isolation is gone; any process can reach what DAC allows |
| Compliance | Required for user builds, CTS/VTS, and GMS | Not allowed in release builds |
| Role in RK3566 bring-up | The final target, after the `.te` rules for custom GPIO, UART, SPI, I2C, camera, display, or vendor HALs are written | Early bring-up, to separate SELinux denials from hardware/driver bugs |

Two details matter when you read logs:

+ Accesses hidden by `dontaudit` rules are not logged in either mode.
+ In permissive mode, the kernel caches the decision after the first denial,
  so the same denial (same source, target, class, permission) is usually logged only **once** until the policy is reloaded or the device reboots.

## 2. Check and switch the mode at runtime

```shell
adb shell getenforce          # Enforcing / Permissive
adb root                      # userdebug/eng only
adb shell setenforce 0        # Permissive
adb shell setenforce 1        # Enforcing
```

+ `setenforce` needs root and the SELinux `setenforce` permission, which only the debug `su` domain has.
  On **user** builds there is no `adb root` and no `su`, so the mode cannot be changed at runtime.
+ The change lasts until the next reboot.
+ The same commands work from the serial console on a userdebug build.

## 3. Permissive at boot

`init` reads `androidboot.selinux=permissive` at boot.
It honors the option only on **userdebug/eng** builds; a **user** build ignores it and always boots enforcing.

+ On Android 12+ devices with boot image header v4 (`vendor_boot`), `androidboot.*` options are usually passed through **bootconfig** instead of the kernel command line.
  Check where your BSP puts them (`BOARD_BOOTCONFIG` or `BOARD_KERNEL_CMDLINE`).
+ Rockchip Android SDKs usually have a BoardConfig switch that adds this option during development,
  for example `BOARD_SELINUX_ENFORCING := false`.
  The exact variable name differs between SDK versions, so grep `device/rockchip/` for `selinux`.
+ Remove the switch, and write the missing `.te` rules, before the build goes to production.

## 4. Permissive for one domain

Usually it is better to make only the new domain permissive and keep the rest of the device enforcing:

```text
# vendor/.../sepolicy/mydaemon.te
type mydaemon, domain;
type mydaemon_exec, exec_type, vendor_file_type, file_type;
init_daemon_domain(mydaemon)
permissive mydaemon;    # bring-up only: remove before release
```

You then see all the denials of `mydaemon` in one run, while other domains are still checked.
Permissive domains are not allowed on user builds, so the `permissive` line must go before release.
How to turn the denials into rules is in [avc_denied.md](avc_denied.md).

## 5. Why not leave it permissive

Permissive mode hides missing rules.
An interface (for example a GPIO or I2C node used by a vendor HAL) may work on your desk and then fail with "Permission denied" as soon as the device runs enforcing.
Switch back to enforcing as early as possible, and test every feature in enforcing mode before release.

## Related notes

+ [SELinux_intro.md](SELinux_intro.md): MAC, labels, and Android policy design
+ [SELinux_policy.md](SELinux_policy.md): writing `.te`, `file_contexts`, and debugging policy
+ [avc_denied.md](avc_denied.md): reading AVC denials and choosing the right fix
+ [neverallow_error.md](neverallow_error.md): build errors from `neverallow` rules

## Reference

+ [SELinux in Android](https://source.android.com/docs/security/features/selinux)
+ [Validate SELinux](https://source.android.com/docs/security/features/selinux/validate)
+ [Implement SELinux](https://source.android.com/docs/security/features/selinux/implement)
