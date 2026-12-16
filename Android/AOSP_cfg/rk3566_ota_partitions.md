# Which partitions an update.zip upgrades on RK3566 (Android 14)

On a Rockchip RK3566 board running Android 14, an OTA package (`update.zip`) can upgrade the Android
partitions (`boot`, `system`, `vendor`, `product`, `system_ext`, `odm`, `vbmeta`, `dtbo`, ...).
Bootloader partitions such as `uboot` are upgraded only if the Rockchip BSP adds them to the package.
The partition table (`parameter`) and the loader (`idbloader` / `MiniLoaderAll.bin`) are normally not upgraded by OTA.

What a given package really writes depends on three things:

+ whether the device uses A/B (or virtual A/B) or non-A/B updates
+ the BSP configuration (`BoardConfig.mk`, the Rockchip releasetools extension)
+ the contents of the generated package, which you can inspect (section 5)

## 1. update.zip vs update.img

| Package | Format | Installed by | Typical content |
|---|---|---|---|
| `update.zip` | Android OTA package (signed ZIP) | Recovery (non-A/B) or `update_engine` (A/B) | Android partitions, optionally Rockchip boot partitions |
| `update.img` | Rockchip firmware image | RKDevTool / `upgrade_tool` over USB (Loader or MaskROM mode) | Everything in `parameter.txt`, including the loader |

They are different packages. Don't assume that a partition in `update.img` is also in `update.zip`,
or that a `uboot.img` in `rockdev/` ends up in the OTA package.

## 2. Find out whether the device is A/B or non-A/B

```shell
adb shell getprop ro.build.ab_update      # true on A/B devices
adb shell getprop ro.boot.slot_suffix     # _a or _b on A/B devices, empty on non-A/B
adb shell getprop ro.virtual_ab.enabled   # true on virtual A/B devices
adb shell ls -l /dev/block/by-name/       # partitions on this board (uboot_a, boot_b, ... on A/B)
```

In the SDK, check the product's `BoardConfig.mk` under `device/rockchip/`:

```text
BOARD_USES_AB_IMAGE := false    # non-A/B (Rockchip variable)
AB_OTA_UPDATER := true          # A/B; AB_OTA_PARTITIONS lists the partitions in the payload
```

| | Non-A/B | A/B / virtual A/B |
|---|---|---|
| Installer | Recovery (`update-binary` runs `updater-script`) | `update_engine`, while Android is running |
| Writes to | The partitions in use, in place | The inactive slot (or COW snapshots on virtual A/B) |
| Power loss during install | Recovery retries the install on the next boot; a broken bootloader write can brick the board | The active slot keeps working |
| Partitions in the package | Chosen by `ota_from_target_files` and the BSP releasetools extension | `AB_OTA_PARTITIONS` |
| `userdata` | Kept, unless the package was built with `--wipe_user_data` | Kept |

Dynamic partitions (`super`) are independent of A/B: devices launching with Android 10 or later use them in both cases.
See [Virtual A/B](virtual_AB.md) for how virtual A/B works.

## 3. Partition support

✅ means the partition is a normal OTA candidate if it exists on the board and is in the package; it doesn't mean every `update.zip` contains it.

| Partition | OTA upgrade | Notes |
|---|---|---|
| `system`, `vendor`, `product`, `system_ext`, `odm` | ✅ Yes | Logical partitions in `super`; the package can also resize them |
| `boot` | ✅ Yes | Kernel (GKI) and, on older layouts, the ramdisk |
| `init_boot`, `vendor_boot` | ✅ If present | Generic ramdisk / vendor ramdisk and DTB |
| `vbmeta`, `vbmeta_system` | ✅ If present | AVB metadata; must match the new images |
| `dtbo` | ✅ If present | Device tree overlays |
| `recovery` | ⚠️ Non-A/B only | Usually restored from `boot` at first boot by `install-recovery.sh` (`recovery-from-boot.p`), unless the build puts the full image into the package. A/B devices normally have no separate recovery partition |
| `uboot` | ⚠️ BSP-dependent | Non-A/B: only if the Rockchip releasetools extension writes it. A/B: if `uboot` is in `AB_OTA_PARTITIONS` (`uboot_a` / `uboot_b`) |
| `trust` | ⚠️ Usually absent | On RK356x, ATF and OP-TEE are packed into the FIT `uboot.img`; a separate `trust.img` is for older SoCs |
| `resource` | ⚠️ BSP-dependent | Rockchip resource image (logo, DTB); some BSPs pack it into `boot.img` |
| `misc` | ⚠️ Used, not upgraded | Bootloader control block: tells the bootloader to boot into Recovery and holds the install command |
| `metadata` | ❌ No | Encryption metadata and, on virtual A/B, the snapshot state |
| `userdata` | ❌ No | Kept, unless the package wipes it |
| `parameter` (GPT) | ❌ No | The new build must keep the existing partition layout |
| loader / `idbloader` | ❌ Normally no | Flash with RKDevTool / `upgrade_tool` |

## 4. How a non-A/B update installs

```text
RKUpdateService (or the user) finds update.zip
        |
        v
writes the install command to misc, reboots into Recovery
        |
        v
Recovery verifies the package signature (otacerts.zip)
        |
        v
update-binary runs updater-script: resizes logical partitions in super,
applies block updates, writes boot and the other images
        |
        v
reboot into the new Android
```

`RKUpdateService` is Rockchip's system app that detects an `update.zip` and starts the install.
You can also install a package by hand with `adb sideload` (see [adb](../Debug/adb_intro.md)).
The package must be signed with the OTA key the device trusts (see [AOSP release keys](../Signing/aosp_release_keys.md)).

Non-A/B writes the partitions in use, with no second slot to fall back to.
Recovery restarts an interrupted install, but an interrupted write to `uboot` can leave the board unbootable,
so keep the power stable during the install.

## 5. Check what a package contains

List the files on the build PC:

```shell
unzip -l update.zip
```

### 5.1 Non-A/B package

A block-based non-A/B package typically contains:

```text
META-INF/com/android/metadata
META-INF/com/android/metadata.pb
META-INF/com/google/android/update-binary
META-INF/com/google/android/updater-script
dynamic_partitions_op_list
system.transfer.list
system.new.dat.br
system.patch.dat
vendor.transfer.list
vendor.new.dat.br
vendor.patch.dat
boot.img
```

+ `<partition>.transfer.list` + `.new.dat.br` + `.patch.dat`: block update of that partition
+ `dynamic_partitions_op_list`: resize, add, or remove logical partitions in `super`
+ an image such as `boot.img` or `uboot.img`: is written only if `updater-script` writes it

Read the script:

```shell
unzip -p update.zip META-INF/com/google/android/updater-script
```

Look for the commands that write partitions:

```text
block_image_update(map_partition("system"), package_extract_file("system.transfer.list"), "system.new.dat.br", "system.patch.dat")
package_extract_file("boot.img", "/dev/block/by-name/boot");
```

Rockchip-specific writes (`uboot`, `resource`) appear in the same script if the BSP adds them.

### 5.2 A/B package

An A/B package contains `payload.bin`, `payload_properties.txt`, and `META-INF/com/android/metadata`.
The partitions are listed in the payload manifest; print it with the AOSP script:

```shell
unzip update.zip payload.bin
python3 system/update_engine/scripts/payload_info.py payload.bin
```

## 6. Check the BSP

The package is generated from the target-files ZIP by `ota_from_target_files`,
plus the vendor extension named by `TARGET_RELEASETOOLS_EXTENSIONS` (on Rockchip, usually under `device/rockchip/common/`).

```shell
unzip -l out/target/product/<product>/obj/PACKAGING/target_files_intermediates/*target_files*.zip
```

+ `IMAGES/`: the images that can go into the package
+ `META/`: build information (`misc_info.txt`, `ab_partitions.txt` on A/B, dynamic partition info)
+ `RADIO/` or the vendor extension: extra images such as `uboot.img`, if the BSP copies them

To upgrade `uboot` or `resource` by OTA, the image must be in the target-files ZIP
and the releasetools extension (non-A/B) or `AB_OTA_PARTITIONS` (A/B) must include it;
copying a file into `update.zip` by hand breaks the signature and does nothing.

## 7. Bootloader and partition table

| Component | Image | OTA |
|---|---|---|
| Kernel | `boot.img` | Standard OTA partition |
| U-Boot (with ATF and OP-TEE on RK356x) | `uboot.img` | Only with Rockchip BSP support |
| Loader (DDR init, SPL) | `MiniLoaderAll.bin` → `idbloader` | Flash with RKDevTool / `upgrade_tool` |
| Partition table | `parameter.txt` | Not changed by OTA; keep the layout compatible across versions |

Upgrading the loader or the partition table is outside the standard OTA flow.
It needs changes to the Rockchip OTA generation or Recovery, or a USB flash with `update.img`.

## Related notes

+ [Virtual A/B](virtual_AB.md)
+ [AOSP release keys](../Signing/aosp_release_keys.md)
+ [adb](../Debug/adb_intro.md)
+ [AOSP build](../Build/AOSP_build.md)

## Reference

+ [OTA updates (AOSP)](https://source.android.com/docs/core/ota)
+ [Non-A/B system updates (AOSP)](https://source.android.com/docs/core/ota/nonab)
+ [A/B (seamless) system updates (AOSP)](https://source.android.com/docs/core/ota/ab)
+ [Dynamic partitions (AOSP)](https://source.android.com/docs/core/ota/dynamic_partitions)
+ [Build OTA packages (AOSP)](https://source.android.com/docs/core/ota/tools)
+ Rockchip Android SDK documentation (`RKDocs/` in the SDK): OTA and firmware upgrade guides
