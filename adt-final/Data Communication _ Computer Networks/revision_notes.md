# Data Communication & Computer Networks — Revision Notes

## 1. OSI vs TCP/IP Reference Models
| OSI Layer | Function | TCP/IP |
|---|---|---|
| 7. Application | User interface, protocols (HTTP, FTP, DNS) | Application |
| 6. Presentation | Encoding, encryption, compression | (merged) |
| 5. Session | Session management, synchronization | (merged) |
| 4. Transport | End-to-end reliability (TCP/UDP) | Transport |
| 3. Network | Routing, IP addressing | Internet |
| 2. Data Link | Framing, MAC, error detection | Network Access |
| 1. Physical | Bits over medium | (merged) |

> **TCP/IP lacks**: Presentation, Session (merged into Application); Physical (merged into Network Access).

## 2. IP Addressing & Subnetting
- CIDR notation: /n → first n bits = network, rest = host.
- Network address: set all host bits to 0.
- Broadcast: set all host bits to 1.
- Usable hosts = 2^h - 2 (subtract network + broadcast).
- Example: 25.34.12.56/16 → Network: 25.34.0.0, Broadcast: 25.34.255.255.

## 3. Switching Techniques
| Technique | Connection | Best For |
|---|---|---|
| Circuit switching | Dedicated path reserved | Voice (constant rate) |
| Packet switching | Store-and-forward, shared | Data (bursty traffic) |
| Virtual circuit | Pre-established path, packets follow same path | ATM, Frame Relay |

> Circuit switching disadvantage: **round-trip setup time + resource wastage during silence**.

## 4. Channel Capacity Formulas
- **Nyquist** (noiseless): C = 2B log₂(V) — B=bandwidth, V=signal levels
- **Shannon** (noisy): C = B log₂(1 + SNR) — theoretical maximum
- SNR in dB = 10 log₁₀(SNR_ratio)
- Example: 3kHz, 20dB SNR → SNR=100, C = 3000×log₂(101) ≈ 19,975 bps

## 5. Multiple Access Protocols
| Protocol | Max Efficiency | Notes |
|---|---|---|
| Pure ALOHA | **1/(2e) ≈ 18.4%** | Any time transmission |
| Slotted ALOHA | 1/e ≈ 36.8% | Only at slot boundaries |
| CSMA/CD | ~40% typical | Ethernet, detect collision |
| CSMA/CA | Lower | WiFi, avoid collision |

> Pure ALOHA: max stations N = (0.184 × channel_rate) / (bits_per_frame / frame_interval)

## 6. Error Detection & Correction
- **Parity bit**: Detects 1 error; cannot correct.
- **CRC**: Detects burst errors; polynomial division.
- **Hamming code**: Corrects 1 error; detects 2 errors.
  - k parity bits: **2^k ≥ n + k + 1**
  - Parity bits at positions 1, 2, 4, 8, 16... (powers of 2)
- **Error correction d_min**: Correct t + detect s → **2t + s + 1 ≤ d_min**

## 7. TCP/IP Protocol Numbers
| Protocol | Number |
|---|---|
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |
| **IPv6-in-IPv4 (6in4)** | **41** |

## 8. Signal Modulation
- **AM (DSB-LC)**: Bandwidth = 2W; wastes power on carrier.
- **DSB-SC**: Bandwidth = 2W; suppresses carrier (linear modulation).
- **SSB**: Bandwidth = W; most efficient.
- **VSB**: Bandwidth ≈ W; used in TV (one full sideband + vestige).
- **PM**: Instantaneous phase ∝ message signal.
- **FM**: Instantaneous frequency ∝ message signal.

## 9. Common Calculations
- **Satellite RTT**: height=40,000km → 4 × (40000/300000) = 533ms
- **TCP min MTU**: 576 bytes (20 IP + 20 TCP + 536 data)
- **Subnet hosts**: 255.255.240.0 = /20 → 2^12 = 4096 addresses

## 10. Network History
- **ARPANET**: First packet network (1969, DoD).
- **NSFNET**: Connected supercomputing centers; became Internet backbone.
- **CSNet**: Computer Science Network.

## 11. TCP — Detailed Header & Congestion Control
### TCP Header Fields
- Source/Destination Port (16-bit each), Sequence Number (32-bit), ACK Number (32-bit).
- Header Length, Flags (SYN/ACK/FIN/RST/PSH/URG), Window Size (16-bit), Checksum, Urgent Pointer.

### TCP Congestion Control Algorithms
| Phase | Trigger | CWND Behaviour |
|---|---|---|
| Slow Start | Connection start / timeout | CWND doubles each RTT (exponential) |
| Congestion Avoidance | CWND ≥ ssthresh | CWND += 1 MSS per RTT (linear) |
| Fast Retransmit | 3 duplicate ACKs | Retransmit immediately without timeout |
| Fast Recovery (Reno) | After fast retransmit | CWND = ssthresh + 3; stay in CA |
| Timeout event | Packet lost (timeout) | ssthresh = CWND/2; CWND = 1; restart slow start |

- **Tahoe**: on any loss → slow start. **Reno**: on 3 dup ACKs → fast recovery (more aggressive).
- **CUBIC**: modern Linux default — uses cubic function for CWND growth after loss.

### Sliding Window Efficiency
- Efficiency = W / (1 + 2a), where a = propagation delay / transmission time.
- Stop-and-Wait (W=1): efficiency → 0 when a >> 1.
- To fully utilise a link: W ≥ 1 + 2a.

## 12. Routing Protocol Comparison
| Protocol | Type | Algorithm | Metric | Scope |
|---|---|---|---|---|
| RIP v2 | Distance Vector | Bellman-Ford | Hop count (max 15) | Intra-domain (IGP) |
| OSPF | Link State | Dijkstra's SPF | Cost (bandwidth-based) | Intra-domain (IGP) |
| IS-IS | Link State | SPF | Cost | Large ISP IGP |
| EIGRP | Hybrid (Cisco) | DUAL | Composite | Intra-domain |
| BGP-4 | Path Vector | Policy-based | AS path, attributes | Inter-domain (EGP) |

- **OSPF areas**: reduce LSA flooding; Area 0 = backbone; ABR connects areas.
- **BGP uses TCP port 179**; all others use UDP.

## 13. ARP, DNS, DHCP — Quick Reference
| Protocol | Port | Purpose | Transport |
|---|---|---|---|
| ARP | — | IP → MAC (broadcast on LAN) | Layer 2 |
| DNS | 53 | Name → IP | UDP (small), TCP (zone transfer) |
| DHCP | 67/68 | Auto-assign IP | UDP; DORA process |
| ICMP | — | Error/control messages | IP (protocol 1) |

- **DORA**: Discover (broadcast) → Offer → Request → Acknowledge.
- **DNS resolution order**: cache → /etc/hosts → local DNS → root server → TLD → authoritative.
- **Reverse DNS**: IP → name; uses in-addr.arpa zone.

## 14. TCP vs UDP Comparison
| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed (ACK + retransmit) | Best-effort |
| Order | In-order delivery | No ordering |
| Flow control | RWND (receiver window) | None |
| Congestion control | Yes (CWND) | None |
| Header size | 20 bytes minimum | 8 bytes |
| Use cases | HTTP, FTP, SMTP, SSH | DNS, DHCP, VoIP, video, TFTP |

## 15. Well-Known Port Numbers
| Port | Protocol | Port | Protocol |
|---|---|---|---|
| 20/21 | FTP (data/control) | 443 | HTTPS |
| 22 | SSH | 53 | DNS |
| 23 | Telnet | 67/68 | DHCP |
| 25 | SMTP | 69 | TFTP |
| 80 | HTTP | 161/162 | SNMP |
| 110 | POP3 | 179 | BGP |
| 143 | IMAP | 3389 | RDP |

## Exam Tips (Enhanced)
- Virtual circuit = Data Link layer (ATM, Frame Relay).
- IPv6-in-IPv4 = protocol 41 (remember: 4+1 → IPv6).
- Pure ALOHA max throughput = 1/(2e) ≈ **18.4%**; Slotted ALOHA = 1/e ≈ **36.8%**.
- Shannon capacity uses SNR **linear ratio** (not dB value — convert: SNR_ratio = 10^(dB/10)).
- HSTS = prevents SSL-stripping on first HTTP request.
- **TCP three-way handshake**: SYN → SYN-ACK → ACK (memorise this sequence).
- **Belady's Anomaly**: FIFO page replacement gets MORE faults with MORE frames.
- OSPF uses **Dijkstra** (link-state); RIP uses **Bellman-Ford** (distance-vector).
- NAT works at **Network layer** (modifies IP header); PAT also modifies port numbers.
- **Subnetting formula**: usable hosts = 2^h − 2 where h = host bits.
- TCP flow control = **RWND** (receiver dictates); Congestion control = **CWND** (sender calculates).
- ARP resolves **IP → MAC** on LAN (within same subnet only).
- Watch out: DNS uses UDP port 53 **mostly**, but TCP for zone transfers and large responses.