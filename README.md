# Secure Network Infrastructure Design

## Project Overview

This project demonstrates the design and implementation of a secure enterprise network infrastructure using Cisco Packet Tracer.

The network represents a fictional organization, SecureTech Solutions, with three departments: HR, IT, and Finance. Each department is placed in a separate VLAN to improve network segmentation and security.

The project implements inter-VLAN routing, Access Control Lists (ACLs), and switch port security to control network communication and protect connected devices.

## Project Objectives

- Design a departmental enterprise network.
- Configure VLANs for network segmentation.
- Implement inter-VLAN routing using Router-on-a-Stick.
- Configure ACLs to restrict selected departmental communication.
- Enable switch port security to limit unauthorized device connections.
- Test and verify network connectivity and security rules.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960-24TT Switch
- VLAN
- IEEE 802.1Q trunking
- Router-on-a-Stick
- Access Control Lists (ACLs)
- Switch Port Security

## Network Design

The network consists of three departments:

| Department | VLAN | Network |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| IT | 20 | 192.168.20.0/24 |
| Finance | 30 | 192.168.30.0/24 |

Each department has two connected PCs.

## Security Implementation

### 1. VLAN Configuration
Created separate VLANs for HR, IT, and Finance and assigned switch access ports to their respective VLANs.

### 2. Trunk Configuration
Configured the switch-to-router connection as an IEEE 802.1Q trunk to carry traffic from multiple VLANs.

### 3. Inter-VLAN Routing
Implemented Router-on-a-Stick using router subinterfaces and VLAN tagging to enable communication between departments.

### 4. Access Control Lists
Configured ACLs to block:
- HR-to-Finance communication.
- Finance-to-HR communication.

Other tested departmental communication paths were allowed.

### 5. Switch Port Security
Configured switch port security on the six PC access ports with:
- Maximum secure MAC addresses: 1
- Sticky MAC address learning
- Violation mode: Restrict

## Testing and Verification

The following configurations and connectivity tests were performed:

- Verified VLAN assignments.
- Verified trunk status.
- Verified router subinterface status.
- Tested communication between departmental PCs.
- Confirmed HR-to-Finance traffic was blocked.
- Confirmed Finance-to-HR traffic was blocked.
- Verified allowed communication paths.
- Checked secure MAC address learning and port security status.

## Project Files

- `SecureTech_Network_Design.pkt` – Cisco Packet Tracer network project.
- `Screenshots/` – Implementation and testing evidence.
- `Project-Report/` – Final project report in PDF format.

## Learning Outcomes

Through this project, I gained practical experience in enterprise network design, VLAN segmentation, inter-VLAN routing, ACL configuration, switch port security, and network troubleshooting using Cisco Packet Tracer.

## Conclusion

This project demonstrates how network segmentation, controlled inter-department communication, and switch port security can be combined to build a more secure enterprise network infrastructure.

**Project Status:** Completed
