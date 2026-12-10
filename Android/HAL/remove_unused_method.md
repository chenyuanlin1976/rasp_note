# Removing an unused method in AOSP (Java, C++, AIDL/HIDL, JNI)

In ordinary code you can delete a method that nothing calls. In an AOSP / BSP tree (for example
RK3566 + Android 14), a method can look unused in one file and still be part of a contract:
an AIDL/HIDL interface, a C++ vtable, a JNI registration table, an exported `.so` symbol,
or a framework API surface. This note lists what to check for each case.

## 1. When plain deletion is fine

+ A **private helper** or file-local function with zero references.
+ **Dead internal code** that nothing calls in the repo, tests, or generated code.
+ A **subclass override** that only repeats the parent's behavior (callers fall back to the parent).

Deleting such a method and letting the following methods move up in the file has no effect:
Java, Kotlin, and C++ callers bind by name and signature, never by line number.
`git` keeps the old code, so there's no need to comment it out "just in case".
If you may switch the behavior back on soon, a feature flag is clearer than commented-out code.

## 2. When the position of a method matters

"Don't delete it, the methods below will shift" is a real concern only at contract and binary boundaries:

| Layer | Does order matter? | Why |
| --- | --- | --- |
| Plain Java / Kotlin / C++ method | No | Bound by name and signature |
| C++ `virtual` method in a class used across separately built binaries | Yes | Removing or reordering a virtual changes the vtable layout; old binaries call the wrong slot |
| AIDL interface (`.aidl`) | Yes | Transaction codes are assigned in declaration order (`FIRST_CALL_TRANSACTION + index`) unless explicit IDs are given (`void foo() = 3;`) |
| HIDL interface (`.hal`) | Yes | Transaction codes follow declaration order, and the interface hash changes |
| JNI `JNINativeMethod` array | No | `RegisterNatives` matches entries by name and signature, not by index |
| Custom table / enum indexed by position | Yes | Later entries get new indices |

Deleting a non-virtual C++ member function doesn't change the vtable, but it still removes an
exported symbol if the class is part of a shared library's ABI (see section 5).

## 3. AIDL interfaces

What you may do depends on whether the interface is stable (versioned) or not.

### 3.1 Unstable AIDL (built and shipped together)

Examples: platform-internal framework interfaces (`unstable: true`, or `.aidl` files compiled into the
same module as both ends). Client and server are always built from the same source and flashed together,
so you can remove the method if you:

1. remove every caller and every server implementation (and mocks/fakes) in the same change, and
2. rebuild and flash everything that uses the interface.

App AIDL is different: a client APK and a service APK are installed separately. Removing a method
shifts the transaction codes of the methods after it, so an old client calls the **wrong method**
on the new service (or fails to unparcel the arguments). Keep such interfaces append-only.

### 3.2 Stable AIDL (`aidl_interface` with `versions`, `@VintfStability` HALs)

A frozen version (`aidl_api/<name>/<N>/`) can't change. A new version may only **add** methods at
the end of the interface (plus new parcelable fields at the end and new enumerators). Removing or
reordering a method is incompatible with the last frozen version, and the API check fails the build.
This holds for every vendor AIDL HAL on Android 14.

So in a stable interface you **retire** a method instead of deleting it:

```java
package vendor.example.hardware.board;

@VintfStability
interface IBoard {
    void setLed(int id, boolean on);

    /** @deprecated No longer used. The server returns EX_UNSUPPORTED_OPERATION. */
    int readLegacyStatus();
}
```

The generated NDK interface still declares the method as pure virtual, so the server must still implement it:

```c++
ndk::ScopedAStatus Board::readLegacyStatus(int32_t* _aidl_return) {
    *_aidl_return = 0;
    return ndk::ScopedAStatus::fromExceptionCode(EX_UNSUPPORTED_OPERATION);
}
```

Then remove the callers on the client side. If you really need a clean interface, define a new
interface (a new package or a new major HAL) and migrate clients; the old version stays as it was.

Build commands for a stable interface `<name>`:

+ `m <name>-update-api`: update the API dump of the current (unfrozen) version.
+ `m <name>-freeze-api`: freeze the current version as a new numbered version.

Runtime behavior with mixed versions: a client built against a newer version that calls a method the
older server doesn't have gets `STATUS_UNKNOWN_TRANSACTION`. Check the remote version with
`getInterfaceVersion()` before calling methods added later.

## 4. HIDL interfaces (`.hal`)

HIDL is deprecated (no new HIDL HALs since Android 10, AIDL HALs since Android 11), so this mostly
applies to legacy vendor HALs.

+ Released HIDL packages are frozen by their hash in `current.txt` (`hardware/interfaces/current.txt`
  for `android.hardware.*`, a vendor `current.txt` for vendor packages). Changing a released `.hal`
  fails the hash check.
+ A minor version (`@1.1`) can only **extend** `@1.0`; it can't remove methods. Removing a method
  needs a new major version (`@2.0`), and at that point migrating the HAL to AIDL is the better choice.
+ If the package was never released (still in development, no hash recorded), you can remove the method,
  update the generated code, and rebuild the server, all clients, and the VTS tests together.

## 5. JNI, exported symbols, and reflection

+ **JNI registration**: framework JNI code registers natives with `RegisterNatives` /
  `jniRegisterNativeMethods` (`JNINativeMethod` tables) or relies on `Java_<package>_<class>_<method>`
  symbol names. Remove the Java `native` declaration, the table entry, and the C/C++ function together:
  + Java declaration removed but table entry kept: registration fails with `NoSuchMethodError` when the
    library loads (`jniRegisterNativeMethods` aborts the process).
  + Native function removed but Java declaration kept: calling it throws `UnsatisfiedLinkError`.
+ **Exported `.so` symbols**: if another binary links against the library or looks the symbol up with
  `dlsym()`, removing it causes an "undefined symbol" / `dlopen` failure at run time. Libraries with
  ABI dumps (NDK, LLNDK, VNDK) fail the build's ABI check. To retire such a function, deprecate it first
  (see [deprecation_c_cpp.md](../../DevTools/deprecation_c_cpp.md)).
+ **Reflection and string lookups**: `Class.getMethod()` / `getDeclaredMethod()`, `Handler` message
  dispatch, XML attributes (`android:onClick`), config tables, and R8/ProGuard keep rules can reference a
  method by name. A plain text search finds these; an IDE "Find Usages" may not.

## 6. Framework API surfaces, tests, and SELinux

+ **API surfaces**: public, `@SystemApi`, and `@TestApi` methods are listed in the API signature files
  (`current.txt`, `system-current.txt`, `test-current.txt`). The build fails until you run
  `m update-api`, and removing an API that shipped in a released SDK breaks API compatibility.
  Deprecate it instead. A method that is only `@hide` isn't in the SDK stubs, but apps may still
  reach it via reflection (restricted since Android 9).
+ **Tests and test doubles**: unit tests, instrumentation tests, VTS/CTS tests, and mocks/fakes
  that call or override the method.
+ **SELinux and permissions**: if the method was the only user of a device node, property, or
  permission, the related `sepolicy` rule or permission entry may now be unnecessary. Removing it is
  optional cleanup; leaving it is harmless.

## 7. Workflow

1. **Classify the method**: private/internal, `virtual` in a shared library, AIDL (stable or not),
   HIDL, JNI, exported symbol, or framework API. Sections 3 to 6 say what each case allows.
2. **Search every reference**, including generated code, tests, XML, `.aidl`, `.hal`, and JNI tables.
   Search the AOSP and vendor trees (`device/rockchip/`, `vendor/`, `hardware/`):

   ```shell
   repo grep -n "readLegacyStatus"            # all projects in the repo checkout
   git grep -n "readLegacyStatus" -- '*.java' '*.kt' '*.aidl' '*.hal' '*.cpp' '*.h' '*.xml'
   ```

   After `source build/envsetup.sh`, `jgrep` (Java/Kotlin) and `cgrep` (C/C++) search below the current directory.
3. **Remove or retire it**: delete callers, implementations, mocks, and any helpers, fields, or imports
   that existed only for it. For stable AIDL or released HIDL, retire the method instead (section 3.2).
4. **Build and test**: build the affected modules (HAL service, clients, framework), update API dumps if
   the build asks, and run the relevant unit/VTS/instrumentation tests.
5. **Flash and check on the board**: the HAL service registers (`service list`, `dumpsys -l`, or
   `lshal` for HIDL), and `logcat` shows no Binder, `UNKNOWN_TRANSACTION`, JNI, or linker errors.

## Related notes

+ [AIDL_HAL_intro.md](AIDL_HAL_intro.md): AIDL as the HAL contract, versioning and freezing
+ [AIDL_HAL_impl.md](AIDL_HAL_impl.md): complete vendor HAL server and client
+ [AIDL_HIDL_cmp.md](AIDL_HIDL_cmp.md), [HIDL_intro.md](HIDL_intro.md), [VINTF_intro.md](VINTF_intro.md)
+ [../IPC/AIDL_intro.md](../IPC/AIDL_intro.md), [../IPC/Binder_intro.md](../IPC/Binder_intro.md): transaction codes and Binder IPC
+ [../Native/JNI_intro.md](../Native/JNI_intro.md): JNI registration
+ [../../DevTools/deprecation_c_cpp.md](../../DevTools/deprecation_c_cpp.md), [../../DevTools/deprecation_kotlin.md](../../DevTools/deprecation_kotlin.md): deprecating instead of deleting
+ [../../Linux/Others/static_shared_lib.md](../../Linux/Others/static_shared_lib.md): shared libraries and ABI breaks

## Reference

+ [AIDL overview](https://source.android.com/docs/core/architecture/aidl)
+ [Stable AIDL](https://source.android.com/docs/core/architecture/aidl/stable-aidl)
+ [AIDL for HALs](https://source.android.com/docs/core/architecture/aidl/aidl-hals)
+ [HIDL](https://source.android.com/docs/core/architecture/hidl)
+ [JNI tips](https://developer.android.com/ndk/guides/jni-tips)
