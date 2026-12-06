# 05. Switch Security Configuration

## Executive Summary

Layer 2 security hardening on Cisco Catalyst 2960 switches (S1, S2), with Router R1 as the VLAN 10 gateway and DHCP server in Cisco Lab 11.6.2 using Packet Tracer.

## Project Files

- [switch-security-config.pkt](./cisco%20files/switch-security-config.pkt) — Completed Cisco Packet Tracer topology.
- [Switch_Security_Configuration.docx](./docs/Switch_Security_Configuration.docx) — Switch security configuration lab documentation and worksheet.

## Addressing & VLAN Design

### Devices & IPs

| Device | Interface/Port | Address | Role |
|---|---|---|---|
| R1 | G0/0/1 | `192.168.10.1/24` | VLAN 10 gateway; DHCP pool `192.168.10.10–200` |
| R1 | Loopback0 | `10.10.1.1/24` | Reachability test destination |
| S1 | SVI VLAN 10 | `192.168.10.201/24` | Management; default gateway `192.168.10.1` |
| S2 | SVI VLAN 10 | `192.168.10.202/24` | Management; default gateway `192.168.10.1` |
| PC-A | S1 Fa0/6 | DHCP `192.168.10.11/24` | Host |
| PC-B | S2 Fa0/18 | DHCP `192.168.10.10/24` | Host |

### VLANs

| VLAN | Purpose | Assigned Ports |
|---|---|---|
| VLAN 10 | Management and active user access | S1 Fa0/5–6; S2 Fa0/18 |
| VLAN 333 | Native VLAN on static 802.1Q trunk | S1/S2 Fa0/1 |
| VLAN 999 | Parking VLAN for unused ports | All unused switch ports; administratively shut down |

## Implemented Layer 2 Security Controls

### Trunk Hardening

- Configured `Fa0/1` between S1 and S2 as a static 802.1Q trunk.
- Changed the native VLAN to `333`.
- Disabled DTP negotiation with `switchport nonegotiate`.

### Unused Port Isolation

- Assigned all unused ports to `VLAN 999`.
- Administratively disabled unused ports with `shutdown`.

### Port Security

| Switch | Port | Configuration |
|---|---|---|
| S1 | Fa0/6 | Maximum 3 MAC addresses; `restrict` violation mode; aging time 60 minutes |
| S2 | Fa0/18 | Maximum 2 MAC addresses; sticky MAC learning; `protect` violation mode; aging time 60 minutes |

### DHCP Snooping — S2

- Enabled DHCP snooping globally and for `VLAN 10`.
- Configured trunk `Fa0/1` as trusted.
- Left access port `Fa0/18` untrusted and limited it to `5` pps.

### STP Edge Protection

- Enabled `PortFast` on S1 Fa0/5–6 and S2 Fa0/18.
- Enabled `BPDU Guard` on host-facing ports S1 Fa0/6 and S2 Fa0/18.

## Key Configuration Snippets

### Trunk + Unused Ports

```cisco
interface FastEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 333
 switchport nonegotiate
!
interface range FastEthernet0/2 - 24
 switchport mode access
 switchport access vlan 999
 shutdown
```

### Port Security

```cisco
! S1 Fa0/6
interface FastEthernet0/6
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 3
 switchport port-security violation restrict
 switchport port-security aging time 60

! S2 Fa0/18
interface FastEthernet0/18
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation protect
 switchport port-security aging time 60
```

### DHCP Snooping + PortFast/BPDU Guard

```cisco
ip dhcp snooping
ip dhcp snooping vlan 10
!
interface FastEthernet0/1
 ip dhcp snooping trust
!
interface FastEthernet0/18
 ip dhcp snooping limit rate 5
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## Verification

- `show interfaces trunk` confirmed the 802.1Q trunk configuration.
- `show interfaces f0/1 switchport` showed `Negotiation of Trunking: Off`.
- `show port-security interface` verified MAC limits and violation actions.
- `show ip dhcp snooping binding` showed PC-B's lease for `192.168.10.10`.
- `show running-config` confirmed PortFast and BPDU Guard configuration.
- End-to-end ICMP reachability passed across PC-A, PC-B, R1, Loopback0, and S1/S2 SVIs.

## Troubleshooting & Packet Tracer Notes

### DHCP Option 82 / APIPA Issue

After enabling DHCP snooping on S2, PC-B fell back to APIPA (`169.254.68.212`) because S2 inserted DHCP Option 82 (`giaddr 0.0.0.0`) and R1 in Packet Tracer did not support `ip dhcp relay information trusted`, causing the request to be dropped.

Resolved by configuring `no ip dhcp snooping information option` globally on S2. PC-B then leased `192.168.10.10/24`, and the address was added to the DHCP snooping binding table.

### Simulator CLI Limitations

Packet Tracer 2960 images omit:

- `switchport port-security aging type inactivity`
- `show running-config interface`
- Explicit BPDU Guard lines in `show spanning-tree interface ... detail`

PortFast and BPDU Guard were verified through the full `show running-config` output.
