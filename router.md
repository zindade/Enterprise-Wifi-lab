# Router Configuration — R1

**Device:** Cisco 2911

The router provides default gateways, DHCP services, inter-VLAN routing and guest network access control.

![Router configuration screenshot](router.png)

## Logical interfaces

| Interface | VLAN | IPv4 address |
|---|---|---|
| GigabitEthernet0/0 | Physical trunk uplink | No IP address |
| GigabitEthernet0/0.10 | Employees | 192.168.10.1/24 |
| GigabitEthernet0/0.20 | Guests | 192.168.20.1/24 |
| GigabitEthernet0/0.30 | Servers | 192.168.30.1/24 |

## Configuration overview

- **Router-on-a-stick:** IEEE 802.1Q subinterfaces provide routing between VLANs over a single physical link.
- **DHCP:** dedicated pools for VLANs 10 and 20, reserving addresses .1–.20 in each subnet for infrastructure.
- **Server network:** static addressing for the internal server in VLAN 30.
- **Guest isolation:** an extended inbound ACL on the guest subinterface is intended to deny access to the employee and server networks, while allowing DHCP and legitimate remaining guest traffic.

## Verification commands

```cisco
show ip interface brief
show ip route
show ip dhcp pool
show ip dhcp binding
show access-lists
```

This document summarizes the lab design rather than reproducing a complete running configuration. Verify the exact settings in the Packet Tracer file.
