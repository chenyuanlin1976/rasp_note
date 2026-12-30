# AIDL: call flow and transaction codes

The diagram shows how one synchronous AIDL call travels from the client, through the Binder driver in the Linux kernel,
to the server, and back.
Sections 3 and 4 show the generated code behind it, and why the order of methods in an `.aidl` file can matter.

## 1. Diagram

```text
+-------------------------------------------------------------------+
| CLIENT PROCESS (user space)                                       |
|                                                                   |
|  [ Client code ]                                                  |
|        |  calls IFoo.method(args)                                 |
|        v                                                          |
|  [ IFoo.Stub.Proxy ]   (generated, implements IFoo)               |
|        |  1. marshal args into a Parcel, call transact()          |
|        v                                                          |
|  [ BinderProxy -> JNI -> libbinder ]  (C++: libbinder(_ndk))      |
+--------|----------------------------------------------------------+
         |  2. ioctl(BINDER_WRITE_READ) on /dev/binder
         v
+-------------------------------------------------------------------+
| LINUX KERNEL: Binder driver                                       |
|                                                                   |
|  3. find target process/node, copy the Parcel ONCE from the       |
|     client into a buffer that is mmap'd into the server process,  |
|     wake an idle server binder thread                             |
+--------|----------------------------------------------------------+
         |  4. the waiting server thread returns from its ioctl()
         v
+-------------------------------------------------------------------+
| SERVER PROCESS (user space)                                       |
|                                                                   |
|  [ binder thread pool thread (libbinder) ]                        |
|        v                                                          |
|  [ IFoo.Stub.onTransact() ]  5. unmarshal Parcel                  |
|        v                                                          |
|  [ Your implementation ]     6. run logic, write reply Parcel     |
+--------|----------------------------------------------------------+
         |  ioctl() with BC_REPLY
         v
+-------------------------------------------------------------------+
| LINUX KERNEL: Binder driver                                       |
|  7. copy the reply into the client's buffer, wake the client      |
+--------|----------------------------------------------------------+
         v
+-------------------------------------------------------------------+
| CLIENT PROCESS                                                    |
|  8. Proxy unmarshals the reply (or throws RemoteException)        |
|     and returns the value to the caller                           |
+-------------------------------------------------------------------+
```

## 2. Step by step

1. **Proxy**: the client calls a method on the interface object it got from `Stub.asInterface()`.
   For a remote binder, this object is the generated `Stub.Proxy`.
   It writes the interface token and the arguments into a `Parcel` and calls `transact()`.
2. **Into the kernel**: Java goes through `android.os.BinderProxy` → JNI → `libbinder`.
   C++ goes through `libbinder` or `libbinder_ndk` directly.
   The library calls `ioctl(BINDER_WRITE_READ)` on `/dev/binder`.
   The calling thread **blocks** until the reply arrives (unless the method is `oneway`).
3. **Kernel routing**: the Binder driver finds the target node, then copies the data **one time**
   from the client's memory into a buffer that is already `mmap`'d into the server's address space.
   That's why Binder is called a *single-copy* IPC. Then the driver wakes an idle server thread.
4. **Server thread pool**: the thread pool lives in the **server's user space**.
   Its threads wait in `ioctl()`, and one of them returns with the transaction.
5. **Stub dispatch**: `Stub.onTransact()` checks the interface token, unmarshals the arguments, and calls your method.
6. **Execution and reply**: your method runs.
   For a synchronous call, the return value (or exception) goes into a reply `Parcel`, which is sent back with `ioctl()`.
   A `oneway` call has no reply, so the client doesn't wait.
7. **Reply routing**: the driver copies the reply to the client and wakes the blocked client thread.
8. **Return**: the Proxy unmarshals the reply. It returns the value or throws the exception.
   If the server process has died, the client gets a `DeadObjectException` (`RemoteException`).

## 3. What the compiler generates

For the Java backend, `aidl` turns one `.aidl` file into one **Java** file (Kotlin code uses the same classes):

```java
// ICalculator.aidl
package com.example.ipc;

interface ICalculator {
    int add(int a, int b);
    int multiply(int a, int b);
}
```

| Generated part | Side | Role |
| --- | --- | --- |
| `interface ICalculator extends IInterface` | Both | The method declarations |
| `abstract static class Stub extends Binder implements ICalculator` | Server | `onTransact()` dispatches an incoming call to your implementation |
| `static class Stub.Proxy implements ICalculator` | Client | Each method marshals its arguments and calls `transact()` |
| `static final int TRANSACTION_*` | Both | One integer per method (section 4) |

The code below is simplified. The real output differs between `aidl` versions.

```java
// Inside Stub
static final int TRANSACTION_add      = IBinder.FIRST_CALL_TRANSACTION + 0;
static final int TRANSACTION_multiply = IBinder.FIRST_CALL_TRANSACTION + 1;

public static ICalculator asInterface(IBinder obj) {
    if (obj == null) return null;
    IInterface local = obj.queryLocalInterface(DESCRIPTOR);
    if (local instanceof ICalculator) return (ICalculator) local;   // same process: direct call
    return new Proxy(obj);                                          // other process: obj is a BinderProxy
}

@Override
public boolean onTransact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    if (code >= IBinder.FIRST_CALL_TRANSACTION && code <= IBinder.LAST_CALL_TRANSACTION) {
        data.enforceInterface(DESCRIPTOR);
    }
    switch (code) {
        case TRANSACTION_add: {
            int a = data.readInt();
            int b = data.readInt();
            int result = this.add(a, b);
            reply.writeNoException();
            reply.writeInt(result);
            return true;
        }
        // case TRANSACTION_multiply: same pattern
        default:
            return super.onTransact(code, data, reply, flags);
    }
}
```

```java
// Inside Stub.Proxy
@Override
public int add(int a, int b) throws RemoteException {
    Parcel data = Parcel.obtain();
    Parcel reply = Parcel.obtain();
    try {
        data.writeInterfaceToken(DESCRIPTOR);
        data.writeInt(a);
        data.writeInt(b);
        mRemote.transact(Stub.TRANSACTION_add, data, reply, 0);   // blocks; oneway uses FLAG_ONEWAY
        reply.readException();                                    // rethrows the server's exception
        return reply.readInt();
    } finally {
        reply.recycle();
        data.recycle();
    }
}
```

+ **Direction tags** decide what is copied: `in` values go only into `data`, `out` values come back only in `reply`,
  and `inout` values travel both ways. Use the narrowest tag to keep the parcels small.
+ **Exceptions**: if your method throws, `android.os.Binder` (the caller of `onTransact()`) writes the exception into `reply`.
  Only a fixed set of types crosses the process boundary, such as `SecurityException`, `IllegalArgumentException`,
  `IllegalStateException`, `NullPointerException`, `UnsupportedOperationException`, and `ServiceSpecificException`.

## 4. Transaction codes and method order

A method reference can't cross a process boundary, so the Proxy sends an integer, the **transaction code**.
The Binder driver passes the code through unchanged. It routes by the target **handle**, and only the `Stub` interprets the code.

By default, codes follow the **declaration order** in the `.aidl` file:
the first method gets `FIRST_CALL_TRANSACTION` (1) + 0, the second + 1, and so on.
Method names and signatures are not sent.

### 4.1 Does the order of methods matter?

| Situation | Does order matter? | Why |
| --- | --- | --- |
| Both sides are built from the same `.aidl` | No | Proxy and Stub get the same constants |
| Client and server have different copies or versions | **Yes** | The same code can mean a different method on each side |
| Calling methods at runtime | Not related | Call order (e.g. `init()` before `start()`) is a rule of your service, not of AIDL |

What happens when the copies differ:

| Change in one copy | Result |
| --- | --- |
| Methods reordered, or one removed from the middle | The server runs the **wrong method**. If the signatures match (`add` / `multiply`), nothing reports an error |
| Parameter types or order changed | The server reads the wrong values from the `Parcel` |
| New method added at the end, server still old | Existing methods work. The new code is unknown to the server: `onTransact()` returns `false`, and an unversioned Java client may just see a default value (`0`, `null`) |
| Method renamed only | Still works, because the code is the same |
| Package or interface name changed | `enforceInterface()` fails with a `SecurityException`, because the descriptor differs |

### 4.2 Rules

+ Keep one source of truth: share the `.aidl` file through a common module, or ship it as a versioned SDK.
+ If the two sides can be updated separately (two APKs), **only append** methods at the end.
  Don't reorder, remove, or change existing ones. For removal, see [../HAL/remove_unused_method.md](../HAL/remove_unused_method.md).
+ Codes can be fixed by hand (`int add(int a, int b) = 0;`). The number is the offset from `FIRST_CALL_TRANSACTION`,
  and either all methods in the interface have one or none do.
+ For HALs and other separately updated platform modules, use **stable AIDL**: the build rejects incompatible changes.
+ A hand-written `Parcelable` has its own order rule: `writeToParcel()` and the reading constructor must handle
  the fields in the same order. `@Parcelize` does this for you, see [marshalling.md](marshalling.md).

### 4.3 Reserved codes and debugging

User methods use the range `FIRST_CALL_TRANSACTION` (`0x00000001`) to `LAST_CALL_TRANSACTION` (`0x00ffffff`).
`IBinder` defines its own codes above that range, for example `INTERFACE_TRANSACTION` (asks for the interface descriptor),
`DUMP_TRANSACTION` (used by `dumpsys`), and `PING_TRANSACTION`.

`service call` sends a raw transaction by code to a service registered in `servicemanager`:

```shell
adb shell service list                              # name: [interface descriptor]
adb shell service call <service_name> 1 i32 2 i32 3 # code 1 = first method, with two int arguments
```

This runs the real method, and the codes of system services change between Android versions, so check the code first.

## 5. Limits worth knowing

+ **Transaction buffer**: each process has about **1 MB** of Binder buffer, shared by all transactions in flight.
  A call that is too large fails with `TransactionTooLargeException` (Java) or `FAILED_TRANSACTION`.
  Send big data as a `ParcelFileDescriptor`, shared memory (`SharedMemory`/ashmem), or in chunks.
+ **`oneway` calls** use the server's async buffer, which is half of that space.
  Calls to the same binder object are queued and delivered one at a time.
  A flood of `oneway` calls can fill the buffer.
+ **Thread pool**: if all of the server's binder threads are busy (for example, blocked in long calls),
  new calls wait. The default limit for Java processes is 15 extra threads plus the main thread when it joins.
+ **Death notification**: a client that keeps a remote binder should call `linkToDeath()` (`AIBinder_linkToDeath()` in NDK)
  to find out when the server process dies.

## Related notes

+ [AIDL_intro.md](AIDL_intro.md)
+ [Binder_intro.md](Binder_intro.md): the driver, contexts, and libraries
+ [marshalling.md](marshalling.md): `Parcel` and `Parcelable`
+ [../HAL/remove_unused_method.md](../HAL/remove_unused_method.md): removing a method from an AIDL interface

## Reference

+ [Android Interface Definition Language (AIDL)](https://developer.android.com/develop/background-work/services/aidl)
+ [Stable AIDL (AOSP)](https://source.android.com/docs/core/architecture/aidl/stable-aidl)
+ [`android.os.IBinder`](https://developer.android.com/reference/android/os/IBinder)
+ [Binder overview (AOSP)](https://source.android.com/docs/core/architecture/hidl/binder-ipc)
