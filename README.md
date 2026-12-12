# Enterprise Network Configuration – VLANs and Inter-VLAN Routing

## 1. Project Overview

This project is a small enterprise network simulation developed using Cisco Packet Tracer.

The goal is to design and configure a segmented network for three departments: Administration, IT, and HR.

## 2. Network Topology

The network consists of:
- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 6 PCs
- 3 VLANs

## 3. VLAN Configuration

| VLAN ID | Department | Network |
|---|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | HR | 192.168.30.0/24 |

## 4. Network Configuration

- Created and configured VLANs.
- Assigned switch access ports to the appropriate VLANs.
- Configured an 802.1Q trunk between the switch and router.
- Configured Router-on-a-Stick for inter-VLAN routing.
- Assigned static IP addresses and default gateways to all PCs.

## 5. Connectivity Testing

Ping tests were performed to verify:
- Communication between devices within the same VLAN.
- Communication between devices in different VLANs.
- Inter-VLAN routing functionality.

The connectivity tests were successful.

## 6. Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- VLANs
- 802.1Q Trunking
- Inter-VLAN Routing
- IPv4 Addressing
- ICMP (Ping)

## 7. Project Files

- `Enterprise-Network-VLAN-Project.pkt` – Packet Tracer simulation.
- `screenshots/` – Project configuration and testing screenshots.
