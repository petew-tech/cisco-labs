# Cisco Packet Tracer Labs

![Cisco Packet Tracer Labs banner showing multi-site routing and VLAN 10 STP failover](packet-tracer-banner.png)

## Multi-site routing, switching, and STP failover

This Cisco Packet Tracer project showcases my work with multi-site routing, VLAN segmentation, and Spanning Tree failover. The simulated network connects HQ, WEST, SOUTH, and EAST over Frame Relay. HQ connects to a simulated ISP over PPP with CHAP. At SOUTH, three switches provide redundant Layer 2 paths, and a router-on-a-stick provides VLAN gateways.

### Packet Tracer topology

![Packet Tracer topology showing HQ, WEST, SOUTH, EAST, and the redundant SOUTH switching links](packet-tracer-topology.png)

### VLAN 10 failover test

I confirmed S1 was the root bridge with `show spanning-tree vlan 10`. On S2, I shut down its forwarding uplink, Fa0/3, and then observed Fa0/4 become the forwarding root port. I checked gateway connectivity from PC1 after convergence and repeated the checks after restoring Fa0/3.

| Stage | S2 forwarding root port | PC1 ping to 10.1.10.1 |
| --- | --- | --- |
| Initial state | Fa0/3 | |
| Fa0/3 shut down | Fa0/4 | 4 of 4 replies |
| Fa0/3 restored | Fa0/3 | 4 of 4 replies |

S1 remained the root bridge throughout. The ping samples measure reachability after convergence on each path.

Based on Cisco Packet Tracer Skills Integration Challenge, Activity 3.6.1.


## Branch routing and VLSM subnet design

This lab showcases my work with VLSM, inter-VLAN routing, and OSPF. The BRANCH router connects the customer and employee networks through a Cisco 2960 switch. The WAN path runs from BRANCH through CENTRAL to the simulated ISP and web server.

![Packet Tracer topology showing BRANCH, CENTRAL, the ISP, and the customer and employee endpoints](branch-routing-topology.png)

### Branch addressing plan

The activity assigns subnets from `192.168.1.0/24` in descending order of host requirements. BRANCH uses the first usable address of each subnet as its VLAN gateway.

| VLAN | Hosts required | Subnet | Gateway | Endpoint addresses |
| --- | ---: | --- | --- | --- |
| 15 — Customers | 100 | `192.168.1.0/25` | `192.168.1.1` | Customer PC `.2` |
| 25 — Employees | 50 | `192.168.1.128/26` | `192.168.1.129` | Register PC `.130`, laser printer `.190` |
| 1 — Default | 20 | `192.168.1.192/27` | `192.168.1.193` | |
| 99 — Management and native | 20 | `192.168.1.224/27` | `192.168.1.225` | S1 management `.226` |

### Routing and switching

- Use PPP with CHAP on the CENTRAL–BRANCH serial link.
- Run OSPF between CENTRAL and BRANCH. Advertise the branch networks and originate the default route from CENTRAL. Set the branch VLAN interfaces and the ISP-facing interface to passive for OSPF.
- Set the CENTRAL default route toward the ISP and configure static return routes on the ISP.
- Assign switch access ports by VLAN and use an 802.1Q trunk with native VLAN 99 between S1 and BRANCH.

### Connectivity checks

The activity calls for checking reachability between CENTRAL and BRANCH, from branch endpoints to one another, and from each endpoint to the simulated web server at `209.165.201.2`.
