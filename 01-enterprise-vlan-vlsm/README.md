# Enterprise Network Design Using VLSM and VLANs

## Project Overview
Designed a departmental enterprise network using Cisco Packet Tracer, implementing VLSM subnetting, VLAN segmentation, and inter-VLAN routing.

## Network Configuration

| Department | VLAN ID | Network Address |
|---|---|---|
| Engineering | 10 | 192.168.10.0/25 |
| HR | 20 | 192.168.10.128/26 |
| Finance | 30 | 192.168.10.192/27 |
| Admin | 40 | 192.168.10.224/28 |

## Technologies Used
- Cisco Packet Tracer
- IPv4 Addressing
- VLSM Subnetting
- VLAN Configuration
- 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing

## Implementation
- Divided the original 192.168.10.0/24 network into four departmental subnets.
- Created and configured four VLANs.
- Configured switch access ports and trunk links.
- Created router subinterfaces using 802.1Q encapsulation.
- Configured departmental IP addressing and default gateways.

## Testing and Verification
- Checked router subinterface status.
- Verified VLAN and trunk configurations.
- Tested connectivity between departmental devices.

## Project Files
- enterprise-vlan-vlsm.pkt – Packet Tracer project.
- VLSM Topology.png – Network topology screenshot.

## Learning Outcomes
Gained practical experience in VLSM subnetting, VLAN configuration, trunking, inter-VLAN routing, and basic network troubleshooting.
