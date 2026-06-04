# Wireless Networks & Mobile Computing — Revision Notes

## 1. Wireless LAN Standards (IEEE 802.11)
| Standard | Frequency | Max Speed | Range |
|---|---|---|---|
| 802.11a | 5 GHz | 54 Mbps | ~35m indoor |
| 802.11b | 2.4 GHz | **11 Mbps** | ~38m indoor |
| 802.11g | 2.4 GHz | 54 Mbps | ~38m indoor |
| 802.11n (WiFi 4) | 2.4/5 GHz | 600 Mbps | ~70m |
| 802.11ac (WiFi 5) | 5 GHz | 3.5 Gbps | ~35m |
| 802.11ax (WiFi 6) | 2.4/5/6 GHz | 9.6 Gbps | ~30m |

## 2. CSMA/CA (Wireless MAC)
- **Carrier Sense**: Listen before transmitting.
- **Collision Avoidance**: Use RTS/CTS handshake; random backoff.
- **DIFS**: Distributed Inter-Frame Space (before data frame).
- **SIFS**: Short IFS (before ACK/CTS — higher priority).
- **Hidden node problem**: A and C can't hear each other but both reach B → solved by RTS/CTS.

## 3. Cellular Networks
| Generation | Technology | Data Rate | Key Feature |
|---|---|---|---|
| 1G | AMPS | Voice only | Analog |
| 2G | GSM/CDMA | 9.6-384 kbps | Digital voice + SMS |
| 3G | WCDMA/CDMA2000 | 2-14 Mbps | Mobile data |
| 4G/LTE | OFDMA/MIMO | 100-1000 Mbps | All-IP |
| 5G | mmWave+sub-6GHz | 1-20 Gbps | Ultra-low latency |

## 4. Mobile IP
- **Home Agent (HA)**: Router at home network; intercepts packets for mobile node.
- **Foreign Agent (FA)**: Router at visited network; delivers packets to mobile node.
- **Care-of Address (CoA)**: Temporary address at foreign network.
- **Triangular routing**: Source → HA → FA → Mobile (inefficient).
- **Route optimization**: Correspondent node sends directly to CoA.

## 5. Handoff (Handover)
- **Hard handoff**: Connection to old BS broken before new BS connection (GSM, 2G).
- **Soft handoff**: Simultaneous connection to multiple BSs during transition (CDMA, 3G).
- **Vertical handoff**: Between different network types (WiFi ↔ 4G).

## 6. Spread Spectrum Techniques
- **FHSS (Frequency Hopping)**: Carrier hops among frequencies per pseudorandom sequence.
- **DSSS (Direct Sequence)**: Data spread by multiplying with high-rate PN code (chipping).
- **OFDM**: Multiple closely-spaced subcarriers; highly spectral efficient (4G/5G/WiFi).

## 7. Bluetooth
- Uses 2.4 GHz ISM band; FHSS with 79 channels hopping 1600 times/sec.
- **Piconet**: 1 master + up to 7 active slaves.
- **Scatternet**: Multiple overlapping piconets.
- **BLE (Bluetooth Low Energy)**: For IoT sensors; 3 advertising channels.

## 8. WiMAX (IEEE 802.16)
- Metropolitan Area Network (MAN) wireless; range ~50km.
- 802.16d (fixed), 802.16e (mobile WiMAX).

## 9. Challenges in Wireless Networks
- **Path loss**: Signal weakens with distance (free-space: ∝ d²).
- **Multipath fading**: Multiple reflected signals interfere.
- **Doppler effect**: Frequency shift due to movement.
- **Security**: WEP (broken) → WPA → WPA2 (AES-CCMP) → WPA3.

## 10. MIMO & Antenna Technologies
| MIMO Mode | Description | Benefit |
|---|---|---|
| Spatial Multiplexing | Multiple independent streams | Multiply throughput |
| Transmit Diversity | Same data on multiple antennas | Improve reliability |
| Beamforming | Focus energy in a direction | Extend range, reduce interference |
| MU-MIMO | Serve multiple users simultaneously | Better spectrum efficiency |
| **Massive MIMO** (5G) | 64-256 antennas | Very high capacity |

- MIMO capacity: C = B × log₂(1 + SNR) per stream × min(Tx, Rx) streams.
- **OFDM** (Orthogonal Frequency Division Multiplexing): divides channel into narrow orthogonal subcarriers, each experiencing flat fading.
- **Cyclic prefix** in OFDM absorbs multipath delay spread.

## 11. 5G Architecture
- **Spectrum**: Sub-6 GHz (FR1: wide coverage), mmWave FR2: 24-52 GHz (high speed, short range).
- **Network slicing**: virtual network instances on shared physical infrastructure.
  - eMBB: enhanced mobile broadband (high speed).
  - URLLC: ultra-reliable low-latency communication (autonomous vehicles, surgery).
  - mMTC: massive machine-type communications (IoT sensors).
- **5G Core**: service-based architecture; NFV (Network Functions Virtualisation) + SDN.
- Latency target: < 1 ms (URLLC).

## 12. Spread Spectrum — Processing Gain
- **Processing Gain (Gp)** = chip rate / data rate = spread bandwidth / original bandwidth.
- Higher Gp = better jamming resistance + lower probability of interception.
- Example: 1 Mbps data × 31-chip PN code → Gp = 31 ≈ 15 dB.
- **CDMA** uses Gp to separate users on same frequency with different PN codes.

## 13. Near-Far & Exposed Node Problems
- **Near-Far problem** (CDMA): nearby transmitter's signal overpowers distant transmitter at BS. Solution: closed-loop **power control** — BS commands each device to adjust transmit power.
- **Hidden node problem**: A and C cannot hear each other but both reach B → collision at B. Solution: **RTS/CTS** handshake.
- **Exposed node problem**: C hears B transmitting to A; defers its own C→D transmission unnecessarily. C→D would NOT interfere with B→A. Reduces network throughput.

## 14. Wireless Security Protocols
| Protocol | Key Exchange | Encryption | Vulnerabilities |
|---|---|---|---|
| WEP | — | RC4 (40-bit) | **Broken** — easy to crack |
| WPA | TKIP | RC4 | Improved but deprecated |
| WPA2-Personal | PSK (4-way handshake) | AES-CCMP | Offline dictionary attack on handshake |
| **WPA3-Personal** | **SAE (Dragonfly)** | AES-CCMP/GCMP | Forward secrecy; no offline attacks |
| WPA2/3-Enterprise | 802.1X + EAP | AES-CCMP | Per-user keys; mutual auth |

- **WPA3 SAE** (Simultaneous Authentication of Equals): Dragonfly handshake provides forward secrecy and resists offline dictionary attacks.
- **Evil Twin attack**: rogue AP with same SSID to perform MITM. Defence: 802.1X mutual authentication, VPN, HTTPS.

## 15. IEEE 802.11 Frame Types
- **Management frames**: Beacon (AP announces), Probe Request/Response, Authentication, Association.
- **Control frames**: RTS, CTS, ACK.
- **Data frames**: actual user data + LLC header.
- **SSID** (Service Set Identifier): network name. **BSSID**: AP's MAC address. **ESSID**: same SSID across multiple APs.

## Exam Tips (Enhanced)
- 802.11b = **11 Mbps** at 2.4 GHz (commonly used in problems as baseline).
- Hidden node problem → solved by **RTS/CTS** (not CSMA/CA alone).
- **Soft handoff** = CDMA/3G (make-before-break); **Hard handoff** = GSM/2G (break-before-make).
- Mobile IP: HA at home, FA at visited network, CoA = temp address.
- CSMA/CA (wireless) vs CSMA/CD (wired Ethernet) — CA avoids, CD detects.
- **WPA3 SAE** prevents offline dictionary attacks (WPA2-PSK is vulnerable to handshake capture + brute force).
- Processing Gain = chip rate / data rate — higher = more jamming-resistant.
- **Near-far problem**: power control solution; affects **CDMA** networks.
- **OFDM advantages**: resistant to multipath fading; used in 4G/5G/WiFi.
- **5G mmWave**: very high speed, very short range (~100m), blocked by walls — needs dense small cells.
- Network slicing: URLLC < 1ms latency (autonomous vehicles), eMBB (HD streaming), mMTC (IoT).
- Watch out: 802.11a = 5 GHz ONLY (no 2.4 GHz); 802.11g = 2.4 GHz only; 802.11n = BOTH bands.