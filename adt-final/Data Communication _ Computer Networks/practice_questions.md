# Data Communication & Computer Networks — Practice Questions

> 35 questions covering OSI/TCP-IP, protocols, routing, IP addressing, transport, application layer and signals.

---

## Section A: Network Models

**Q1.** In the OSI model, which layer is responsible for end-to-end delivery of the entire message?

(A) Network layer
(B) Data link layer
(C) Transport layer
(D) Session layer

**>> Correct Answer: (C) Transport layer**
**Explanation:** Transport layer provides end-to-end (host-to-host) delivery: segmentation, flow control, error control, and multiplexing. TCP (reliable) and UDP (unreliable) operate here. Network layer handles hop-by-hop (router-to-router) delivery.

---

**Q2.** Which OSI layer converts data into electrical, optical, or radio signals for transmission?

(A) Data link layer
(B) Network layer
(C) Physical layer
(D) Presentation layer

**>> Correct Answer: (C) Physical layer**
**Explanation:** Physical layer deals with bits on the transmission medium: encoding (NRZ, Manchester), modulation, bandwidth, attenuation, connector types. It does NOT understand framing or addressing — that is the data link layer's job.

---

**Q3.** The TCP/IP model's "Internet layer" corresponds to which OSI layer?

(A) Data link layer
(B) Transport layer
(C) Network layer
(D) Session layer

**>> Correct Answer: (C) Network layer**
**Explanation:** TCP/IP Internet layer = OSI Network layer (Layer 3). It handles IP addressing, routing, and logical addressing. Protocols: IPv4, IPv6, ICMP, ARP, OSPF, BGP. The TCP/IP model consolidates OSI's Presentation and Session into its Application layer.

---

**Q4.** Which protocol resolves IP addresses to MAC addresses on a local network?

(A) DNS
(B) DHCP
(C) ARP
(D) ICMP

**>> Correct Answer: (C) ARP**
**Explanation:** ARP (Address Resolution Protocol): when a host knows the destination IP but needs the MAC address, it broadcasts an ARP request. The host with that IP replies with its MAC. The result is cached in the ARP table. RARP does the reverse (MAC to IP, now replaced by DHCP).

---

**Q5.** The "ping" utility uses which protocol to test connectivity?

(A) TCP
(B) UDP
(C) ICMP
(D) SNMP

**>> Correct Answer: (C) ICMP**
**Explanation:** Ping sends ICMP Echo Request messages and waits for ICMP Echo Reply. It measures round-trip time and packet loss. ICMP (Internet Control Message Protocol) operates at the Network layer and handles error reporting (Destination Unreachable, Time Exceeded, etc.).

---

## Section B: IP Addressing & Subnetting

**Q6.** An IPv4 address 192.168.10.50 with subnet mask 255.255.255.192 belongs to which subnet?

(A) 192.168.10.0/26
(B) 192.168.10.0/27
(C) 192.168.10.32/26
(D) 192.168.10.64/26

**>> Correct Answer: (C) 192.168.10.32/26**
**Explanation:** /26 = 255.255.255.192. Host bits = 6. Subnets: .0-.63, .64-.127, .128-.191, .192-.255. 50 falls in .0-.63 → subnet address = 192.168.10.0/26. Wait: 50 AND 192 = 32. Network = 192.168.10.32/26 (block: .32 to .63). ✓

---

**Q7.** How many usable host addresses does a /28 subnet provide?

(A) 14
(B) 16
(C) 30
(D) 32

**>> Correct Answer: (A) 14**
**Explanation:** /28 = 32-28 = 4 host bits. Total addresses = 2^4 = 16. Usable hosts = 16 - 2 (network + broadcast) = 14. The subnet block size is 16 (e.g., .0-.15, .16-.31, etc.).

---

**Q8.** An IPv6 address is:

(A) 32 bits expressed in dotted decimal
(B) 64 bits expressed in hexadecimal
(C) 128 bits expressed in hexadecimal groups separated by colons
(D) 128 bits in dotted decimal notation

**>> Correct Answer: (C) 128 bits in hex groups separated by colons**
**Explanation:** IPv6 uses 128-bit addresses written as 8 groups of 4 hex digits separated by colons (e.g., 2001:0db8:85a3:0000:0000:8a2e:0370:7334). Consecutive groups of zeros can be compressed to :: (only once per address). Provides 3.4×10^38 unique addresses.

---

**Q9.** Which IPv4 address range is designated as "private" (RFC 1918)?

(A) 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
(B) 127.0.0.0/8, 169.254.0.0/16, 224.0.0.0/4
(C) 100.64.0.0/10, 198.51.100.0/24, 203.0.113.0/24
(D) 0.0.0.0/8, 240.0.0.0/4, 255.255.255.255/32

**>> Correct Answer: (A) 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16**
**Explanation:** RFC 1918 private ranges (not routable on Internet): Class A: 10.0.0.0–10.255.255.255, Class B: 172.16.0.0–172.31.255.255, Class C: 192.168.0.0–192.168.255.255. Used in home/corporate LANs with NAT for Internet access.

---

**Q10.** NAT (Network Address Translation) primarily solves:

(A) IP packet fragmentation across different MTU networks
(B) IPv4 address exhaustion by mapping multiple private IPs to a single public IP
(C) Encryption of IP packets during transit
(D) Automatic IP address assignment

**>> Correct Answer: (B) IPv4 address exhaustion by mapping multiple private IPs to one public IP**
**Explanation:** NAT allows an entire private network to share one public IP address. PAT (Port Address Translation / NAT overload) uses different port numbers to distinguish connections. NAT adds complexity (breaks end-to-end connectivity) and is a main reason IPv6 adoption has been slow.

---

## Section C: Routing

**Q11.** Dijkstra's algorithm is used in which routing protocol?

(A) RIP (Routing Information Protocol)
(B) BGP (Border Gateway Protocol)
(C) OSPF (Open Shortest Path First)
(D) EIGRP

**>> Correct Answer: (C) OSPF**
**Explanation:** OSPF is a Link State routing protocol — each router builds a complete topology map (LSDB) and runs Dijkstra's SPF (Shortest Path First) algorithm to compute shortest paths. RIP uses Distance Vector (Bellman-Ford). BGP uses path-vector algorithm.

---

**Q12.** RIP (Routing Information Protocol) limits network diameter to 15 hops because:

(A) 15 is the maximum number of routers in a LAN
(B) 16 hops is considered infinity (unreachable) to prevent routing loops
(C) RIP version 2 only supports /16 subnets
(D) 15 is the maximum TTL supported by UDP

**>> Correct Answer: (B) 16 = infinity to prevent routing loops**
**Explanation:** RIP's metric is hop count; maximum 15. Any route with metric ≥ 16 is considered unreachable (infinity). This limits scalability but prevents counting-to-infinity loops from propagating indefinitely. Count-to-infinity is partially mitigated by split horizon and poison reverse.

---

**Q13.** BGP (Border Gateway Protocol) is used for:

(A) Routing within an autonomous system (intra-AS)
(B) Routing between autonomous systems on the Internet (inter-AS)
(C) Address assignment in IPv6 networks
(D) Multicast routing

**>> Correct Answer: (B) Routing between autonomous systems (inter-AS)**
**Explanation:** BGP is the Internet's inter-domain routing protocol — the "glue" of the Internet. It exchanges reachability information between Autonomous Systems (AS). eBGP runs between different ASes; iBGP runs within an AS. Policy-based routing; uses TCP port 179.

---

## Section D: Transport Layer

**Q14.** The TCP three-way handshake sequence is:

(A) SYN → ACK → SYN-ACK
(B) SYN → SYN-ACK → ACK
(C) SYN-ACK → SYN → ACK
(D) ACK → SYN → FIN

**>> Correct Answer: (B) SYN → SYN-ACK → ACK**
**Explanation:** TCP connection establishment: 1) Client sends SYN (synchronize sequence number). 2) Server replies SYN-ACK (acknowledges client's SYN, sends its own SYN). 3) Client sends ACK. Connection established. Connection teardown uses a 4-way handshake: FIN → ACK → FIN → ACK.

---

**Q15.** TCP flow control uses which mechanism to prevent a fast sender from overwhelming a slow receiver?

(A) Congestion window (CWND)
(B) Receive window (RWND)
(C) Sequence numbers
(D) Checksum

**>> Correct Answer: (B) Receive window (RWND)**
**Explanation:** TCP flow control: the receiver advertises its available buffer size as RWND in each ACK. The sender may not have more than RWND bytes unacknowledged. Congestion control (CWND) handles network congestion (separate from flow control).

---

**Q16.** UDP is preferred over TCP for real-time applications like VoIP because:

(A) UDP guarantees delivery
(B) UDP has error correction built in
(C) UDP has lower overhead and no connection setup delay
(D) UDP uses less bandwidth

**>> Correct Answer: (C) Lower overhead and no connection setup delay**
**Explanation:** UDP: no handshake, no acknowledgments, no retransmission, no flow/congestion control. Header = 8 bytes (vs TCP's 20 bytes). For VoIP/video, a late packet is useless (better dropped than retransmitted). Low latency > reliability. RTP (Real-time Transport Protocol) runs over UDP for multimedia.

---

**Q17.** TCP's slow start algorithm:

(A) Reduces the transmission rate to prevent congestion collapse
(B) Begins with CWND=1 MSS and doubles it each RTT until a threshold
(C) Starts with maximum window size and gradually reduces
(D) Only activates after a timeout

**>> Correct Answer: (B) CWND=1 MSS, doubles each RTT until threshold**
**Explanation:** Slow start: CWND starts at 1 MSS, doubles each RTT (exponential growth) until it reaches ssthresh (slow start threshold). Then switches to congestion avoidance (linear increase: +1 MSS per RTT). On loss (timeout): ssthresh = CWND/2, restart slow start. On 3 duplicate ACKs (Reno): fast retransmit + fast recovery.

---

## Section E: Application Layer Protocols

**Q18.** DNS (Domain Name System) uses which transport protocol for most queries?

(A) TCP only
(B) UDP (port 53) for most queries; TCP for large responses/zone transfers
(C) ICMP
(D) SCTP

**>> Correct Answer: (B) UDP port 53; TCP for large responses**
**Explanation:** DNS queries/responses fit in one UDP datagram (≤512 bytes traditional, 4096 bytes with EDNS0). UDP is used for speed. If response exceeds limit or for zone transfers (AXFR), TCP port 53 is used. DNS over HTTPS (DoH) and DNS over TLS (DoT) use TCP for encryption.

---

**Q19.** Which protocol is used to automatically assign IP addresses to hosts on a network?

(A) DNS
(B) DHCP
(C) FTP
(D) SNMP

**>> Correct Answer: (B) DHCP**
**Explanation:** DHCP (Dynamic Host Configuration Protocol) automatically assigns IP address, subnet mask, default gateway, and DNS server addresses to hosts. Process: DORA — Discover (broadcast), Offer, Request, Acknowledge. Uses UDP ports 67 (server) and 68 (client).

---

**Q20.** HTTP is a stateless protocol. Sessions are maintained using:

(A) TCP connections
(B) Cookies, session tokens, or URL rewriting
(C) IP addresses
(D) MAC addresses

**>> Correct Answer: (B) Cookies, session tokens, or URL rewriting**
**Explanation:** HTTP has no built-in state tracking — each request is independent. Web applications maintain state by: cookies (stored in browser, sent with each request), server-side sessions (session ID in cookie), localStorage, or URL parameters. Persistent HTTP/1.1 and HTTP/2 connections reuse TCP connections but remain stateless.

---

**Q21.** Which HTTP method is idempotent (repeating has the same effect as doing once) but NOT safe?

(A) GET
(B) POST
(C) PUT
(D) DELETE

**>> Correct Answer: (C) PUT**
**Explanation:** Safe methods: GET, HEAD (no side effects). Idempotent but not safe: PUT (replace resource — same result if done 10 times), DELETE. Not idempotent: POST (creating a resource — each call creates a new one). GET is both safe and idempotent.

---

## Section F: Data Link Layer

**Q22.** The purpose of the preamble in an Ethernet frame is:

(A) Identify the source MAC address
(B) Provide bit synchronization between sender and receiver
(C) Indicate the type of network layer protocol
(D) Error detection

**>> Correct Answer: (B) Bit synchronization**
**Explanation:** Ethernet frame preamble: 7 bytes of alternating 10101010... followed by 1 byte SFD (Start Frame Delimiter: 10101011). The alternating pattern allows the receiver's clock to synchronize with the sender's clock before actual data arrives.

---

**Q23.** CSMA/CD (used in Ethernet) detects collisions and:

(A) Retransmits immediately
(B) Sends a jam signal, waits a random backoff time, then retransmits
(C) Switches to a different frequency channel
(D) Reduces the frame size and retransmits

**>> Correct Answer: (B) Jam signal + random backoff + retransmit**
**Explanation:** CSMA/CD: Carrier Sense (listen before transmit), Multiple Access (shared medium), Collision Detection (while transmitting, listen for collision). On collision: transmit 48-bit jam signal (ensure all stations detect collision), then wait random backoff time using binary exponential backoff, then retry.

---

**Q24.** VLANs (Virtual LANs) operate at which layer of the OSI model?

(A) Physical layer
(B) Data link layer (Layer 2)
(C) Network layer (Layer 3)
(D) Transport layer

**>> Correct Answer: (B) Data link layer (Layer 2)**
**Explanation:** VLANs logically segment a physical LAN into multiple broadcast domains at Layer 2. IEEE 802.1Q standard adds a 4-byte tag (VLAN ID) to Ethernet frames. Inter-VLAN routing requires a Layer 3 device (router or Layer 3 switch).

---

## Section G: Signal Transmission & Modulation

**Q25.** According to Nyquist's theorem, to perfectly reconstruct a signal of maximum frequency f Hz, the sampling rate must be at least:

(A) f samples/second
(B) f/2 samples/second
(C) 2f samples/second
(D) 4f samples/second

**>> Correct Answer: (C) 2f samples/second**
**Explanation:** Nyquist-Shannon sampling theorem: sampling rate ≥ 2 × maximum frequency (Nyquist rate). Sampling below this causes aliasing (high frequencies are misrepresented as lower frequencies). For voice (300-3400 Hz), telephone systems sample at 8000 Hz > 2×3400 = 6800 Hz.

---

**Q26.** In Frequency Division Multiplexing (FDM), multiple signals are transmitted simultaneously by:

(A) Interleaving bits in time slots
(B) Assigning each signal a different frequency band
(C) Using different transmission speeds
(D) Encoding data as different phase angles

**>> Correct Answer: (B) Assigning different frequency bands**
**Explanation:** FDM: the total bandwidth is divided into sub-bands; each signal occupies one band continuously in time. Used in traditional cable TV, radio broadcasting, and ADSL (upstream/downstream bands). Guard bands prevent inter-channel interference. TDM interleaves time slots instead.

---

**Q27.** In PCM (Pulse Code Modulation), if the sampling rate is 8000 samples/second and each sample is quantized to 256 levels, the bit rate is:

(A) 8000 bps
(B) 32,000 bps
(C) 64,000 bps
(D) 256,000 bps

**>> Correct Answer: (C) 64,000 bps**
**Explanation:** 256 levels = 2^8 → 8 bits per sample. Bit rate = 8000 samples/sec × 8 bits/sample = 64,000 bps = 64 kbps. This is the standard G.711 PCM telephone channel rate. T1 line = 24 channels × 64 kbps = 1.544 Mbps.

---

## Section H: Error Control

**Q28.** The Go-Back-N sliding window protocol requires the sender to retransmit:

(A) Only the lost or corrupted frame
(B) The lost frame and all subsequently transmitted frames
(C) The next frame after the lost one only
(D) All frames in the current window

**>> Correct Answer: (B) The lost frame and ALL subsequently transmitted frames**
**Explanation:** Go-Back-N: on receiving a NAK (or timeout), sender goes back to the lost frame N and retransmits it and ALL frames after it. Simple for receiver (needs no buffering for out-of-order) but wastes bandwidth. Selective Repeat (SR) retransmits ONLY the damaged frame.

---

**Q29.** In Selective Repeat protocol, the maximum sender window size for a n-bit sequence number is:

(A) 2^n
(B) 2^n - 1
(C) 2^(n-1)
(D) n

**>> Correct Answer: (C) 2^(n-1)**
**Explanation:** Selective Repeat: sender window size = receiver window size = 2^(n-1) (half the sequence space). This prevents ambiguity when the receiver cannot tell if arriving frames are new or retransmissions. Go-Back-N allows sender window = 2^n - 1 (receiver window = 1).

---

**Q30.** CRC (Cyclic Redundancy Check) is based on:

(A) Parity bit addition
(B) Polynomial division of message bits
(C) Checksum of byte values
(D) Hamming distance calculation

**>> Correct Answer: (B) Polynomial division of message bits**
**Explanation:** CRC treats message bits as a polynomial. Divides by a generator polynomial (e.g., CRC-32 uses x^32+x^26+...+1). The remainder (CRC value) is appended to the message. Receiver performs same division — non-zero remainder indicates error. Excellent for burst error detection.

---

## Section I: Network Performance Calculations

**Q31.** A 1 Gbps link has propagation delay of 20ms. A 1500-byte frame takes:

(A) 12 microseconds to transmit + 20ms propagation
(B) 1.5ms to transmit + 20ms propagation
(C) 12ms to transmit + 20ms propagation
(D) 150 microseconds to transmit + 20ms propagation

**>> Correct Answer: (A) 12 microseconds transmission + 20ms propagation**
**Explanation:** Transmission delay = frame size / link rate = (1500×8 bits) / (1×10^9 bps) = 12,000 / 10^9 = 12×10^-6 s = 12 μs. Propagation delay = 20ms (given). Total = 12μs + 20ms ≈ 20.012ms. Transmission delay is negligible at 1 Gbps.

---

**Q32.** What is the efficiency of Stop-and-Wait protocol when propagation delay >> transmission time (α >> 1)?

(A) Close to 1 (100%)
(B) Close to 0 (near 0%)
(C) Exactly 0.5 (50%)
(D) Depends on frame size only

**>> Correct Answer: (B) Close to 0**
**Explanation:** Efficiency = 1/(1+2α) where α = propagation delay/transmission time. When α >> 1, efficiency → 1/(2α) → 0. The sender spends most time waiting for ACK while the link is idle. Sliding window protocols solve this: efficiency = W/(1+2α) where W = window size.

---

**Q33.** The token ring protocol avoids collisions because:

(A) It uses CSMA/CD
(B) Only the station holding the token is permitted to transmit
(C) It uses a random backoff algorithm
(D) All stations transmit at the same time

**>> Correct Answer: (B) Only the station holding the token can transmit**
**Explanation:** Token Ring (IEEE 802.4/802.5): a special control frame (token) circulates around the ring. A station captures the token, transmits its frame, then releases the token. Deterministic, collision-free, predictable latency — suitable for industrial/real-time applications. FDDI uses similar token-passing on fiber.

---

**Q34.** OSPF divides large networks into "areas" to:

(A) Assign different IP address classes
(B) Reduce flooding of LSAs and limit topology database size
(C) Separate IPv4 and IPv6 routing
(D) Implement policy-based routing

**>> Correct Answer: (B) Reduce flooding of LSAs and limit topology database size**
**Explanation:** In OSPF, Link State Advertisements (LSAs) flood within an area only. Area 0 (backbone) connects all other areas through Area Border Routers (ABRs). This hierarchy reduces the LSDB size, limits SPF recalculation to the affected area, and improves scalability.

---

**Q35.** Which congestion control algorithm reduces CWND to 1 MSS upon detecting packet loss via timeout (as opposed to 3 duplicate ACKs)?

(A) TCP Tahoe
(B) TCP Reno only
(C) Both TCP Tahoe and TCP Reno
(D) Neither — both use linear reduction

**>> Correct Answer: (C) Both TCP Tahoe and TCP Reno**
**Explanation:** On timeout (severe congestion): BOTH Tahoe and Reno set CWND=1 and restart slow start (ssthresh = CWND/2 at time of loss). The difference: on 3 duplicate ACKs (mild congestion): Tahoe resets CWND=1 (slow start); Reno uses Fast Recovery (CWND = ssthresh + 3, stays in congestion avoidance). Reno is more efficient.

---

## Quick Reference

| Protocol | Port | Transport |
|---|---|---|
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| DNS | 53 | UDP (mostly) |
| DHCP | 67/68 | UDP |
| FTP | 20 (data), 21 (control) | TCP |
| SMTP | 25 | TCP |
| SSH | 22 | TCP |
| SNMP | 161 | UDP |
| TFTP | 69 | UDP |
| BGP | 179 | TCP |
