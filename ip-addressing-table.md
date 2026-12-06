IP Addressing Plan1. Network Information

Project: Small Office Network Design & Configuration

Network Type: LAN

Routing Method: Router-on-a-Stick

IP Version:  IPv4

Subnet Mask: 255.255.255.0 (/24)

2. VLAN and Network Addressing

Department      |      VLAN ID      | Network Address |   Subnet Mask   | Default Gateway |

IT              |       10          | 192.168.10.0    |  255.255.255.0  |   192.168.10.1  |
HR              |       20          | 192.168.20.0    |  255.255.255.0  |   192.168.20.1  |
SALES           |       30          | 192.168.30.0    |  255.255.255.0  |   192.168.30.1  |

3. Router Interface Addressing

Interface | VLAN   | IP Address   |
G0/0.10   | 10     | 192.168.10.1 |
G0/0.20   | 20     | 192.168.20.1 |
G0/0.30   | 30     | 192.168.30.1 |

4. End Device Addressing

Device       | VLAN | IP Assignment |
| IT-PC1     | 10   |     STATIC    |
| IT-PC2     | 10   |     STATIC    |
| HR-PC1     | 20   |     STATIC    |
| HR-PC2     | 20   |     STATIC    |
| SALES-PC1  | 30   |     STATIC    |
| SALES-PC2  | 30   |     STATIC    |


5. Switch Port Allocation

| Switch Port | Connected Device | VLAN  |
| Fa0/2       | IT-PC1           |   10  |
| Fa0/3       | IT-PC2           |   10  |
| Fa0/4       | HR-PC1           |   20  |
| Fa0/5       | HR-PC2           |   20  |
| Fa0/6       | SALES-PC1        |   30  |
| Fa0/7       | SALES-PC2        |   30  | 
| Gi0/1       | Router0 G0/0     | Trunk |



7. Notes

- Each department operates in a separate VLAN.
- Router subinterfaces provide inter-VLAN routing.
- The switch-to-router connection uses an 802.1Q trunk.
