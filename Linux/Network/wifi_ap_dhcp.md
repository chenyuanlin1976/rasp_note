# Wi-Fi access point: DHCP, router vs. bridge mode, and "no internet"

A Wi-Fi access point (AP) either runs its own subnet (router mode) or extends an existing one (bridge mode).
That choice decides whether the AP's DHCP server should be on.
Most "clients connect but have no internet" problems come from getting it wrong, or from the uplink, the routing, or DNS.

## 1. Router mode vs. bridge (AP) mode

| | Router (gateway) mode | Bridge (AP) mode |
| --- | --- | --- |
| Subnet | The AP's own private subnet (e.g. `192.168.50.0/24`), separate from the upstream network | Same subnet and broadcast domain as the upstream router and its wired devices |
| Uplink | WAN port | A LAN port, or the WAN port bridged to the LAN on APs that support it |
| Routing | The AP routes between its subnet and the uplink, usually with NAT (masquerade) | None: the AP forwards frames at layer 2 |
| DHCP server | **On**: the AP leases addresses, gateway (itself), and DNS to its clients | **Off**: the upstream router's DHCP server serves the Wi-Fi clients too |
| Typical use | Standalone hotspot, isolated guest or IoT network, a phone or board as hotspot | Adding Wi-Fi coverage to an existing LAN |

The DHCP server and the routing mode are separate settings on most APs, but they belong together: only the device that owns a subnet should hand out its addresses.
Router mode behind another router means **double NAT**. Browsing works, but port forwarding, inbound connections, and some VPNs or games don't.

IPv6 clients usually configure themselves from router advertisements (SLAAC), so switching DHCPv4 on or off doesn't change their IPv6 setup.

## 2. DHCP on or off

+ **On:** the AP is the only device that assigns addresses on its segment (router mode).
+ **Off:** the AP joins an existing network that already has a DHCP server (bridge mode).

| Mistake | Symptom |
| --- | --- |
| 2 DHCP servers on one segment, e.g. an AP in router mode with its **LAN** port plugged into the main LAN | Clients get addresses, gateways, or DNS servers from whichever server answers first. Connections drop or go nowhere, also for wired devices on the main LAN |
| DHCP off and no other DHCP server | Clients get no address. Many fall back to an IPv4 link-local address (`169.254.x.x`) and reach nothing. Static addresses on every client are the only workaround |
| DHCP on in bridge mode | Same as 2 DHCP servers |

The IPv6 link-local address (`fe80::...`) is always present and doesn't indicate a DHCP problem.

## 3. Clients connect but have no internet

Narrow it down by symptom:

| Symptom | Likely cause |
| --- | --- |
| Client has `169.254.x.x` or no IPv4 address | No DHCP server reachable (section 2), or the AP's DHCP server is off or full |
| Client has an address in an unexpected subnet, or a wrong gateway | A second DHCP server (section 5) |
| Gateway answers ping, `8.8.8.8` doesn't | Uplink down, no default route on the AP, NAT or forwarding missing on the AP, or the upstream router or ISP has no connection (PPPoE or VLAN tagging required, outage) |
| `ping 8.8.8.8` works, `ping example.com` fails | DNS: the DNS server handed out by DHCP is unreachable or wrong |
| AP's uplink has no link or no address | Cable, port (WAN vs. LAN), or the upstream device |

## 4. Troubleshoot step by step

Check from a client first, then on the AP itself.

### 4.1 On a client

1. Check the address, mask, and gateway (Linux: `ip -br addr`, `ip route show default`; phones: the Wi-Fi network details).
   Expect an address in the AP's subnet (router mode) or the main LAN's subnet (bridge mode), not `169.254.x.x`.
2. `ping` the gateway, then `8.8.8.8` (or `1.1.1.1`), then a name such as `example.com`. The first one that fails tells you the layer (section 3).
3. Check which DHCP server answered. On Linux with NetworkManager: `nmcli -f DHCP4 device show wlan0` (look for `dhcp_server_identifier`).

### 4.2 On a Linux-based AP (hostapd, NetworkManager hotspot)

```shell
ip -br addr                              # uplink (eth0 / end0) UP with an address; AP interface (wlan0 / br0) up
ip route show default                    # default via <upstream gateway> dev <uplink>
ping -c 3 <upstream gateway>
ping -c 3 8.8.8.8
dig example.com +short                   # or: nslookup example.com

# router mode only: forwarding and NAT
sysctl net.ipv4.ip_forward               # must be 1
sudo nft list ruleset | grep -i masquerade
sudo iptables -t nat -L POSTROUTING -n -v   # if the system uses iptables

# DHCP leases (dnsmasq; the file depends on the distribution and on NetworkManager)
cat /var/lib/misc/dnsmasq.leases
```

+ Bridge mode: the uplink and the AP interface must be ports of the same bridge (`bridge link`), and the AP runs no DHCP server.
+ Router mode: `ip_forward=0` or a missing masquerade rule gives exactly "gateway reachable, internet not".
+ Commands in detail: [network_troubleshoot.md](network_troubleshoot.md), firewall rules: [firewall_intro.md](firewall_intro.md).

### 4.3 On an Android device as hotspot (e.g. RK3566, Android 14)

Android hotspot is always router mode. The tethering module picks a private subnet, runs its own DHCP server (older releases used `dnsmasq`), and sets up NAT to the upstream network (Ethernet, Wi-Fi, or mobile).

```shell
adb shell ip -br addr                    # upstream interface (eth0 / wlan0) and hotspot interface (e.g. wlan1, ap0)
adb shell ip rule                        # Android uses policy routing: one routing table per network
adb shell ip route show table all | grep default
adb shell ping -c 3 8.8.8.8
adb shell dumpsys tethering              # tethering state, upstream network, downstream interfaces
```

+ `ip route` without `table` shows only the main table, which on Android usually has no default route. That is normal.
+ If the device itself has no internet, check the upstream first ([../../Android/Debug/check_peripherals.md](../../Android/Debug/check_peripherals.md)).

## 5. Find a second DHCP server

Capture DHCP traffic on the LAN while a client reconnects. More than one server address in the `OFFER` / `ACK` replies means more than one server:

```shell
sudo tcpdump -i eth0 -n -v 'udp port 67 or udp port 68'
```

Then find that address's MAC in the ARP table (`ip neigh`) or the switch, and turn off its DHCP server or switch it to bridge mode.

## Related notes

+ [network_troubleshoot.md](network_troubleshoot.md): `ip`, `ping`, `dig`, `tcpdump`
+ [wifi_cmds.md](wifi_cmds.md): `nmcli`, `iw`, `wpa_supplicant`, DHCP clients
+ [network_cmds.md](network_cmds.md): `ip`, ARP table, PPPoE
+ [firewall_intro.md](firewall_intro.md): netfilter, nftables, iptables (NAT rules)
+ [../../Android/Debug/check_peripherals.md](../../Android/Debug/check_peripherals.md): Wi-Fi and Ethernet checks on an Android board

## Reference

+ [RFC 2131: DHCP](https://www.rfc-editor.org/rfc/rfc2131)
+ [RFC 3927: IPv4 link-local addresses](https://www.rfc-editor.org/rfc/rfc3927)
+ [hostapd](https://w1.fi/hostapd/)
+ [dnsmasq man page](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
+ [IP sysctl (`ip_forward`) (kernel docs)](https://docs.kernel.org/networking/ip-sysctl.html)
