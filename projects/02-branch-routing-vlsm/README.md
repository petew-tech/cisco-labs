# Project 02 — Branch routing and VLSM subnet design

[Download the Packet Tracer activity](https://github.com/petew-tech/cisco-labs/raw/refs/heads/main/projects/02-branch-routing-vlsm/branch-routing-activity.pka) and open it in Cisco Packet Tracer.

This lab showcases my work with VLSM, inter-VLAN routing, and OSPF. The BRANCH router connects the customer and employee networks through a Cisco 2960 switch. The WAN path runs from BRANCH through CENTRAL to the simulated ISP and web server.

## Packet Tracer topology

![Branch network topology showing BRANCH, CENTRAL, ISP, and the simulated web server](branch-routing-topology.png)

## Branch addressing plan

The activity assigns subnets from `192.168.1.0/24` in descending order of host requirements. BRANCH uses the first usable address of each subnet as its VLAN gateway.

| VLAN | Hosts required | Subnet | Gateway | Endpoint addresses |
| --- | ---: | --- | --- | --- |
| 15 — Customers | 100 | `192.168.1.0/25` | `192.168.1.1` | Customer PC `.2` |
| 25 — Employees | 50 | `192.168.1.128/26` | `192.168.1.129` | Register PC `.130`, laser printer `.190` |
| 1 — Default | 20 | `192.168.1.192/27` | `192.168.1.193` | |
| 99 — Management and native | 20 | `192.168.1.224/27` | `192.168.1.225` | S1 management `.226` |

## Routing and switching

- Use PPP with CHAP on the CENTRAL–BRANCH serial link.
- Run OSPF between CENTRAL and BRANCH. Advertise the branch networks and originate the default route from CENTRAL. Set the branch VLAN interfaces to passive and keep OSPF off the ISP-facing link.
- Set the CENTRAL default route toward the ISP and configure static return routes on the ISP.
- Assign switch access ports by VLAN and use an 802.1Q trunk with native VLAN 99 between S1 and BRANCH.

## Connectivity checks

The activity calls for checking reachability between CENTRAL and BRANCH, from branch endpoints to one another, and from each endpoint to the simulated web server at `209.165.201.2`.
