# Network Administration, Configuration & Deployment

## Project summary
This portfolio section documents practical networking and field-support tasks involving Cisco routers and switches, MikroTik RouterOS, secure remote management, LAN deployment, and CCTV installation.

**Experience areas documented from the project owner's notes:**
- Cisco 1841/1811 router configuration through console access
- VLAN creation and switch-port assignment on Catalyst 2950 and SG300-20
- MikroTik hAP and RB3011 configuration using WinBox/RouterOS
- DHCP, NAT, PPPoE, VLAN and routing configuration/troubleshooting
- SSHv2 and L2TP VPN configuration; Telnet disabled for remote-management security
- LAN cabling, IP addressing, router setup, and CCTV camera installation/configuration

> This README describes the tasks reported by the project owner. Add only configurations, screenshots, and test results that you personally performed and can explain. Do not upload customer passwords, public IPs, VPN secrets, CCTV footage, or other confidential information.

## Skills demonstrated
| Area | Devices / tools | Tasks |
|---|---|---|
| Cisco routing | Cisco 1841 / 1811 | Console access, interface and router configuration |
| Switching | Catalyst 2950, Cisco SG300-20 | VLAN creation, access-port assignment |
| MikroTik | hAP, RB3011, WinBox / RouterOS | DHCP, NAT, PPPoE, VLAN, routing |
| Secure management | SSHv2, L2TP VPN | Secure remote administration, Telnet disabled |
| Field deployment | LAN cabling, IP addressing, CCTV | Physical installation, configuration and connectivity checks |

## Suggested repository structure
```
Network-Administration-and-Deployment/
├── README.md
├── Documentation.md
├── Cisco/
│   ├── router-1841/
│   ├── router-1811/
│   ├── catalyst-2950/
│   └── sg300-20/
├── MikroTik/
│   ├── DHCP/
│   ├── NAT/
│   ├── PPPoE/
│   ├── VLAN/
│   └── Routing/
├── Security/
│   ├── SSHv2/
│   └── L2TP-VPN/
├── LAN-and-CCTV/
│   ├── cabling-and-ip-plan/
│   └── CCTV-installation/
└── Evidence/
    ├── topology/
    ├── configuration-screenshots/
    └── test-results/
```

## What to add for each practical task
1. **Objective:** what you needed to configure or fix.
2. **Topology:** a labelled Packet Tracer / GNS3 diagram or a sanitized real-world diagram.
3. **Device details:** model and software/RouterOS version where known.
4. **Addressing plan:** IP, subnet mask, VLAN ID, gateway and interface mapping. Use private/lab addresses or anonymize customer details.
5. **Configuration:** sanitized command export or step-by-step configuration. Remove usernames, passwords, keys, VPN secrets and public customer addresses.
6. **Verification:** relevant command output and successful/failed test results.
7. **Troubleshooting:** issue, diagnostic steps, root cause and fix.
8. **Outcome:** what worked and what you learned.

## Verification examples
Use commands that match the platform and feature actually configured.

**Cisco IOS**
```text
show ip interface brief
show vlan brief
show interfaces switchport
show running-config
show ip route
show ip ssh
```

**MikroTik RouterOS**
```text
/interface print
/ip address print
/ip route print
/ip dhcp-server print
/ip firewall nat print
/interface vlan print
/ppp active print
```

## Evidence and privacy
- Use screenshots of your own lab or sanitized deployments.
- Hide passwords, pre-shared keys, serial numbers, customer names, phone numbers, public IPs and CCTV views of private spaces.
- Do not publish full unredacted running configurations.
- Include a short caption explaining what each screenshot proves.

## Status
This is a documentation framework based on the supplied experience summary. Device-specific configuration files, topology diagrams and test evidence still need to be added from the actual lab or deployment. No unverified configuration is presented as a completed device backup.
