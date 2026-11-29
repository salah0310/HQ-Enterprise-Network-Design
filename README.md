# HQ Enterprise Network Infrastructure Design

An enterprise network infrastructure project designed and implemented using **Cisco Packet Tracer**, focusing on network segmentation, high availability, dynamic routing, link aggregation, and firewall-based DMZ security.

## Project Overview

This project simulates the network infrastructure of a company's Head Office (HQ), connecting multiple departments through a redundant and segmented network architecture.

The design aims to improve:
- Network availability and gateway redundancy.
- Network segmentation and traffic organization.
- Routing between different network segments.
- Infrastructure scalability and manageability.
- Security through firewall policies and DMZ isolation.

## Network Topology
![Network Topology](Network_Topology_Salahedine.png)

The HQ network architecture includes:

- Two Cisco Catalyst 3560 Multilayer Core Switches.
- Four Cisco Catalyst 2960 Access Switches.
- One Cisco 2911 Router.
- One Cisco ASA 5505 Firewall.
- One DMZ Access Switch.
- Web Server and Mail Server.
- End-user PCs distributed across departments.

## Network Technologies & Protocols

| Technology | Purpose |
|---|---|
| VLANs | Logical network segmentation |
| Inter-VLAN Routing | Communication between VLANs |
| HSRP | Default gateway redundancy |
| OSPF | Dynamic routing between Layer 3 devices |
| RSTP / Rapid-PVST+ | Layer 2 loop prevention |
| LACP EtherChannel | Link aggregation and redundancy |
| ACLs | Traffic filtering and access control |
| Cisco ASA Firewall | Network security and traffic control |
| DMZ | Isolated zone for public-facing servers |
| SSH | Secure remote device management |

## VLAN & IP Addressing Plan

| VLAN ID | Department | Network | Gateway |
|---|---|---|---|
| 10 | IT | 10.10.10.0/24 | 10.10.10.1 |
| 20 | HR | 10.10.20.0/24 | 10.10.20.1 |
| 30 | Finance | 10.10.30.0/24 | 10.10.30.1 |
| 40 | Operations | 10.10.40.0/24 | 10.10.40.1 |
| 200 | Management | 10.10.200.0/24 | 10.10.200.1 |
| 999 | Native / Parking | No user subnet | N/A |

## High Availability & Routing

### HSRP
HSRP is configured between the two Core Switches to provide redundant default gateways.

Active gateway roles are distributed across VLANs to balance gateway responsibilities between CORE-SW1 and CORE-SW2.

### OSPF
OSPF Area 0 is used for dynamic routing between the two Core Switches and the HQ Router.

Neighbor relationships were verified successfully, reaching the **FULL** state.

### LACP EtherChannel
LACP is used to aggregate two physical links into Port-channel 1 between the Core Switches, providing increased link capacity and link redundancy.

### RSTP
Rapid-PVST+ is implemented to prevent Layer 2 switching loops and provide rapid spanning-tree convergence.

Root Bridge roles are distributed between the two Core Switches according to VLANs.

## Firewall & DMZ

The Cisco ASA 5505 Firewall separates the internal network from the DMZ.

The DMZ contains:
- Web Server: `10.10.253.10`
- Mail Server: `10.10.253.11`

An extended ACL named `OUTSIDE_IN` controls permitted traffic from internal VLANs to DMZ services, including:

- HTTP (TCP/80)
- HTTPS (TCP/443)
- SMTP (TCP/25)
- POP3 (TCP/110)
- ICMP (connectivity testing)

The ACL includes an implicit deny rule for traffic not explicitly permitted.

## Validation & Testing

The following tests were performed during implementation:

| Test | Result |
|---|---|
| HSRP Active/Standby verification | PASS |
| HSRP failover test (VLAN 10) | PASS |
| OSPF neighbor adjacency | PASS |
| LACP EtherChannel status | PASS |
| RSTP status verification | PASS |
| Inter-VLAN connectivity | PASS |
| Internal-to-DMZ connectivity | PASS |
| HTTP Web Server access | PASS |
| HTTPS Web Server access | PARTIAL |
| SMTP and POP3 email communication | PASS |
| Telnet negative test | INCONCLUSIVE |

Results reflect the tests performed in Cisco Packet Tracer. HTTPS behavior was intermittent, and the Telnet test did not conclusively establish firewall denial.

## Project Scope & Design Decisions

- Voice VLAN 150 was initially implemented/planned, then removed from the final intended project scope. Some residual configuration references may remain in device configurations.
- Additional switch security hardening was not included in the completed scope.
- Branch connectivity and Site-to-Site VPN are planned as a separate project.

## Repository Structure

```text
HQ-Enterprise-Network-Design/
│
├── Topology/
│   └── HQ-Enterprise-Network.pkt
│
├── Documentation/
│   ├── Technical-Documentation.pdf
│   └── Technical-Documentation.docx
│
├── Configurations/
│   ├── CORE-SW1.txt
│   ├── CORE-SW2.txt
│   ├── Router-2911.txt
│   ├── ASA-Firewall.txt
│   ├── IT-SW.txt
│   ├── HR-SW.txt
│   ├── FINANCE-SW.txt
│   ├── OPS-SW.txt
│   └── DMZ-SW.txt
│
├── Topology-Images/
│   └── Network-Topology.png
│
├── Screenshots/
│
└── README.md
```

## Tools & Environment

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco ASA CLI
- Network troubleshooting commands
- Windows Command Prompt

## Learning Outcomes

This project provided practical experience in:

- Designing a multi-VLAN enterprise network.
- Configuring Layer 2 and Layer 3 switching.
- Implementing gateway redundancy using HSRP.
- Configuring dynamic routing with OSPF.
- Implementing LACP EtherChannel.
- Understanding RSTP root bridge election and loop prevention.
- Configuring ASA firewall ACLs.
- Deploying Web and Mail services in a DMZ.
- Performing end-to-end connectivity and service validation.

## Project Status

**HQ Network Implementation & Validation: Completed**

Branch connectivity and Site-to-Site VPN are planned for a future extension.

---

*Educational and technical portfolio project developed using Cisco Packet Tracer.*
