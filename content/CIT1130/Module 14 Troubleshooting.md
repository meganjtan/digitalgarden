Objectives: 
- Explain the importance of structured troubleshooting methodologies, including steps such as problem identification, hypothesis testing, and root cause analysis. (CO2)
- Use troubleshooting tools and techniques, such as ping, traceroute, and log analysis, to diagnose network problems. (CO1)
- Analyze and resolve common network issues, such as connectivity failures, misconfigurations, and performance bottlenecks. (CO2)
- Document troubleshooting processes and outcomes to improve future diagnostics and network maintenance. (CO4)

AAA through RADIUS and TACACS+


Physical Tools
Cable crimpers
- pinch connector onto a wire
- usually for UTP
- last step to connect RJ45 to ethernet cable
Punch down tool
- punch a wire into a wiring block
- 66 vs 110 block
Tone generator
- tells you where end of cable might be, wire tracing
- puts analog sound on wire, then use an inductive probe on the other end, like echolocation
Loopback plug
- tells you if physical port is workinng or not
- serial / rs232 9 or 25 pin, ethernet t1 fiber connections
- not crossover cables
TDR and OTDR
- (optical) time domain reflectometer
- copper / fiber
Cable tester
- simple wire map, tells you if you messed up wire pins
- really just to tell you if cables are connected, continuity
- for more complex problems, use TDR
Tap box
- intercepts network traffic and sends data to packet capture device
- passive - no power needed
- active - needs power source
- port mirror capability - SPAN switched port analyzer, software based
Fusion splicer
- connects two ends of fiber
Light meter
- tests fiber cable how much light goes through
Spectrum analyzer
- manages wireless access points (WAP)
- tells you if server or wireless network is the problem

https://www.youtube.com/watch?v=wHo-IpFblio
Common issues

Common wireless issues
**Overlapping channels**
![[Screenshot 2026-12-08 at 10.55.57 AM.png]]
1, 6, 11 are 20MHz apart but each channel is only 5MHz apart in 2.4GHz
![[Screenshot 2026-12-08 at 10.58.32 AM.png]]

**Attentuation**
- wireless signal gets weaker the further you get
- analyze with wifi analyzer

**wrong SSID**
- service set identifier
- might correct to the wrong access point (ap)

**Security mismatch**
- encryption on host and guest device need to be the same or compatible
- WPA 2 / 3 makes this super easy
- legacy devices can be issues
- migrate WEP to WPA 1/2/3

DDoS Client disassociation
- DoS takes advantage of older 802.11 frame transmission management
- the device never connects or keeps dropping from network
- disassociation frames never seen in a packet capture - solution: grab 802.11 frame from wireshark
- solution: remove device from network completely
- solution: upgrade to new 802.11 standard

Wireless Troubleshooting
Wireless signals
**RSSI** received signal strength indication 
- strength of received signal
- dBm decibel milliwatts
- -50dBm is great, -80dBm is worse
**EIRP** effective isotropic radiated power
- transmit strength + antenna gain - cable loss
- 2.4GHz, max EIRP = +36dBm or 4W
- regulated by FCC

AP association time
- track association metrics via SNMP
- channel utilization monitoring (once 100%, no more wireless frequency space)
- disable low speed support and configure for only fastest possible and or updated standards


https://www.youtube.com/watch?v=XfvBsCcJ500
https://www.youtube.com/watch?v=W0Sm8mKwNII

https://www.youtube.com/watch?v=OKI4CIItKK8

https://www.youtube.com/watch?v=IIlgojrwjB4