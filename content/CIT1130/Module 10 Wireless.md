![[Screenshot 2026-12-06 at 10.39.11 PM.png]]![[Screenshot 2026-12-06 at 10.26.09 PM.png]]![[Screenshot 2026-12-06 at 10.26.03 PM.png]]Wireless Technologies

Wifi 802.11
Wireless Specialty Networks (WSN) 802.15
Wireless Cellular Networks 802.16

wifi
- wifi = radio signal sent from wireless router to a nearby device
- factors of performance: transmission speed, transmission frequency, capacity, physical obstacles

802.11
speed / transmission frequency / range / reliability capacity
- a- 54 Mbps, 5GHz, 100m, single input single output (SISO)
	- more coverage
- b - 11Mbps max, 2.4GHz, 100m, SISO
	- consumer applications
- g - 54 Mbps, 2.4 GHz, 100m, SISo
	- backwards compatible with a, b
- n - 600 Mbps, 2.4 or 5 GHz, 100m, dual (DIDO)
- ac - 2.3 - 6.9 Gbps, 5GHz, 100m, single user multi input multi output (SU-MIMO)
	- SU MIMO uses multiple antennas to combine independent data streams to send more data 
- ax - 6.9 - 9.6 Gbps, 2.4 or 5 GHz, 100m, (MU-MIMO)
	- wifi 6. 8 devices per channel to download and upload, 37 clients per channel
- be - 30Gbps max, 2.4, 5, and 6 GHz, 100m, (MU-MIMO)
	- wifi 7, 16 devices per channel


WSN
- wireless personal area networks WPAN
- bluetooth
- IoT
- mesh networks
- body area networks
- wearables
bluetooth
- short range radio wave frequency
- no internet access needed
- 30ft
ultra wide band
- radio wave
- high frequencies
- motion and relative position
- smartphone, smartwatch, etc
zigbee
- low power, low data rate, close proximity
- 802.15.4
- smart home networks. 
- mesh![[Screenshot 2026-12-06 at 12.28.53 AM.png]]
zwave
- mesh network, radio waves
- another smart home networks
- ex. alexa

wireless cellular networks
- 802.16 = broadband wireless access **standards** for wireless metro area networks (WiMAX, WirelessMAN)
- 3G, 4G, 5G = each generation has a different network standards![[Screenshot 2026-12-06 at 12.43.05 AM.png]]


Signal Propagation, Interference, Frequency Ranges

Wifi Standards and Config - Frequency band selection

Securing wireless networks. WPA3, SSID management, securing access points

Troubleshooting Wireless Networking issues (connectivity, interference, signal strength challenges)


Wireless Security
https://www.youtube.com/watch?v=ThwWlZ3rbtM

- WPA
	- TKIP encryption
- WPA2
	- uses CCMP-AES encryption

- MAC Filtering, limits access through physical hardware address. network admin have to put in all accepted mac addresses
- easy to find working MAC addresses through wireless LAN analysis, then spoof them, wait them to leave, then configure your own device with that address

- client isolation
	- wireless devices on an access point / network can't communicate laterally with each other
	- ex. coffee shop, hotel
	- not ex. work
	- guest network, does not have access to internal private network

- authentication
	- open system, for guests in public spaces
	- WPA 2/3 Pre-Shared Key (PSK)
		- 256-bit key
	- WPA 2/3 802.1x (Enterprise)
		- authenticates users **individually** with an authentication server RADIUS database

- EAP extensible authentication protocol
	- framework
	- common on WPA 2 / 3
	- five EAP types
	- common to authenticate networks using 802.1x

- geofencing
	- no international or hawaii

- captive portal
	- authentication to a network. if your device is listed on an access table as an allowed device, then you get routed to the captive portal to authenticate with username and password

- IoT security
	- best practice = segmented from private network
	- use a separate VLAN or guest network, not DMZ or screened-subnet bc guest network only has outbound access and is not connected to the internet

DNS overview
DNS
- domain name system
- domain name -> ip address
- distributed database, lots of DNS servers, 13 root server clusters
- lots of top-level domains (gTLDs) ex. .com, .org. net. 
- country top-level domains (ccTLDs) ex. .us, .ca
![[Screenshot 2026-12-06 at 10.26.15 PM.png]]
FQDN - fully qualified domain name
![[Screenshot 2026-12-06 at 10.26.46 PM.png]]
- the name
Internal DNS
- managed on internal servers, run by local IT team
- contains internal DNS info
- run on own DNS service 
External DNS
- third-party, doesn't keep internal dns info
- ex. google dns, quad9
Recursive dns queries
- send request to local dns server which then tries to find ip address and reports back what it finds. the local dns server keeps a cache to be faster in future![[Screenshot 2026-12-06 at 10.29.01 PM.png]]
iterative dns queries
- do the queries yourself to dns servers, no shared dns server cache, cache is local![[Screenshot 2026-12-06 at 10.29.18 PM.png]]
authority
non authoritative
- dns answer came from a cache, not from the og server, if changed then answer might be wrong
TTL
- time to live
- all dns answers have a ttl, specifies how long a cache is valid
- configured on authoritative server
forward lookups
- perform these to dns server. give the dns server a FQDN and they give you an ip address
reverse lookup
- reversed. ip address -> FQDN


DHCP
- IPv4 address config used to be manual. IP address, subnet mask, default gateway, DNS servers, NTP servers, etc.
- manual config sucks
- DHCP - dynamic host config protocol
	- automatic ip config for almost all devices
	- recognizes when ip address leases are over and reassign them to new devices
Config
- ip address
- subnet mask
- lease duration
- other options: dns server, default gateway, voip servers
Renewal
- T1 timer renewal (50% of lease time default)
	- checks in with lending DHCP server to renew ip address
- T2 timer rebinding (87.5%, 7/8th)
	- if og dhcp server is down, tries to rebind with any dhcp server
DHCP Process
1. Discover
	- send a request via a port![[Screenshot 2026-12-06 at 10.33.41 PM.png]]
2. Offer
	1. sent out as a broadcast because can't unicast that message to sam's computer yet bc they don't have an ip address
	2. the offer broadcast message is seen by everyone on network![[Screenshot 2026-12-06 at 10.34.25 PM.png]]
3. Request
	1. DHCP offer does contain an ip address, but sam's computer first needs to send a request to say that the ip address looks good and that they want to use it![[Screenshot 2026-12-06 at 10.35.25 PM.png]]
4. Acknowledgement
	1. broadcast message sent from dhcp server again![[Screenshot 2026-12-06 at 10.36.12 PM.png]]

All sent through broadcast. Broadcast can't be sent through routers
- limited communication range due to using IPv4 broadcast domain
Large networks
- con: don't want to put a DHCP server on every local subnet
- fix: multiple servers for scalability (load) and redundancy and still provide a way for all devices to access them
- fix: DHCP relay / IP helper function
	- relays message from broadcast to a local DHCP server
5. DHCP relay
	1. configs router. tells router if they ever receive a DHCP message, send it to the correct DHCP![[Screenshot 2026-12-06 at 10.39.20 PM.png]]
6. Discover with DHCP relay
	1. Jack's computer does not realize that a DHCP relay happened
	2. source address is changed to the router's ip address![[Screenshot 2026-12-06 at 10.39.53 PM.png]]![[Screenshot 2026-12-06 at 10.40.46 PM.png]]![[Screenshot 2026-12-06 at 10.40.28 PM.png]]


DNS Record Types
Resource Records
- database records of domain name services
- > 30
SOA Record (Start of Authority)
- describes dns zone details
- structure (name of zone, serial number, refresh, retry, expiry time frames, TTL)
- beginning of dns config
AAAA (Address records)
- defines ip address of a host
- the most popular query
- A = IPv4
- AAAA = Ipv6
CNAME
- canonical name
- when one ip address handles multiple services (ex. chat, ftp, www)
SRV 
- service records
- to find a specific service
- where is the windows domain controller? VoIP?
MX
- mail exchanger record
- determines host name for the mail server. not an ip address, a name
NS
- name server records
- lists name servers for a domain, ns records will point to the name of the server![[Screenshot 2026-12-06 at 10.51.49 PM.png]]
PTR
- pointer record
- reverse of an A or AAAA record
TXT
- text records
- human-readable text info, useful publi info
- SPF protocol (Sender Policy Framework)
	- prevents mail spoofing
	- mail servers check that incoming mail come from authorized host
- DKIM
	- "domain keys identified mail"
	- digitally signs outgoing mail
	- validated by mail server, not seen by end user
	- put public key in DKIM TXT record![[Screenshot 2026-12-06 at 10.57.14 PM.png]]
Zone Transfers
- replicate a DNS database
- primary DNS server has a copy of the zone info
- full zone transfers can be a security risk bc attackers can use data as reconnaissance
- triggered by referencing serial number


Wireless Standards
- 802.11, networking![[Screenshot 2026-12-06 at 11.06.16 PM.png]]

NTP (Network Time Protocol)
- affects switches, routers, firewalls, servers, workstations, everything
- synchronizes clocks
NTP clients and servers
- NTP servers - udp/123 - responds to requests from clients - doesn't modify the client's time
NTP client
- requests time updates from NTP servers
NTP client / server
- requests time updates from ntp server
- responds to time requests from other ntp clients
NTP strategy
- delegating clients, servers, client / servers
NTP stratum layers
- Stratum 0 - super accurate
- Stratum 1 - synced to stratum 0, primary time servers


Wireless Tech
IBSS "independent basic service set"
Ad hoc
- allows two devices to talk directly without a switch or router using 802.11. no access point 
SSID BSSID
- "service set identifier"
- gives wireless network an id
- BSSID - hardware address - MAC address
- Attackers can capture packets transmitted over the network and read the SSID from them in legitimate ways.
- Disabling SSID broadcast hides network name from passerbies and spotting wifi
Antennas
- Number of antennas. 802.11n 802.11ac 802.11ax
- antennas on ap x antennas on client : number of streams
- 2x2:2, 3x3:2, 4x4:4
MIMO / MU-MIMO
- 802.11ax introduces OFDMA orthogonal frequency-division multiple access
	- sends multiple streams of data, breaks those streams into smaller pieces and only sends devices data. 
	- result: devices can receive exactly the right amount of data![[Screenshot 2026-12-06 at 11.21.06 PM.png]]


2.4GHZ
Channels 1 - 11
20MHz channels wide
Each channel number is 5MHz apart

