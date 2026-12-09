# USB Type-C vs Type-A ports on RK3566, and Type-C problems that break adb

On an RK3566 board running Android 14, adb over USB works only on the port that is wired to the SoC's **OTG (dual-role) controller**, and only while that port is in **device role**.
That port is usually the Type-C receptacle, so Type-C details (CC pins, VBUS, cable type) decide whether the PC sees the board at all.

PC-side checks (Device Manager, `lsusb`, one PC port works and another doesn't, storage device instead of adb) are in [adb_usb_detection.md](adb_usb_detection.md).
Host, device, and dual-role ports in general: [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md).

## 1. Type-A vs Type-C ports on a typical RK3566 board

RK3566 has one OTG controller (DWC3, `fcc00000.usb`) and several host-only controllers (a USB 3 xHCI host and USB 2 EHCI/OHCI hosts).
On RK3566 the OTG port is USB 2.0 only (RK3568 adds a USB 3 lane to it); check the datasheet for your SoC.

| Aspect | Type-A receptacle | Type-C receptacle |
| --- | --- | --- |
| Usual role | Host only (xHCI or EHCI/OHCI port) | Depends on the board: OTG port, host-only port, or power input only |
| adb, MTP, flashing | No: a host port can't be a USB device. Exception: some boards (TV boxes) wire the OTG port to a Type-A receptacle and flash over an A-to-A cable | Yes, if it is the OTG port and in device role |
| Role detection | None | CC pins: fixed 5.1 kΩ Rd resistors (always device/sink), or a Type-C controller (TCPC, e.g. FUSB302) for dual role |
| VBUS | Board supplies 5 V through a switched regulator (e.g. `vcc5v0_host`) | Input (the board may be powered from this port), and/or 5 V output in host role (`vcc5v0_otg`) |
| Plug orientation | One way | Reversible. USB 2.0 D+/D− are on both rows, so USB 2.0 data doesn't depend on orientation; the CC pins report it |
| Device tree | Host controller nodes `status = "okay"`, VBUS regulator | `dr_mode`, `extcon` or `usb-role-switch`, `vbus-supply`, a TCPC node if present |

The OTG device tree nodes and the `otg_mode` sysfs attribute are in [../../Comm/USB_OTG.md §3.3](../../Comm/USB_OTG.md#33-rk3566-with-the-rockchip-bsp-kernel).
The TCPC/TCPM driver and its device tree are in [../../Linux/Kernel/typec_pd_driver.md](../../Linux/Kernel/typec_pd_driver.md).

## 2. Type-C problems that break adb

| Problem | Symptom | Cause |
| --- | --- | --- |
| Port in host role | PC sees nothing; a flash drive on the same port works | `dr_mode = "host"`, `otg_mode` set to `host`, or role detection (extcon, TCPC) reports host |
| Charge-only cable | Board charges, PC sees nothing in either orientation | Cable has no D+/D− wires |
| Works with A-to-C, fails with C-to-C | PC sees the board only through an A-to-C cable | Missing CC pull-downs: a USB-C host turns on VBUS only after it sees Rd on CC |
| Works in one orientation only | Flipping the plug changes the result | D+/D− wired to only one row of the board's receptacle, Rd on only one CC pin, a damaged receptacle or cable, or (on boards with USB 3 on Type-C) a missing orientation mux |
| VBUS conflict or brownout | Board reboots on plug-in, PC reports a USB overcurrent, link drops and re-enumerates | Board drives VBUS while the PC also does, or the board draws more than the PC port supplies |
| Gadget or adbd not set up | Port is in device role and enumerates, but `adb devices` stays empty | USB debugging off, no `init` trigger for the requested function, adbd not running, SELinux denials |
| Flashing not detected | RKDevTool shows "No Devices Found" | Wrong port, cable, key timing, or missing Rockchip USB driver on Windows |

### 2.1 Port in the wrong role

The board acts as a USB host, so the PC (also a host) sees nothing.
Causes: `dr_mode` in the device tree is `"host"`, something wrote `host` to the PHY's `otg_mode` (an `init` `.rc` file or a BSP Settings toggle), or the detection logic reports host.
With `dr_mode = "otg"` and no TCPC, the role follows the PHY's ID/VBUS detection; a port stuck in host role after an OTG adapter was removed is a detection or driver problem.
Fixes: [../../Comm/USB_OTG.md §3.3](../../Comm/USB_OTG.md#33-rk3566-with-the-rockchip-bsp-kernel) and [../AOSP_cfg/usb_default_mode.md §3.3](../AOSP_cfg/usb_default_mode.md#33-the-port-must-be-in-device-role).

### 2.2 Cable and CC resistors

+ A **USB-C host** (a PC's Type-C port, a C-to-C cable) supplies VBUS only after it detects a sink, that is, an Rd (5.1 kΩ) pull-down on CC.
  Without Rd the PC never turns on VBUS, the board's VBUS detection never sees a connection, and nothing enumerates.
+ An **A-to-C cable** has the Rp pull-up (56 kΩ) inside the cable and VBUS is always on, so it works even on a board with missing CC resistors.
  "Works with A-to-C, fails with C-to-C" points at the board's CC resistors.
+ Each CC pin needs **its own** 5.1 kΩ resistor. A single resistor shared by CC1 and CC2 makes some e-marked cables and chargers misdetect the port (the Raspberry Pi 4 rev 1.1 problem).
+ Use a cable that you know carries data (one you have used for adb or file transfer with another device).

### 2.3 VBUS and power

+ If the board is powered from the same Type-C port and also turns on its own VBUS output in host role, two 5 V supplies drive the same line.
  The hardware needs a load switch or isolation between the VBUS input and `vcc5v0_otg`, and the device tree must turn the output on only in host role (`vbus-supply`).
+ A board powered only from a PC port (500 mA for USB 2.0, 900 mA for USB 3.x, more only with Type-C current advertisement) can brown out and reboot when the CPU or Wi-Fi loads it.
  Power the board from its own supply and use the PC port for data only, if the board allows it.

### 2.4 Gadget configuration and adbd

The port is in device role and the PC enumerates something, but adb doesn't appear.
Android brings up the USB gadget through configfs from the board's `init.*.usb.rc`, driven by `sys.usb.config`; `sys.usb.state` follows when the matching trigger ran.

+ USB debugging must be on. The USB preference in the notification ("No data transfer", "File transfer", ...) doesn't remove adb.
+ `sys.usb.state` must equal `sys.usb.config` and contain `adb`. If it doesn't, the `.rc` file has no trigger for that function combination: [../AOSP_cfg/usb_default_mode.md §3.2](../AOSP_cfg/usb_default_mode.md#32-the-init-usb-rules).
+ SELinux denials for `adbd` or the USB `init` rules show as `avc: denied` in the kernel log.
+ The first connection to a new PC shows **Allow USB debugging?**; until it is accepted, `adb devices` lists the board as `unauthorized`. Headless board: [adb_intro.md §2.2](adb_intro.md#22-unauthorized-on-a-board-without-a-screen).

### 2.5 Flashing in Loader or Maskrom mode

+ **Loader mode**: the board runs the Rockchip bootloader's USB download mode. Enter it with `adb reboot loader`, or hold the Recovery (often Volume+) key while powering on with the USB cable connected.
+ **Maskrom mode**: the boot ROM's USB download mode. It starts when no valid bootloader is found, or when the Maskrom key is held (on some boards: the eMMC clock is shorted to ground) at power-on.
+ Both use the OTG port and run before Linux, so the kernel device tree (`dr_mode`) doesn't matter. The cable and CC problems of §2.2 still do.
+ On Windows, RKDevTool needs the Rockchip USB driver (DriverAssistant). It reports "Found One LOADER Device" or "Found One MASKROM Device".

## 3. Using a Type-C to Type-A cable

A Type-C to Type-A cable is the usual adb and flashing cable when the PC has Type-A ports. Which end goes where matters:

| Board end | PC end | Result |
| --- | --- | --- |
| Type-C plug in the board's OTG Type-C port | Type-A plug in a PC Type-A port | Normal setup: the PC is the host, the board is the device. adb, MTP, and flashing work |
| Type-A plug in a board Type-A port | Type-C plug in a PC Type-C port | No adb: both sides are hosts. The board's Type-A ports are host ports (§1), and PC Type-C ports are almost always host-only too |

+ **Data lines**: these cables carry USB 2.0 D+/D− and VBUS. USB 3 versions (blue tongue in the Type-A plug) add SuperSpeed pairs.
  The RK3566 OTG port is USB 2.0, so a USB 2.0 cable is enough for adb. A charge-only cable has no D+/D− and never works.
+ **Orientation**: the cable's Rp and VBUS don't depend on how the Type-C plug is turned, and USB 2.0 D+/D− exist on both rows of the receptacle.
  If one orientation fails, the board connects D+/D− on only one row, or a receptacle pin or the cable is damaged. Flip the plug to confirm, then try another cable.
+ **PC port**: PC Type-A ports and hubs can suspend ports (USB selective suspend) or have worn contacts. Try another port directly on the PC: [adb_usb_detection.md §1](adb_usb_detection.md#1-works-on-one-pc-port-but-not-another).

### 3.1 How the link comes up (PC on Type-A, board on Type-C)

A PC Type-A port is always the host: it supplies VBUS, resets the bus, and polls the device.
The board's OTG port has to switch to device role before the PC can enumerate it:

```text
PC (host, Type-A)                  cable                     RK3566 OTG port (Type-C)
-----------------                  -----                     ------------------------
VBUS 5 V always on    ---- VBUS, Rp on CC ---->  1. PHY detects VBUS (a TCPC, if any, sees Rp: attached as sink)
                                                 2. role switch: DWC3 in device role
                                                 3. configfs gadget bound to the UDC
bus reset, descriptors <------ D+ / D- ------->  4. enumeration, UDC state "configured"
adb server            <---- adb interface ---->  5. adbd answers (FunctionFS)
```

| Stage | What happens | Check on the board | If it fails |
| --- | --- | --- | --- |
| 1. VBUS | The USB 2 PHY sees VBUS from the PC. With a TCPC, it also sees the cable's Rp on one CC pin, reports "attached as sink", and knows the plug orientation. Without a TCPC, CC is not used | Kernel log on plug-in; `/sys/class/typec/port0-partner` exists (TCPC only) | §2.2, §2.3 |
| 2. Role | VBUS present and ID not grounded (or the TCPC's sink attach) makes extcon or the role switch put DWC3 in device role | `otg_mode`, `/sys/class/usb_role/*/role`, or `/sys/class/typec/port0/data_role` | §2.1 |
| 3. Gadget | Android's `init` USB rules build the configfs gadget with the functions in `sys.usb.config` (e.g. `mtp,adb`) and bind it to the UDC | `ls /sys/class/udc`, `getprop sys.usb.state` | §2.4 |
| 4. Enumeration | The PC resets the bus and reads the descriptors. The UDC state goes to `configured` | `cat /sys/class/udc/*/state`; on the PC: `dmesg`, Device Manager | §2.2, [adb_usb_detection.md](adb_usb_detection.md) |
| 5. adb | adbd talks to the adb server on the PC. Needs USB debugging on and the PC's key accepted | `adb devices` on the PC | §2.4 |

## 4. Troubleshooting order

1. **Cable and PC port** (2 min).
   Check which end goes where (§3). Use a known data cable and try both orientations. Try an A-to-C cable if a C-to-C cable fails (§2.2).
   Plug into a rear motherboard port, without a hub.
   Check whether the PC sees any new USB device: [adb_usb_detection.md §1.2](adb_usb_detection.md#12-what-to-try).
2. **USB debugging** (1 min).
   **Settings → About tablet → Build number** (tap 7 times) enables Developer options; then **Settings → System → Developer options → USB debugging**.
   Accept the **Allow USB debugging?** prompt when you plug in.
3. **Board-side log while plugging in** (3 min).
   Use the serial console ([uart_console.md](uart_console.md)) or adb over the network ([adb_intro.md §2.3](adb_intro.md#23-over-the-network)); both commands need root (`adb root` on a userdebug build, or the console):

   ```shell
   dmesg -w | grep -iE 'dwc3|udc|usb|extcon|vbus|fusb302|tcpm|avc'   # plug and unplug the cable
   cat /sys/devices/platform/fe8a0000.usb2-phy/otg_mode   # Rockchip BSP kernel: otg | host | peripheral
   cat /sys/class/typec/port0/data_role                   # only with a Type-C controller: [host] device
   cat /sys/class/udc/*/state                              # configured = the PC enumerated the gadget
   getprop sys.usb.config
   getprop sys.usb.state
   ```

4. **Read the result.**

   | What you see | Meaning | Next step |
   | --- | --- | --- |
   | No kernel message on plug-in | The board sees no VBUS: cable, CC resistors, or a power-only port | §2.2, step 5 |
   | Host-side messages (`xhci-hcd`, `new USB bus registered`), `otg_mode` or `data_role` = host | Port in host role | §2.1 |
   | UDC `state` = `configured`, `sys.usb.state` without `adb` | Gadget up, adb function missing | §2.4 |
   | `sys.usb.state` ≠ `sys.usb.config` | `init` trigger missing for that function | §2.4 |
   | Board reboots or the link resets on plug-in | VBUS conflict or brownout | §2.3 |

5. **Schematic** (3 min).
   Confirm that the Type-C receptacle's D+/D− go to the RK3566 OTG port (not to a host port or nowhere), that each CC pin has its own 5.1 kΩ pull-down or goes to a TCPC, and that VBUS reaches the OTG VBUS detection input.

## Related notes

+ [adb_usb_detection.md](adb_usb_detection.md): PC-side detection, storage device instead of adb
+ [adb_intro.md](adb_intro.md): install adb, "unauthorized", adb over the network
+ [../AOSP_cfg/usb_default_mode.md](../AOSP_cfg/usb_default_mode.md): default USB mode, `init` USB rules
+ [check_peripherals.md](check_peripherals.md): USB gadget and Type-C state on the board
+ [uart_console.md](uart_console.md): serial console, for debugging without adb
+ [USB_port_speed.md](USB_port_speed.md): USB 2.0 vs 3.0 host controllers
+ [../../Comm/USB_OTG.md](../../Comm/USB_OTG.md): host, device, and dual-role ports; RK3566 `dr_mode` and `otg_mode`
+ [../../Linux/Kernel/typec_pd_driver.md](../../Linux/Kernel/typec_pd_driver.md): Type-C/PD controller drivers (TCPC/TCPM)

## Reference

+ [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
+ [Run apps on a hardware device (USB debugging)](https://developer.android.com/studio/run/device)
+ [USB Type-C connector class (kernel docs)](https://docs.kernel.org/driver-api/usb/typec.html)
+ [USB dual-role device tree binding (`dr_mode`)](https://www.kernel.org/doc/Documentation/devicetree/bindings/usb/usb-drd.yaml)
+ [USB-IF documents: Type-C specification](https://www.usb.org/documents)
