# Enterprise Wi-Fi Lab

A Cisco Packet Tracer project that simulates a small enterprise wireless network, with separate employee and guest networks and an internal web server.

The goal is to demonstrate practical networking and cybersecurity skills through wireless connectivity, network segmentation, inter-VLAN routing and access control.

## Network topology

![Enterprise wireless network topology](topology.png)

The lab uses a Cisco 2911 router, a Cisco 2960 switch, two wireless access points, three laptops, a smartphone and an internal server.

## Network design

| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | Employees | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Guests | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Servers | 192.168.30.0/24 | 192.168.30.1 |

- **Wireless:** separate employee and guest SSIDs, WPA2-PSK with AES, and channels 1 and 11.
- **DHCP:** independent address pools for employee and guest clients.
- **Switching:** dedicated access VLANs and an IEEE 802.1Q trunk to the router.
- **Routing:** router-on-a-stick using one subinterface per VLAN.
- **Security:** an extended ACL is designed to prevent guest traffic from reaching employee and server networks while preserving DHCP and access to the guest gateway.
- **Internal services:** an HTTP intranet server with a static address of 192.168.30.10.

## Configuration documentation

- [Router configuration overview](router.md)
- [Switch configuration overview](switch.md)

## Opening the lab

1. Download [enterpriseWifi.pkt](enterpriseWifi.pkt).
2. Open it in Cisco Packet Tracer.
3. Inspect the network configuration and use Simulation Mode to observe packet forwarding.

## Validation checklist

| Test | Expected outcome |
|---|---|
| Employee and guest DHCP | Clients receive addresses from their respective subnets |
| Client to its own gateway | Allowed |
| Employee to internal web server | Allowed |
| Guest to employee network | Blocked |
| Guest to internal web server | Blocked |

These are expected outcomes from the documented design; repeat the tests in Packet Tracer to verify the saved simulation.

## Learning outcomes

- Wireless networking and WPA2 security
- IPv4 addressing and DHCP
- VLANs and 802.1Q trunking
- Inter-VLAN routing
- Network access control and troubleshooting

This is an educational simulation, not a production-ready enterprise deployment. Internet connectivity, dedicated management VLANs, SSH management, device hardening and WPA2-Enterprise are outside the current scope.
