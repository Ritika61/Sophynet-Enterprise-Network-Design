# Proposed addressing improvement

This is a suggested follow-up design, not the existing Packet Tracer configuration. It assigns nonoverlapping private subnets to the three departmental VLANs and a dedicated server VLAN.

| Segment | VLAN | Network | Mask | Suggested gateway | Usable host range |
| --- | ---: | --- | --- | --- | --- |
| IT | 10 | 192.168.10.0/27 | 255.255.255.224 | 192.168.10.1 | 192.168.10.1–30 |
| Finance | 20 | 192.168.20.0/27 | 255.255.255.224 | 192.168.20.1 | 192.168.20.1–30 |
| HR | 30 | 192.168.30.0/27 | 255.255.255.224 | 192.168.30.1 | 192.168.30.1–30 |
| Servers | 40 (proposed) | 192.168.40.0/27 | 255.255.255.224 | 192.168.40.1 | 192.168.40.1–30 |

Each /27 supplies 30 usable addresses, including its gateway. Reserve gateway, infrastructure and manually assigned server addresses from DHCP. Confirm trunk membership and routed interfaces, create separate DHCP pools, adjust authorized inter-VLAN routing and repeat connectivity and policy tests. The WAN, recovery and infrastructure links need their own verified address plan before implementation.
