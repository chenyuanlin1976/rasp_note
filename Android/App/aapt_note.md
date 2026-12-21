# aapt / aapt2 - Android Asset Packaging Tool

AAPT2 (Android Asset Packaging Tool 2) parses, indexes, compiles and links an app's resources (layouts, drawables, strings, other XML) and the manifest into the binary formats that Android reads at run time.
It replaced the legacy **aapt**, and the Android Gradle Plugin (AGP) uses it by default since AGP 3.0.0, so it runs on every Gradle build.
You can also run it by hand to inspect an APK or to debug a resource error.

Both tools ship in the Android SDK under `build-tools/<version>/` (`aapt2.exe` on Windows).
Prefer aapt2 when it is available.

## 1. How aapt2 builds resources: compile, then link

aapt (legacy) processed all resources in one step. aapt2 splits the work into two phases, so a build only recompiles the resource files that changed (**incremental compilation**).

```text
res/values-en/strings.xml ─┐
res/drawable/img.png ──────┤  aapt2 compile   →  values-en_strings.arsc.flat, drawable_img.png.flat, ...
res/layout/main.xml ───────┘
                                    │
*.flat + AndroidManifest.xml        ▼
+ android.jar (-I)          aapt2 link        →  app.apk (resources.arsc, binary XML, res/)
                                                 + R.java (--java), ProGuard rules (--proguard)
```

1. **Compile (`aapt2 compile`)**: parses each resource file and writes an intermediate binary file with the `.flat` extension, named `<folder>_<file>.flat` (for example `values-en_strings.arsc.flat`, `drawable_img.png.flat`). `--dir res/` compiles a whole directory into one zip of `.flat` files.
2. **Link (`aapt2 link`)**: merges all `.flat` files with `AndroidManifest.xml` and the framework resources of the target platform's `android.jar`, assigns resource IDs, and writes one APK. It can also generate `R.java` and ProGuard keep rules.

The linked APK contains resources only: it has no DEX bytecode and no signature, so it is not installable yet.
Gradle adds the DEX files (D8/R8), then runs `zipalign` and `apksigner` ([../Signing/sign_apk.md](../Signing/sign_apk.md)).

A manual run looks like this (paths and API level are examples):

```shell
aapt2 compile --dir app/src/main/res -o build/res.zip
aapt2 link -o build/app-res.apk \
    -I $ANDROID_HOME/platforms/android-34/android.jar \
    --manifest app/src/main/AndroidManifest.xml \
    --java build/gen \
    build/res.zip
```

## 2. aapt2 subcommands

| Subcommand | What it does |
| --- | --- |
| `compile` | Compiles resource files into `.flat` intermediates (section 1) |
| `link` | Links `.flat` files, the manifest and `android.jar` into an APK (section 1) |
| `dump` | Prints information from an APK: `badging`, `packagename`, `permissions`, `resources`, `strings`, `xmltree`, and more (sections 3 and 4) |
| `diff` | Compares two APKs and prints the differences |
| `optimize` | Rewrites an APK's resources, for example `--shorten-resource-paths`, `--collapse-resource-names`, `--enable-sparse-encoding` |
| `convert` | Converts an APK between the binary resource format and the protobuf format used inside Android App Bundles (`--output-format binary\|proto`) |
| `version` | Prints the aapt2 version |

`--enable-sparse-encoding` makes the resource table smaller, but resource lookup gets slower, so it is a size optimization, not a speed one.

## 3. Quick reference: what do I want to know about an APK?

| Goal | aapt2 (preferred) | aapt (legacy) |
| --- | --- | --- |
| Package name | `aapt2 dump packagename xxx.apk` | `aapt dump badging xxx.apk \| grep "package:"` |
| Version, SDK versions, launcher activity (summary) | `aapt2 dump badging xxx.apk` | `aapt dump badging xxx.apk` |
| Min / target SDK | `aapt2 dump badging xxx.apk \| grep -E "sdkVersion\|targetSdkVersion"` | same command with `aapt` |
| Permissions | `aapt2 dump permissions xxx.apk` | `aapt dump permissions xxx.apk` |
| Manifest as a tree | `aapt2 dump xmltree xxx.apk --file AndroidManifest.xml` | `aapt dump xmltree xxx.apk AndroidManifest.xml` |
| Resource table (entries and IDs) | `aapt2 dump resources xxx.apk` | `aapt dump resources xxx.apk` |
| Resource string pool | `aapt2 dump strings xxx.apk` | (not covered here) |
| List archive contents | (no `list` subcommand; use `unzip -l xxx.apk`) | `aapt list xxx.apk` |

## 4. dump subcommands explained

+ **badging**: prints information extracted from the APK's manifest (package name, version, SDK versions, permissions, labels, launchable activity, and so on). It is the best single command for a quick overview.
+ **packagename**: prints the APK's package name (aapt2 only).
+ **permissions**: prints the permissions requested in the manifest.
+ **resources**: prints the resource table: each resource's ID (`0xPPTTEEEE`), type, name and value per configuration.
+ **xmltree**: prints a compiled (binary) XML file inside the APK as a tree. `AndroidManifest.xml` is the usual target.
+ **strings**: prints the contents of the APK's resource table string pool (aapt2 only).
+ **list**: lists the contents of a Zip-compatible archive (aapt only). Add `-a` to also print manifest and resource info.

## 5. Syntax differences

+ aapt: `aapt <command> [options] <file.apk> [files...]`. The file inside the APK is a **positional** argument.
+ aapt2: `aapt2 [compile|link|dump|diff|optimize|convert|version] [options] files`. For `dump xmltree`, the file inside the APK is passed with `--file`.

## 6. Alternative: min SDK with aapt only

`aapt list -a xxx.apk | grep minSdkVersion` also works, but it dumps the whole archive listing plus manifest and resource info before filtering.
`dump badging` (section 3) is cleaner.

## 7. Why aapt2 matters in practice

+ **Faster builds**: incremental `.flat` compilation means a changed layout or string recompiles only that file.
+ **Stricter validation**: aapt2 enforces tighter syntax and visibility rules than aapt. Invalid resource references and use of private framework attributes fail the build instead of slipping through, so projects migrated from aapt may show new resource errors.
+ **Inspection**: `aapt2 dump` checks permissions, package name, resource IDs or binary XML without unpacking the APK.

## Related notes

+ [AndroidManifest.md](AndroidManifest.md): the manifest that `link` compiles and `dump badging` reads
+ [app_project_structure.md](app_project_structure.md): where `res/` lives in a project
+ [gradle_build.md](gradle_build.md): building APKs and bundles with Gradle
+ [../Signing/sign_apk.md](../Signing/sign_apk.md): `zipalign` and `apksigner` after linking

## Reference

+ [AAPT2 (developer.android.com)](https://developer.android.com/tools/aapt2)
+ [Configure your build (developer.android.com)](https://developer.android.com/build)
