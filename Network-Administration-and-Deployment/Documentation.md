# Documentation – Network Administration, Configuration & Deployment

## 1. Scope
This document records practical networking and field-deployment activities reported by the project owner. It is a portfolio record, not a claim that all tasks were performed on one network or one site.

## 2. Cisco router and switch configuration
**Reported devices:** Cisco 1841 and 1811 routers; Catalyst 2950 and SG300-20 switches.

**Reported work:**
- Accessed routers through the console.
- Configured VLANs and assigned switch ports.
- Performed router and switch configuration tasks.

**Add to this section:**
- Exact device model and IOS/firmware version.
- VLAN ID, VLAN name, subnet and purpose.
- Switch port membership and mode (access/trunk).
- Router interface and gateway details.
- Sanitized configuration and verification output.

**Useful verification commands (where supported):**
```text
show vlan brief
show interfaces status
show interfaces switchport
show running-config
show ip interface brief
```

## 3. MikroTik RouterOS
**Reported devices:** MikroTik hAP and RB3011, configured through WinBox/RouterOS.

**Reported features:** DHCP, NAT, PPPoE, VLAN and routing.

For each feature, add a separate practical example:
- DHCP: address pool, DHCP network/gateway, DNS and lease verification.
- NAT: source NAT/masquerade rule and a sanitized connectivity test.
- PPPoE: server/interface, profile, secret/account handling (never publish passwords), and active-session evidence.
- VLAN: VLAN ID, tagged/untagged ports, bridge VLAN filtering and endpoint test.
- Routing: connected/static/dynamic routes as applicable and route verification.

**Useful inspection commands:**
```text
/interface print
/ip address print
/ip route print
/ip dhcp-server print
/ip firewall nat print
/interface vlan print
/ppp active print
```

## 4. Secure device management
**Reported work:** SSHv2 and L2TP VPN configuration; Telnet disabled.

Add the device model, software version, management subnet, authentication approach (without secrets), and verification evidence. Explain whether L2TP was used with IPsec if that was part of the actual configuration; do not assume it.

**Cisco verification examples:**
```text
show ip ssh
show running-config | include transport input
```

**Security note:** Never commit passwords, private keys, VPN pre-shared keys, user secrets or unredacted configuration exports.

## 5. LAN setup and CCTV installation
**Reported work:** LAN cabling, IP addressing, router setup, and installation/configuration of CCTV cameras in live environments.

For each deployment, add:
- A sanitized network diagram and cable/port map.
- IP plan and gateway/DNS details (private addresses only).
- Camera make/model and recording platform only if safe to disclose.
- Installation and configuration steps.
- Camera reachability and recording/playback test results.
- A note describing any troubleshooting completed.

Do not upload CCTV footage or images containing people, home interiors, customer sites or other private information.

## 6. Evidence checklist
- [ ] Cisco router configuration example (sanitized)
- [ ] VLAN table and switch-port assignment
- [ ] MikroTik DHCP configuration and lease evidence
- [ ] MikroTik NAT rule and connectivity evidence
- [ ] PPPoE server/profile configuration and session evidence
- [ ] VLAN and routing example with test output
- [ ] SSHv2 verification and Telnet-disabled evidence
- [ ] L2TP VPN topology and sanitized connection test
- [ ] LAN diagram, cable/port map and IP plan
- [ ] CCTV installation checklist and sanitized camera connectivity test

## 7. How to present a case study
Use this format for every project:
1. Problem / requirement
2. Network diagram
3. Device list
4. Addressing and VLAN plan
5. Configuration steps
6. Verification commands and results
7. Troubleshooting and resolution
8. Final outcome and lessons learned

## 8. Accuracy statement
The initial content in this repository is based only on the experience summary supplied by the project owner. Exact command sets, VLAN IDs, IP ranges, interface numbers, VPN settings and test results were not supplied and must be added only after checking the original devices or lab files.
