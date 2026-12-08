# Project 01 — Multi-site routing, switching, and STP failover

[Download the Packet Tracer activity](stp-failover-activity.pka) and open it in Cisco Packet Tracer.

[Read the Cisco Activity 3.6.1 guide](activity-3.6.1-guide.md).

This Cisco Packet Tracer project showcases my work with multi-site routing, VLAN segmentation, and Spanning Tree failover. The simulated network connects HQ, WEST, SOUTH, and EAST over Frame Relay. HQ connects to a simulated ISP over PPP with CHAP. At SOUTH, three switches provide redundant Layer 2 paths, and a router-on-a-stick provides VLAN gateways.

## Packet Tracer topology

![Packet Tracer topology showing HQ, WEST, SOUTH, EAST, and the redundant SOUTH switching links](../../packet-tracer-topology.png)

## VLAN 10 failover test

I confirmed S1 was the root bridge with `show spanning-tree vlan 10`. On S2, I shut down its forwarding uplink, Fa0/3, and then observed Fa0/4 become the forwarding root port. I checked gateway connectivity from PC1 after convergence and repeated the checks after restoring Fa0/3.

| Stage | S2 forwarding root port | PC1 ping to 10.1.10.1 |
| --- | --- | --- |
| Initial state | Fa0/3 | |
| Fa0/3 shut down | Fa0/4 | 4 of 4 replies |
| Fa0/3 restored | Fa0/3 | 4 of 4 replies |

S1 remained the root bridge throughout. The ping samples measure reachability after convergence on each path.

Based on Cisco Packet Tracer Skills Integration Challenge, Activity 3.6.1.
