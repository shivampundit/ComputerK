# Wireless Networks & Mobile Computing — Practice Questions

> 30 questions covering IEEE 802.11, mobile IP, cellular networks, handoff, Bluetooth, spread spectrum, and security.

---

## Section A: IEEE 802.11 (WiFi)

**Q1.** CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance) is used in wireless networks instead of CSMA/CD because:

(A) Wireless devices cannot detect collisions while transmitting (collision detection is impractical)
(B) CSMA/CA is faster than CSMA/CD
(C) Wireless networks have no collisions
(D) CSMA/CD requires physical cables

**>> Correct Answer: (A) Collision detection is impractical in wireless**
**Explanation:** In wireless, a transmitting node cannot simultaneously listen for collisions (near-far problem, hidden node problem, and the fact that the transmitted signal drowns out weaker incoming signals). CSMA/CA: listen before transmit, use random backoff to AVOID collisions. RTS/CTS mechanism addresses hidden node problem.

---

**Q2.** IEEE 802.11n (WiFi 4) achieves higher throughput compared to 802.11g primarily due to:

(A) Operating in the 60 GHz band
(B) MIMO (Multiple Input Multiple Output) antennas and channel bonding (40 MHz channels)
(C) Using DSSS instead of OFDM
(D) Operating only in the 5 GHz band

**>> Correct Answer: (B) MIMO and channel bonding**
**Explanation:** 802.11n improvements: MIMO (multiple antennas transmit/receive simultaneously using spatial multiplexing), channel bonding (combine two 20 MHz channels → 40 MHz), frame aggregation (send multiple frames in one transmission). Max speed: 600 Mbps theoretical. Operates at 2.4 GHz and/or 5 GHz.

---

**Q3.** The IEEE 802.11 standard defines which two sublayers of the Data Link Layer?

(A) LLC and IP sublayers
(B) LLC (Logical Link Control) and MAC (Medium Access Control) sublayers
(C) PHY and MAC sublayers
(D) TCP and MAC sublayers

**>> Correct Answer: (B) LLC and MAC sublayers**
**Explanation:** IEEE 802 architecture: Data link layer = LLC (IEEE 802.2, provides interface to network layer, flow control) + MAC (medium-specific access control — 802.11 for WiFi, 802.3 for Ethernet, 802.15.4 for ZigBee). Physical layer is separate. The MAC sublayer handles addressing and framing; LLC handles error control and multiplexing.

---

**Q4.** Which 802.11 standard operates exclusively in the 5 GHz band?

(A) 802.11b
(B) 802.11g
(C) 802.11a
(D) 802.11n

**>> Correct Answer: (C) 802.11a**
**Explanation:** IEEE 802.11 standards: 802.11b (2.4 GHz, 11 Mbps, DSSS), 802.11a (5 GHz only, 54 Mbps, OFDM), 802.11g (2.4 GHz, 54 Mbps, OFDM, backward compatible with b), 802.11n/WiFi4 (2.4+5 GHz, up to 600 Mbps, MIMO), 802.11ac/WiFi5 (5 GHz, up to 3.5 Gbps, MU-MIMO), 802.11ax/WiFi6 (2.4+5+6 GHz).

---

**Q5.** The DCF (Distributed Coordination Function) in 802.11 uses which access method?

(A) Token passing
(B) CSMA/CA with binary exponential backoff
(C) TDMA with fixed time slots
(D) Polling by a central coordinator

**>> Correct Answer: (B) CSMA/CA with binary exponential backoff**
**Explanation:** DCF: the basic 802.11 access method. When medium is idle for DIFS time, station transmits. On collision or busy medium: wait random backoff = random(0, 2^k - 1) × slot time where k = collision count (binary exponential backoff). PCF (Point Coordination Function) uses polling (optional, rarely implemented).

---

## Section B: Mobile IP

**Q6.** In Mobile IP, the Home Agent (HA) is responsible for:

(A) Assigning IP addresses to mobile nodes
(B) Maintaining location of mobile node and tunneling packets to its current Care-of Address
(C) Providing authentication for wireless connections
(D) Routing packets between access points

**>> Correct Answer: (B) Maintaining mobile node location and tunneling packets**
**Explanation:** Mobile IP: Home Agent (router on home network) maintains a mobility binding (home address ↔ care-of address). When a correspondent node sends a packet to MN's home address → HA intercepts, encapsulates in IP-in-IP tunnel, forwards to MN's current CoA. Foreign Agent (FA) at visited network helps receive tunneled packets.

---

**Q7.** The Care-of Address (CoA) in Mobile IP is:

(A) The permanent IP address of the mobile node (from home network)
(B) A temporary IP address at the visited network identifying the mobile node's current location
(C) The IP address of the home agent
(D) The address used for multicast communication

**>> Correct Answer: (B) Temporary address at visited network**
**Explanation:** CoA: when mobile node visits a foreign network, it gets a CoA (from FA announcement or DHCP). Types: Foreign Agent CoA (FA's address — multiple MNs share) or Co-located CoA (MN's own address at foreign network). MN registers CoA with HA → HA can forward packets. Home address remains permanent, CoA changes per visit.

---

**Q8.** "Triangle routing" (inefficiency) in Mobile IPv4 occurs because:

(A) The mobile node has to take a detour to reach the correspondent node
(B) All traffic is routed via the home agent even when shorter direct path exists
(C) Three routers are always involved in routing
(D) IPv4 has a triangular topology

**>> Correct Answer: (B) All traffic goes via home agent even if direct path is shorter**
**Explanation:** Triangle routing: Correspondent Node (CN) → Home Agent → Mobile Node. Even if CN and MN are geographically close, packets travel to HA first. Solution: Route Optimization (Mobile IPv6 feature) — CN caches MN's CoA and sends directly (direct routing). Mobile IPv6 has built-in route optimization; Mobile IPv4 needs extensions.

---

## Section C: Handoff / Handover

**Q9.** "Soft handoff" in CDMA networks is different from "hard handoff" because:

(A) Soft handoff breaks the old connection before establishing the new one
(B) Soft handoff maintains connections with multiple base stations simultaneously (make before break)
(C) Soft handoff uses different frequencies
(D) Soft handoff requires the mobile node to power off and on

**>> Correct Answer: (B) Soft handoff: maintains multiple connections simultaneously (make before break)**
**Explanation:** Hard handoff (GSM, FDMA/TDMA): break old connection, then make new connection (break-before-make) — brief interruption. Soft handoff (CDMA): mobile communicates with multiple BSs simultaneously; seamless transition. Possible because CDMA uses same frequency — all BSs can communicate on same channel.

---

**Q10.** Inter-cell handoff (horizontal handoff) vs Inter-system handoff (vertical handoff) differs in that:

(A) Horizontal handoff is between different technologies (WiFi to 3G); vertical is within same technology
(B) Vertical handoff is between different wireless technologies (e.g., WiFi to LTE); horizontal is between cells of same technology
(C) Both are the same term
(D) Horizontal handoff requires manual user action

**>> Correct Answer: (B) Vertical: between technologies; horizontal: within same technology**
**Explanation:** Horizontal handoff: between cells of same technology (cell A to cell B in 4G network). Vertical handoff: between different access technologies (WiFi to LTE to 5G). Vertical handoff is more complex: different authentication, addressing, QoS, and billing systems. Used when moving from indoor WiFi to outdoor cellular.

---

## Section D: Cellular Networks

**Q11.** In cellular networks, the term "frequency reuse" means:

(A) Using the same frequency in adjacent cells
(B) Using the same frequencies in non-adjacent cells far enough apart to avoid interference
(C) Each cell uses all available frequencies
(D) Mobile phones reuse frequencies from previous calls

**>> Correct Answer: (B) Same frequencies in non-adjacent cells far enough apart**
**Explanation:** Frequency reuse: cells are grouped into clusters; same frequency set reused in cells of different clusters separated by sufficient distance (reuse distance). Reuse factor N = cluster size (typically 7 for FDMA). Smaller N = more capacity but more co-channel interference. CDMA uses universal frequency reuse (N=1) — distinguishes by codes, not frequency.

---

**Q12.** The main advancement of 3G over 2G cellular networks was:

(A) Introduction of voice calling
(B) Higher data rates and packet-switched data services for mobile internet
(C) Frequency-hopping spread spectrum
(D) Introduction of SIM cards

**>> Correct Answer: (B) Higher data rates and packet-switched data services**
**Explanation:** 2G (GSM/CDMA): digital voice, SMS, circuit-switched data (GPRS/EDGE up to ~384 kbps). 3G (UMTS/WCDMA, CDMA2000): packet-switched data, video calls, mobile broadband (up to 14.4 Mbps with HSPA+). 4G (LTE): all-IP, flat architecture, up to 150 Mbps (LTE-A: 1 Gbps). 5G: mmWave, network slicing, <1ms latency.

---

**Q13.** 4G LTE uses which multiple access technology?

(A) TDMA (Time Division Multiple Access) like GSM
(B) CDMA (Code Division Multiple Access) like 3G UMTS
(C) OFDMA (Orthogonal Frequency Division Multiple Access)
(D) FDMA (Frequency Division Multiple Access) like 1G

**>> Correct Answer: (C) OFDMA**
**Explanation:** LTE downlink: OFDMA — divides available spectrum into many orthogonal subcarriers (15 kHz spacing); users are assigned resource blocks (12 subcarriers × 0.5ms slots). LTE uplink: SC-FDMA (Single Carrier FDMA) — reduces peak-to-average power ratio for handset battery efficiency. OFDM is also used in 802.11a/g/n/ac.

---

**Q14.** Network slicing in 5G refers to:

(A) Physically dividing the network into multiple independent segments
(B) Creating multiple virtual network instances on shared infrastructure, each optimized for different use cases
(C) Slicing data packets for faster transmission
(D) Dividing spectrum into equal slices for different operators

**>> Correct Answer: (B) Multiple virtual networks on shared infrastructure for different use cases**
**Explanation:** 5G network slicing: using SDN and NFV, one physical network can host multiple logical "slices" simultaneously. Example: eMBB slice (enhanced mobile broadband — high speed), URLLC slice (ultra-reliable low latency — autonomous vehicles, surgery), mMTC slice (massive IoT — smart cities). Each slice has different QoS requirements.

---

## Section E: Bluetooth & Personal Area Networks

**Q15.** In a Bluetooth piconet, the architecture consists of:

(A) Multiple equal-peer devices
(B) One master device and up to 7 active slave devices (255 parked)
(C) Multiple masters and one slave
(D) A central coordinator and unlimited clients

**>> Correct Answer: (B) One master and up to 7 active slaves**
**Explanation:** Bluetooth piconet: master device controls timing and frequency hopping sequence; slaves synchronize to master. Max 7 active slaves; additional devices can be "parked" (inactive state, still synchronized). Multiple overlapping piconets = scatternet (a device can be slave in multiple piconets; or master in one and slave in another).

---

**Q16.** Bluetooth uses which spread spectrum technique?

(A) DSSS (Direct Sequence Spread Spectrum)
(B) FHSS (Frequency Hopping Spread Spectrum)
(C) OFDM (Orthogonal Frequency Division Multiplexing)
(D) CDMA (Code Division Multiple Access)

**>> Correct Answer: (B) FHSS**
**Explanation:** Bluetooth Classic: FHSS with 1600 hops/second across 79 channels (2.4 GHz ISM band, 1 MHz spacing). Fast frequency hopping makes it resistant to interference and difficult to intercept. BLE (Bluetooth Low Energy) uses 3 advertising channels and 37 data channels, also with FHSS. Compared to WiFi's DSSS/OFDM.

---

## Section F: Spread Spectrum

**Q17.** In Direct Sequence Spread Spectrum (DSSS), the data signal is:

(A) Transmitted on a rapidly changing frequency sequence
(B) Multiplied by a pseudorandom noise (PN) code to spread it over a wide bandwidth
(C) Compressed before transmission
(D) Encrypted using AES before spreading

**>> Correct Answer: (B) Multiplied by PN code to spread over wide bandwidth**
**Explanation:** DSSS: each data bit is multiplied by a PN chip sequence (higher rate), spreading the signal across a wide bandwidth. Processing gain = chip rate / data rate. Benefits: jamming resistance (spread signal below noise floor), CDMA (different codes for different users), and robustness to multipath fading. Used in IEEE 802.11b, GPS, CDMA IS-95.

---

**Q18.** Processing gain in spread spectrum is defined as:

(A) The ratio of data rate to chip rate
(B) The ratio of spread bandwidth to original data bandwidth (chip rate / data rate)
(C) The power increase after spreading
(D) The number of channels available

**>> Correct Answer: (B) Spread bandwidth / original bandwidth (chip rate / data rate)**
**Explanation:** Processing gain (Gp) = Bandwidth_spread / Bandwidth_data = chip rate / data rate. Higher Gp = better jamming resistance and lower probability of interception. Example: 1 Mbps data × 31-chip PN sequence → 31 Mbps spread signal → Gp = 31 (≈ 15 dB). CDMA systems have Gp = 10-1000.

---

**Q19.** OFDM's key advantage over single-carrier transmission is:

(A) Higher peak power
(B) Resistance to multipath fading — subcarriers are narrow enough that each experiences flat fading
(C) Simpler receiver design
(D) Uses less spectrum

**>> Correct Answer: (B) Resistance to multipath through narrow subcarrier flat fading**
**Explanation:** OFDM: divides wideband channel into many narrow orthogonal subcarriers. Each subcarrier is narrow → flat fading (simple 1-tap equalizer per subcarrier vs complex equalizer for wideband). Cyclic prefix (CP) absorbs multipath delay spread. Key technology: 4G LTE, WiFi 802.11a/g/n, 5G NR, DSL (ADSL).

---

## Section G: WiMAX & Other Standards

**Q20.** IEEE 802.16 (WiMAX) was designed for:

(A) Short-range PAN communication
(B) Broadband wireless metropolitan area network (MAN) access — "wireless DSL"
(C) Indoor-only local area networks
(D) Vehicle-to-vehicle communication

**>> Correct Answer: (B) Broadband wireless MAN — "wireless DSL"**
**Explanation:** WiMAX (Worldwide Interoperability for Microwave Access): IEEE 802.16e (mobile WiMAX). Range: up to 50 km (fixed), 3-10 km (mobile). Speed: up to 75 Mbps. Uses OFDMA. Designed as "wireless last mile" alternative to DSL/cable. Largely replaced by LTE in market. Fixed WiMAX: line-of-sight; Mobile WiMAX: NLOS.

---

**Q21.** The "near-far problem" in CDMA networks refers to:

(A) Difficulty connecting to distant base stations
(B) A nearby transmitter overpowering a distant transmitter's signal at the receiver
(C) A mobile node moving too far from the base station
(D) Radio waves not reaching distant receivers

**>> Correct Answer: (B) Nearby transmitter overpowers distant transmitter**
**Explanation:** Near-far problem: in CDMA, all users share the same frequency. A user close to BS transmits at high power → overwhelms signal from distant user. Solution: power control — BS continuously measures each user's signal and commands power adjustment. CDMA systems use both open-loop and closed-loop power control.

---

## Section H: Mobile Security

**Q22.** WPA3 improves upon WPA2 by:

(A) Reducing encryption key size for performance
(B) Using Simultaneous Authentication of Equals (SAE) to replace PSK, preventing offline dictionary attacks
(C) Eliminating the need for passwords
(D) Using symmetric instead of asymmetric encryption

**>> Correct Answer: (B) SAE replaces PSK, preventing offline dictionary attacks**
**Explanation:** WPA2-Personal uses PSK (Pre-Shared Key) — 4-way handshake captures can be subjected to offline dictionary attacks. WPA3-Personal: SAE (Dragonfly key exchange) — provides forward secrecy and is resistant to offline dictionary attacks (each authentication attempt requires network interaction). Also adds Enhanced Open (opportunistic encryption for public WiFi).

---

**Q23.** In a Man-in-the-Middle (MITM) attack on a WiFi network, an attacker:

(A) Physically disconnects the access point
(B) Creates a rogue AP to intercept traffic between clients and the legitimate network
(C) Floods the network with packets (DDoS)
(D) Modifies firmware of IoT devices

**>> Correct Answer: (B) Rogue AP intercepts traffic between clients and network**
**Explanation:** Evil Twin attack (WiFi MITM): attacker creates a rogue AP with same SSID as legitimate AP. Clients connect to rogue AP (stronger signal) — attacker can intercept, read, or modify traffic. Defense: HTTPS/TLS encryption (end-to-end), certificate validation, 802.1X enterprise authentication (mutual authentication), VPN.

---

**Q24.** 802.1X (EAP-based) authentication provides:

(A) MAC address filtering
(B) Port-based network access control with mutual authentication between client and RADIUS server
(C) Static IP address assignment
(D) Wireless channel selection

**>> Correct Answer: (B) Port-based NAC with mutual authentication via RADIUS**
**Explanation:** 802.1X / EAP: enterprise WiFi security. Supplicant (client) ↔ Authenticator (AP) ↔ Authentication Server (RADIUS). AP blocks all traffic until authentication completes. EAP methods: EAP-TLS (certificates, strongest), PEAP (MS-CHAPv2 in TLS tunnel), EAP-TTLS. Per-user, per-session keys prevent credential sharing and rogue AP attacks.

---

## Section I: Mobile Computing Concepts

**Q25.** The "bandwidth asymmetry" challenge in mobile networks means:

(A) Upload and download speeds are different in 3G/4G
(B) Mobile networks have widely varying bandwidth due to signal strength, interference, and mobility
(C) Bandwidth is allocated asymmetrically between operators
(D) Only one direction (uplink or downlink) is supported at a time

**>> Correct Answer: (B) Widely varying bandwidth due to signal, interference, mobility**
**Explanation:** Mobile bandwidth asymmetry (in context of challenges): bandwidth varies significantly as mobile node moves (signal attenuation, Doppler effect, multipath fading, handoffs). Applications must adapt: video streaming with adaptive bitrate (DASH), TCP congestion control tuned for wireless, prefetching content during good connectivity.

---

**Q26.** Location services on mobile devices can use:

(A) GPS only
(B) GPS, WiFi positioning, cell tower triangulation, and Bluetooth beacons
(C) WiFi only
(D) Cellular only

**>> Correct Answer: (B) GPS, WiFi, cell tower, and Bluetooth beacons**
**Explanation:** Hybrid location: GPS (accurate outdoors, slow TTFF, power hungry), WiFi positioning (Google/Apple scan WiFi SSIDs against database), Cell ID triangulation (approximate, low power), BLE beacons (indoor positioning, ~1m accuracy). Android/iOS use "fused location provider" combining all sources for best accuracy/power tradeoff.

---

**Q27.** The "exposed node" problem in wireless networks is when:

(A) A node's IP address is exposed to attackers
(B) A node unnecessarily defers transmission thinking its transmission would interfere, when it actually wouldn't
(C) A hidden node exposes itself via RTS/CTS
(D) A node transmits without checking the channel

**>> Correct Answer: (B) Node unnecessarily defers transmission when it's safe to transmit**
**Explanation:** Exposed node (complementary to hidden node): Node B transmits to A; Node C hears B's transmission, defers its own transmission to D (fearing collision). But C→D wouldn't interfere with B→A (different destination, out of range). Exposed node reduces throughput unnecessarily. RTS/CTS partially addresses this.

---

**Q28.** Mobile IPv6 (MIPv6) improves over Mobile IPv4 by:

(A) Removing the need for a home agent
(B) Supporting route optimization natively without foreign agents; correspondent nodes can send directly to MN
(C) Adding foreign agents in every network
(D) Using only IPv4 addresses for tunneling

**>> Correct Answer: (B) Native route optimization; no foreign agents; direct communication**
**Explanation:** MIPv6 improvements: no Foreign Agent (mobile node gets CoA directly via DHCP/SLAAC). Route optimization built-in — MN sends Binding Update to correspondent directly → CN can route directly to CoA. IPv6 header has Routing Header type 2 for direct routing. No triangle routing after initial binding exchange.

---

**Q29.** In 5G, mmWave frequencies refer to:

(A) 700 MHz - 2 GHz bands
(B) 24 GHz - 100 GHz bands
(C) 2.4 GHz and 5 GHz WiFi bands
(D) Sub-1 GHz frequencies

**>> Correct Answer: (B) 24 GHz - 100 GHz bands**
**Explanation:** 5G spectrum: Sub-6 GHz (FR1: 450 MHz - 6 GHz) — better coverage, lower speed. mmWave (FR2: 24.25 - 52.6 GHz) — very high speed (multi-Gbps), very high frequency, short range (~100m), line-of-sight, blocked by walls/rain/foliage. Used in dense urban deployments, stadiums. Requires massive MIMO and beamforming.

---

**Q30.** MIMO (Multiple-Input Multiple-Output) antenna technology in wireless:

(A) Reduces the number of required antennas
(B) Uses multiple antennas at transmitter and receiver to increase throughput (spatial multiplexing) or reliability (diversity)
(C) Multiplies the frequency band by the number of antennas
(D) Eliminates multipath fading entirely

**>> Correct Answer: (B) Multiple antennas for higher throughput or reliability**
**Explanation:** MIMO modes: Spatial multiplexing (send multiple independent streams → multiply throughput, capacity = min(Tx,Rx) streams), Transmit diversity (send same data on multiple antennas → reliability), Beamforming (focus energy in specific direction → range/SINR improvement). MU-MIMO (802.11ac/5G): serve multiple users simultaneously. Massive MIMO (5G): 64-256 antennas.

---

## Quick Reference: Cellular Generation Comparison

| Generation | Technology | Multiple Access | Key Feature |
|---|---|---|---|
| 1G | AMPS | FDMA | Analog voice |
| 2G | GSM, IS-95 | TDMA, CDMA | Digital voice, SMS |
| 2.5G | GPRS, EDGE | TDMA+packet | Packet data |
| 3G | UMTS/WCDMA | W-CDMA | Mobile internet |
| 4G | LTE | OFDMA | All-IP, high speed |
| 5G | NR | OFDMA+NOMA | mmWave, slicing, <1ms |
