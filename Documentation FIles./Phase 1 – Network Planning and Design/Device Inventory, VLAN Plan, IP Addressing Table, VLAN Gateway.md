Two Building Campus Network

Topology is written in the paper.

•Device Inventory

Edge Router - 1
ISP Router - 1
Layer 3 Switch - 1
Access Switch - 3
Wireless Access Point - 2
Server - 1
PC's - 8
Printer - 2

•VLAN PLAN

VLAN 10 - Administrator - 192.168.10.0/24
VLAN 20 - HR - 192.168.20.0/24
VLAN 30 - IT - 192.168.30.0/24
VLAN 40 - Operation - 192.168.40.0/24
VLAN 50 - Guest Network - 192.168.50.0/24
VLAN 60 - Server - 192.168.60.0/24
VLAN 99 - Management - 192.168.99.0/24
VLAN 100 - Printer - 192.168.100.0/24

VLAN Suggested gateway
10 – Admin 192.168.10.1
20 – HR	192.168.20.1
30 – IT	192.168.30.1
40 – Operations	192.168.40.1
50 – Guest 192.168.50.1
60 – Server 192.168.60.1
99 – Management 192.168.99.1
100 – Printer 192.168.100.1

•IP Addressing Table

•Admin
-PC0 = DHCP Configured
-PC1 = 192.168.10.20
•HR
-PC2 = DHCP Configured
-PC3 = 192.168.20.20
•IT
-PC4 = DHCP Configured
-PC5 = 192.168.30.20
•Operation
-PC6 = DHCP Configured
-PC7 = 192.168.40.20
•Printer
-Printer0 = 192.168.100.10
-Printer1 = 192.168.100.20
•Server
-Campus Server = 192.168.60.10
