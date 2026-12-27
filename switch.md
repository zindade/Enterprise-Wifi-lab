# Switch Configuration — SW1

**Device:** Cisco 2960

The switch connects the access points and internal server, separates traffic into VLANs, and transports tagged VLAN traffic to the router.

![Switch configuration screenshot](switch.png)

## VLANs

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | EMPLOYEES | Employee wireless clients |
| 20 | GUESTS | Guest wireless clients |
| 30 | SERVERS | Internal server network |

## Port assignments

| Port | Connected device | Mode | VLAN |
|---|---|---|---|
| FastEthernet0/1 | Employee access point | Access | 10 |
| FastEthernet0/2 | Guest access point | Access | 20 |
| FastEthernet0/3 | Internal server | Access | 30 |
| GigabitEthernet0/1 | Router R1 | 802.1Q trunk | 10, 20, 30 |

## Configuration overview

- The employee and guest access points are connected to separate access VLANs.
- The server is assigned to its own VLAN.
- The trunk uplink carries traffic from all three VLANs to the router.
- Inter-VLAN routing and access control are handled by R1, not the Layer 2 switch.

## Verification commands

```cisco
show vlan brief
show interfaces trunk
show interfaces status
```

This document summarizes the lab design rather than reproducing a complete running configuration. Verify the exact settings in the Packet Tracer file.
