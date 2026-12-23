![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet_Tracer-1BA0D7?logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Domain-Networking-blue)
![VLAN](https://img.shields.io/badge/Technology-VLAN-green)
![IPv4](https://img.shields.io/badge/Addressing-IPv4-orange)
![DHCP](https://img.shields.io/badge/Service-DHCP-blueviolet)
![Static Routing](https://img.shields.io/badge/Routing-Static-success)
![WAN](https://img.shields.io/badge/Connectivity-WAN-informational)
# Enterprise Network Infrastructure Design and Implementation

## Project Overview

This project demonstrates the design and implementation of a simulated enterprise network infrastructure using Cisco Packet Tracer.

The network was designed to represent a medium-sized organisation with multiple departments, centralised network services, VLAN segmentation, inter-VLAN routing, DHCP address allocation, and WAN connectivity.

The implementation focuses on building a structured, scalable and logically segmented enterprise network while demonstrating practical understanding of switching, routing, IP addressing and network infrastructure configuration.

## Project Objectives

- Design a structured enterprise network topology.
- Implement VLAN segmentation for departmental separation.
- Configure access and trunk ports across multiple switches.
- Implement inter-VLAN routing using a multilayer switch.
- Configure DHCP services for automatic IP address allocation.
- Deploy internal servers within a dedicated server VLAN.
- Establish connectivity between the enterprise LAN, an edge router and a simulated ISP.
- Configure static routing between network devices.
- Test and verify network connectivity.

## Network Architecture

The network follows a hierarchical-style design consisting of:

| Device | Role |
|---|---|
| CORE-SW1 (Cisco 3560) | Layer 3 switching and inter-VLAN routing |
| SW1, SW2, SW3 (Cisco 2960) | Access layer switching |
| R1 (Cisco 2911) | Enterprise edge router |
| ISP-R1 (Cisco 2911) | Simulated Internet Service Provider |
| Server-PT | Internal network servers |
| PCs and printer | End-user devices |

The multilayer switch performs internal routing between VLANs, while the edge router provides the connection towards the simulated ISP.

## VLAN and IP Addressing Plan

| VLAN | Department / Purpose | Network | Default Gateway |
|---|---|---|---|
| 10 | NOC | 192.168.10.0/24 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Customer Support | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Administration | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Management Department | 192.168.50.0/24 | 192.168.50.1 |
| 70 | Servers | 192.168.70.0/24 | 192.168.70.1 |



## Network Implementation

### 1. VLAN Configuration and Segmentation
Created departmental VLANs to logically separate network devices based on their organisational functions.

### 2. Switching and Trunking
Configured access ports for end devices and 802.1Q trunk links between the core and access switches to carry the required VLAN traffic.

### 3. Inter-VLAN Routing
Configured the Cisco 3560 multilayer switch with Switched Virtual Interfaces (SVIs) and enabled Layer 3 routing using `ip routing`.

### 4. DHCP Configuration
Configured DHCP pools on the multilayer switch to automatically allocate IP addresses, default gateways and DNS server information to client devices.

### 5. Server Deployment
Connected two internal servers to the core switch within the dedicated server VLAN (VLAN 70), using static IP addressing.

### 6. WAN Connectivity and Static Routing
Established point-to-point connectivity between the multilayer switch and the enterprise edge router using a /30 transit network.

Connected the enterprise edge router to a simulated ISP router and configured static routes to enable communication between the enterprise network and the simulated external network.

## Addressing for Transit and WAN Links

| Link | Device Interface | IP Address |
|---|---|---|
| Core–Edge Router | CORE-SW1 Gi0/1 | 10.0.0.2/30 |
| Core–Edge Router | R1 Gi0/0 | 10.0.0.1/30 |
| Edge Router–ISP | R1 Gi0/1 | 203.0.113.1/30 |
| Edge Router–ISP | ISP-R1 Gi0/0 | 203.0.113.2/30 |

## Verification and Testing

The following commands were used during implementation and verification:

```bash
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
ping
```

Verification included:

- VLAN creation and port assignment.
- Trunk link configuration.
- Interface status checks.
- DHCP address allocation.
- Inter-VLAN routing configuration.
- Routing table verification.
- Connectivity testing between network devices.

## Technologies and Concepts Demonstrated

- Cisco Packet Tracer
- VLAN segmentation
- Layer 2 and Layer 3 switching
- 802.1Q trunking
- Switched Virtual Interfaces (SVIs)
- Inter-VLAN routing
- IPv4 addressing and subnetting
- DHCP
- Static routing
- Default routing
- WAN connectivity
- Network troubleshooting

## Project Status

The enterprise LAN, DHCP services, internal server connectivity, edge-router connection and simulated ISP connection have been configured.

Further testing and documentation will be completed as the project progresses.

## Disclaimer

This is a simulated educational network infrastructure project developed in Cisco Packet Tracer. The WAN addresses use documentation-only IP ranges and do not represent a live Internet connection.

## Author

Network Infrastructure and Enterprise Networking Lab Project.