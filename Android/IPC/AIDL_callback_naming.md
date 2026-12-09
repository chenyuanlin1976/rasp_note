# Naming: `registerCallback` vs `registerListener`

Android has no hard rule that separates a "callback" from a "listener". Both names are used for
the same pattern: a client hands an object to a service or manager, and the service calls it later.
The choice is a naming convention, and the most important thing is to pick one and use it consistently.

In practice:

+ **AIDL interfaces between processes** (system services, vendor services, AIDL HALs) mostly use
  `I...Callback` with `registerCallback()` / `unregisterCallback()`.
+ **App-facing Java/Kotlin APIs** use both. `Listener` is common for streams of events
  (sensors, input, location, UI). `Callback` is common for async results and state changes.

## 1. Quick decision guide

| Choose | Best when | Examples |
| --- | --- | --- |
| `registerCallback` | The service pushes async results, state transitions, or service/HAL events. Typical for AIDL interfaces. | `ConnectivityManager.registerNetworkCallback()`, `CameraManager.registerAvailabilityCallback()`, `MediaController.registerCallback()`, `IHealth.registerCallback()` (Health AIDL HAL) |
| `registerListener` | Subscribing to an ongoing event stream, sensor/input changes, or UI/lifecycle updates, often with several observers | `SensorManager.registerListener()`, `DisplayManager.registerDisplayListener()`, `InputManager.registerInputDeviceListener()`, `LocationManager.requestLocationUpdates(..., LocationListener)` |

The two layers can differ. For example, the public `DisplayManager.registerDisplayListener()` is
implemented on top of the internal AIDL call `IDisplayManager.registerCallback(IDisplayManagerCallback)`.
The convention isn't universal either: `IInputManager` uses `registerInputDevicesChangedListener()`.

Related verbs:

+ `register*` / `unregister*` or `add*` / `remove*` (e.g. `PowerManager.addThermalStatusListener()`):
  several callbacks can be registered.
+ `set*` (e.g. `View.setOnClickListener()`, `IGnss.setCallback()` in the GNSS HAL): only one slot;
  a new call replaces the previous object.

## 2. AIDL and system services: use `registerCallback`

For an AIDL interface between an app or system service and a vendor service or HAL
(for example on an RK3566 board), `registerCallback` is the better choice:

+ **Matches AIDL practice**: remote interfaces passed into a service over Binder are usually named
  `I...Callback` (for example `IBoardEventCallback` in a `vendor.<company>.hardware.*` package),
  with `registerCallback()` / `unregisterCallback()`.
+ **Marks the IPC boundary**: "Callback" tells the reader that a remote process calls back over Binder,
  so they need to think about binder threads, `oneway`, `RemoteCallbackList`, and death notifications.
+ **Keeps the layers apart**: an app-facing SDK can wrap the AIDL callback in a `Listener`,
  like `DisplayManager` does, without mixing the two names inside one layer.

If the existing tree already uses a different convention, follow it.

## 3. Checklist

+ **Pair every `register*` with `unregister*`** (or `add*` with `remove*`). Keep the names symmetric.
+ **Don't mix names for one concept**: one API should not have both `registerCallback()` and
  `registerListener()` for the same events.
+ **Service storage**: in Java/Kotlin services, keep callbacks in `RemoteCallbackList<T>`.
  It matches entries by binder identity and drops callbacks of dead clients automatically.
  In NDK services, use `AIBinder_linkToDeath()` (see [AIDL_callback.md](AIDL_callback.md)).
+ **Document threading and `oneway`**: say in the AIDL comments whether the callback methods are
  `oneway` (the service doesn't wait for the client) and that they run on a client binder thread,
  not the main thread.

## Related notes

+ [AIDL_callback.md](AIDL_callback.md): AIDL callbacks, `RemoteCallbackList`, NDK death notification, pitfalls
+ [AIDL_callback_events.md](AIDL_callback_events.md): one service, callbacks per event type
+ [AIDL_intro.md](AIDL_intro.md): AIDL basics, `oneway`, threading
+ [../HAL/AIDL_HAL_impl.md](../HAL/AIDL_HAL_impl.md): complete vendor AIDL HAL

## Reference

+ [AIDL style guide (AOSP)](https://source.android.com/docs/core/architecture/aidl/aidl-style-guide)
+ [AIDL overview (AOSP)](https://source.android.com/docs/core/architecture/aidl)
+ [RemoteCallbackList](https://developer.android.com/reference/android/os/RemoteCallbackList)
+ [ConnectivityManager.NetworkCallback](https://developer.android.com/reference/android/net/ConnectivityManager.NetworkCallback)
+ [SensorManager](https://developer.android.com/reference/android/hardware/SensorManager)
+ [DisplayManager.DisplayListener](https://developer.android.com/reference/android/hardware/display/DisplayManager.DisplayListener)
