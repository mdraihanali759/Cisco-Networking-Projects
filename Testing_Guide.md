# Testing and Troubleshooting Guide

## 1. Verify PC settings
Each PC needs a unique IP address, the correct subnet mask, and its router LAN address as the default gateway.

## 2. Verify router interfaces
On every router:
```text
enable
show ip interface brief
```
All used interfaces should be `up/up`. If an interface is administratively down:
```text
configure terminal
interface <interface-name>
no shutdown
```

## 3. Verify WAN neighbors
Ping the directly connected /30 neighbor from each router. For example:
- R1 -> 172.16.8.130
- R2 -> 172.16.8.129, 172.16.8.134, 172.16.8.142, 172.16.8.146
- R3 -> 172.16.8.133, 172.16.8.138, 172.16.8.150, 172.16.8.154

## 4. Verify routing table
```text
show ip route
```
Check that each remote LAN has a route and that next-hop addresses are reachable. Static routes must be configured in both directions (or use a valid default route at branch routers).

## 5. Test in stages
1. PC to its default gateway.
2. Router to directly connected WAN neighbor.
3. Router to a remote LAN gateway.
4. PC to a PC in another LAN.

## 6. Common causes of failed ping
- Incorrect PC IP address, mask, or default gateway.
- Wrong /30 endpoint address or subnet mask.
- WAN interface mapped to the wrong physical port.
- Interface shutdown or serial encapsulation mismatch.
- Missing route or missing return route.
- Serial DCE side has no clock rate (when required).

## 7. Useful commands
```text
show ip interface brief
show interfaces
show controllers serial <slot/port>
show ip route
show running-config
ping <destination-ip>
traceroute <destination-ip>
```

Do not report the lab as fully verified until the failed ICMP test from the original screenshot has been repeated successfully.
