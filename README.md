#Cisco Packet Tracer VLAN Configuration Lab
## Overview
This Project demonstrates how to configure virtual local area networks using Cisco Packet Tracer. The network is segmented into 2 VLANs to improve organizations and security.
## Objectives
Create VLAN 10 HR.
CREATE VLAN 20 Finance
Assign switch ports to the correct VLANs.
Configure IP address on end devices.
Verify communication within the same VLAN.
Demonstrate isolation between different VLANs.
## Network Topology
One cisco 2960 switch.
4 PCs
VLANs
VLAN 10, HR PC1,PC2.
VLAN 20, Finance, PC3, PC4.
##IP Addressing
PC1, 192.168.10.10, VLAN 10.
PC2, 192.168.10.11, VLAN 10.
PC3, 192.168.20.10, VLAN 20.
PC4, 192.168.20.11, VLAN 20.
## Testing
PC1 successfully communicates with PC2.
PC3 successfully communicates with PC4.
Communication between VLAN 10 and VLAN 20 is not possible because inter VLAN routing has not been configured.
## Skills Demonstrated
VLAN configured.
Switch port assignment.
IP addressing.
Network segmentation.
Connectivity testing.
Cisco Packet Tracer.
