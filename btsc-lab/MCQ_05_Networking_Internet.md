# 🌐 MCQ Practice — Subject 5: Networking & Internet
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What does OSI stand for?

- A) Open System Interconnection
- B) Open Software Integration
- C) Operating System Interface
- D) Open Source Internetworking

**Answer: A**
**Explanation:** OSI (Open System Interconnection) model, developed by ISO, is a conceptual framework describing how different network protocols interact in 7 layers. Layers (bottom to top): Physical, Data Link, Network, Transport, Session, Presentation, Application. Mnemonic: "Please Do Not Throw Sausage Pizza Away."

---

**Q2.** Which layer of the OSI model is responsible for routing packets between networks?

- A) Data Link Layer (Layer 2)
- B) Network Layer (Layer 3)
- C) Transport Layer (Layer 4)
- D) Application Layer (Layer 7)

**Answer: B**
**Explanation:** The Network Layer (Layer 3) handles logical addressing (IP addresses) and routing — determining the best path for packets to travel from source to destination across multiple networks. Devices: Routers. Protocols: IP, ICMP, ARP, OSPF, RIP.

---

**Q3.** Which device operates at the Data Link Layer (Layer 2)?

- A) Hub
- B) Router
- C) Switch
- D) Repeater

**Answer: C**
**Explanation:** Switches operate at Layer 2 (Data Link) — they use MAC addresses to forward frames within a LAN. Routers operate at Layer 3 (Network) — use IP addresses. Hubs operate at Layer 1 (Physical) — dumb repeaters, broadcast to all ports. Repeaters also at Layer 1, just amplify signals.

---

**Q4.** What protocol is used to assign IP addresses automatically to devices?

- A) DNS
- B) DHCP
- C) FTP
- D) SNMP

**Answer: B**
**Explanation:** DHCP (Dynamic Host Configuration Protocol) automatically assigns IP addresses, subnet masks, default gateways, and DNS server addresses to network devices. DHCP DORA process: Discover, Offer, Request, Acknowledge. Default port: 67 (server), 68 (client). Operates at Application Layer.

---

**Q5.** What is the default port number for HTTP?

- A) 21
- B) 22
- C) 80
- D) 443

**Answer: C**
**Explanation:** HTTP (HyperText Transfer Protocol) uses port 80. HTTPS (HTTP Secure) uses port 443. Common ports: FTP (20/21), SSH (22), Telnet (23), SMTP (25), DNS (53), HTTP (80), HTTPS (443), RDP (3389), MySQL (3306).

---

**Q6.** The Transport Layer provides which services?

- A) Physical transmission of bits
- B) Logical addressing and routing
- C) End-to-end communication, segmentation, error control, flow control
- D) Session establishment and termination

**Answer: C**
**Explanation:** Transport Layer (Layer 4): End-to-end communication between applications. Protocols: TCP (reliable, connection-oriented, error checking, flow control, congestion control) and UDP (unreliable, connectionless, fast). Provides: segmentation/reassembly, port numbers (application identification), multiplexing.

---

**Q7.** What does TCP stand for?

- A) Transfer Control Protocol
- B) Transmission Control Protocol
- C) Terminal Communication Protocol
- D) Total Control Protocol

**Answer: B**
**Explanation:** TCP (Transmission Control Protocol) is a connection-oriented, reliable protocol at the Transport Layer. Features: 3-way handshake (SYN-SYN/ACK-ACK), guaranteed delivery, ordered data, error recovery, flow control (sliding window), congestion control. Used for HTTP, HTTPS, FTP, SMTP, SSH.

---

**Q8.** The TCP 3-way handshake sequence is:

- A) SYN → ACK → SYN/ACK
- B) SYN → SYN/ACK → ACK
- C) ACK → SYN → SYN/ACK
- D) SYN/ACK → SYN → ACK

**Answer: B**
**Explanation:** TCP 3-way handshake: 1) Client sends **SYN** (synchronize — want to connect). 2) Server responds with **SYN/ACK** (acknowledge SYN + my own SYN). 3) Client sends **ACK** (acknowledge server's SYN). Connection established. Connection termination uses 4-way: FIN → ACK → FIN → ACK.

---

**Q9.** Which protocol provides unreliable, connectionless data transfer?

- A) TCP
- B) HTTP
- C) UDP
- D) FTP

**Answer: C**
**Explanation:** UDP (User Datagram Protocol) is connectionless and unreliable — no handshake, no guaranteed delivery, no ordering, no error recovery. Faster and lower overhead than TCP. Used when speed > reliability: video streaming, online gaming, VoIP, DNS queries, DHCP.

---

**Q10.** What is the purpose of DNS?

- A) Assign IP addresses to devices
- B) Translate domain names to IP addresses
- C) Route packets between networks
- D) Encrypt web traffic

**Answer: B**
**Explanation:** DNS (Domain Name System) translates human-readable domain names (google.com) to machine-readable IP addresses (142.250.183.206). Hierarchy: Root DNS servers → TLD servers (.com, .org) → Authoritative name servers. Default port: 53. Uses UDP for queries, TCP for zone transfers.

---

**Q11.** Class C IPv4 addresses support how many host addresses per network?

- A) 254
- B) 256
- C) 65,534
- D) 16,777,214

**Answer: A**
**Explanation:** Class C: Network /24 (255.255.255.0), 8 bits for hosts = 2⁸ - 2 = 254 hosts (subtract 2: network address and broadcast). Class A: 2²⁴-2 = ~16M hosts. Class B: 2¹⁶-2 = 65,534 hosts. Class C range: 192.0.0.0 – 223.255.255.255.

---

**Q12.** What is the loopback address in IPv4?

- A) 0.0.0.0
- B) 127.0.0.1
- C) 192.168.0.1
- D) 255.255.255.255

**Answer: B**
**Explanation:** 127.0.0.1 (loopback/localhost) refers to the device itself. Pinging 127.0.0.1 tests the network stack without sending traffic to the network. Entire 127.0.0.0/8 block is reserved for loopback. 0.0.0.0 = "this host on this network" / wildcard. 255.255.255.255 = limited broadcast.

---

**Q13.** What does CIDR stand for?

- A) Classless InterDomain Routing
- B) Classful Internet Domain Routing
- C) Common Internet Data Routing
- D) Centralized Internet Device Registry

**Answer: A**
**Explanation:** CIDR (Classless Inter-Domain Routing) notation expresses IP address and subnet mask together: e.g., 192.168.1.0/24 means 24 bits are network bits. Introduced to replace classful addressing and reduce routing table sizes through route aggregation (supernetting).

---

**Q14.** How many IPv6 bits are used to represent an address?

- A) 32 bits
- B) 64 bits
- C) 128 bits
- D) 256 bits

**Answer: C**
**Explanation:** IPv6 uses 128-bit addresses, allowing 2¹²⁸ ≈ 3.4 × 10³⁸ unique addresses — vastly more than IPv4's 2³² ≈ 4.3 billion. Written as 8 groups of 4 hex digits, separated by colons: 2001:0db8:85a3:0000:0000:8a2e:0370:7334. Created to solve IPv4 address exhaustion.

---

**Q15.** Which protocol is used to send email?

- A) IMAP
- B) POP3
- C) SMTP
- D) FTP

**Answer: C**
**Explanation:** SMTP (Simple Mail Transfer Protocol) sends email (port 25, or 587 for submission). IMAP (Internet Message Access Protocol, port 143/993) retrieves email while keeping it on server. POP3 (port 110/995) downloads and removes email from server. SMTP pushes; IMAP/POP3 pulls.

---

**Q16.** What is the full form of MAC address?

- A) Machine Access Code
- B) Media Access Control address
- C) Memory Address Control
- D) Managed Access Configuration

**Answer: B**
**Explanation:** MAC (Media Access Control) address is a 48-bit (6-byte) hardware identifier assigned to network interfaces. Written as 6 hex pairs: AA:BB:CC:DD:EE:FF. First 3 bytes = OUI (Organizationally Unique Identifier, identifies manufacturer). Last 3 bytes = device-specific. Operates at Layer 2 (Data Link).

---

**Q17.** Which network topology has every device connected to a central hub or switch?

- A) Ring
- B) Bus
- C) Star
- D) Mesh

**Answer: C**
**Explanation:** Star topology: All devices connect to a central hub/switch. Advantages: Easy to add/remove devices, failure of one device doesn't affect others, easy troubleshooting. Disadvantage: Single point of failure (central hub/switch). Most common topology in modern LANs.

---

**Q18.** What does the acronym HTTP stand for?

- A) HyperText Transfer Protocol
- B) High Transfer Text Protocol
- C) HyperText Transmission Protocol
- D) Hosted Text Transfer Protocol

**Answer: A**
**Explanation:** HTTP (HyperText Transfer Protocol) is the protocol for transmitting web pages. Operates at Application Layer (Layer 7). Stateless protocol — each request is independent. HTTP methods: GET (retrieve), POST (submit), PUT (update), DELETE (remove), HEAD (headers only). HTTPS adds TLS encryption.

---

**Q19.** What is NAT (Network Address Translation)?

- A) Translating domain names to IP addresses
- B) Translating private IP addresses to a public IP address for internet access
- C) Assigning IP addresses automatically
- D) Encrypting network traffic

**Answer: B**
**Explanation:** NAT translates private IP addresses (used inside a LAN: 192.168.x.x, 10.x.x.x) to a public IP address when communicating over the internet. Allows many devices to share one public IP. Types: Static NAT (1-to-1), Dynamic NAT (many-to-pool), PAT/Masquerade (many-to-one using port numbers).

---

**Q20.** What is the private IP address range for Class C?

- A) 10.0.0.0 – 10.255.255.255
- B) 172.16.0.0 – 172.31.255.255
- C) 192.168.0.0 – 192.168.255.255
- D) 169.254.0.0 – 169.254.255.255

**Answer: C**
**Explanation:** Private IP ranges (RFC 1918): Class A: 10.0.0.0/8, Class B: 172.16.0.0/12 (172.16-172.31), Class C: 192.168.0.0/16. These are not routable on the public internet. APIPA (Automatic Private IP Addressing): 169.254.0.0/16 — self-assigned when DHCP fails.

---

**Q21.** The Data Link Layer is divided into two sub-layers. They are:

- A) TCP and UDP
- B) HTTP and FTP
- C) LLC (Logical Link Control) and MAC (Media Access Control)
- D) Physical and Network sub-layers

**Answer: C**
**Explanation:** Data Link Layer (Layer 2) sub-layers: LLC (Logical Link Control) — handles flow control, error control, identifies upper-layer protocol. MAC (Media Access Control) — handles physical addressing (MAC addresses), access to shared medium (CSMA/CD). Ethernet primarily uses MAC.

---

**Q22.** What is a subnet mask used for?

- A) Protect network from hackers
- B) Determine which part of an IP address is the network ID and which is the host ID
- C) Assign IP addresses to devices
- D) Encrypt network traffic

**Answer: B**
**Explanation:** A subnet mask distinguishes the network portion from the host portion of an IP address. Example: IP 192.168.1.100, mask 255.255.255.0 (/24) — the first 24 bits (192.168.1) are network, last 8 bits (.100) are host. AND the IP with mask to get the network address.

---

**Q23.** What is the maximum number of hosts in a /26 subnet?

- A) 64
- B) 62
- C) 30
- D) 126

**Answer: B**
**Explanation:** /26 subnet: 32 - 26 = 6 host bits. 2⁶ = 64 total addresses. Subtract 2 (network address + broadcast) = **62 usable hosts**. Quick formula: 2^(32-prefix) - 2. /28 = 14 hosts, /27 = 30 hosts, /26 = 62 hosts, /25 = 126 hosts, /24 = 254 hosts.

---

**Q24.** Which layer of the OSI model handles encryption and data format conversion?

- A) Session Layer
- B) Presentation Layer
- C) Application Layer
- D) Transport Layer

**Answer: B**
**Explanation:** Presentation Layer (Layer 6): Handles data translation, formatting, encryption/decryption, and compression. Translates data between application format and network format. Examples: SSL/TLS encryption, JPEG/MPEG compression, ASCII/Unicode conversion. Also called "syntax layer."

---

**Q25.** What is the purpose of ARP (Address Resolution Protocol)?

- A) Resolve domain names to IP addresses
- B) Resolve IP addresses to MAC addresses on the local network
- C) Assign IP addresses to devices
- D) Route packets between networks

**Answer: B**
**Explanation:** ARP resolves IPv4 addresses to MAC addresses on the local network. When a device knows destination IP but not MAC, it broadcasts an ARP request "Who has IP X? Tell me your MAC." The owner replies with its MAC. ARP cache stores recent mappings. RARP (Reverse ARP) does the opposite.

---

**Q26.** Which protocol is used to detect errors in IP packet routing?

- A) TCP
- B) ICMP
- C) UDP
- D) ARP

**Answer: B**
**Explanation:** ICMP (Internet Control Message Protocol) works with IP to send error messages and operational information. Used by: ping (echo request/reply), traceroute (TTL exceeded messages), "Destination unreachable", "Time exceeded." Not for data transport. ICMP is part of the Network Layer.

---

**Q27.** What does "bandwidth" measure in networking?

- A) The distance data travels
- B) The maximum rate of data transfer in a network link (bits per second)
- C) The time for a packet to travel from source to destination
- D) The number of devices on a network

**Answer: B**
**Explanation:** Bandwidth = maximum data transfer rate of a network link, measured in bps, Kbps, Mbps, Gbps. Latency = time for a packet to travel from source to destination (measured in milliseconds). Throughput = actual data transfer rate achieved (usually less than bandwidth). Latency ≠ Bandwidth.

---

**Q28.** WPA3 is the latest standard for:

- A) Wired Ethernet security
- B) Wi-Fi network security
- C) VPN encryption
- D) Bluetooth security

**Answer: B**
**Explanation:** WPA3 (Wi-Fi Protected Access 3) is the latest Wi-Fi security standard. WPA3 advantages over WPA2: uses SAE (Simultaneous Authentication of Equals) instead of PSK, more resistant to offline dictionary attacks, forward secrecy. WEP (broken), WPA (broken), WPA2 (widely used), WPA3 (current standard).

---

**Q29.** What is the function of a router?

- A) Connect devices within the same LAN using MAC addresses
- B) Forward packets between different networks using IP addresses
- C) Amplify network signals
- D) Assign MAC addresses to devices

**Answer: B**
**Explanation:** Router operates at Layer 3 (Network), forwards packets between networks using routing tables and IP addresses. Makes intelligent path decisions. Routers connect LANs to WANs, and different subnets to each other. Switch (Layer 2) connects devices within a LAN using MAC addresses.

---

**Q30.** Which Wi-Fi standard provides the highest theoretical speed?

- A) 802.11b (Wi-Fi 1)
- B) 802.11g (Wi-Fi 3)
- C) 802.11n (Wi-Fi 4)
- D) 802.11ax (Wi-Fi 6)

**Answer: D**
**Explanation:** Wi-Fi standards: 802.11b = 11 Mbps (2.4GHz), 802.11g = 54 Mbps (2.4GHz), 802.11n (Wi-Fi 4) = 600 Mbps, 802.11ac (Wi-Fi 5) = 6.9 Gbps, 802.11ax (**Wi-Fi 6**) = 9.6 Gbps — highest speed, operates on 2.4 and 5 GHz, improved for dense environments.

---

**Q31.** What is the purpose of a firewall?

- A) Boost network speed
- B) Monitor and filter incoming/outgoing network traffic based on security rules
- C) Assign IP addresses to devices
- D) Resolve domain names

**Answer: B**
**Explanation:** A firewall monitors and controls network traffic based on predefined security rules. Can be hardware or software. Types: Packet filter (stateless, checks IP/port), Stateful inspection (tracks connections), Application-layer/WAF (inspects content), Next-Gen (deep packet inspection + IPS). First line of network defense.

---

**Q32.** In which layer of the TCP/IP model does HTTP operate?

- A) Network Access Layer
- B) Internet Layer
- C) Transport Layer
- D) Application Layer

**Answer: D**
**Explanation:** TCP/IP model has 4 layers: Application (HTTP, FTP, DNS, SMTP), Transport (TCP, UDP), Internet (IP, ICMP, ARP), Network Access/Link (Ethernet, Wi-Fi). The OSI Presentation, Session, and Application layers all map to the TCP/IP Application layer.

---

**Q33.** What is a VLAN (Virtual LAN)?

- A) A LAN that uses wireless connections only
- B) A logical grouping of network devices that appears as a single LAN regardless of physical location
- C) A type of internet connection
- D) A virtual network for cloud computing

**Answer: B**
**Explanation:** VLAN logically segments a physical network into multiple virtual networks. Devices in the same VLAN communicate as if on the same physical network, even if connected to different switches. Benefits: security isolation, reduced broadcast domains, flexible organization. Configured on managed switches.

---

**Q34.** What does FTP stand for and what is its port?

- A) Fast Transfer Protocol; port 80
- B) File Transfer Protocol; ports 20 (data) and 21 (control)
- C) File Transfer Protocol; port 25
- D) Fast Text Protocol; port 21

**Answer: B**
**Explanation:** FTP (File Transfer Protocol) transfers files between client and server. Uses two connections: port 21 for control commands (login, directory listing, file commands) and port 20 for actual data transfer. FTPS = FTP over TLS. SFTP = SSH File Transfer Protocol (different protocol, port 22). Both secure alternatives to plain FTP.

---

**Q35.** The "ping" command uses which protocol?

- A) TCP
- B) UDP
- C) ICMP
- D) ARP

**Answer: C**
**Explanation:** ping uses ICMP (Internet Control Message Protocol) Echo Request/Reply messages to test connectivity. `ping destination` sends ICMP Echo Requests; if the destination is reachable, it replies with ICMP Echo Replies. Shows round-trip time (latency) and packet loss. Part of network troubleshooting toolkit.

---

**Q36.** What is the range of "well-known ports"?

- A) 0 – 1023
- B) 1024 – 49151
- C) 49152 – 65535
- D) 0 – 65535

**Answer: A**
**Explanation:** Port ranges: Well-known ports: 0–1023 (reserved for system services: HTTP-80, HTTPS-443, FTP-21, SSH-22, DNS-53). Registered ports: 1024–49151 (registered for specific applications: MySQL-3306, PostgreSQL-5432). Dynamic/Ephemeral ports: 49152–65535 (used by clients for outgoing connections).

---

**Q37.** Which topology provides the highest redundancy but is the most expensive?

- A) Star
- B) Ring
- C) Bus
- D) Mesh (Full Mesh)

**Answer: D**
**Explanation:** Full mesh topology: Every device is connected to every other device. n nodes require n(n-1)/2 connections. Highest fault tolerance (multiple paths between any two nodes). Extremely expensive for large networks. Partial mesh is a compromise. Used in WAN/core infrastructure.

---

**Q38.** What is the role of HTTPS?

- A) Faster version of HTTP
- B) HTTP over TLS — provides encrypted, authenticated communication
- C) HTTP for mobile devices
- D) HTTP for high-traffic servers

**Answer: B**
**Explanation:** HTTPS = HTTP over TLS (Transport Layer Security). Provides: Encryption (prevents eavesdropping), Authentication (server certificate verifies identity), Integrity (data not tampered). Uses port 443. The lock icon in browsers indicates HTTPS. Required for login pages, payments, and all modern web applications.

---

**Q39.** What does "traceroute" (tracert on Windows) show?

- A) Current network speed
- B) List of routers (hops) the packets traverse to reach the destination
- C) Open ports on a target host
- D) DNS resolution path

**Answer: B**
**Explanation:** traceroute sends packets with incrementing TTL values (Time To Live). Each router decrements TTL and returns ICMP "Time Exceeded" when TTL reaches 0. This reveals each hop (router) on the path, its IP address, and round-trip time per hop. Used to diagnose routing issues and find where packets are dropped.

---

**Q40.** What is the purpose of the Session Layer in OSI?

- A) End-to-end data delivery
- B) Establish, maintain, and terminate communication sessions between applications
- C) Physical bit transmission
- D) Data encryption

**Answer: B**
**Explanation:** Session Layer (Layer 5): Manages sessions (persistent connections) between applications. Handles: session establishment, maintenance, termination, synchronization (checkpoints for long transfers), dialog control. Examples: NetBIOS, PPTP, RPC. Less commonly discussed in TCP/IP networking.

---

**Q41.** Which protocol resolves IP address to MAC address in a network?

- A) DNS
- B) RARP
- C) ARP
- D) DHCP

**Answer: C**
**Explanation:** ARP (Address Resolution Protocol) resolves IP address → MAC address. Process: broadcast ARP request "Who has 192.168.1.1? Tell 192.168.1.100 your MAC." Owner replies unicast with its MAC address. ARP cache stores recent entries. RARP (Reverse ARP) resolves MAC → IP (older, replaced by DHCP).

---

**Q42.** What is a "broadcast" in networking?

- A) Sending data to a specific IP address
- B) Sending data to all devices on the network simultaneously
- C) Sending data to a group of specific devices
- D) Sending data across the internet

**Answer: B**
**Explanation:** Broadcast: Sent to all devices on the network. IPv4 broadcast: 255.255.255.255 (limited broadcast) or network_address.255 (directed broadcast, e.g., 192.168.1.255). Unicast = one-to-one. Multicast = one-to-many (specific group, e.g., 224.0.0.0/4). Broadcast = one-to-all. Routers don't forward broadcasts.

---

**Q43.** What is the purpose of the `netstat` command?

- A) Test network connectivity
- B) Display active network connections, listening ports, and network statistics
- C) Flush DNS cache
- D) Assign new IP address

**Answer: B**
**Explanation:** netstat (network statistics) displays: active TCP/UDP connections, listening ports, routing table, network interface statistics. Common options: `-a` (all), `-n` (numeric, no hostname resolution), `-p` (show process), `-r` (routing table). Used for troubleshooting connections and finding rogue services.

---

**Q44.** What is a VPN (Virtual Private Network)?

- A) A faster internet connection
- B) An encrypted tunnel over the public internet for secure private network access
- C) A virtual local area network
- D) A type of wireless network

**Answer: B**
**Explanation:** VPN creates an encrypted tunnel over the public internet, allowing remote users to securely access private network resources as if they were physically connected. Benefits: security, privacy, bypass geo-restrictions. Types: Remote access VPN, Site-to-site VPN. Protocols: IPSec, OpenVPN, WireGuard, L2TP.

---

**Q45.** OSI Layer 1 (Physical Layer) deals with:

- A) Logical addressing
- B) Error correction
- C) Physical transmission of raw bits over a communication channel
- D) Application protocols

**Answer: C**
**Explanation:** Physical Layer (Layer 1) transmits raw bits (0s and 1s) over physical media. Deals with: cables (coaxial, fiber, twisted pair), connectors, voltages, bit timing, bandwidth, modulation. Devices: Hubs, repeaters, cables. Does NOT deal with data formats, addressing, or error correction.

---

**Q46.** What does "collisions" refer to in Ethernet networks?

- A) Two packets arriving at the wrong destination
- B) Two devices transmitting simultaneously on a shared medium, corrupting both packets
- C) Two IP addresses assigned to one device
- D) Two switches connecting the same devices

**Answer: B**
**Explanation:** In early Ethernet (bus topology, half-duplex), when two devices transmitted simultaneously, their signals "collided" and corrupted both packets. CSMA/CD (Carrier Sense Multiple Access / Collision Detection) protocol detected and managed this. Modern full-duplex switched networks eliminate collisions since each device has a dedicated connection to the switch.

---

**Q47.** What is the purpose of a proxy server?

- A) Assign IP addresses
- B) Act as an intermediary for requests between client and server; caching, filtering, anonymity
- C) Encrypt network traffic
- D) Connect two different network protocols

**Answer: B**
**Explanation:** A proxy server sits between client and internet server. Functions: Caching (store responses, reduce bandwidth), Content filtering (block certain sites), Anonymity (hide client IP from server), Load balancing. Forward proxy: client-side. Reverse proxy: server-side (hides backend servers, load balances, e.g., Nginx, Apache).

---

**Q48.** How many layers does the TCP/IP model have?

- A) 5
- B) 7
- C) 4
- D) 3

**Answer: C**
**Explanation:** TCP/IP model has 4 layers: Application, Transport, Internet (Network), Network Access (Link). OSI model has 7 layers. TCP/IP is the practical implementation; OSI is the theoretical reference model. OSI Application+Presentation+Session = TCP/IP Application. OSI Physical+DataLink = TCP/IP Network Access.

---

**Q49.** What type of cable is used for Gigabit Ethernet over short distances?

- A) Coaxial cable
- B) Twisted pair (Cat5e or Cat6)
- C) Fiber optic cable only
- D) Serial cable

**Answer: B**
**Explanation:** Cat5e (Category 5 Enhanced) supports Gigabit Ethernet (1 Gbps) up to 100m. Cat6 supports 10 Gbps up to 55m, 1 Gbps up to 100m. Fiber optic supports much longer distances (km) and faster speeds but is more expensive. Coaxial is older, used for cable TV and legacy Ethernet.

---

**Q50.** What is CSMA/CD used for?

- A) Detect collisions and manage retransmission in Ethernet networks
- B) Control multiple access in Wi-Fi networks
- C) Manage routing table updates
- D) Control satellite communications

**Answer: A**
**Explanation:** CSMA/CD (Carrier Sense Multiple Access / Collision Detection): Before transmitting, a device senses if the medium is busy (Carrier Sense). If collision detected (CD), devices stop, wait random backoff time, then retry. Used in wired Ethernet. Wi-Fi uses CSMA/CA (Collision Avoidance — no detection because can't detect while transmitting wirelessly).

---

**Q51.** What is the purpose of port number in TCP/UDP?

- A) Identify the destination computer
- B) Identify the specific application/service on a computer
- C) Identify the router to use
- D) Encrypt the data

**Answer: B**
**Explanation:** Port numbers identify specific applications/services on a computer. IP address identifies the host; port number identifies the application. Example: 192.168.1.1:80 → web server on that host. 192.168.1.1:22 → SSH on that host. 16-bit numbers: 0–65535.

---

**Q52.** Which routing protocol is used within a single autonomous system (interior gateway protocol)?

- A) BGP
- B) OSPF
- C) Both BGP and OSPF
- D) Neither

**Answer: B**
**Explanation:** Interior Gateway Protocols (IGP) route within an autonomous system (AS): OSPF (link-state), RIP (distance vector), EIGRP. Exterior Gateway Protocols (EGP) route between autonomous systems: BGP (Border Gateway Protocol) — the routing protocol of the internet, used between ISPs.

---

**Q53.** What is the broadcast address for the subnet 192.168.10.0/24?

- A) 192.168.10.0
- B) 192.168.10.1
- C) 192.168.10.255
- D) 192.168.10.254

**Answer: C**
**Explanation:** For subnet 192.168.10.0/24: Network address = 192.168.10.0 (all host bits = 0), Broadcast = 192.168.10.255 (all host bits = 1), First usable host = 192.168.10.1, Last usable host = 192.168.10.254. Broadcast is sent to all hosts in the subnet.

---

**Q54.** What does "latency" measure in networking?

- A) Amount of data transferred per second
- B) Number of packets lost
- C) Time taken for data to travel from source to destination
- D) Frequency of Wi-Fi signal

**Answer: C**
**Explanation:** Latency (network delay) = time for a packet to travel from source to destination, measured in milliseconds (ms). Caused by: propagation delay (physical distance), processing delay (routing), queuing delay (congestion), transmission delay (serialization). Low latency is critical for real-time apps (gaming, VoIP).

---

**Q55.** What is SSID in wireless networking?

- A) Subscriber Service Interface Descriptor
- B) The name (identifier) of a Wi-Fi network that devices see when searching for networks
- C) A Wi-Fi security standard
- D) A type of wireless channel

**Answer: B**
**Explanation:** SSID (Service Set Identifier) is the name of a Wi-Fi network (e.g., "HomeNetwork123"). Up to 32 characters. Broadcasted in beacon frames by the access point. Hiding SSID (disabling broadcast) provides minimal security — can be discovered with packet sniffers. Multiple access points with same SSID = extended service set (ESS) for seamless roaming.

---

**Q56.** Which device is used to connect two different types of networks (e.g., Ethernet and Token Ring)?

- A) Hub
- B) Switch
- C) Bridge
- D) Gateway

**Answer: D**
**Explanation:** Gateway: Translates between different protocols/network architectures (e.g., Ethernet to Token Ring, LAN to internet). A gateway operates at all layers as needed. Router is a specific type of gateway for IP networks. Switch: same protocol. Bridge: connects same protocol networks at Layer 2.

---

**Q57.** The `nslookup` command is used to:

- A) Check network speed
- B) Query DNS to resolve a hostname to an IP address
- C) List all active network connections
- D) Show the routing table

**Answer: B**
**Explanation:** `nslookup hostname` queries DNS to find the IP address for a hostname (or vice versa). Can specify DNS server: `nslookup google.com 8.8.8.8`. `dig` is the more powerful Unix equivalent. Used to troubleshoot DNS issues (verify DNS resolution, find mail server via MX record).

---

**Q58.** What is a "collision domain"?

- A) Physical area covered by a network
- B) Set of devices that can interfere with each other's transmissions on a shared medium
- C) Group of devices sharing the same IP subnet
- D) Range of ports blocked by a firewall

**Answer: B**
**Explanation:** Collision domain: All devices on a shared medium that could detect each other's collisions. Hubs create one large collision domain. Each switch PORT is a separate collision domain (switches isolate collisions). Broadcast domain: Group of devices that receive each other's broadcasts (bounded by routers).

---

**Q59.** Which layer of OSI is responsible for end-to-end error recovery?

- A) Data Link Layer
- B) Network Layer
- C) Transport Layer
- D) Session Layer

**Answer: C**
**Explanation:** Transport Layer (Layer 4) provides end-to-end error recovery, flow control, and reliability between applications. TCP implements acknowledgments, retransmission, and sequencing for reliable delivery. Data Link Layer handles error detection/correction on a single hop (between adjacent nodes only).

---

**Q60.** What does the term "bandwidth throttling" mean?

- A) Increasing network bandwidth automatically
- B) Intentionally limiting the data transfer rate for certain traffic
- C) Blocking specific websites
- D) Encrypting high-bandwidth traffic

**Answer: B**
**Explanation:** Bandwidth throttling = intentionally slowing down internet speeds for specific users, services, or traffic types. Done by ISPs (manage congestion, enforce data caps) or network admins (prioritize critical traffic via QoS). Net neutrality debates center around throttling — should ISPs throttle Netflix to favor their own streaming service?

---
*End of MCQ Set — Networking & Internet | 60 Questions*
