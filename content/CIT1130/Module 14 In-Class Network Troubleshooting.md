
osi model
1. physical
2. data link
3. network
4. transport
5. session
6. presentation
7. application

Troubleshooting
Layer 1 - Physical layer item, ex hardware / network media, solution; ping test
Layer 2 data link layer, ex. switch or mac address
Layer 3 network layer, router or ip address
Layer 4 transport layer, tcp or firewall

Troubleshooting: Start with Layer 1 then move up. 

Implementing a solution: Level 0 - 4 support
Level 0 - you look it up online
Level 1 - Basic troubleshooting, ex. account lockouts
Level 2 - in-depth troubleshooting of a networking device, ex. switch or router
Level 3 - experts and large-scale problem, ex. disaster recovery
Level 4 - support from vendor or service provider, ex. sev call, companies allow you to buy packages of support (24/7 vs 9-5, etc.)

Preventative Measures
Physical, ex. door lock
Logical, technical option, ex. intrusion prevention system
Administrative, ex. acceptable use policy

Employee training 
* ex. compliance
* ex. documentation, sops, continued company knowledge
"trouble ticket": a system to log, track, and resolve issues 

Problem Symptoms
Layer 1 
	Physical layer issue. 
	ex. no lights on network card
	Bounded media problem - not done anymore. Cables go up to 10gb so you don't have to bound them together. 
	Wireless connections are harder to diagnose. antenna polarization, asymmetric power (AP problems)
High Layers
	layer 2-4 = network (ex. router, switcher, firewall)
	layer 5-7 = service problem, sev call
Layer 2
	network card issue, very rare. if you think you have an issue here, it's usually the motherboard (the network card is usually in the motherboard. it might just be better to get a new laptop rather than replace the motherboard)
Layer 3
	ip config. tracing route, netstat, wireshark. all useful tools to troubleshoot
Layer 4
	certificate problems possibly, things that look at traffic patterns
	host based or network based firewall / ids / ips / proxy servy is blocking something
	certificate problem is a whole other issue. negotiation btw your device and another device about a cipher and encryption is clashing
	not common unless you have malware
DHCP , higher layers
	169 address (169.254.x.x). you're fucked. sev call
Fiber 
	OTDR, OSA - tools to fix troubleshoot. fluke meters. usually if they think a fiber cable is broken, they just replace it bc fiber cables are relatively cheap
Wireless
	apps allow you to analyze wireless connections  - wifi analyzer
Other tools
	wire map, TAP, multimeter
Software tools
	wireshark  - packet capture, protocol analyzer
	nmap - port scanner
	ip scanner
	wifi analyzer 
	bandwith speed tester - iperf
	netflow analyzer - usually only used for engineers, not really for casual testing. NDR type tool is a good alternative, helps you find norms for traffic behavior and find blindspots and blanks when they occur
	


![[Screenshot 2026-12-02 at 6.50.11 PM.png]]
Command line OP tools
* ping
* ipconfig
* tracert
* netstat
* route
Linux
* ip a 

Protocol specific tools![[Screenshot 2026-12-02 at 6.51.16 PM.png]]
used to check if something is wrong with network gear itself
just use wireshark

platform specific tools
ex. cisco cli

only use shielded twisted pair cables - it's only a bit more expensive than unshielded twisted pairs - stops emf. fire-rated shielded twisted pair cables are better bc they don't burn toxic![[Screenshot 2026-12-02 at 6.52.44 PM.png]]

reaching out to him about hacking events or learning or just chatting! 