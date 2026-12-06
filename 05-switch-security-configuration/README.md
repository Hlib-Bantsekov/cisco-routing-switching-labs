# 05. Switch Security Configuration

Layer 2 hardening for a Cisco Catalyst 2960 access layer, covering VLAN segmentation, secure trunks, port security, DHCP snooping, and spanning-tree edge protections.

## Project Files

- [switch-security-config.pkt](./cisco%20files/switch-security-config.pkt) — Completed Cisco Packet Tracer topology.
- [Switch_Security_Configuration.docx](./docs/Switch_Security_Configuration.docx) — Switch security configuration lab documentation and worksheet.

## Key Objectives & Technologies

- **VLAN Segmentation:** VLAN 10 for management and lab hosts, VLAN 333 as the native VLAN, and VLAN 999 as the unused-port parking VLAN.
- **802.1Q Trunking:** Static trunking on Fa0/1, native VLAN 333, with DTP negotiation disabled.
- **Port Security:** Port security configured on access ports, including address limits, violation actions, and aging.
- **DHCP Snooping:** Enabled for VLAN 10, with the uplink trusted and a rate limit on the client-facing port.
- **Edge Protection:** PortFast and BPDU Guard on active access ports; unused ports assigned to VLAN 999 and shut down.

## Topology & Verification

The topology uses R1 as the VLAN 10 gateway and DHCP server, with S1 and S2 management SVIs at `192.168.10.201` and `192.168.10.202`. The Packet Tracer file contains the configured topology and verification results.

