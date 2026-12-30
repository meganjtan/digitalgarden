SAN - Storage Area Network
- looks and feels like a local storage device
- block-level device
- efficient read write
- needs a lot of bandwidth (connect across network)
- SANs sometimes have own network for best bandwidth
- no filesystem
- no OS
- no file-level storage access

NAS - network attached storage
- OS
- file-level storage
- file-system
- no integrated iSCSI targets

FC - Fibre channel
- high speed, 2- 4- 8- 16- GB
- fiber and copper options
- to connect, Fibre Channel Switch
	- server (initiator) - end user, needs a FC interface
	- storage (target) - connect using commands SCSI, SAS, SATA
- uses FCP fiber channel protocols

FCoE - fibre channel over ethernet
- no special hardware to connect to FC. 
- switch technology runs in one broadcast domain, does not send routable info
- ethernet protcols

iSCSI - internet small computer systems interface
- send SCSI commands over ip network
- standard by IBM and Cisco
- iSCSI drive looks like a local disk, like fibre channel

Documentation
Floor plans - patch pannels
Physical Network Maps - data flow![[Screenshot 2026-12-07 at 1.22.59 PM.png]]
Distribution frames - punch down blocks, patch panels, terminates all wires and cables for easier management, makes it easy when you need to extend all of your connections
Main Distribution Frame - MDF, central point in network, termination for WAN links and connects inside to outside, often the data center
Intermediate Distribution frame - IDF, ex. one floor, uplinks from MDF
![[Screenshot 2026-12-07 at 1.24.06 PM.png]]
![[Screenshot 2026-12-07 at 1.25.06 PM.png]]

Logical Network Maps - wan layout, application flow![[Screenshot 2026-12-07 at 1.25.25 PM.png]]

Cable Management
- ANSI/TIA/EIA 606 standard![[Screenshot 2026-12-07 at 1.25.51 PM.png]]
- ex. CB01-01A-D088
- CB01 - main facility
- 01A - floor 1, space a
- D088 - data port 88

Site Survey - wireless frequency mapping, identify ap (acces points)![[Screenshot 2026-12-07 at 1.26.34 PM.png]]