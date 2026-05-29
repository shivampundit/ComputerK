# [Back to Index](README.md)

# 📶 WIRELESS NETWORKS & MOBILE COMPUTING — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Wireless Communication Fundamentals
2. WiFi (IEEE 802.11) Standards
3. Cellular Networks (1G – 5G)
4. Bluetooth & Short-Range Wireless
5. Mobile IP & Handoff
6. Wireless MAC & Access Protocols
7. Wireless Security
8. Mobile Computing Architecture

---

# 📡 MODULE 1: WIRELESS COMMUNICATION FUNDAMENTALS

## 1.1 Wireless vs Wired Networks

| Feature | Wired | Wireless |
|---------|-------|---------|
| Medium | Physical cable | Electromagnetic waves |
| Bandwidth | Higher, stable | Variable |
| Security | More secure | More vulnerable |
| Mobility | None | Full |
| Installation | Fixed | Flexible |
| Interference | Minimal | Significant |

## 1.2 Electromagnetic Spectrum Used

| Band | Frequency | Technology |
|------|-----------|-----------|
| **Radio** | 3 KHz – 300 MHz | AM/FM radio, TV |
| **Microwave** | 300 MHz – 300 GHz | WiFi, cellular, satellite |
| **Infrared** | 300 GHz – 430 THz | TV remote, IrDA |
| **Visible Light** | 430–770 THz | Li-Fi |

## 1.3 Wireless Propagation Issues

| Issue | Cause | Effect |
|-------|-------|--------|
| **Path Loss** | Signal spreads over distance | Signal weakens with distance² |
| **Multipath** | Signals bounce off objects | Fading, interference |
| **Doppler Effect** | Relative motion | Frequency shift |
| **Shadowing** | Obstacles block signal | Dead zones |
| **Interference** | Multiple sources on same frequency | Signal corruption |
| **Hidden Terminal Problem** | Two nodes can't hear each other but collide at AP | CSMA/CA fails |
| **Exposed Terminal Problem** | Unnecessary transmission deferral | Reduced throughput |

## 1.4 MIMO (Multiple Input Multiple Output)
- Multiple antennas at transmitter and receiver.
- **Spatial multiplexing:** Multiple data streams simultaneously → higher throughput.
- **Beamforming:** Direct signal toward specific user.
- Used in: 802.11n/ac/ax, 4G LTE, 5G.

---

### MCQs — Section 1

## Q1. The "hidden terminal problem" in wireless networks refers to:
A. A node that cannot access the network  
B. Two nodes that cannot hear each other causing collisions at the access point  
C. A node that is physically hidden  
D. A wireless node with no security

> **Correct Option: B**
> **Explanation:** Hidden terminal: Nodes A and C can both reach access point B but cannot hear each other. Both transmit, causing collision at B — not detected by either node.

---

# 📶 MODULE 2: WiFi (IEEE 802.11) STANDARDS

## 2.1 IEEE 802.11 Standards Comparison

| Standard | Generation | Band | Max Speed | Range | Key Feature |
|----------|-----------|------|-----------|-------|-------------|
| **802.11b** | WiFi 1 | 2.4 GHz | 11 Mbps | ~30m | First popular WiFi |
| **802.11a** | WiFi 2 | 5 GHz | 54 Mbps | ~15m | Less congested band |
| **802.11g** | WiFi 3 | 2.4 GHz | 54 Mbps | ~30m | Popular home WiFi |
| **802.11n** | WiFi 4 | 2.4/5 GHz | 600 Mbps | ~70m | MIMO; dual band |
| **802.11ac** | WiFi 5 | 5 GHz | 3.5 Gbps | ~35m | MU-MIMO, beamforming |
| **802.11ax** | WiFi 6/6E | 2.4/5/6 GHz | 9.6 Gbps | ~35m | OFDMA; dense environments |
| **802.11be** | WiFi 7 | 2.4/5/6 GHz | 46 Gbps | ~35m | Multi-Link Operation |

## 2.2 WiFi Components

| Component | Role |
|-----------|------|
| **AP (Access Point)** | Central node; connects wireless clients to wired network |
| **BSS (Basic Service Set)** | Single AP with its associated clients |
| **ESS (Extended Service Set)** | Multiple APs with same SSID; coverage extension |
| **IBSS (Ad-hoc)** | Direct device-to-device; no AP |
| **SSID** | Network name (up to 32 characters) |
| **BSSID** | MAC address of AP |

## 2.3 WiFi Security Protocols

| Protocol | Year | Key Size | Status |
|----------|------|----------|--------|
| **WEP** | 1997 | 40/104-bit | Broken — deprecated |
| **WPA** | 2003 | TKIP | Compromised |
| **WPA2** | 2004 | AES-CCMP | Current standard |
| **WPA3** | 2018 | AES-256, SAE | Latest; stronger |

---

### MCQs — Section 2

## Q2. Which IEEE 802.11 standard introduced MIMO technology?
A. 802.11a  
B. 802.11g  
C. 802.11n  
D. 802.11ac

> **Correct Option: C**
> **Explanation:** IEEE 802.11n (WiFi 4) introduced MIMO (Multiple Input Multiple Output) for higher throughput and range.

## Q3. WPA3 introduced _____ to replace the older Pre-Shared Key (PSK) for more secure key exchange:
A. TKIP  
B. SAE (Simultaneous Authentication of Equals)  
C. WEP  
D. AES-128

> **Correct Option: B**
> **Explanation:** WPA3 uses SAE (Dragonfly key exchange) instead of PSK, providing forward secrecy and resistance to offline dictionary attacks.

---

# 📱 MODULE 3: CELLULAR NETWORKS (1G – 5G)

## 3.1 Evolution of Cellular Networks

| Generation | Year | Technology | Data Rate | Key Feature |
|-----------|------|-----------|-----------|-------------|
| **1G** | 1980s | AMPS, NMT | Voice only | Analog; no data |
| **2G** | 1990s | GSM, CDMA | 9.6–14.4 Kbps | Digital voice, SMS |
| **2.5G** | Late 1990s | GPRS, EDGE | 56–384 Kbps | Packet data added |
| **3G** | 2000s | WCDMA, CDMA2000 | 2–42 Mbps | Mobile internet |
| **3.5G** | Mid-2000s | HSDPA, HSPA+ | 21–168 Mbps | Enhanced 3G |
| **4G LTE** | 2010s | LTE, LTE-A | 100–1000 Mbps | All-IP; no circuit switching |
| **5G** | 2019+ | NR (New Radio) | 1–20+ Gbps | Ultra-low latency; IoT; massive MIMO |

## 3.2 Multiple Access Technologies

| Technology | Generation | Method |
|-----------|-----------|--------|
| **FDMA** | 1G | Divide frequency band into channels |
| **TDMA** | 2G (GSM) | Share frequency; time slots per user |
| **CDMA** | 2G/3G | Each user gets unique code; all share same frequency/time |
| **OFDMA** | 4G LTE, 5G | Orthogonal sub-carriers; flexible allocation |

## 3.3 GSM Architecture

```
Mobile Station (MS)
      ↓
Base Transceiver Station (BTS)  ← Radio interface
      ↓
Base Station Controller (BSC)   ← Manages BTS
      ↓
Mobile Switching Center (MSC)   ← Core; routing
      ↓
PSTN / Internet
```

## 3.4 5G Key Features
- **eMBB (Enhanced Mobile Broadband):** High speeds (1–10 Gbps).
- **mMTC (Massive Machine Type Comm.):** Connect billions of IoT devices.
- **URLLC (Ultra-Reliable Low Latency):** <1ms latency; critical applications.
- **Technologies:** Massive MIMO, millimeter waves (mmWave), network slicing, beamforming.
- **Frequency bands:** Sub-6 GHz (wide coverage) + mmWave 24–100 GHz (high speed, short range).

---

### MCQs — Section 3

## Q4. Which access technology is used in 4G LTE networks?
A. FDMA  
B. TDMA  
C. CDMA  
D. OFDMA

> **Correct Option: D**
> **Explanation:** 4G LTE uses OFDMA (Orthogonal Frequency Division Multiple Access) for the downlink, enabling flexible resource allocation across sub-carriers.

## Q5. 5G's URLLC use case refers to:
A. Very high data rates for mobile video  
B. Connecting billions of IoT sensors  
C. Ultra-reliable communication with very low latency (<1ms)  
D. Enhanced broadband for smartphones

> **Correct Option: C**
> **Explanation:** URLLC (Ultra-Reliable Low Latency Communication) targets critical applications like autonomous vehicles, remote surgery requiring <1ms latency and 99.9999% reliability.

---

# 🔵 MODULE 4: BLUETOOTH & SHORT-RANGE WIRELESS

## 4.1 Bluetooth Versions

| Version | Max Speed | Range | Key Feature |
|---------|-----------|-------|-------------|
| Bluetooth 2.1 | 3 Mbps | 10m | Secure Simple Pairing |
| Bluetooth 4.0 | 24 Mbps / BLE 1 Mbps | 50m | BLE (Low Energy) introduced |
| Bluetooth 5.0 | 2 Mbps (BLE) | 240m | 4× range, 2× speed vs 4.2 |
| Bluetooth 5.3 | 2 Mbps | 300m | Enhanced power control |

## 4.2 Short-Range Wireless Technologies

| Technology | Standard | Range | Speed | Use Case |
|-----------|---------|-------|-------|---------|
| **Bluetooth** | IEEE 802.15.1 | ~10–300m | 1–24 Mbps | Personal devices, audio |
| **Zigbee** | IEEE 802.15.4 | ~10–100m | 250 Kbps | IoT, smart home |
| **Z-Wave** | Z-Wave Alliance | ~30m | 100 Kbps | Home automation |
| **NFC** | ISO 14443 | < 4cm | 424 Kbps | Payment, access cards |
| **RFID** | ISO 18000 | cm to 100m | Varies | Inventory, tracking |
| **UWB** | IEEE 802.15.3a | ~10m | 480 Mbps | Precise location |

## 4.3 Piconet and Scatternet (Bluetooth)
- **Piconet:** 1 master + up to 7 active slaves.
- **Scatternet:** Multiple overlapping piconets; a device can be slave in multiple.
- **Frequency Hopping:** 2.4 GHz ISM band; hops 1600 times/second across 79 channels.

---

### MCQs — Section 4

## Q6. NFC (Near Field Communication) operates at a maximum range of approximately:
A. 10 cm  
B. 1 meter  
C. 10 meters  
D. 100 meters

> **Correct Option: A**
> **Explanation:** NFC works at very short range (< 4 cm typically, up to ~10 cm), requiring near-contact — used in contactless payments.

---

# 🔀 MODULE 5: MOBILE IP & HANDOFF

## 5.1 Mobile IP (RFC 3344)
- Allows mobile devices to maintain connections while **changing IP networks**.
- **Entities:**
  - **Mobile Node (MN):** The mobile device.
  - **Home Agent (HA):** Router at home network; tunnels packets to mobile node.
  - **Foreign Agent (FA):** Router at visited network; delivers tunneled packets.
  - **Care-of Address (CoA):** Temporary IP at visited network.
- **Triangular Routing Problem:** Sender → Home Agent → Mobile Node (inefficient).

## 5.2 Handoff / Handover Types

| Type | When | What's Transferred |
|------|------|-------------------|
| **Hard Handoff** | Old connection dropped before new one established | Connection, channel |
| **Soft Handoff** | Connected to both old and new simultaneously | Multiple connections |
| **Horizontal** | Same technology (LTE → LTE) | Just base station |
| **Vertical** | Different technology (4G → WiFi) | Network type + station |

## 5.3 Handoff Triggers
- Signal strength falls below threshold.
- Load balancing across base stations.
- User preference (prefer WiFi over cellular).

---

### MCQs — Section 5

## Q7. In Mobile IP, the Care-of Address (CoA) is:
A. The permanent home address of the mobile node  
B. The temporary address assigned at the visited network  
C. The address of the Home Agent  
D. The broadcast address of the subnet

> **Correct Option: B**
> **Explanation:** CoA is the temporary address assigned to the mobile node at the visited (foreign) network; Home Agent tunnels packets to this address.

---

# 📡 MODULE 6: WIRELESS MAC PROTOCOLS

## 6.1 CSMA/CA (IEEE 802.11)
- **Carrier Sense Multiple Access / Collision Avoidance.**
- Cannot detect collision in wireless (unlike CSMA/CD in Ethernet) — avoids instead.
- **DCF (Distributed Coordination Function):** Core MAC mechanism.

**CSMA/CA Steps:**
1. Sense channel; if idle, wait for DIFS period.
2. If still idle, transmit; else wait random backoff.
3. Receive ACK; if no ACK, assume collision → retry with exponential backoff.

## 6.2 RTS/CTS Mechanism
- **Solves hidden terminal problem.**
- **RTS (Request to Send):** Sender sends small RTS frame.
- **CTS (Clear to Send):** AP replies; all nodes hearing CTS defer.
- Only used for large frames (overhead not worth it for small frames).

## 6.3 Wireless Channels (2.4 GHz)
- 14 channels total; only **3 non-overlapping:** channels 1, 6, 11.
- Channel width: 20 MHz or 40 MHz (802.11n+).

---

### MCQs — Section 6

## Q8. In IEEE 802.11, CSMA/CA avoids collisions using:
A. Carrier detection during transmission  
B. Random backoff timer before transmission  
C. Token passing mechanism  
D. Frequency division multiplexing

> **Correct Option: B**
> **Explanation:** CSMA/CA: nodes wait a random backoff time before transmitting on an idle channel — avoids simultaneous transmissions (collision avoidance, not detection).

---

# 🔒 MODULE 7: WIRELESS SECURITY

## 7.1 Wireless Attacks

| Attack | Description |
|--------|-------------|
| **Evil Twin / Rogue AP** | Attacker creates fake AP with same SSID |
| **War Driving** | Scanning for open/weak WiFi networks |
| **WEP Cracking** | Break WEP encryption (trivial) |
| **KRACK (WPA2)** | Key Reinstallation Attack on WPA2 4-way handshake |
| **Deauth Attack** | Send forged deauthentication frames to disconnect users |
| **WPS PIN Attack** | Brute force WPS 8-digit PIN |
| **Bluetooth Bluesnarfing** | Unauthorized access to Bluetooth device data |
| **Bluetooth Bluejacking** | Sending unsolicited messages |

## 7.2 Wireless Security Best Practices
- Use WPA3 (or WPA2-AES minimum).
- Disable WPS.
- Use hidden SSID + MAC filtering (weak defenses, not sufficient alone).
- Change default router credentials.
- Use HTTPS/VPN over public WiFi.
- Disable Bluetooth when not in use.
- Use 802.1X (EAP) enterprise authentication.

---

### MCQs — Section 7

## Q9. KRACK attack exploits a vulnerability in:
A. WEP encryption  
B. WPA2's 4-way handshake  
C. Bluetooth pairing  
D. WPS PIN

> **Correct Option: B**
> **Explanation:** KRACK (Key Reinstallation Attack, 2017) exploits WPA2's 4-way handshake to force nonce reuse, potentially decrypting encrypted traffic.

---

# 📱 MODULE 8: MOBILE COMPUTING ARCHITECTURE

## 8.1 Mobile Computing Components

| Component | Description |
|-----------|-------------|
| **Mobile Hardware** | Smartphones, tablets, laptops, wearables |
| **Mobile OS** | Android (Linux), iOS (XNU), KaiOS, HarmonyOS |
| **Mobile Middleware** | Abstraction layer; handles connectivity, sync |
| **Mobile Software** | Native apps, hybrid apps, web apps |

## 8.2 Mobile OS Comparison

| Feature | Android | iOS |
|---------|---------|-----|
| Kernel | Linux | XNU (hybrid) |
| App Store | Google Play (+ sideload) | App Store only |
| Language | Java/Kotlin | Swift/Objective-C |
| Open source | Mostly open (AOSP) | Closed source |
| Market share | ~72% | ~27% |

## 8.3 WAP (Wireless Application Protocol)
- Early protocol stack for internet on mobile (1999–2006s).
- **Layers:** WAE (Application), WSP (Session), WTP (Transaction), WTLS (Security), WDP (Datagram).
- **WML (Wireless Markup Language):** Like HTML for small screens.
- Now largely replaced by mobile browsers (HTML5, CSS3).

## 8.4 Mobile Cloud Computing (MCC)
- Offloads computation/storage to cloud from resource-constrained mobile devices.
- **Benefits:** Extended battery life, more storage, complex processing.
- **Challenges:** Latency, connectivity, privacy.
- **Mobile Edge Computing (MEC):** Bring cloud services closer (to base station level) to reduce latency.

---

### MCQs — Section 8

## Q10. Mobile Edge Computing (MEC) aims to:
A. Replace cloud computing entirely  
B. Move computing resources closer to mobile users at network edge  
C. Increase cloud server capacity  
D. Add more cellular base stations

> **Correct Option: B**
> **Explanation:** MEC (Mobile Edge Computing) deploys compute/storage at the edge of the network (near base stations), reducing latency for mobile applications.

---

*End of Topic 13 — Wireless Networks & Mobile Computing*  
*[← Back to Index](README.md)*
