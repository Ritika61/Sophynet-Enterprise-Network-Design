# Sophynet Enterprise Network Design

**Designed by Ritika Poudel** · Academic networking project

A Cisco Packet Tracer network simulation for Sophynet Tech Solution's Pokhara branch, with a three-floor departmental network, centralized server services, wired and wireless access, and an enhanced design for network resilience.

## Project overview

The objective was to design an expandable branch-office network with centralized administration, appropriate traffic separation, reliable internal services and a connection to the main office in Bhaktapur.

| Scope | Details |
| --- | --- |
| Branch | Pokhara, with main-office connectivity in Bhaktapur |
| Departments | IT, Finance and HR |
| Workstations | 18 planned department PCs, including team leaders |
| Core services | DHCP, DNS, web and FTP servers in a dedicated server room |
| Wireless | Departmental access points and wireless LAN controller |
| Technologies | VLANs, IPv4, multilayer switching, routing, firewall filtering |
| Tool | Cisco Packet Tracer |

## Network architecture

### Proposed architecture

![Conceptual design showing ISP connectivity, perimeter firewall, central switch and three floors](config-images/proposed-architecture.png)

### Initial implementation

![Initial Packet Tracer topology for three departmental floors](config-images/initial-topology.png)

The initial design connects three floors and a server room through a central multilayer switch, access switches, a perimeter firewall and router.

### Enhanced design

![Enhanced topology with redundant multilayer switches, firewalls and WAN routers, data center, recovery site and wireless controller](config-images/enhanced-topology.png)

The enhanced topology introduces additional routers, firewalls and switching paths alongside dedicated data center and recovery segments. The goal is to improve resilience while maintaining departmental connectivity.

## Departmental VLANs and IP addressing

The VLAN IDs are taken from the original `show vlan` screenshots. The ranges below were listed in the written assignment; they are recorded here for traceability, not as a validated subnet plan.

| Floor | Department | Planned PCs | VLAN | Documented host range |
| --- | --- | ---: | ---: | --- |
| Top | IT | 7 | 10 | 192.168.3.1–192.168.3.7 |
| Second | Finance | 6 | 20 | 192.168.3.8–192.168.3.13 |
| First | HR | 5 | 30 | 192.168.3.14–192.168.3.18 |

The original DHCP screenshot shows several pools with the same starting address, gateway and /24 mask. Those settings and the written host ranges require reconciliation before the VLANs can be treated as distinct routed subnets. See the [proposed addressing improvements](addressing-plan.md) for a separate, unimplemented design.

## Configuration highlights

### VLAN configuration

| IT — VLAN 10 | Finance — VLAN 20 | HR — VLAN 30 |
| --- | --- | --- |
| [![IT VLAN output](config-images/vlan-it.jpg)](config-images/vlan-it.jpg) | [![Finance VLAN output](config-images/vlan-finance.jpg)](config-images/vlan-finance.jpg) | [![HR VLAN output](config-images/vlan-hr.jpg)](config-images/vlan-hr.jpg) |
| Fa0/1–6 assigned | Fa0/1–5 assigned | Fa0/1–4 assigned |

### DHCP server configuration

![Packet Tracer DHCP service configuration](config-images/dhcp-server.jpg)

The original configuration records departmental DHCP pool names, a default gateway and DNS server. The pool overlap shown here is an improvement item.

### DNS server configuration

![Packet Tracer DNS A record configuration](config-images/dns-server.jpg)

The simulated DNS service contains a lab A record pointing to 192.168.3.4.

### Web server validation

![Packet Tracer browser successfully displaying the Sophynet welcome page](config-images/web-service.jpg)

The in-lab web page loaded in the simulator browser.

### Firewall design

The topology incorporates perimeter firewalls to control traffic. A separate [host firewall settings screenshot](config-images/host-firewall-settings.jpg) shows rules entered but the host firewall service set to Off, so policy enforcement must be retested after enabling and reviewing the rules.

## Connectivity testing

![Successful and unsuccessful ICMP connectivity tests](config-images/connectivity-test.jpg)

| Test | Observed result | Interpretation |
| --- | --- | --- |
| VLAN membership | VLAN 10, 20 and 30 appear active | Port assignment visible in switch output |
| Local web page | Loaded | Simulated web service reachable |
| Ping to 192.168.3.10 | 4/4 replies, 0% packet loss | Destination reachable |
| Ping to 192.168.4.10 | 0/4 replies, 100% packet loss | Destination unreachable; root cause not established |
| DHCP pools | Several overlapping entries | Addressing needs correction |
| Host firewall | Service Off in screenshot | Enforcement not verified |

The original written report describes further checks of cabling, routing, service availability, firewall behavior and failover. These must be repeated against the actual simulation to confirm the final configuration.

## Skills demonstrated

- Hierarchical enterprise network design and departmental connectivity
- Cisco switch CLI and VLAN configuration
- IPv4 addressing, DHCP and DNS configuration
- Wireless network and server-room planning
- Connectivity troubleshooting and redundancy design
- Documenting configuration evidence and technical limitations

## Reproducing the project

The original `.pkt` simulation file is not included in the supplied coursework documents. Once it is available, open it in Cisco Packet Tracer, verify the device configuration against these screenshots and repeat the listed tests. Do not publish embedded passwords, keys or other sensitive configuration values.

## Conclusion

The project illustrates the architecture and configuration process for a multi-floor enterprise network. The enhanced design provides a foundation for growth, with specific improvements identified for subnet allocation, firewall verification and failover testing.

This repository documents an academic simulation. Diagrams and screenshots are selected from my original Networking coursework, not a production deployment.
