![[Screenshot 2026-12-07 at 1.08.56 PM.png]]
design once
- "instances - infrastructure
- network infrastructure becomes code![[Screenshot 2026-12-07 at 1.02.02 PM.png]]

connection
- VPN
- Virtual Private Cloud Gateway
- VPC Endpoint
	- direct connection between cloud provider network
![[Screenshot 2026-12-07 at 1.03.11 PM.png]]

VM Sprawl avoidance
- can become too easy to build instance bc click a button and it creates a server -> VP sprawl
- fix: formal process and documentation

VM Escape protection
- from inside of a VM, it can seem like there's no way out, self contained
- but there is, attackers escaping VM can have greater control to guest VMs and network
- ex. Pwn2Own 2017, escaped to host in VMware


Remote Access
VPN
- concentrator - encryption decryption access, often integrated into firewall
Types of VPN
- ![[Screenshot 2026-12-07 at 1.05.39 PM.png]]
- ![[Screenshot 2026-12-07 at 1.06.03 PM.png]]
- ![[Screenshot 2026-12-07 at 1.06.32 PM.png]]
- Full Tunnel. All traffic goes through VPN concentrator![[Screenshot 2026-12-07 at 1.06.49 PM.png]]
- Split tunnel. Traffic can be sent in scope and out of scope![[Screenshot 2026-12-07 at 1.07.23 PM.png]]


Remote Desktop
- RDP (use on Microsoft host), for Mac OS, Linux clients
- VNC (use on Mac or Linux host), RFB protocol
Gateway![[Screenshot 2026-12-07 at 1.08.45 PM.png]]
![[Screenshot 2026-12-07 at 1.09.02 PM.png]]


SSH
- encrypted tcp/22
- telnet look tcp/23

Cloud-hosted virtual desktop 
- VDI (virtual desktop interface)
- can access from almost any OS
- Virtual NIC - all communication in desktop is local to virtual desktop, no sensitive info sent from your local device

Security
Out-of-band Management
- devices at different sites
- connect a modem, 9 port or usb
- comm server connection. first connect to comm server then connect to interface![[Screenshot 2026-12-07 at 1.10.59 PM.png]]


Cloud Models
IaaS - Infrastructure /Hardware as a service
- outsourcing equipment
- still responsible for management (os, data, software) and security
- ex. web server providers
- ex. vms
SaaS - Software as a service
- no local installation, you dont make the software or manage anything
- data is managed by a third party
- ex. gmail, payroll
PaaS - Platform as a service
- someone handles the system and building blocks but you handle the development
- you don't control the data, people, infrastructure, or security
- ex. SalesForce.com, eCW
![[Screenshot 2026-12-07 at 1.17.05 PM.png]]

Cloud deployment models
- public - available over internet
- community - shared by orgs
- private - managed in your own data center
- hybrid - mix of public and private

DaaS - Desktop as a Service 
- ex. Virtual Desktop Infrastructure run on the cloud is DaaS
- your local device connects to a desktop in the cloud
- minimal hardware resource on your client to connect to DaaS
- needs bandwidth 
- ex. AWS

VMs
Host = computer you are runnning the vm on
Guest = the vm server running on host