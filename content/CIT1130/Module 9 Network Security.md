Firewalls, secure access policies, authentication protocols
Endpoint protection, MFA, VPN

Lab: Configuring switches, VLAN, and port aggregation (LACP protocol)

Videos:
Defense in Depth

Password Attacks
- sha256 hash

Wireless Encryption
WPA 
- RC4 with TKIP
- every packet gets unique 128 bit encryption key
- WPA 2 and WPA 3 
	- only people with the right key get to listen
- WPA 2 
	- wifi protected access ii
	- CCMP block cipher mode
	- AES encryption
	- MIC CBC-MAC (message integrity check)
- WPA 3
	- GCMP block cipher mode
		- galois
	- GCMP security services
		- AES data confidentialy
		- MIC with GMAC
- issues
	- WPA2 has a PSK brute force problem and can listen to a 4-way handshake to capture the hash password
- 256 bit key

CIA triad
- confidentiality
- integrity
- avaiability

on-path attack
- ARP poisoning. ARP has no security. Attack the ip
	- spoofing the destination address
- DNS poisoning. 
	- Modifies the DNS server
	- Modifies the client host file, takes precedent over dns queries
	- sends fake response to valid DNS request

Rogue DHCP
- no inherent security in DHCP
Rogue access point
- ex. add a wireless access point (ap) or enable wireless sharing in os
- safeguards: 802.1x network authentication

Authentication
RADIUS
- ethernet authentication
- routers, switches, firewalls
- server
- remote vpn access
- 802.1x network access
TACAS / TACAS+
- remote authentication protocol
- network devices
- probably a cisco device
LDAP
- protocol for reading writing directories over ip network
- used to update X.500 directories
- probably microsoft network
Kerberos
- network authentication protocol
- authenticate once, trusted by whole system. mutual trust between client and server
- SSO with Kerberos
- probably microsoft network
IEEE 802.1x
- port based network access control (NAC)
- can plug in ethernet to network but can't access (send or get data) until you authenticate
EAP 
- extensible authentication protocol
- integrates with 802.1x. 
- prevents access to network until authentication succeeds
- credentials checked against some other authentication service
- a framework

DDoS
- distributed denial of service, botnet
denial of service: overload the service
unintentional
- network dos, layer 2 loop without stp
- bandwidth dos, download huge linux distributions over dsl line
DDoS vs DRoS 
DRoS (reflective)
- uses third party servers
- spoofs target's ip address to get third party services like DNS servers to flood the victim with traffic
DDoS
- uses botnet 
Amplified
- send a looooot of data or data that requires a lot of processing

vlan hopping
- switch spoofing
	- no authentication required. 
	- evil: hacker pretends to be a switch. tells their laptop to send truck negotiation to the desired switch. the switch with automatic configuration then connects to the hacker's laptop which is pretending to be a switch = truck link to switch
		- circumvents VLAN segmentation that keeps VLANs from communication with each other
		- best practice: disable automatic configuration for switches
- double tagging
	- hacker crafts a packet that includes two VLAN tages
	- takes advantage of "native" VLAN configuration
	- first "native" VLAN tag is removed by first switch. then the hackers second fake tag is visible to the second switch which forwards the malware to the target. 
	- one-way. responses don't come back to the host. good for DoS

DoS attack
deauthentication / wireless dissassociation
On a wireless network
- 802.11 management frames. does everything for your wireless network (access points)
- OG wireless standards had no protection for these management frames
- disconnects device to the wireless network
Solution
- 802.11w
- encrypts management frames

Network hardening
https://www.youtube.com/watch?v=SbG3z1Pl8YY&t=151s
SNMP
- simple network management protocol: monitors and controls servers, switches, routers, firewalls, and other devices
- SNMPv3 adds encryption
Router Advertisement (RA) guard
- IPv6 includes RA guard. 
- a router receives router solicitation and device sends back RA 
- RA guard ensures you only receive RA from legit routers
Port security
- prevents unauthorized users from connecting to a switch and gaining access to the network
- based on source MAC address. 
- methods:
	- lock your MAC addresses
	- set max no. of source mac addresses
	- switch monitors the no. of unique mac addresses
ARP spoofing + Dynamic ARP inspecition (DAI)
- arp has no spoofing
- adds additional monitoring
- relies on DHCP snooping. makes a map of all devices on your network on what IP addresses are assigned to what MAC addresses
- uses chart to determine if ARP request is legit or evil
Control Plane Policing
Private VLAN
- port isolation
- ex. hotel room access is limited to internet connectivity
DHCP snooping
- switch creates a table of DHCP info. filters for invalid ip and dhcp info
Default VLAN
- assign unused interfaces to a dead-end VLAN

Cellular Standards
GSM
- global system for mobile communication
- AT&T and T-Mobile. Allowed for sim-swapping
- used multiplexing. allowed multiple users could communicate one tower using one frequency
CDMA
- code division multiple access
- not multiplexing, used a code to send lots of data at once. your code filtered out your data
- Verizon and Sprint
4G LTE
- converged GSM and CDMA providers
- supports download rates of 150 Mbit/s
5G
- 10GB / s
- cellular (mobile network) becomes comparable to wired network
- IoT impact
	- bandwidth not a constraint
	- huge data transfers
	- more cloud processing

IEEE Standards
802.1x- port-based nework access control (PNAC) for wireless networks
802.11n and 802.11ac - wifi standards for sending data ,"wireless LAN (wifi) physicial and data-link throughput"
802.3 - flow control for wired ethernet links

out-of-band management
- physically separate dedicated channel for admin to manage a network device
- does not rely on main data network
- can fix a problem even if primary network is down
in-band
- access device over SSH, Telnet, HTTPS, etc.


intrusion detection systems (IDS)
- SIEM security info and event management systems 
	- these systems collect and analyze data from IDS

NFGW 
- next gen firewall
- filters traffic AND blocks traffic

VoIP
- voice over internet protocol
- handles voice comms over ip networks

RADIUS
- AAA (authentication authorization and accounting) for network access

AAA model
- authenticate - verify data
- authorize - limits what a user can see
- accounting - logs what users do 
- (RADIUS, TACAS+)
- 