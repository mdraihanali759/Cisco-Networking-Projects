# Multi-Router Network Design – Cisco Packet Tracer

## Project overview
This lab models a multi-site IPv4 network using Cisco routers, access switches and end devices in Cisco Packet Tracer. Seven LANs are interconnected through point-to-point WAN links.

> **Documentation note:** This package was prepared from the topology screenshot. WAN interface names are not readable in the screenshot, so the configuration file uses clear interface placeholders. Confirm the actual ports in Packet Tracer before pasting commands. The screenshot also shows one failed ICMP PDU; successful end-to-end connectivity has therefore not been assumed.

## Topology and technologies
- Cisco Packet Tracer
- Seven LAN segments and seven router-to-router point-to-point links
- IPv4 addressing and VLSM
- /30 WAN subnets
- Static routing (proposed configuration)
- ICMP connectivity testing and troubleshooting

## LAN addressing plan

| Router | LAN interface | LAN network | Default gateway | Example PCs |
|---|---|---|---|---|
| R1 | G0/0 | 172.16.0.0/22 | 172.16.0.1 | 172.16.0.2, 172.16.0.3 |
| R5 | G0/0 | 172.16.4.0/23 | 172.16.4.1 | 172.16.4.2, 172.16.4.3 |
| R6 | G0/0 | 172.16.6.0/24 | 172.16.6.1 | 172.16.6.2, 172.16.6.3 |
| R4 | G0/0 | 172.16.7.0/24 | 172.16.7.1 | 172.16.7.2, 172.16.7.3 |
| R7 | G0/0 | 172.16.8.0/25 | 172.16.8.1 | 172.16.8.2, 172.16.8.3 |
| R8 | G0/0 | 172.16.9.0/24 | 172.16.9.1 | 172.16.9.2, 172.16.9.3 |

## WAN addressing plan

| Link | Point-to-point network | Endpoint A | Endpoint B |
|---|---|---|---|
| R1–R2 | 172.16.8.128/30 | R1: 172.16.8.129 | R2: 172.16.8.130 |
| R2–R3 | 172.16.8.132/30 | R2: 172.16.8.133 | R3: 172.16.8.134 |
| R3–R4 | 172.16.8.136/30 | R3: 172.16.8.137 | R4: 172.16.8.138 |
| R2–R5 | 172.16.8.140/30 | R2: 172.16.8.141 | R5: 172.16.8.142 |
| R2–R6 | 172.16.8.144/30 | R2: 172.16.8.145 | R6: 172.16.8.146 |
| R3–R7 | 172.16.8.148/30 | R3: 172.16.8.149 | R7: 172.16.8.150 |
| R3–R8 | 172.16.8.152/30 | R3: 172.16.8.153 | R8: 172.16.8.154 |

The endpoint assignments above interpret the visible labels as the first usable address on the named side. Verify them against each router's running configuration.

## Configuration approach
1. Configure each router's G0/0 LAN address and bring the interface up.
2. Configure each WAN interface with its /30 address and `no shutdown`.
3. On serial links, set `clock rate 64000` only on the DCE end, if required by the Packet Tracer device.
4. Add the static routes shown in `Router_Configurations.txt`.
5. Configure each PC with the IP address, subnet mask and default gateway from the addressing plan.
6. Save the Packet Tracer file and router configurations.

## Verification
Use:
```text
show ip interface brief
show ip route
show running-config
ping <next-hop-address>
traceroute <destination-ip>
```
Test progressively: local PC to gateway, router to directly connected neighbor, then PC-to-PC across remote LANs.

## Current verification status
The supplied screenshot displays an ICMP test marked **Failed** between Laptop0 and Laptop2. This is a recorded issue, not proof that all links are broken. Re-run tests after verifying interfaces, PC addressing, routes and return routes.

## Repository contents
- `README.md` – project overview and addressing tables
- `Documentation.docx` – detailed lab documentation
- `Router_Configurations.txt` – IOS configuration template and static routes
- `Testing_Guide.md` – step-by-step verification and troubleshooting

## Important
This package is based on the screenshot, not the original `.pkt` file or device running-configs. Replace interface placeholders with the actual WAN port names and verify every route before treating the configuration as final.
