# Internet of Things & Applications — Revision Notes

## 1. IoT Architecture (4-Layer Model)
1. **Perception Layer**: Sensors, actuators, RFID, cameras — collect data.
2. **Network Layer**: WiFi, Bluetooth, ZigBee, 4G/5G — transmit data.
3. **Processing Layer**: Cloud/Fog/Edge computing — process and store.
4. **Application Layer**: Smart home, healthcare, industry — end-user services.

## 2. IoT Communication Protocols
| Protocol | Range | Data Rate | Power | Use Case |
|---|---|---|---|---|
| Zigbee | 10-100m | 250 kbps | Low | Home automation |
| Z-Wave | ~30m | 100 kbps | Low | Smart home |
| Bluetooth LE | ~50m | 1 Mbps | Very low | Wearables |
| LoRa/LoRaWAN | km | <50 kbps | Very low | Agriculture, cities |
| NB-IoT | km | 200 kbps | Low | Cellular IoT |
| MQTT | — | — | Low overhead | IoT messaging protocol |
| CoAP | — | — | Low | Constrained devices |

## 3. MQTT Protocol
- **Publish-Subscribe** model; broker manages message distribution.
- **QoS levels**: 0 (at most once), 1 (at least once), 2 (exactly once).
- Lightweight — designed for constrained devices and unreliable networks.
- Topics are hierarchical: `home/bedroom/temperature`.

## 4. Edge vs Fog vs Cloud Computing
| Tier | Location | Latency | Storage | Use Case |
|---|---|---|---|---|
| **Edge** | On device/sensor | Ultra-low | Minimal | Real-time control |
| **Fog** | Local gateway/hub | Low | Medium | Pre-processing |
| **Cloud** | Data center | High | Unlimited | Analytics, AI |

## 5. IoT Security Challenges
- Default/weak credentials on devices.
- Lack of encryption on constrained devices.
- Difficulty patching firmware (long lifecycles).
- Physical access to devices.
- **Botnet risk**: Mirai botnet used IoT devices for DDoS.

## 6. Sensors & Actuators
- **Sensors**: Temperature (DHT11/22, LM35), Humidity, PIR (motion), Ultrasonic, Gas, Light (LDR).
- **Actuators**: Relays, motors, solenoids, LEDs.
- **Microcontrollers**: Arduino (AVR), ESP8266/ESP32 (WiFi built-in), Raspberry Pi (Linux SBC).

## 7. Standards & Organizations
- **IEEE 802.15.4**: PHY/MAC standard for low-rate wireless (Zigbee base).
- **OneM2M**: Global IoT standards body.
- **IETF**: CoAP (RFC 7252), 6LoWPAN (IPv6 over low-power wireless).

## 8. IoT Security Protocols
| Protocol | Based On | Purpose |
|---|---|---|
| TLS | TCP | Secure MQTT, HTTPS-based IoT |
| **DTLS** | UDP | TLS-equivalent security for CoAP (UDP-based) |
| WPA2/WPA3 | 802.11 | WiFi device authentication |
| RADIUS/802.1X | EAP | Enterprise IoT network access control |

- **DTLS (Datagram TLS)**: adapts TLS for UDP by adding sequence numbers, retransmission, replay protection.
- CoAP over DTLS is the secure IoT equivalent of HTTPS.
- **JOSE/JWT**: JSON Web Token for IoT API authentication.

## 9. Low-Power Wide-Area Networks (LPWAN) Comparison
| Technology | Standard | Spectrum | Range | Battery Life | Ideal Use |
|---|---|---|---|---|---|
| LoRaWAN | LoRa Alliance | Unlicensed (sub-GHz) | 2–15 km | ~10 years | Agriculture, smart city |
| NB-IoT | 3GPP LTE | Licensed | Wide (cellular) | ~10 years | Smart metering, tracking |
| Sigfox | Sigfox | Unlicensed (sub-GHz) | ~10 km | Years | Low-frequency alerts |
| LTE-M (Cat-M1) | 3GPP | Licensed | Wide | Years | Mobile IoT, wearables |

- **LoRaWAN vs NB-IoT**: LoRa = unlicensed spectrum (deploy anywhere); NB-IoT = carrier-dependent.
- **Duty cycle**: sub-GHz ISM band regulations limit transmission time (e.g., 1% in EU).

## 10. Emerging IoT Standards
### Thread & Matter
- **Thread**: IPv6 mesh protocol over IEEE 802.15.4; no single point of failure; used by Apple, Google, Samsung.
- **Matter** (2022): application-layer interoperability standard — Apple HomeKit, Google Home, Amazon Alexa, Samsung SmartThings all support Matter devices.
- Matter uses Thread (for low-power devices) and WiFi (for higher-bandwidth devices).

### 6LoWPAN
- IPv6 over Low-Power Wireless PAN (RFC 4944).
- Provides **header compression** (40-byte IPv6 → 2-3 bytes), fragmentation, mesh addressing.
- Enables direct IPv6 connectivity for constrained devices (IEEE 802.15.4 max frame = 127 bytes).

## 11. Digital Twin & Industrial IoT
- **Digital Twin**: a virtual replica of a physical asset updated in real-time via IoT sensors.
- Use cases: predictive maintenance, remote monitoring, simulation, process optimisation.
- Examples: GE Predix (jet engines), Siemens (factories), smart building management.
- **OPC-UA (OPC Unified Architecture)**: industrial interoperability standard for IIoT (Industrie 4.0); supports secure pub/sub and client-server.

## 12. RFID vs NFC vs Barcode
| Technology | Range | Data Rate | Power | Use Cases |
|---|---|---|---|---|
| RFID UHF | Up to 10 m | — | Passive/Active | Supply chain, inventory |
| RFID HF (13.56 MHz) | < 1 m | — | Passive | Access cards, library |
| NFC | < 4 cm | 106-848 kbps | Passive | Contactless payment, pairing |
| Barcode / QR | Line-of-sight | — | None | Product scanning |

- NFC is a **subset of HF RFID** at 13.56 MHz with additional peer-to-peer and card emulation modes.

## Exam Tips (Enhanced)
- MQTT = publish-subscribe, broker-based, **TCP** (port 1883 / 8883 for TLS).
- **CoAP** = RESTful over **UDP** (port 5683); DTLS secures CoAP (port 5684).
- Edge computing = closest to device, lowest latency; **Cloud = highest latency, unlimited storage**.
- LoRa = long range, low power, low data rate (agriculture, smart cities).
- Zigbee uses IEEE **802.15.4** at PHY/MAC layers; adds mesh networking on top.
- **MQTT QoS 2**: exactly-once delivery (4-step handshake — most expensive).
- **6LoWPAN** enables IPv6 on 802.15.4 devices via header compression.
- **Mirai botnet**: exploited default passwords on IoT devices for DDoS.
- **DTLS** = TLS for UDP — used when CoAP needs encryption.
- NFC range = ~4 cm (very short); RFID UHF = up to 10 m; remember the distinction.
- **Matter** = smart home interoperability (all major ecosystems); **Thread** = underlying mesh protocol.
- IoT gateway functions: protocol translation + data aggregation + edge compute + security.