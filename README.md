Small Office Network Design & Configuration

1. Project Overview

This project demonstrates the design and configuration of a small office network using Cisco Packet Tracer.

The network consists of three departments:
- IT
- HR
- SALES

Each department is assigned a separate VLAN to provide logical network segmentation and improve network management.

2. Project Objectives

- Design a small office network topology.
- Configure VLANs for different departments.
- Configure switch access ports.
- Configure trunk links using IEEE 802.1Q.
- Implement Inter-VLAN Routing using Router-on-a-Stick.
- Configure a static IP addresses
- Test connectivity between different VLANs.

3. Network Devices

Cisco 2911 Router        1
Cisco 2960 Switch        1
PCs                      6

4. Network Topology

The network uses a single router connected to a Layer 3 switch. The router provides communication between the three VLANs.

Topology: Router-on-a-Stick

5. VLAN Configuration

IT          10    192.168.10.0/24
HR          20    192.168.20.0/24
SALES       30    192.168.30.0/24

6. IP Addressing Plan
DEFAULT GATEWAYS

VLAN 10      192.168.10.1
VLAN 20      192.168.20.1
VLAN 30      192.168.30.1 

Subnet Mask: 255.255.255.0

7. Technologies Used

- Cisco Packet Tracer
- VLAN Configuration
- Access Port Configuration
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- IPv4 Addressing
- Network Troubleshooting

8. Configuration and Implementation

The following configurations are implemented in this project:

1. Physical network topology design.
2. VLAN creation and configuration.
3. Switch port assignment.
4. Trunk link configuration.
5. Router subinterface configuration.
6. Inter-VLAN routing.
7. End-device IP configuration.

9. Network Testing

The following tests are performed to verify network functionality:

- VLAN configuration verification.
- Trunk link verification.
- Default gateway connectivity testing.
- Inter-VLAN communication testing.

10. Screenshots

Project screenshots are available in the `screenshots` directory.

They demonstrate the network topology, device configurations and connectivity test results.

11. Project Files

network-topology.pkt        Cisco Packet Tracer project file
ip-addressing-table.md      Network IP addressing documentation
screenshots                 Configuration and testing screenshots

12. Learning Outcomes

Through this project, I aim to develop practical knowledge and experience in:

- Small office network design.
- VLAN creation and management.
- Switch and router configuration.
- Inter-VLAN routing.
- Network connectivity testing and troubleshooting.

Author

Networking & IT Enthusiast

GitHub: https://github.com/KathiravelDhanushan
