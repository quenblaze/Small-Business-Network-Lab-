# Small Business Network Lab

## Project Overview

Designed and configured a small business network using Cisco Packet Tracer. This project demonstrates network segmentation, automated IP addressing, inter-VLAN routing, and connectivity testing.

## Objectives

- Build a small business network topology.
- Configure VLANs to separate departments and devices.
- Implement router-on-a-stick inter-VLAN routing.
- Configure DHCP services for multiple networks.
- Assign a static IP address to a network printer.
- Verify connectivity using ping tests and router commands.

## Tools & Technologies

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- VLANs
- IEEE 802.1Q trunking
- DHCP
- IPv4 addressing and subnetting
- Router-on-a-stick
- Command-line interface (CLI)

## Network Design

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Employees | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Printers | 192.168.30.0/24 | 192.168.30.1 |

## Configuration & Implementation

1. Built the network using a Cisco 2911 router, Cisco 2960 switch, three PCs, and a network printer.
2. Connected devices using copper straight-through cables.
3. Created VLAN 10 (Administration), VLAN 20 (Employees), and VLAN 30 (Printers).
4. Assigned switch access ports to their respective VLANs.
5. Configured an 802.1Q trunk between the switch and router.
6. Configured router subinterfaces to provide gateways and inter-VLAN routing.
7. Created DHCP pools for all three VLANs.
8. Assigned the printer a static IPv4 address of 192.168.30.20.

## Testing & Verification

- Verified VLAN creation and port assignments using `show vlan brief`.
- Verified trunk configuration using `show interfaces trunk`.
- Verified router interfaces using `show ip interface brief`.
- Verified DHCP pools using `show ip dhcp pool`.
- Tested connectivity between Administration, Employees, and Printer VLANs using ICMP ping tests.
- Confirmed successful communication across all three VLANs.

## Project Files

- `Small-Business-Network-Lab.pkt` — Cisco Packet Tracer project file.
- PNG screenshots — configuration and connectivity verification evidence.

## Skills Demonstrated

Network configuration, VLAN segmentation, DHCP configuration, IPv4 addressing, subnetting, trunking, inter-VLAN routing, CLI troubleshooting, and network connectivity testing.
