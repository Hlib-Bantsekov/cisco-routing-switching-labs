# 05. Switch Security Configuration

Layer 2 hardening for a Cisco Catalyst 2960 access layer, covering VLAN segmentation, secure trunks, port security, DHCP snooping, and spanning-tree edge protections.

## Project Files

- [switch security configuration.pkt](cisco%20files/switch%20security%20configuration.pkt) — Completed Packet Tracer topology with saved device configurations and successful PDU checks.
- [Completed 11.6.2 lab worksheet](docs/11.6.2-lab-report.docx) — Default Port Security settings and the three reflection answers.

## Key Objectives & Technologies

- **VLAN Segmentation:** VLAN 10 for management and lab hosts, VLAN 333 as the native VLAN, and VLAN 999 as the unused-port parking VLAN.
- **802.1Q Trunking:** Static trunking on Fa0/1, native VLAN 333, with DTP negotiation disabled.
- **Port Security:** S1 Fa0/6 uses a three-address limit with `restrict` and 60-minute inactivity aging. S2 Fa0/18 uses sticky learning, a two-address limit, `protect`, and 60-minute absolute aging.
- **DHCP Snooping:** Enabled for VLAN 10 on S2, Fa0/1 trusted, and Fa0/18 rate-limited to five DHCP packets per second.
- **Edge Protection:** PortFast and BPDU Guard on active access ports; unused ports assigned to VLAN 999 and shut down.

## Topology & Verification

The topology uses R1 as the VLAN 10 gateway and DHCP server, with S1 and S2 management SVIs at `192.168.10.201` and `192.168.10.202`. PC-A received `192.168.10.11`; PC-B received `192.168.10.10`.

Successful Packet Tracer ICMP PDUs were recorded between the PCs, gateway `192.168.10.1`, R1 Loopback0 `10.10.1.1`, and both switch SVIs. Both switch SVIs were verified `up/up`. A first one-shot packet to an SVI can fail while ARP resolves; repeat attempts succeeded.

## Troubleshooting

Packet Tracer initially did not pass PC-B's DHCP exchange while DHCP snooping Option 82 insertion was enabled. Disabling insertion with `no ip dhcp snooping information option` restored DHCP operation in the simulation. DHCP snooping remained enabled on VLAN 10 with the trusted trunk and access-port rate limit configured.
