# Simulation-of-an-Enterprise-LAN-with-DHCP-Router-and-Shared-Services
This project simulates a small enterprise network using Cisco Packet Tracer.  Features: - LAN with 6 PCs - DHCP configuration on router - Static IP for server and printer - Network connectivity tests (ping)

#Network Architecture

The network consists of:

- 1 Router (Gateway + DHCP Server)
- 1 Switch (Central connection point)
- 6 PCs (Client machines)
- 1 Network Printer
- 1 Server (Internal services)

All devices are connected in a star topology through a central switch.


#IP Addressing Scheme

Network: `192.168.10.0 /24`

| Device        | IP Address         | Type        |
|---------------|------------------|------------|
| Router        | 192.168.10.1     | Gateway    |
| Server        | 192.168.10.20    | Static IP  |
| Printer       | 192.168.10.10    | Static IP  |
| PCs (x6)      | DHCP (automatic)  | Dynamic IP |


#Router Configuration
- DHCP enabled on router
- Default gateway: `192.168.10.1`
- DNS server: `8.8.8.8`

#DHCP Settings
- Automatic IP assignment for client PCs
- IP range managed by router

#Static Devices
- Printer and Server use fixed IP addresses for stability and accessibility

#Testing & Verification

The network was tested using:
- `ping` between PCs and server
- `ping` to printer
- IP verification using DHCP

Expected results:
- All devices are reachable
- PCs receive IP automatically via DHCP
- No IP conflicts

#Learning Objectives

This project helped me understand:

- LAN design and topology
- DHCP configuration
- Router role as gateway
- IP addressing and subnetting
- Basic network troubleshooting

#Skills Demonstrated

- Network setup in Cisco Packet Tracer
- IP configuration (static & dynamic)
- Router configuration
- Basic IT infrastructure design
- Problem solving in networking environments


# Author
Segbe Abdoul Aziz Diomande
Student in Computer Science engeneering  
Focused on Networking & Cybersecurity 
