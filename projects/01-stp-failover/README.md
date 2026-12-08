# Project 01 — Multi-site routing, switching, and STP failover

[Download the Packet Tracer activity](https://github.com/petew-tech/cisco-labs/raw/refs/heads/main/projects/01-stp-failover/stp-failover-activity.pka) and open it in Cisco Packet Tracer.

This Cisco Packet Tracer project showcases my work with multi-site routing, VLAN segmentation, and Spanning Tree failover. The simulated network connects HQ, WEST, SOUTH, and EAST over Frame Relay. HQ connects to a simulated ISP over PPP with CHAP. At SOUTH, three switches provide redundant Layer 2 paths, and a router-on-a-stick provides VLAN gateways.

## Packet Tracer topology

![Packet Tracer topology showing HQ, WEST, SOUTH, EAST, and the redundant SOUTH switching links](../../packet-tracer-topology.png)

## Lab instructions

[Open the full Cisco Activity 3.6.1 instructions](activity-3.6.1-guide.md) for the addressing table, Frame Relay DLCI mappings, and all ten tasks.

1. Configure PPP with CHAP between HQ and the ISP and verify link connectivity.
2. Build the full-mesh Frame Relay WAN between HQ, WEST, SOUTH, and EAST and verify router-to-router reachability.
3. Configure static and default routes and test reachability to the simulated web server.
4. Configure router-on-a-stick on SOUTH for VLANs 10, 20, 30, and 99.
5. Configure VTP and switch trunks with VLAN 99 as the native VLAN.
6. Create the VLANs on S1 and verify they propagate to S2 and S3.
7. Configure and verify VLAN 99 switch management access.
8. Set S1 as the spanning-tree root and verify the root bridge role.
9. Assign the PC-facing access ports on S2 to their VLANs.
10. Verify end-to-end connectivity to the remote LANs and simulated web server.

## VLAN 10 failover test

I confirmed S1 was the root bridge with `show spanning-tree vlan 10`. On S2, I shut down its forwarding uplink, Fa0/3, and then observed Fa0/4 become the forwarding root port. I checked gateway connectivity from PC1 after convergence and repeated the checks after restoring Fa0/3.

| Stage | S2 forwarding root port | PC1 ping to 10.1.10.1 |
| --- | --- | --- |
| Initial state | Fa0/3 | |
| Fa0/3 shut down | Fa0/4 | 4 of 4 replies |
| Fa0/3 restored | Fa0/3 | 4 of 4 replies |

S1 remained the root bridge throughout. The ping samples measure reachability after convergence on each path.

## Activity completion and route troubleshooting

The WEST router had a duplicate static route to the SOUTH VLAN 20 subnet (`10.1.20.0/24`) using the EAST next hop. I replaced that entry with the route to the EAST LAN (`10.1.200.0/24`) via `10.0.0.4`. The routing table confirmed the EAST route and showed that SOUTH VLAN 20 still used `10.0.0.3`. Packet Tracer then reported that the activity was complete.

![Packet Tracer assessment displaying You completed the activity](activity-3.6.1-completion.png)

Based on Cisco Packet Tracer Skills Integration Challenge, Activity 3.6.1.
