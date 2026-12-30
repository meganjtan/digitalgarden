Network Ports. There are # 0 - 65,535 ports. 
- TCP UDP use a 16-bit headers to store port number.
- 2^16 = 65,356.
- 00000000 00000000 = 0
- 11111111 11111111 = 65,535
Used by TCP and UDP to route in / outgoing traffic to the right program and service on a device

IP address = street address
Port = apartment number 

The port number hands the data to the right app on a device (ex. mail client, web browser, etc.)

Port numbers are paired with transport protocols (TCP or UDP). For example, TCP 443 is a transportation endpoint.

TCP vs UDP![TCP handshake versus UDP transfer, AI generated](https://encrypted-tbn3.gstatic.com/licensed-image?q=tbn:ANd9GcQb27eiyt935Uf4O0OaCD_rwG3qVIKPh9549xbUyMS-HMCRUdqnaRIJaRs8u1aCWclEEwt8oQ7nr2MrHso)
TCP:
- 3 way handshake
- syn, syn-ack, ack
- guaranteed delivery. missing segments are detected and retransmitted
- exact byte order using sequence numbers
- large header, added latency (20 byte minimum)
- accuracy > latency
- ex. http / https, file transfer (FTP, SFTP), email (SMTP, IMAP, POP3), remote terminals (SSH)
UDP
- no setup or teardown or handshakes. just raw dogs your data
- small header (8 bytes)
- speed > accuracy
- ex. live a/v, marvel rivals

Common Ports
1. Port 20 / 21: transfer files, FTP (tcp)
	1. 21 = control commands
	2. 20 = data transfer

2. Port 22: remote cli, SSH (tcp)

3. Port 25: relays outbound email, SMTP (tcp)

4. Port 53: domain names to IP, DNS (udp, tcp)
5. Port 67 / 68: assigns ip addresses and config network settings, DHCP (udp)

6. Port 80: HTTP, (tcp)
7. Port 443: HTTPS (tcp)

8. Port 993: IMAPS, syncs email (tcp)
9. Port 995: POP3S, downloads email (tcp)

10. Port 3389: RDP, remote desktop, (tcp, udp)

![[Screenshot 2026-12-04 at 5.51.07 PM.png]]

Special Ports
No. # 0: Wildcard, assign any available ephemeral port
No. # 1-1023: Reserved for services
- HTTP = 80
- HTTP = 443
- SSH = 22
No. # 1024-49151: App and vendor specific
No. # 49152 - 65535: Ephemeral dynamic ports. Temporarily assigned by os on client side
