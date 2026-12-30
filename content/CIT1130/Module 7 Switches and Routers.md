![[Screenshot 2026-12-05 at 2.57.22 PM.png]]![[Screenshot 2026-12-05 at 2.27.49 PM.png]]VLAN
Trunking

Routing Basics

NAT/PAT

Routing / Switching
- Traffic Segmenation
- VLAN
- Inter-VLAN

VLAN (Virtual LAN)
- logically separating a group of devices connected to the switching infrastructure into a separate network or broadcast domain
- devices then only talk to those in their group and not other devices in the same physically connected network
- switch ports get assigned a specific VLAN
- tl;dr segmenting devices in the same network
- isolates and contains broadcast traffic into logical traffic patterns - reduces broadcast traffic in LAN + allows for config flexibility
- **switches** are used to implement VLANS
- **router** is needed to provide VLAN-VLAN connection
- individual VLANs don't connect to other VLANS
- MAC address = hardware address. identifies devices on a vlan
![[Screenshot 2026-12-05 at 2.22.52 PM.png]]


Creating VLAN
1. VLAN Database - VLAN numbers and names
	1. Note: Ports not assigned belong to VLAN1
	2. Note: Each VLAN uses a different IP network address

2. Option 1: Manually assign switch ports to VLAN
![[Screenshot 2026-12-05 at 2.27.28 PM.png]]
3. Option 2: Port assignments automatically assigned based on MAC address
![[Screenshot 2026-12-05 at 2.27.49 PM.png]]

Static VLAN
- "**port-based" VLAN**
- requires manual assignment of switch ports to a virtual network
- once a port is assigned, it will always be a part of that VLAN

Dynamic VLAN
- based on **device**, not port location
- **MAC-based VLAN**
- requires central server "VLAN Member Policy Server". Contains the database of MAC addresses + associated VLANs

VLAN Trunks
- For VLANs on one switch to communicate with VLANs on a different switch, the switches must configured with **TRUNK ports**
- **trunk port**: port that allows all VLAN traffic all the time. uses "**tagging**" (VLAN identification process) to direct traffic to the correct VLAN ports on each switch
- tl;dr allows VLANs on different switches to talk to each other![[Screenshot 2026-12-05 at 2.32.53 PM.png]]

VLAN Tagging
- VLAN tag = 4bytes
- "**frame tagging**" helps identify packets traveling through trunks
- IEEE 802.1q frame tagging standard
	- identifies VLAN destination of frames crossing trunk lines
	- supports up to 4096 VLANs
- frame traveling the trunk has a special VLAN. when it arrives, the VLAN tag is removed and then it proceeds to the correct access link port according to the switch table
	- tl;dr receiving end switch doesn't know any VLAN info

interVLAN routing
- allows hosts on separate vlans to communicate 
1. Option 1: physical connection. sucks
	1. each VLAN on the switch needs a cable connected to router![[Screenshot 2026-12-05 at 2.41.01 PM.png]]
2. Option 2: trunk 
	1. ![[Screenshot 2026-12-05 at 2.41.17 PM.png]]
3. Option 3: interVLAN routing. most widely used
	1. ![[Screenshot 2026-12-05 at 2.41.53 PM.png]]


Network Address Translation. 
- NAT - allows IPv4 to exceed 4 billion address capacity
- NAT allows multiple devices within the private network (home) to access the internet via public address at the same time
![[Screenshot 2026-12-05 at 2.44.08 PM.png]]
process:
1. setup router a private ip address
2. create an ip address pool
3. enable nat on router
![[Screenshot 2026-12-05 at 2.47.20 PM.png]]

hello
1. Router converts private address to public ip
2. Private network only has one public ip address assigned by ISP
	1. router adds a unique port number and saves this information to its NAT forwarding table
3. Remote server sends reply back. Router checks NAT table to send data to device in private network

what about multiple requests sent from one device?
- PAT (port address translation)
- the port is also saved
- port security on an ethernet switch
	- port-by-port mac address filtering

![[Screenshot 2026-12-05 at 2.57.30 PM.png]]


Routing Basics
- subnetting requires routers
- router applies subnet mask to the ip address to determine the network address for each interface![[Screenshot 2026-12-05 at 2.59.35 PM.png]]
	- Full Class C beginnings are the same as is the subnet mask
	![[Screenshot 2026-12-05 at 3.00.50 PM.png]]![[Screenshot 2026-12-05 at 3.01.39 PM.png]]

256 - digit
increments of result
