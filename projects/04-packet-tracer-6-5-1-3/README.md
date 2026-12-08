# Project 04 — Packet Tracer Skills Integration Challenge (Activity 6.5.1)

[Download the Packet Tracer activity](https://github.com/petew-tech/cisco-labs/raw/refs/heads/main/projects/04-packet-tracer-6-5-1-3/cisco-pt-6.5.1.3.pka) and open it in Cisco Packet Tracer.

Configure and verify inter-VLAN routing in Cisco Packet Tracer using VTP, 802.1Q trunks, access VLANs, Spanning Tree, and router-on-a-stick.

## Packet Tracer topology

![Activity 6.5.1 topology showing R1, switches S1–S3, PCs on VLANs 10, 20, and 30, and the Web/TFTP server](activity-6.5.1-topology.png)

## Addressing table

| Device | Interface | IP address | Subnet mask | Default gateway |
| --- | --- | --- | --- | --- |
| R1 | Fa0/0 | 172.17.50.1 | 255.255.255.0 | — |
| R1 | Fa0/1.10 | 172.17.10.1 | 255.255.255.0 | — |
| R1 | Fa0/1.20 | 172.17.20.1 | 255.255.255.0 | — |
| R1 | Fa0/1.30 | 172.17.30.1 | 255.255.255.0 | — |
| R1 | Fa0/1.99 | 172.17.99.1 | 255.255.255.0 | — |
| S1 | VLAN 99 | 172.17.99.31 | 255.255.255.0 | 172.17.99.1 |
| S2 | VLAN 99 | 172.17.99.32 | 255.255.255.0 | 172.17.99.1 |
| S3 | VLAN 99 | 172.17.99.33 | 255.255.255.0 | 172.17.99.1 |
| PC1 | NIC | 172.17.10.21 | 255.255.255.0 | 172.17.10.1 |
| PC2 | NIC | 172.17.20.22 | 255.255.255.0 | 172.17.20.1 |
| PC3 | NIC | 172.17.30.23 | 255.255.255.0 | 172.17.30.1 |

The topology labels the Web/TFTP server as `172.17.50.254`.

## Lab instructions

The percentages below are expected assessment checkpoints. Use **Check Results → Assessment Items** to identify missing configuration.

1. **Configure the devices (17%).** Set the hostnames, banner, enable secret, line settings, password encryption, and switch default gateways. Create and enable the VLAN 99 management interface on S1, S2, and S3 using the addressing table. Of the basic device settings, the activity grades the hostnames and default gateways.
2. **Configure VTP (28%).** Set S1 as the server and S2 and S3 as clients. Configure the `CCNA` domain and the activity's lab password, `cisco`, on each switch.
3. **Configure trunks (62%).** Set the applicable switch links to trunk mode and use VLAN 99 as the native VLAN.
4. **Create the VLANs (67%).** On S1, create VLAN 10 **Faculty/Staff**, VLAN 20 **Students**, VLAN 30 **Guest(Default)**, and VLAN 99 **Management&Native**. Allow time for VTP propagation, then verify the VLANs on S2 and S3.
5. **Assign S2 access ports (75%).** Set PC1 on Fa0/11 to VLAN 10, PC2 on Fa0/18 to VLAN 20, and PC3 on Fa0/6 to VLAN 30. Verify the port assignments.
6. **Configure STP (82%).** Set S1's priority to 4096 for the lab VLANs and verify that S1 is the root bridge.
7. **Configure router-on-a-stick (100% expected).** Configure R1's Fa0/1 subinterfaces using the VLAN IDs and addresses in the table. Match the native VLAN to VLAN 99 on the switch trunk.
8. **Verify end-to-end connectivity.** Run the checks below.

## Connectivity checks

| Endpoints | Expected result |
| --- | --- |
| PC1 ↔ Web/TFTP server (172.17.50.254) | Ping succeeds both ways |
| PC1 ↔ PC2 | Ping succeeds both ways |
| PC3 ↔ PC1 | Ping succeeds both ways |
| PC2 ↔ PC3 | Ping succeeds both ways |
| S1, S2, and S3 → R1 (172.17.99.1) | Ping succeeds from each switch |

## Assessment completion

Packet Tracer reported that Activity 6.5.1 was complete. The screenshot shows the Assessment Items tab and the completion message. Individual ping results are still pending documentation.

![Packet Tracer Assessment Items showing the activity completion message](activity-6.5.1-completion.png)
