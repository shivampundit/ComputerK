# 🌐 Subject 5: Networking & Internet
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Protocols, OSI model, IP addressing, devices, wireless

---

## 📑 Table of Contents
1. [Networking Basics](#1-networking-basics)
2. [Types of Networks](#2-types-of-networks)
3. [Network Topologies](#3-network-topologies)
4. [Network Devices](#4-network-devices)
5. [OSI Model](#5-osi-model)
6. [TCP/IP Model](#6-tcpip-model)
7. [IP Addressing — IPv4](#7-ip-addressing--ipv4)
8. [IPv6](#8-ipv6)
9. [Subnetting](#9-subnetting)
10. [Important Protocols](#10-important-protocols)
11. [Wireless Networks](#11-wireless-networks)
12. [Internet Concepts](#12-internet-concepts)
13. [Quick-Fire MCQ Facts](#13-quick-fire-mcq-facts)

---

## 1. Networking Basics

### What is a Computer Network?
A collection of computers and devices connected together to **share resources and communicate**.

### Key Terms

| Term | Definition |
|---|---|
| **Node** | Any device connected to a network (PC, printer, router) |
| **Host** | A node that sends/receives data (user device) |
| **Server** | Provides services/resources to clients |
| **Client** | Requests services from server |
| **Bandwidth** | Maximum data transfer rate (bits per second) |
| **Latency** | Delay from sender to receiver (milliseconds) |
| **Throughput** | Actual data transfer rate achieved |
| **Protocol** | Set of rules for communication |
| **Packet** | Unit of data transmitted over a network |
| **Port** | Logical endpoint for specific services |
| **Socket** | IP address + Port number |

### Transmission Media

| Type | Examples | Speed | Interference |
|---|---|---|---|
| **Twisted Pair** | UTP, STP (Ethernet Cat5/6) | 100 Mbps–10 Gbps | Moderate |
| **Coaxial Cable** | Cable TV, older LAN | 10 Mbps–10 Gbps | Low |
| **Fiber Optic** | Internet backbone | Up to 100 Gbps+ | Immune to EMI |
| **Radio Waves** | Wi-Fi, Bluetooth | Variable | High (interference) |
| **Microwave** | Satellite, point-to-point | High | Weather-dependent |

---

## 2. Types of Networks

### By Geographic Area

| Network | Full Form | Range | Example |
|---|---|---|---|
| **PAN** | Personal Area Network | ~10 meters | Bluetooth connecting phone to earbuds |
| **LAN** | Local Area Network | Building/Campus (~1 km) | Office network, college lab |
| **MAN** | Metropolitan Area Network | City (~50 km) | City-wide cable TV, BSNL in a city |
| **WAN** | Wide Area Network | Country/Global | Internet, MPLS corporate networks |
| **CAN** | Campus Area Network | University campus | Larger than LAN, smaller than MAN |

### Detailed Comparison

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| Area | Small (building) | City | Country/World |
| Speed | High (1–10 Gbps) | Medium | Lower (due to distance) |
| Cost | Low | Medium | High |
| Ownership | Private | Private/Public | Public (ISP) |
| Error Rate | Low | Medium | Higher |
| Example | Ethernet, Wi-Fi | Cable TV network | Internet |

### By Architecture

| Architecture | Description |
|---|---|
| **Client-Server** | Centralized server; clients request services |
| **Peer-to-Peer (P2P)** | No central server; each node is both client and server |

---

## 3. Network Topologies

| Topology | Layout | Pros | Cons |
|---|---|---|---|
| **Bus** | All devices on single cable | Simple, cheap | Failure of bus = entire network down |
| **Star** | All devices connect to central hub/switch | Easy to add/remove; fault isolation | Hub failure = entire network down |
| **Ring** | Devices in a circular loop | Equal access; no collisions | Any failure breaks the ring |
| **Mesh** | Every device connected to every other | Highly reliable; redundant | Expensive; complex cabling |
| **Tree (Hierarchical)** | Star networks connected to bus | Scalable | If backbone fails, sections go down |
| **Hybrid** | Combination of above | Flexible | Complex |

```
Star Topology (most common in modern LANs):
    PC1
     |
PC4-[Switch]-PC2
     |
    PC3
```

---

## 4. Network Devices

### Comparison of Network Devices

| Device | OSI Layer | Function | Key Difference |
|---|---|---|---|
| **Hub** | Layer 1 (Physical) | Broadcasts to all ports | Dumb; sends to everyone |
| **Switch** | Layer 2 (Data Link) | Forwards to specific port using MAC address | Smart; uses MAC table |
| **Router** | Layer 3 (Network) | Routes packets between networks using IP | Connects different networks |
| **Bridge** | Layer 2 (Data Link) | Connects two LAN segments; filters by MAC | Like 2-port switch |
| **Repeater** | Layer 1 (Physical) | Amplifies/regenerates signal | Extends cable distance |
| **Gateway** | Layer 7 (Application) | Protocol converter; connects different architectures | Full protocol translation |
| **Modem** | Layer 1-2 | Modulates/demodulates analog-digital signals | Connects to ISP |
| **Access Point (AP)** | Layer 2 | Wireless extension of wired LAN | Wi-Fi connectivity |
| **Firewall** | Layer 3-7 | Filters traffic based on rules | Security device |
| **NIC** | Layer 2 | Network Interface Card — connects device to network | Has MAC address |

> **Key Distinctions for MCQs:**
> - Hub = broadcasts (Layer 1); Switch = unicast based on MAC (Layer 2)
> - Router works on IP addresses (Layer 3); Switch works on MAC addresses (Layer 2)
> - Gateway can connect networks with different protocols

---

## 5. OSI Model

### The 7 Layers

```
┌──────────────────────────────────────────────────────────┐
│  7. APPLICATION   │ HTTP, FTP, SMTP, DNS, DHCP           │ ← User interface
├──────────────────────────────────────────────────────────┤
│  6. PRESENTATION  │ SSL/TLS, JPEG, MPEG, ASCII, Encrypt  │ ← Data format/encrypt
├──────────────────────────────────────────────────────────┤
│  5. SESSION       │ NetBIOS, RPC, PPTP                   │ ← Session management
├──────────────────────────────────────────────────────────┤
│  4. TRANSPORT     │ TCP, UDP                             │ ← End-to-end delivery
├──────────────────────────────────────────────────────────┤
│  3. NETWORK       │ IP, ICMP, OSPF, BGP, RIP             │ ← Routing
├──────────────────────────────────────────────────────────┤
│  2. DATA LINK     │ Ethernet, Wi-Fi, MAC, ARP, PPP       │ ← Node-to-node
├──────────────────────────────────────────────────────────┤
│  1. PHYSICAL      │ Cables, Hubs, Bits, Fiber            │ ← Physical medium
└──────────────────────────────────────────────────────────┘
```

### OSI Layers — Detailed

| Layer | # | Data Unit | Key Protocols/Devices | Function |
|---|---|---|---|---|
| **Application** | 7 | Message/Data | HTTP, HTTPS, FTP, SMTP, DNS, DHCP, POP3, IMAP | User-facing services |
| **Presentation** | 6 | Message | SSL/TLS, JPEG, GIF, MPEG, ASCII, Encryption | Data translation, compression, encryption |
| **Session** | 5 | Message | NetBIOS, RPC, PPTP | Establish, manage, terminate sessions |
| **Transport** | 4 | Segment | TCP, UDP | Reliable delivery, error control, flow control, port numbers |
| **Network** | 3 | Packet | IP, ICMP, IGMP, OSPF, BGP | Logical addressing (IP), routing |
| **Data Link** | 2 | Frame | Ethernet, Wi-Fi (802.11), ARP, PPP | Physical addressing (MAC), error detection, access control |
| **Physical** | 1 | Bits | Cables, Hubs, Repeaters, NIC | Transmits raw bits over medium |

### Mnemonic for OSI Layers

> **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing  
> Application → Presentation → Session → Transport → Network → Data Link → Physical

### Data Encapsulation

```
Application:   DATA
Transport:     SEGMENT = TCP Header + DATA
Network:       PACKET  = IP Header + SEGMENT
Data Link:     FRAME   = Frame Header + PACKET + Trailer (CRC)
Physical:      BITS
```

---

## 6. TCP/IP Model

### TCP/IP vs OSI

| OSI Layer | TCP/IP Layer | Protocols |
|---|---|---|
| Application (7) | Application | HTTP, FTP, SMTP, DNS, DHCP |
| Presentation (6) | Application | SSL/TLS |
| Session (5) | Application | — |
| Transport (4) | Transport | TCP, UDP |
| Network (3) | Internet | IP, ICMP, ARP |
| Data Link (2) | Network Access | Ethernet, Wi-Fi |
| Physical (1) | Network Access | Cables, NICs |

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| **Full Form** | Transmission Control Protocol | User Datagram Protocol |
| **Connection** | Connection-oriented (3-way handshake) | Connectionless |
| **Reliability** | Reliable (guarantees delivery) | Unreliable (best effort) |
| **Ordering** | Ordered delivery | No ordering |
| **Error Control** | Yes (retransmission) | No (no retransmission) |
| **Flow Control** | Yes | No |
| **Speed** | Slower | Faster |
| **Header Size** | 20 bytes | 8 bytes |
| **Use Cases** | HTTP, Email, File transfer | DNS, Video streaming, Gaming |

### TCP 3-Way Handshake

```
Client              Server
  │──── SYN ──────────▶│  Step 1: Client sends SYN (synchronize)
  │◀─── SYN-ACK ───────│  Step 2: Server responds with SYN-ACK
  │──── ACK ──────────▶│  Step 3: Client confirms with ACK
  │                    │
  │◀─── DATA ──────────│  Connection established; data transfer begins
```

---

## 7. IP Addressing — IPv4

### IPv4 Structure

```
32-bit address written as 4 octets in dotted decimal:
192.168.1.1  =  11000000.10101000.00000001.00000001
  ↑ Each group = 1 octet (8 bits) = value 0-255
```

### IPv4 Address Classes

| Class | Range | Default Subnet | Hosts per Network | Usage |
|---|---|---|---|---|
| **A** | 0.0.0.0 – 126.255.255.255 | 255.0.0.0 (/8) | 16,777,214 | Large networks (ISPs, large orgs) |
| **B** | 128.0.0.0 – 191.255.255.255 | 255.255.0.0 (/16) | 65,534 | Medium networks |
| **C** | 192.0.0.0 – 223.255.255.255 | 255.255.255.0 (/24) | 254 | Small networks |
| **D** | 224.0.0.0 – 239.255.255.255 | N/A | N/A | Multicast |
| **E** | 240.0.0.0 – 255.255.255.255 | N/A | N/A | Research/Reserved |

> **127.x.x.x** = Loopback (localhost) — used for testing local network stack

### Private IP Ranges (Not routable on Internet)

| Class | Private Range |
|---|---|
| A | 10.0.0.0 – 10.255.255.255 |
| B | 172.16.0.0 – 172.31.255.255 |
| C | 192.168.0.0 – 192.168.255.255 |

> **NAT (Network Address Translation)**: Allows multiple private IP devices to share one public IP.

### Special Addresses

| Address | Meaning |
|---|---|
| `127.0.0.1` | Loopback (localhost) |
| `0.0.0.0` | Current/default network |
| `255.255.255.255` | Limited broadcast |
| `192.168.x.255` | Directed broadcast for that subnet |

---

## 8. IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Format | Dotted decimal (192.168.1.1) | Hex groups (2001:0db8:85a3::8a2e:0370:7334) |
| Address Space | ~4.3 billion | ~3.4 × 10³⁸ |
| Header Size | 20 bytes (variable) | 40 bytes (fixed) |
| Checksum | Yes | No (handled by Transport layer) |
| NAT Needed | Yes | Not needed (enough addresses) |
| Security | Optional (IPSec) | Built-in (IPSec mandatory) |
| DHCP | Uses DHCP | Uses SLAAC (Stateless Address Auto-configuration) |

### IPv6 Address Types

| Type | Description | Example Prefix |
|---|---|---|
| **Unicast** | One-to-one | 2000::/3 (global), fe80::/10 (link-local) |
| **Multicast** | One-to-many | ff00::/8 |
| **Anycast** | One-to-nearest | Same as unicast format |
| **No Broadcast** | IPv6 uses multicast instead | — |

---

## 9. Subnetting

### Why Subnet?
- Divide large network into smaller logical segments
- Reduce broadcast domain size
- Improve security and performance

### CIDR Notation

```
192.168.1.0/24
            ↑ Prefix length = 24 bits for network part
              → 32-24 = 8 bits for host part
              → 2^8 = 256 addresses (but 2 reserved)
              → 254 usable hosts
```

### Subnet Calculation

| CIDR | Subnet Mask | Hosts per Subnet | Subnets (from /24) |
|---|---|---|---|
| /24 | 255.255.255.0 | 254 | 1 |
| /25 | 255.255.255.128 | 126 | 2 |
| /26 | 255.255.255.192 | 62 | 4 |
| /27 | 255.255.255.224 | 30 | 8 |
| /28 | 255.255.255.240 | 14 | 16 |
| /29 | 255.255.255.248 | 6 | 32 |
| /30 | 255.255.255.252 | 2 | 64 |

### Formulas

```
Usable hosts per subnet = 2^(host bits) - 2
  (subtract 2 for network address and broadcast address)

Number of subnets = 2^(borrowed bits)

Example: 192.168.1.0/26
  Network bits = 26, Host bits = 32-26 = 6
  Hosts = 2^6 - 2 = 62 usable hosts per subnet
  Subnets from /24: 2^(26-24) = 2^2 = 4 subnets
```

---

## 10. Important Protocols

### Application Layer Protocols

| Protocol | Full Form | Port | Function |
|---|---|---|---|
| **HTTP** | HyperText Transfer Protocol | 80 | Web browsing (unsecured) |
| **HTTPS** | HTTP Secure | 443 | Secure web browsing (SSL/TLS) |
| **FTP** | File Transfer Protocol | 20 (data), 21 (control) | File transfer |
| **SFTP** | SSH File Transfer Protocol | 22 | Secure file transfer |
| **SSH** | Secure Shell | 22 | Secure remote login |
| **Telnet** | — | 23 | Remote login (unsecured) |
| **SMTP** | Simple Mail Transfer Protocol | 25 | Sending emails |
| **POP3** | Post Office Protocol v3 | 110 | Receiving emails (download & delete) |
| **IMAP** | Internet Message Access Protocol | 143 | Receiving emails (sync, keep on server) |
| **DNS** | Domain Name System | 53 | Resolves domain names to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol | 67 (server), 68 (client) | Automatic IP assignment |
| **SNMP** | Simple Network Management Protocol | 161, 162 | Network management/monitoring |

### Transport Layer Protocols

| Protocol | Port Used For | Type |
|---|---|---|
| **TCP** | HTTP(80), HTTPS(443), FTP(21), SMTP(25), SSH(22) | Connection-oriented, reliable |
| **UDP** | DNS(53), DHCP(67/68), Video streaming, VoIP | Connectionless, fast |

### Network Layer Protocols

| Protocol | Purpose |
|---|---|
| **IP** | Logical addressing and routing |
| **ICMP** | Error reporting and diagnostics (ping uses ICMP) |
| **ARP** | Resolves IP address to MAC address |
| **RARP** | Reverse ARP (MAC → IP) — obsolete, replaced by DHCP |
| **OSPF** | Open Shortest Path First (link-state routing) |
| **RIP** | Routing Information Protocol (distance-vector) |
| **BGP** | Border Gateway Protocol (inter-AS routing on Internet) |

### Well-Known Ports Summary

| Port | Protocol | Service |
|---|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 443 | TCP | HTTPS |
| 3306 | TCP | MySQL |
| 3389 | TCP | RDP (Remote Desktop) |

### DNS Resolution Process

```
User types: www.google.com

1. Browser checks local DNS cache
2. If not found → query Local DNS Resolver (ISP's DNS)
3. If not found → query Root Name Server (.) → returns TLD (.com) server
4. TLD server (.com) → returns authoritative server for google.com
5. Authoritative server → returns IP of www.google.com
6. Browser connects to that IP
```

### DHCP Process (DORA)

```
D – DISCOVER: Client broadcasts "I need an IP"
O – OFFER:    DHCP server offers an IP address
R – REQUEST:  Client requests the offered IP
A – ACK:      Server acknowledges; IP assigned

DHCP provides: IP address, Subnet mask, Default gateway, DNS server
```

---

## 11. Wireless Networks

### Wi-Fi Standards (IEEE 802.11)

| Standard | Frequency | Max Speed | Range | Name |
|---|---|---|---|---|
| **802.11b** | 2.4 GHz | 11 Mbps | 35 m indoor | Wi-Fi 1 |
| **802.11g** | 2.4 GHz | 54 Mbps | 38 m | Wi-Fi 3 |
| **802.11n** | 2.4/5 GHz | 600 Mbps | 70 m | Wi-Fi 4 |
| **802.11ac** | 5 GHz | 3.5 Gbps | 35 m | Wi-Fi 5 |
| **802.11ax** | 2.4/5/6 GHz | 9.6 Gbps | — | Wi-Fi 6 |

> **2.4 GHz**: More range, more interference  
> **5 GHz**: Less range, less interference, higher speed

### Bluetooth

| Version | Speed | Range | Notes |
|---|---|---|---|
| **Bluetooth 1.x** | 1 Mbps | 10 m | Basic |
| **Bluetooth 4.0 (BLE)** | 1 Mbps | 60 m | Low Energy; IoT devices |
| **Bluetooth 5.0** | 2 Mbps | 240 m | Long range, mesh support |
| **Bluetooth 5.3** | Latest | Long range | Improved BLE |

> **Bluetooth uses 2.4 GHz ISM band** (same as 2.4 GHz Wi-Fi — potential interference)  
> **Bluetooth uses frequency hopping spread spectrum (FHSS)**

### Cellular Technologies

| Generation | Speed | Key Features | Technology |
|---|---|---|---|
| **1G** | ~2 kbps | Analog voice calls | AMPS |
| **2G** | ~50–100 kbps | Digital voice, SMS, GPRS | GSM, CDMA |
| **3G** | ~2–42 Mbps | Mobile data, video calls | UMTS, HSPA |
| **4G LTE** | ~100 Mbps–1 Gbps | HD streaming, fast mobile internet | LTE, WiMAX |
| **5G** | 1–20 Gbps | Ultra-low latency, IoT, autonomous vehicles | mmWave, Sub-6 GHz |

> **4G → 5G improvements:**
> - Latency: 30–50 ms (4G) → ~1 ms (5G)
> - Speed: 100 Mbps (4G) → up to 20 Gbps (5G)
> - Connection density: Higher (for IoT)

### Wi-Fi Security Protocols

| Protocol | Security Level | Status |
|---|---|---|
| **WEP** | Weak (easily cracked) | Deprecated |
| **WPA** | Moderate | Deprecated |
| **WPA2** | Strong (AES encryption) | Current standard |
| **WPA3** | Very Strong | Latest standard |

---

## 12. Internet Concepts

### URL Structure

```
https://www.example.com:443/path/page?query=value#section
  ↑       ↑              ↑    ↑            ↑       ↑
scheme  subdomain        port  path       query  fragment
         domain
```

### IP vs MAC Address

| Feature | IP Address | MAC Address |
|---|---|---|
| Layer | Network (Layer 3) | Data Link (Layer 2) |
| Type | Logical (assigned by network) | Physical (burned into NIC) |
| Format | 192.168.1.1 (IPv4, 32-bit) | 00:1A:2B:3C:4D:5E (48-bit hex) |
| Changes? | Yes (DHCP assigns new) | No (permanent, but can be spoofed) |
| Scope | Global routing | Local network only |

### NAT (Network Address Translation)

```
Internal network (private IPs) → Router (has public IP) → Internet
192.168.1.10 ──→ [NAT Router: 203.0.113.5] ──→ Server at 1.1.1.1
         All traffic appears from 203.0.113.5

Types:
- SNAT (Static NAT): One-to-one private to public
- DNAT (Dynamic NAT): Pool of public IPs
- PAT (Port Address Translation / NAT Overload): Many-to-one using ports
```

### VPN (Virtual Private Network)

- Creates an **encrypted tunnel** over public Internet
- Extends private network across internet
- Uses **IPSec, SSL/TLS, or OpenVPN**
- Hides real IP; bypasses geo-restrictions

### Proxy Server

- Intermediate server between client and internet
- Hides client's real IP from destination
- Can cache web content for speed
- Types: Forward proxy (client-side), Reverse proxy (server-side)

---

## 13. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | LAN = Local (building); MAN = Metropolitan (city); WAN = Wide (country/world) |
| 2 | Hub = broadcasts (Layer 1); Switch = MAC-based (Layer 2); Router = IP-based (Layer 3) |
| 3 | OSI has 7 layers; TCP/IP has 4 layers |
| 4 | TCP = reliable, ordered; UDP = fast, unreliable |
| 5 | HTTP port = 80; HTTPS port = 443; FTP = 21; SSH = 22; SMTP = 25; DNS = 53 |
| 6 | IPv4 = 32 bits; IPv6 = 128 bits |
| 7 | Class A: 0-126; Class B: 128-191; Class C: 192-223; Class D: 224-239 |
| 8 | 127.0.0.1 = loopback/localhost |
| 9 | Private IP ranges: 10.x.x.x, 172.16-31.x.x, 192.168.x.x |
| 10 | DNS resolves domain names to IP addresses (port 53) |
| 11 | DHCP assigns IP automatically (DORA process) |
| 12 | ARP maps IP → MAC address |
| 13 | TCP 3-way handshake: SYN → SYN-ACK → ACK |
| 14 | /24 subnet = 254 usable hosts; /25 = 126 hosts |
| 15 | Wi-Fi: 802.11n = Wi-Fi 4; 802.11ac = Wi-Fi 5; 802.11ax = Wi-Fi 6 |
| 16 | Bluetooth uses 2.4 GHz; frequency hopping spread spectrum (FHSS) |
| 17 | 5G latency ≈ 1 ms; 4G latency ≈ 30-50 ms |
| 18 | WPA3 is most secure Wi-Fi protocol; WEP is deprecated |
| 19 | ICMP is used by ping command |
| 20 | SMTP sends email; POP3/IMAP receives email |
| 21 | Fiber optic is immune to EMI (electromagnetic interference) |
| 22 | Star topology most common in modern LANs; hub failure downs whole network |
| 23 | Gateway connects networks with DIFFERENT protocols (Layer 7) |
| 24 | NAT allows multiple private IPs to share one public IP |
| 25 | BGP is used for routing between autonomous systems on the Internet |

---

*Subject 5 Complete | Next: Cyber Security*
