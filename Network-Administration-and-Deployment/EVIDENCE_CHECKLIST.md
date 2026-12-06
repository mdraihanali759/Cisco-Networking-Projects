# Evidence Checklist

Use this checklist before publishing each networking case study.

## Cisco
- [ ] Device model and IOS version
- [ ] Sanitized router configuration
- [ ] VLAN ID/name table
- [ ] Switch port assignments (access/trunk)
- [ ] Topology screenshot
- [ ] show vlan brief / show ip interface brief output
- [ ] Ping or other connectivity test

## MikroTik
- [ ] Router model and RouterOS version
- [ ] Sanitized export (remove secrets)
- [ ] DHCP pool and lease evidence
- [ ] NAT rule and connectivity test
- [ ] PPPoE server/profile/session evidence
- [ ] VLAN tagged/untagged port table
- [ ] Routing table and reachability test

## Security
- [ ] SSHv2 enabled and verified
- [ ] Telnet disabled and verified
- [ ] L2TP configuration overview
- [ ] State clearly whether IPsec was used
- [ ] No credentials, keys or shared secrets in files

## LAN and CCTV
- [ ] Sanitized physical/logical diagram
- [ ] Cable and switch-port map
- [ ] IP addressing table
- [ ] Camera model and network settings where safe
- [ ] Camera online / recording test
- [ ] No customer identities or private footage

## Final review
- [ ] Remove passwords, tokens, private keys and VPN secrets
- [ ] Remove customer names, phone numbers and public IPs
- [ ] Ensure screenshots are yours and safe to publish
- [ ] Confirm commands match the actual device/software version
- [ ] Explain what each file and screenshot demonstrates
