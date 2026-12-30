![[Screenshot 2026-12-03 at 4.13.16 PM.png]]
Subnetting
- splits IP address into 
1. Network id
2. subnet id
3. host id

TCP / IP protocol connects networks of different sizes and systemd of different types. To configure TCP/IP correctly, a device requires 1. IP address 2. subnet mask 3. default gateway. The 2. subnet mask divides an IP address into two parts (network + device/host)

Benefits:
- improves network performance and speed by dividing a network's broadcast domain to better control traffic flow
- reduces network traffic - traffic destined for a device in a subnet stays in that subnet. if a network had no subnets, every computer sees packets broadcasted from all computers and servers
- improves network security
- controls netowrk growth - subnet design
- easier network admin - networks have logical host limits vs ip address class limits. teams can be assigned to specific subnets

Determining Subnet size (class A, B, C subnetting)
1. powers of 2
	1. 255.255.254.0 - uses 23 bits for subnet mask = 32-23 = 9. 2^9 = 512. 512-2 = 510 available host addresses
	![[Screenshot 2026-12-03 at 1.26.31 PM.png]]
2. binary (boolean AND)![[Screenshot 2026-12-03 at 1.31.18 PM.png]]
3. magic number
	1. 256-last mask value = magic number
	![[Screenshot 2026-12-03 at 1.34.51 PM.png]]![[Screenshot 2026-12-03 at 1.35.39 PM.png]]![[Screenshot 2026-12-03 at 1.36.36 PM.png]]
	![[Screenshot 2026-12-03 at 1.42.53 PM.png]]
	![[Screenshot 2026-12-03 at 1.42.47 PM.png]]

Network Classes
OG IP address range uses 32-bits (4 billion addresses)

IPv4 Classes
1. A - big, up to 16,777,214 hosts (2^24-2)
2. B - mid size, up to 65,534 hosts (2^16-2)
3. C - small networks up to 254 hosts (2^8-2)
4. D - not important. multicasting
5. E - research and future

Address Space Allocation
NET ID = identifies local network
HOST ID = identifies local device on the local network
1. A
	1. Octet 1 = NET ID. 128 networks
	2. Octet 2-4 = Host ID. 16mil addresses per network
2. B
	1. Octet 1-2 = NET ID. 16,384 networks
	2. Octet 3-4 = Host ID
3. C
	1. Octet 1-3 = NET ID. 2 mil networks
	2. Octet 4 =Host ID

First Octet
1. A 
	1. decimal value: 1-126 
	2. no. of high order bits: 1
	3. binary value: 0
	4. ex. 00000001 to 01111110 
	5. 8 - 1 = 7 changeable bits
2. B
	1.  decimal value: 128-191
	2. no. of high order bits: 2
	3. binary value: 10
	4. ex. 10000000 to 10111111
	5. 16 - 2 = 14 changeable bits
3. C
	1. decimal value: 192-223
	2. no. of high order bits: 3
	3. binary value: 110
	4. ex. 11000000 to 11011111
	5. 24 - 3 = 21 changeable bits

Summary
![[Screenshot 2026-12-03 at 2.08.12 PM.png]]![[Screenshot 2026-12-03 at 2.08.25 PM.png]]![[Screenshot 2026-12-03 at 2.08.30 PM.png]]


IP Address Ranges and Default Subnet Mask
![[Screenshot 2026-12-03 at 2.08.53 PM.png]]



MAC Address vs Public IP address
Understanding the use of MAC addressing within a network and IP addressing outside of a network
- public IP address is like a home address, and MAC address is like each person's name inside of the house
- WAN routers just need the public address of your home's default gateway. they don't care who gets the web address request once the default gateway IP address is found


Addressing in Networking
- Home address changes if you move, SSN does not
- IP address changes if you move. MAC address does not

IPv6
- IANA administers IP addresses from Unallocated Address Number Pool
- the last /8 IPv4 address blocks are allocated to RIRs (regional internet registries) 
- RIRs administer locally from there
- IP address ranges go to ISPs
- ISPs assign to end user
- IANA -> RIR -> ISP -> you
- IPv6 = 128-bit in hexadecimal (0-9, a-f)
- 8 16-bit segments or 8 4-hex-digit segments
- 1XXX.2XXX.3XXX.4XXX.5XXX.6XXX.7XXX.8XXX.![[Screenshot 2026-12-03 at 2.20.06 PM.png]]
- Rule 1: compressed format. leading zeroes do not have to be written
- Rule 2: continuous string of >1 16-bit segments that are all zeros can be written ::
	- 2001:0db8:cafe:1111:0000:0000:0080:0100
	- 2001:db8:cafe:1111::80:100
- Rule 3: compressing multiple zero segments
	- ![[Screenshot 2026-12-03 at 2.23.55 PM.png]]

Types of IPv6
1. unicast - identifies a single node on a network. sends a single packet to a single destination
	1. global unicast - routable
	2. link local - not routable
	3. loopback and unique local addresses (private)
2. anycast
	1. assigned to more than one interface (usually different devices). 
	2. delivered to the closest interface when a packet is addressed to an anycast address. 
	3. can only be used by a device, not host. 
	4. cannot be used as the source of a IPv6 packet
3. multicast
	1. used by multiple hosts (same functionality as an IPv4 broadcast address)
	2. begins with FF
	3. sends one packet to multiple destinations

Structure
- network and subnetwork + interface ID
	- ![[Screenshot 2026-12-03 at 2.28.59 PM.png]]
- interface ID
	- ![[Screenshot 2026-12-03 at 2.29.44 PM.png]]
- routing / global prefix + subnet ID 
	- ![[Screenshot 2026-12-03 at 2.29.09 PM.png]]

Range
![[Screenshot 2026-12-03 at 2.30.02 PM.png]]

special cases![[Screenshot 2026-12-03 at 2.30.46 PM.png]]


IPv6 benefits
* more addresses - IoT devices and more technology
* better security, IPsec is integrated in IPv6
* better connectivty - IPv6 eliminates need for network address translation (NAT)
* more efficient packet processing - simpler package header

NAT Addresses
- inside local - my ip address from the inside pov
- inside global - my ip address from a global pov
- outside local 
- outside global
- ex. laptop (inside local) visits a website on the internet (with ip outside global). my router sends a request out using my laptop's public ip (inside global) and my network sees the website (outside local)
- usually outside local and outside global are the same unless a router or firewall changes it

SNAT, DNAT, 1-to-1 NAT
Port Forwarding - outside global accesses host inside a private network. needs to initate a session with an internal host on a specific port / protocol. all connection is established with the router's public ip address on a well known port, and thus. all traffic for the port is rewritten to address the internal private host

" SNAT is used to translate many private addresses from inside a network/subnet to a single public IP address to reach hosts outside. DNAT is used to redirect traffic using specific ports and protocols to an internal private network or host from outside public devices. 1-to-1 NAT is similar to DNAT, but is used to translate for all IP protocols and not specific ports. 1-to-1 NAT is a combination of both SNAT and DNAT for bi-directional traffic translations. "

SNAT
![[Screenshot 2026-12-03 at 4.13.23 PM.png]]

DNAT![[Screenshot 2026-12-03 at 4.13.30 PM.png]]