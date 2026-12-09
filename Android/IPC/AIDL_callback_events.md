# AIDL event subscription: one service, many event types

A vendor system app (a priv-app, e.g. in `/system/priv-app` or `/system_ext/priv-app`) can act as an **event broker**.
Customer apps don't poll it with getters such as `getBatteryLevel()` every second.
Instead each app passes a **callback** together with the **event type** it cares about (`EVENT_BATTERY`, `EVENT_GPIO`, ...),
and the service **pushes** an update over Binder only when that event happens or the value changes.

The service can do this because it runs with privileges that a 3rd-party app doesn't have:
privileged permissions, and an SELinux domain that may talk to vendor HALs.
Customer apps reach those events only through this bound service, never directly
(see [AIDL_app_3rdParty_access.md](AIDL_app_3rdParty_access.md)).

The callback basics (`RemoteCallbackList`, `oneway`, binder threads, NDK backend) are in [AIDL_callback.md](AIDL_callback.md).
This note covers what changes when callbacks are registered **per event type**.

## 1. When to use it

+ **Use it** when state changes asynchronously and one or more apps need timely updates:
  GPIO inputs and keys, serial or vendor peripheral state, thresholds (light level, temperature) that the app shouldn't poll for.
+ **Don't use it** for one-shot queries (`getSerialNumber()`, `getCurrentLux()`). A synchronous getter is simpler.
  Pair each event with a getter anyway, so a client can read the current value at any time.
+ **Check the SDK first.** Many system events already have a public API that any app can use (section 6).
  A broker is worth it for vendor-only data, for filtering and thresholds, or to give the customer one simple API.

## 2. Flow

```text
 customer app (own UID)                       vendor priv-app (DeviceEventService)
+--------------------------------+   Binder   +-------------------------------------------+
| 1. registerCallback(           |----------->| 2. stores the callback proxy in the       |
|      EVENT_BATTERY, cb)        |            |    RemoteCallbackList for EVENT_BATTERY,  |
|    registerCallback(           |            |    then sends the current value at once   |
|      EVENT_GPIO, cb)           |            |                                           |
|                                |            | 3. watches its sources: broadcasts, SDK   |
|                                |            |    listeners, vendor AIDL HAL callbacks   |
| 5. cb.onEvent(EVENT_BATTERY,   |<-----------| 4. on a change: loops over that list,     |
|      82, null)                 |  oneway    |    one try/catch per client               |
|    runs on a binder thread     |            |                                           |
+--------------------------------+            +-------------------------------------------+
```

+ **Steps 1-2 (subscribe):** the client passes its `IDeviceEventCallback.Stub`.
  Binder delivers it to the service as a proxy, through which the service can later call back into the client process.
+ **Step 3 (observe):** the service watches the real source with its own privileges.
+ **Steps 4-5 (push):** only the clients subscribed to that event type are called, and only when the value changed.

## 3. AIDL contract

Event types are AIDL constants, so client and service share one definition:

```java
// IDeviceEventCallback.aidl
package com.example.deviceevents;

oneway interface IDeviceEventCallback {
    void onEvent(int eventType, int value, String detail);
}
```

```java
// IDeviceEventService.aidl
package com.example.deviceevents;

import com.example.deviceevents.IDeviceEventCallback;

interface IDeviceEventService {
    const int EVENT_BATTERY = 1;
    const int EVENT_POWER_SOURCE = 2;
    const int EVENT_GPIO = 3;

    void registerCallback(int eventType, IDeviceEventCallback cb);
    void unregisterCallback(IDeviceEventCallback cb);   // removes cb from every event type
    int getCurrentValue(int eventType);
}
```

+ Keep the payload small: primitives, short strings, or a small `parcelable`.
  Don't send bitmaps or large buffers through a callback (Binder transaction buffer limits, see [AIDL_call_flow.md](AIDL_call_flow.md)).
+ Typed fields (`int value`) are easier to version and parse than a formatted string such as `"82%"`.

## 4. Service: one `RemoteCallbackList` per event type

`RemoteCallbackList` keys entries by `cb.asBinder()`.
Registering the same callback a second time **replaces** the first entry (and its cookie).
So a single list can't hold "cbA for battery" and "cbA for GPIO" at the same time.
Use one list per event type, or a single list with an event **bitmask** as the cookie (`register(cb, mask)`, read it back with `getBroadcastCookie(i)`).
The per-type version:

```kotlin
class DeviceEventService : Service() {
    private val lists: Map<Int, RemoteCallbackList<IDeviceEventCallback>> = listOf(
        IDeviceEventService.EVENT_BATTERY,
        IDeviceEventService.EVENT_POWER_SOURCE,
        IDeviceEventService.EVENT_GPIO,
    ).associateWith { RemoteCallbackList<IDeviceEventCallback>() }

    private val lastValue = mutableMapOf<Int, Int>()   // guarded by the service lock

    private val binder = object : IDeviceEventService.Stub() {
        override fun registerCallback(eventType: Int, cb: IDeviceEventCallback?) {
            val list = lists[eventType] ?: throw IllegalArgumentException("unknown event $eventType")
            if (cb == null) return
            synchronized(this@DeviceEventService) {
                list.register(cb)
                // send the current state right away, so the client has no gap between getter and first event
                lastValue[eventType]?.let { v ->
                    try { cb.onEvent(eventType, v, null) } catch (e: RemoteException) { }
                }
            }
        }

        override fun unregisterCallback(cb: IDeviceEventCallback?) {
            cb ?: return
            lists.values.forEach { it.unregister(cb) }
        }

        override fun getCurrentValue(eventType: Int): Int =
            synchronized(this@DeviceEventService) { lastValue[eventType] ?: -1 }
    }

    // Example source: a system broadcast. Vendor events come from a vendor AIDL HAL callback instead.
    private val batteryReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            val level = intent.getIntExtra(BatteryManager.EXTRA_LEVEL, -1)
            val scale = intent.getIntExtra(BatteryManager.EXTRA_SCALE, 100)
            if (level >= 0 && scale > 0) publish(IDeviceEventService.EVENT_BATTERY, level * 100 / scale)
            publish(IDeviceEventService.EVENT_POWER_SOURCE, intent.getIntExtra(BatteryManager.EXTRA_PLUGGED, 0))
        }
    }

    // beginBroadcast() must not be nested or run on 2 threads at once for the same list
    @Synchronized
    private fun publish(eventType: Int, value: Int) {
        if (lastValue.put(eventType, value) == value) return   // push only on change
        val list = lists[eventType] ?: return
        val n = list.beginBroadcast()
        try {
            for (i in 0 until n) {
                try {
                    list.getBroadcastItem(i).onEvent(eventType, value, null)
                } catch (e: RemoteException) {
                    // client died during the broadcast; the list drops it by itself
                }
            }
        } finally {
            list.finishBroadcast()
        }
    }

    override fun onCreate() {
        super.onCreate()
        // a protected system broadcast: no RECEIVER_EXPORTED/NOT_EXPORTED flag needed
        registerReceiver(batteryReceiver, IntentFilter(Intent.ACTION_BATTERY_CHANGED))
    }

    override fun onBind(intent: Intent): IBinder = binder

    override fun onDestroy() {
        unregisterReceiver(batteryReceiver)
        lists.values.forEach { it.kill() }
        super.onDestroy()
    }
}
```

+ **Dead clients**: each list calls `linkToDeath()` and drops a callback when its process dies.
  This doesn't stop the `RemoteException` (`DeadObjectException`) for a client that dies mid-broadcast,
  so every call still has its own `try`/`catch`. One bad client must not stop the others.
+ **Unregister everywhere**: `unregisterCallback(cb)` removes the callback from all lists.
  Add `unregisterCallback(eventType, cb)` if clients need to drop single event types.
+ **Rate**: push only on change, and throttle noisy sources (sensor values, ADC) with a threshold or a minimum interval.
  `oneway` calls queue up in the client's async buffer.

Protect the service with a permission in the manifest. Whether that is a `signature` permission
or a caller allowlist depends on who signs the customer app ([../Signing/signature_permission.md](../Signing/signature_permission.md)):

```xml
<permission
    android:name="com.example.permission.DEVICE_EVENTS"
    android:protectionLevel="signature" />

<application>
    <service
        android:name=".DeviceEventService"
        android:exported="true"
        android:permission="com.example.permission.DEVICE_EVENTS">
        <intent-filter>
            <action android:name="com.example.action.DEVICE_EVENTS" />
        </intent-filter>
    </service>
</application>
```

For per-event checks (e.g. only some apps may receive `EVENT_GPIO`), check `Binder.getCallingUid()` inside `registerCallback()`.

## 5. Client

The client keeps **one** Stub object and uses it for all event types and for unregister.
`onEvent()` runs on a binder thread, so hop to the main thread before touching views.
Binding is covered in [AIDL_app_bound_svc.md](AIDL_app_bound_svc.md).
Since Android 11, the client also needs a `<queries>` entry for the service's package or action to see it.

```kotlin
private val mainHandler = Handler(Looper.getMainLooper())

private val callback = object : IDeviceEventCallback.Stub() {
    override fun onEvent(eventType: Int, value: Int, detail: String?) {
        mainHandler.post {
            when (eventType) {
                IDeviceEventService.EVENT_BATTERY -> batteryView.text = "$value %"
                IDeviceEventService.EVENT_GPIO -> doorView.text = if (value != 0) "open" else "closed"
            }
        }
    }
}

// in onServiceConnected():
service.registerCallback(IDeviceEventService.EVENT_BATTERY, callback)
service.registerCallback(IDeviceEventService.EVENT_GPIO, callback)

// in onStop(), before unbindService():
service.unregisterCallback(callback)
```

## 6. Event catalog

Common event types for an RK3566 Android 14 device, with the source the service watches
and the public SDK API a client could use instead:

| Event | Source in the service | Public SDK alternative |
| --- | --- | --- |
| `EVENT_POWER_SOURCE` / `EVENT_CHARGING_STATE` | `ACTION_BATTERY_CHANGED` (`EXTRA_PLUGGED`, `EXTRA_STATUS`) | Same broadcast, `ACTION_POWER_CONNECTED`/`DISCONNECTED` ([../HW/battery_status_flow.md](../HW/battery_status_flow.md)) |
| `EVENT_BATTERY` | `ACTION_BATTERY_CHANGED` (`EXTRA_LEVEL`) | Same broadcast, `BatteryManager` |
| `EVENT_AMBIENT_LIGHT` | `SensorManager`, `Sensor.TYPE_LIGHT`, with a threshold | `SensorManager` |
| `EVENT_THERMAL_STATE` | `PowerManager.addThermalStatusListener()`, vendor thermal HAL | `PowerManager.addThermalStatusListener()` (API 29) |
| `EVENT_SCREEN_STATE` / `EVENT_DISPLAY_STATE` | `ACTION_SCREEN_ON`/`OFF`, `DisplayManager.DisplayListener` (HDMI/eDP added or removed) | Same (screen broadcasts only with a runtime receiver) |
| `EVENT_NETWORK_STATE` | `ConnectivityManager.NetworkCallback` (Ethernet, Wi-Fi, cellular) | `ConnectivityManager.NetworkCallback` |
| `EVENT_GPIO` / `EVENT_KEY_EVENT` | Vendor AIDL HAL (libgpiod, input events) | None for GPIO; key events reach only the focused window ([../HW/input_key_flow.md](../HW/input_key_flow.md)) |
| `EVENT_USB_DEVICE` | `UsbManager` attach/detach broadcasts | `UsbManager`, `ACTION_USB_DEVICE_ATTACHED`/`DETACHED` |
| `EVENT_SERIAL_PORT` | Vendor service/HAL that owns the UART (RS-232/RS-485) | None |
| `EVENT_AUDIO_ROUTE` | `AudioManager.registerAudioDeviceCallback()` | Same |
| `EVENT_STORAGE_STATE` | `StorageManager` volume callbacks, `ACTION_MEDIA_MOUNTED`/`UNMOUNTED` | `StorageManager.StorageVolumeCallback` (API 30) |
| `EVENT_TIME_SYNC` | `ACTION_TIME_CHANGED`, `ACTION_TIMEZONE_CHANGED` | Same broadcasts ([../AOSP_cfg/time_detection.md](../AOSP_cfg/time_detection.md)) |

Rule of thumb: add an `EVENT_*` when the state changes asynchronously and apps need pushed updates.
Static or on-demand values (hardware revision, MAC address, current temperature) get a getter only.

## 7. Android 14 / RK3566 checklist

+ **`privapp-permissions`**: every privileged permission the service requests must be in the allowlist on the app's partition.
  With `ro.control_privapp_permissions=enforce` (the default), a missing entry stops the device from booting
  ([../App/app_permissions.md](../App/app_permissions.md)).
+ **SELinux**: the service runs in `priv_app` (or `platform_app` if platform-signed).
  Reach hardware through a vendor AIDL HAL with `hal_client_domain`, not by opening device nodes from the app.
  Customer apps bind to the exported service; they don't look it up in `ServiceManager`, and they get no extra SELinux rules.
+ **Process lifetime**: the service lives while clients are bound.
  If it must watch sources with no client bound (e.g. to keep `lastValue` current), start it at boot
  ([../App/boot_completed_receiver.md](../App/boot_completed_receiver.md)) or make the app `persistent`.
+ **Receivers**: apps targeting Android 14 must pass `RECEIVER_EXPORTED` or `RECEIVER_NOT_EXPORTED` to `registerReceiver()`,
  except for receivers that only get protected system broadcasts such as `ACTION_BATTERY_CHANGED`.

## Related notes

+ [AIDL_callback.md](AIDL_callback.md): callback basics, `RemoteCallbackList`, NDK backend
+ [AIDL_callback_naming.md](AIDL_callback_naming.md): naming `registerCallback` vs `registerListener`
+ [AIDL_app_bound_svc.md](AIDL_app_bound_svc.md): bound service and client
+ [AIDL_app_3rdParty_access.md](AIDL_app_3rdParty_access.md): exposing vendor features to 3rd-party apps
+ [AIDL_call_flow.md](AIDL_call_flow.md): one call in detail, binder buffer limits
+ [../Signing/signature_permission.md](../Signing/signature_permission.md): restricting who can bind
+ [../App/app_permissions.md](../App/app_permissions.md): protection levels, `privapp-permissions`
+ [../HW/battery_status_flow.md](../HW/battery_status_flow.md): where battery events come from

## Reference

+ [Android Interface Definition Language (AIDL)](https://developer.android.com/develop/background-work/services/aidl)
+ [RemoteCallbackList](https://developer.android.com/reference/android/os/RemoteCallbackList)
+ [Privileged permission allowlisting](https://source.android.com/docs/core/permissions/perms-allowlist)
+ [Behavior changes: apps targeting Android 14](https://developer.android.com/about/versions/14/behavior-changes-14)
+ [Package visibility](https://developer.android.com/training/package-visibility)
