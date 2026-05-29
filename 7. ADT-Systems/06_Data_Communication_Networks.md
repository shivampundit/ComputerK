# [Back to Index](README.md)

# 🌐 DATA COMMUNICATION & COMPUTER NETWORKS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Network Fundamentals & OSI Model
2. Physical Layer
3. Data Link Layer
4. Network Layer
5. Transport Layer
6. Application Layer
7. TCP/IP Protocol Suite
8. Network Devices & Addressing

---

# 🏛️ MODULE 1: NETWORK FUNDAMENTALS & OSI MODEL

## 1.1 OSI Model (7 Layers)
```
┌─────────────────────────────────────┐
│ 7. Application  │ HTTP, FTP, SMTP   │
│ 6. Presentation │ SSL, TLS, JPEG    │
│ 5. Session      │ NetBIOS, RPC      │
│ 4. Transport    │ TCP, UDP          │
│ 3. Network      │ IP, ICMP, OSPF    │
│ 2. Data Link    │ Ethernet, PPP     │
│ 1. Physical     │ Bits, cables      │
└─────────────────────────────────────┘
```

**Mnemonic:** "All People Seem To Need Data Processing" (7 → 1)  
Or reversed: "Please Do Not Throw Sausage Pizza Away" (1 → 7)

## 1.2 Layer PDUs (Protocol Data Units)

| Layer | PDU Name | Add/Remove |
|-------|----------|------------|
| Transport | **Segment** (TCP) / **Datagram** (UDP) | Port numbers |
| Network | **Packet** | IP addresses |
| Data Link | **Frame** | MAC addresses |
| Physical | **Bits** | Raw bits |

## 1.3 OSI vs TCP/IP

| OSI | TCP/IP | Protocols |
|-----|--------|-----------|
| Application + Presentation + Session | Application | HTTP, FTP, SMTP, DNS, DHCP |
| Transport | Transport | TCP, UDP |
| Network | Internet | IP, ICMP, ARP |
| Data Link + Physical | Network Access | Ethernet, WiFi |

---

### MCQs — Section 1

## Q1. Which layer of the OSI model is responsible for end-to-end error recovery and flow control?
A. Network Layer  
B. Data Link Layer  
C. Transport Layer  
D. Session Layer

> **Correct Option: C**
> **Explanation:** Transport layer (TCP) ensures reliable end-to-end delivery, flow control, and error recovery between processes.

## Q2. The PDU at the Data Link layer is called:
A. Packet  
B. Segment  
C. Frame  
D. Datagram

> **Correct Option: C**
> **Explanation:** Data Link layer wraps packets into frames, adding MAC addresses as source/destination.

---

# 📡 MODULE 2: PHYSICAL LAYER

## 2.1 Transmission Media

| Type | Category | Bandwidth | Distance | Interference |
|------|----------|-----------|----------|--------------|
| **Twisted Pair (UTP)** | Guided | Up to 10 Gbps | 100m | High |
| **Coaxial Cable** | Guided | Up to 10 Gbps | 500m | Medium |
| **Fiber Optic** | Guided | Up to 100 Tbps | 100 km | Immune |
| **Radio Waves** | Unguided | Variable | Wide area | High |
| **Microwave** | Unguided | GHz range | Line-of-sight | Moderate |
| **Satellite** | Unguided | GHz range | Global | High latency |

## 2.2 Bandwidth & Data Rate

| Term | Definition |
|------|------------|
| **Bandwidth** | Frequency range; measured in Hz |
| **Data Rate (Bit rate)** | Bits per second (bps) |
| **Baud Rate** | Symbols per second |
| **Nyquist Theorem** | Max data rate = 2 × Bandwidth × log₂(L) (noiseless, L = signal levels) |
| **Shannon's Theorem** | Max data rate = B × log₂(1 + S/N) (noisy channel) |

## 2.3 Modulation Techniques
- **AM (Amplitude Modulation):** Vary signal amplitude.
- **FM (Frequency Modulation):** Vary signal frequency.
- **PM (Phase Modulation):** Vary signal phase.
- **ASK / FSK / PSK:** Digital equivalents (Amplitude/Frequency/Phase Shift Keying).
- **QAM (Quadrature Amplitude Modulation):** Combines ASK + PSK — used in WiFi, cable.

## 2.4 Multiplexing

| Type | Technique | Usage |
|------|-----------|-------|
| **FDM** | Frequency Division Multiplexing | Cable TV, FM radio |
| **TDM** | Time Division Multiplexing | Telephone networks |
| **WDM** | Wavelength Division Multiplexing | Fiber optic |
| **CDMA** | Code Division Multiple Access | Mobile networks |

---

### MCQs — Section 2

## Q3. Shannon's theorem gives the maximum channel capacity for a:
A. Noiseless channel  
B. Noisy channel with Gaussian noise  
C. Optical fiber only  
D. Digital channel only

> **Correct Option: B**
> **Explanation:** Shannon's formula C = B·log₂(1+S/N) computes maximum theoretical data rate for a noisy channel given SNR.

## Q4. Which multiplexing technique is used in fiber optic cables?
A. FDM  
B. TDM  
C. WDM  
D. CDMA

> **Correct Option: C**
> **Explanation:** WDM (Wavelength Division Multiplexing) combines multiple light wavelengths in a single fiber.

---

# 🔗 MODULE 3: DATA LINK LAYER

## 3.1 Functions
- **Framing:** Encapsulate packets into frames.
- **Error Detection & Correction.**
- **Flow Control:** Match speed of sender/receiver.
- **Access Control (MAC):** Who can transmit on shared medium.

## 3.2 Error Detection Codes

| Method | How | Detects | Corrects |
|--------|-----|---------|----------|
| **Parity Bit** | Add 1 bit; odd/even parity | 1-bit errors | ❌ |
| **CRC (Cyclic Redundancy Check)** | Polynomial division | Burst errors | ❌ |
| **Checksum** | Sum of data words | Most errors | ❌ |
| **Hamming Code** | Multiple parity bits | 1-bit errors | ✅ 1-bit errors |

## 3.3 ARQ Protocols (Automatic Repeat reQuest)

| Protocol | Window Size | Efficiency |
|----------|-------------|------------|
| **Stop and Wait** | 1 | Low (idle time) |
| **Go-Back-N (GBN)** | N | Medium (resend from error) |
| **Selective Repeat (SR)** | N | High (resend only error frame) |

- **Window size for GBN:** ≤ 2ⁿ − 1 (n = sequence number bits)
- **Window size for SR:** ≤ 2ⁿ⁻¹

## 3.4 MAC Protocols

| Protocol | Type | Used In |
|----------|------|---------|
| **CSMA/CD** | Collision detection | Ethernet (wired) |
| **CSMA/CA** | Collision avoidance | WiFi (wireless) |
| **TDMA** | Time slots | GSM, satellite |
| **Token Ring** | Token passing | Old LAN |
| **ALOHA** | Random access | Satellite, early packet radio |

- **Pure ALOHA Efficiency:** 18.4% (1/2e)
- **Slotted ALOHA Efficiency:** 36.8% (1/e)

---

### MCQs — Section 3

## Q5. CRC (Cyclic Redundancy Check) is used for:
A. Data compression  
B. Error correction  
C. Error detection  
D. Encryption

> **Correct Option: C**
> **Explanation:** CRC detects errors using polynomial division; it does not correct errors — requires retransmission.

## Q6. In Stop-and-Wait ARQ, sender:
A. Sends all frames without waiting  
B. Sends next frame only after receiving acknowledgment for previous  
C. Sends in a pipeline of frames  
D. Sends frames in reverse order

> **Correct Option: B**
> **Explanation:** Stop-and-Wait: send one frame, wait for ACK, then send next. Very inefficient for high latency links.

---

# 🌍 MODULE 4: NETWORK LAYER

## 4.1 IP Addressing (IPv4)

| Class | First Octet Range | Network Bits | Default Mask | Hosts per Network |
|-------|-------------------|--------------|--------------|-------------------|
| A | 1–126 | 8 | 255.0.0.0 (/8) | ~16 million |
| B | 128–191 | 16 | 255.255.0.0 (/16) | ~65,000 |
| C | 192–223 | 24 | 255.255.255.0 (/24) | 254 |
| D | 224–239 | Multicast | — | — |
| E | 240–255 | Reserved | — | — |

- **Loopback:** 127.0.0.1 (localhost)
- **Private Ranges:** 10.x, 172.16-31.x, 192.168.x.x
- **Broadcast:** All host bits = 1 (e.g., 192.168.1.255)

## 4.2 CIDR & Subnetting
- **CIDR (Classless Inter-Domain Routing):** Prefix notation (e.g., 192.168.1.0/24)
- **Subnet Mask:** Separates network and host portions.
- **Usable Hosts per Subnet** = 2^(host bits) − 2 (subtract network and broadcast)

## 4.3 IPv6
- **128-bit address** (8 groups of 4 hex digits separated by :)
- **Address space:** 2¹²⁸ ≈ 3.4 × 10³⁸ addresses
- **No broadcast:** Uses multicast and anycast.
- **Built-in IPSec support.**
- **Auto-configuration:** SLAAC (Stateless Address Autoconfiguration)

## 4.4 Routing Algorithms

| Protocol | Type | Algorithm | Metric |
|----------|------|-----------|--------|
| **RIP** | Distance Vector | Bellman-Ford | Hop count (max 15) |
| **OSPF** | Link State | Dijkstra's | Cost (bandwidth-based) |
| **BGP** | Path Vector | Policy-based | AS path, policies |
| **EIGRP** | Hybrid | DUAL | Bandwidth + delay |

- **RIP:** Max 15 hops; slow convergence; uses UDP port 520.
- **OSPF:** Fast convergence; uses Dijkstra's; within an AS; IP protocol 89.
- **BGP:** Between ASes (Internet routing); TCP port 179; Internet backbone.

## 4.5 ICMP, ARP, DHCP

| Protocol | Purpose | Layer |
|----------|---------|-------|
| **ICMP** | Error messages, ping, traceroute | Network |
| **ARP** | IP → MAC address resolution | Data Link / Network |
| **RARP** | MAC → IP (obsolete) | Data Link |
| **DHCP** | Dynamic IP assignment | Application (UDP 67/68) |
| **NAT** | Translate private to public IP | Network |

---

### MCQs — Section 4

## Q7. OSPF routing protocol uses which algorithm?
A. Bellman-Ford  
B. Floyd-Warshall  
C. Dijkstra's  
D. Prim's

> **Correct Option: C**
> **Explanation:** OSPF is a link-state protocol; each router builds a complete topology map and runs Dijkstra's to find shortest paths.

## Q8. ARP is used to resolve:
A. MAC address to IP address  
B. IP address to MAC address  
C. IP address to domain name  
D. MAC address to domain name

> **Correct Option: B**
> **Explanation:** ARP (Address Resolution Protocol) maps a known IP address to the corresponding MAC address on a local network.

## Q9. A Class C network 192.168.10.0/24 has how many usable host addresses?
A. 256  
B. 255  
C. 254  
D. 252

> **Correct Option: C**
> **Explanation:** /24 → 8 host bits → 2⁸ = 256 addresses − 2 (network + broadcast) = 254 usable.

---

# 🚚 MODULE 5: TRANSPORT LAYER

## 5.1 TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed delivery | No guarantee |
| Ordering | In-order delivery | No ordering |
| Error checking | Checksum + retransmit | Checksum only |
| Flow control | Yes (sliding window) | No |
| Congestion control | Yes | No |
| Speed | Slower (overhead) | Faster |
| Header size | 20 bytes minimum | 8 bytes |
| Use cases | HTTP, FTP, Email, SSH | DNS, VoIP, Video streaming, DHCP |

## 5.2 TCP Connection Management
- **Three-Way Handshake (Connection Establishment):**
  1. Client → SYN → Server
  2. Server → SYN-ACK → Client
  3. Client → ACK → Server
- **Four-Way Handshake (Connection Termination):**
  1. Client → FIN → Server
  2. Server → ACK → Client
  3. Server → FIN → Client
  4. Client → ACK → Server

## 5.3 TCP Flow & Congestion Control

| Mechanism | Purpose |
|-----------|---------|
| **Sliding Window** | Flow control — limit sender based on receiver buffer |
| **Slow Start** | Congestion control — start with cwnd=1, double each RTT |
| **Congestion Avoidance** | After threshold, linear increase of cwnd |
| **Fast Retransmit** | Retransmit after 3 duplicate ACKs (without waiting timeout) |
| **Fast Recovery** | Don't slow start after fast retransmit |

## 5.4 Port Numbers

| Protocol | Port |
|----------|------|
| HTTP | 80 |
| HTTPS | 443 |
| FTP (data) | 20 |
| FTP (control) | 21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| DNS | 53 |
| DHCP (server) | 67 |
| DHCP (client) | 68 |
| POP3 | 110 |
| IMAP | 143 |
| SNMP | 161 |
| RDP | 3389 |

---

### MCQs — Section 5

## Q10. TCP uses _____ handshake for connection establishment and _____ handshake for termination.
A. 2-way, 3-way  
B. 3-way, 4-way  
C. 4-way, 2-way  
D. 3-way, 3-way

> **Correct Option: B**
> **Explanation:** SYN → SYN-ACK → ACK (3-way) for setup. FIN → ACK → FIN → ACK (4-way) for termination.

## Q11. UDP is preferred over TCP for:
A. File transfer  
B. Email  
C. Real-time video streaming  
D. Web browsing

> **Correct Option: C**
> **Explanation:** Real-time video needs low latency; occasional packet loss is acceptable. TCP's retransmission adds unacceptable delay.

---

# 🖥️ MODULE 6: APPLICATION LAYER

## 6.1 Key Application Layer Protocols

| Protocol | Purpose | Transport | Port |
|----------|---------|-----------|------|
| **HTTP/1.1** | Web browsing | TCP | 80 |
| **HTTPS** | Secure web | TCP + TLS | 443 |
| **HTTP/2** | Multiplexed web | TCP | 443 |
| **DNS** | Domain name → IP | UDP/TCP | 53 |
| **SMTP** | Send email | TCP | 25 |
| **POP3** | Retrieve email (download & delete) | TCP | 110 |
| **IMAP** | Retrieve email (keep on server) | TCP | 143 |
| **FTP** | File transfer | TCP | 20/21 |
| **SFTP/SCP** | Secure file transfer | TCP (SSH) | 22 |
| **DHCP** | IP address assignment | UDP | 67/68 |
| **SNMP** | Network management | UDP | 161 |
| **Telnet** | Remote terminal (insecure) | TCP | 23 |
| **SSH** | Secure remote terminal | TCP | 22 |
| **NTP** | Time synchronization | UDP | 123 |

## 6.2 DNS (Domain Name System)
- **Hierarchical, distributed database** mapping domain names to IP addresses.
- **Hierarchy:** Root → TLD (.com, .in) → Authoritative → Local DNS.
- **Record Types:**

| Record | Purpose |
|--------|---------|
| **A** | Hostname → IPv4 |
| **AAAA** | Hostname → IPv6 |
| **MX** | Mail server |
| **CNAME** | Alias (canonical name) |
| **NS** | Name server |
| **PTR** | Reverse lookup (IP → hostname) |
| **TXT** | Text records (SPF, DKIM) |

---

### MCQs — Section 6

## Q12. DNS primarily uses which transport protocol?
A. TCP  
B. UDP  
C. Both, UDP for queries and TCP for zone transfers  
D. ICMP

> **Correct Option: C**
> **Explanation:** DNS uses UDP (port 53) for standard queries; TCP for zone transfers (large data) or when response > 512 bytes.

## Q13. Which email protocol allows multiple clients to access mail without deleting from server?
A. SMTP  
B. POP3  
C. IMAP  
D. FTP

> **Correct Option: C**
> **Explanation:** IMAP keeps messages on server; allows access from multiple devices. POP3 downloads and typically deletes.

---

# 🔌 MODULE 7: NETWORK DEVICES & LAN TECHNOLOGIES

## 7.1 Network Devices

| Device | OSI Layer | Function |
|--------|-----------|----------|
| **Repeater** | 1 (Physical) | Amplifies signal; extends distance |
| **Hub** | 1 (Physical) | Multi-port repeater; broadcasts to all |
| **Bridge** | 2 (Data Link) | Connects two segments; filters by MAC |
| **Switch** | 2 (Data Link) | Multi-port bridge; learns MAC table |
| **Router** | 3 (Network) | Routes packets between networks; uses IP |
| **Gateway** | 4–7 | Protocol conversion; highest layer device |
| **Modem** | 1 (Physical) | Modulate/Demodulate for analog links |
| **Firewall** | 3–7 | Traffic filtering based on rules |
| **Load Balancer** | 4–7 | Distribute traffic across servers |

## 7.2 Ethernet Standards

| Standard | Speed | Medium |
|----------|-------|--------|
| 10Base-T | 10 Mbps | UTP (Cat3) |
| 100Base-TX (Fast Ethernet) | 100 Mbps | UTP (Cat5) |
| 1000Base-T (Gigabit) | 1 Gbps | UTP (Cat5e/6) |
| 10GBase-T | 10 Gbps | UTP (Cat6a/7) |

## 7.3 Network Topologies

| Topology | Advantage | Disadvantage | Failure Impact |
|----------|-----------|--------------|----------------|
| **Bus** | Simple, cheap | Single point of failure | Whole network down |
| **Star** | Easy to manage | Hub/switch failure = network down | Only affected node |
| **Ring** | Equal access | Single failure = network down | Whole ring |
| **Mesh** | Redundant paths | Expensive, complex | Minimal |
| **Tree** | Scalable | Root failure = down | Large portion |

---

### MCQs — Section 7

## Q14. A switch operates at which OSI layer?
A. Layer 1  
B. Layer 2  
C. Layer 3  
D. Layer 4

> **Correct Option: B**
> **Explanation:** A switch operates at Layer 2 (Data Link), using MAC address table to forward frames to the correct port.

## Q15. Which device connects networks using different protocols?
A. Switch  
B. Bridge  
C. Router  
D. Gateway

> **Correct Option: D**
> **Explanation:** Gateway performs protocol conversion between different network architectures (e.g., SNA to TCP/IP).

---

*End of Topic 06 — Data Communication & Computer Networks*  
*[← Back to Index](README.md)*
