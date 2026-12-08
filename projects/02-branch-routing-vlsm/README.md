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

## Activity 2.6.1 lab instructions

Use the final topology above for interface and cable assignments. The percentages below are expected checkpoints. Use **Check Results → Assessment Items** to identify missing configuration.

1. **Configure static and default routing (4%).** On ISP, configure exit-interface static routes to 10.1.1.0/30 and 192.168.1.0/24 through CENTRAL. On CENTRAL, configure an exit-interface default route toward ISP. Verify that CENTRAL can ping the web server at 209.165.201.2. The activity uses cisco for line access and class for privileged EXEC access.
2. **Add and connect BRANCH (9%).** Add a Cisco 1841 from Custom Made Devices and set the case-sensitive display name to BRANCH on the Config tab. Configure the hostname in Task 5. Cable BRANCH to CENTRAL using the interfaces shown in the topology.
3. **Design the addressing plan.** Use the provided WAN addressing and divide 192.168.1.0/24 by descending host requirement: VLAN 15 needs 100 hosts, VLAN 25 needs 50, and VLANs 1 and 99 need 20 each. Assign the first usable address of each subnet to the matching BRANCH subinterface. Assign the second usable address in VLAN 99 to S1, the second in VLAN 15 to Customer PC, and the second in VLAN 25 to Register PC. Assign the last usable address in VLAN 25 to the Laser Printer. Record the mask and gateway for each endpoint using the addressing plan above.
4. **Build and cable the branch LAN (22%).** Add a Cisco 2960, two PCs, and a printer. Set the case-sensitive display names to S1, Customer PC, Register PC, and Laser Printer. Configure the S1 hostname in Task 5. Cable S1 to BRANCH and the endpoints to S1 as shown in the topology.
5. **Configure BRANCH, S1, and the endpoints (63%).** Set the case-sensitive BRANCH and S1 hostnames, use cisco for the activity's line passwords and class for the enable secret, and address and enable the required interfaces. Set a serial clock rate of 64000 bps on the DCE side. Set VLAN 99 as native on BRANCH Fa0/0.99 and configure S1's VLAN 99 management interface. Address the PCs and printer from the plan above. Verify CENTRAL can ping BRANCH. S1 management connectivity depends on trunking in Task 8.
6. **Enable PPP with CHAP (71%).** Configure PPP and CHAP on both ends of the CENTRAL–BRANCH serial link using the activity's shared secret, cisco123. The link can go down while only one end is configured. After both ends come up, verify CENTRAL can ping BRANCH again.
7. **Configure OSPF (86%).** Use process ID 1. On CENTRAL, enable OSPF only on the network shared with BRANCH, originate the default route, and keep OSPF off the ISP-facing link. On BRANCH, advertise its active routed networks and make the VLAN interfaces passive. Verify BRANCH can ping 209.165.201.2.
8. **Configure S1 VLANs and trunking (100% expected).** Create the case-sensitive VLAN names Customers(Default) for VLAN 15, Employee for VLAN 25, and Management&Native for VLAN 99. Use the topology's Ports listing to assign endpoint access ports. Configure Fa0/1 as an 802.1Q trunk with VLAN 99 native and verify S1's VLAN 99 management interface is up.
9. **Verify end-to-end connectivity.** Verify Customer PC, Register PC, and Laser Printer can ping one another. Then verify each can ping the simulated web server at 209.165.201.2.


## Assessment evidence

Packet Tracer marked BRANCH’s OSPF process 1 passive interfaces for VLANs 1, 15, 25, and 99 as correct. It also marked the subinterface VLAN IDs, IP addresses, subnet masks, and native VLAN 99 setting as correct.

![Packet Tracer Assessment Items showing BRANCH OSPF passive interfaces and VLAN subinterfaces marked correct](activity-2.6.1-assessment.png)
