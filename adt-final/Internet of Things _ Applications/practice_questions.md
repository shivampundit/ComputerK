# Internet of Things & Applications — Practice Questions

> 30 questions covering IoT architecture, protocols, security, sensors, edge/fog/cloud computing, and applications.

---

## Section A: IoT Architecture

**Q1.** The IoT Reference Architecture typically has how many layers?

(A) 2 layers
(B) 3 layers (Perception, Network, Application)
(C) 5 layers
(D) 7 layers (like OSI)

**>> Correct Answer: (B) 3 layers**
**Explanation:** Standard IoT 3-layer architecture: 1) Perception Layer: physical devices — sensors and actuators that collect data (temperature, humidity, motion, etc.). 2) Network Layer: transmits data using WiFi, 3G/4G, ZigBee, LoRa, Ethernet. 3) Application Layer: delivers services — smart home, healthcare, agriculture, etc. Extended 5-layer model adds: Transport and Processing layers.

---

**Q2.** In the IoT ecosystem, an "actuator" is:

(A) A device that senses environmental data
(B) A device that takes a physical action in response to a control signal
(C) A cloud processing node
(D) A security module for device authentication

**>> Correct Answer: (B) A device that takes physical action on control signal**
**Explanation:** Sensors: collect data (input). Actuators: perform actions (output) — e.g., motor, relay, solenoid valve, LED, speaker. Example: temperature sensor detects overheating → actuator activates cooling fan. Both sensors and actuators together are "transducers" (convert one form of energy to another).

---

**Q3.** The term "Thing" in IoT refers to:

(A) Only smartphones
(B) Any physical or virtual object uniquely identifiable and able to communicate
(C) Cloud servers only
(D) Network routers and switches

**>> Correct Answer: (B) Any uniquely identifiable physical or virtual object that communicates**
**Explanation:** An IoT "Thing" = any device with: sensing/actuation capability, unique identity (IP address, MAC, UUID, URI), ability to communicate data over a network, and optionally processing capability. Examples: smart bulb, industrial sensor, wearable, autonomous vehicle, smart meter.

---

## Section B: IoT Communication Protocols

**Q4.** MQTT (Message Queuing Telemetry Transport) uses which communication model?

(A) Request-Response (like HTTP)
(B) Publish-Subscribe via a message broker
(C) Peer-to-peer direct messaging
(D) Broadcast only

**>> Correct Answer: (B) Publish-Subscribe via a broker**
**Explanation:** MQTT: lightweight pub/sub protocol designed for constrained devices and low-bandwidth networks. Publishers send messages to a topic on a broker; subscribers who subscribed to that topic receive the message. Broker (e.g., Mosquitto) decouples publishers and subscribers. Runs over TCP/IP; default port 1883 (8883 for TLS).

---

**Q5.** CoAP (Constrained Application Protocol) is designed for:

(A) High-bandwidth streaming from IoT devices
(B) RESTful web services on constrained devices (microcontrollers) using UDP
(C) Secure firmware updates over HTTPS
(D) Device-to-cloud communication only

**>> Correct Answer: (B) RESTful services on constrained devices over UDP**
**Explanation:** CoAP: lightweight REST-like protocol for IoT devices with limited CPU/memory. Uses UDP (not TCP) for low overhead. Supports GET/POST/PUT/DELETE like HTTP. Features: confirmable/non-confirmable messages, observe (subscribe to resource changes), block transfers. Port 5683 (5684 for DTLS).

---

**Q6.** AMQP (Advanced Message Queuing Protocol) differs from MQTT because:

(A) AMQP uses UDP; MQTT uses TCP
(B) AMQP is for enterprise-grade messaging with routing, queuing, and reliability guarantees
(C) AMQP only supports peer-to-peer; MQTT supports pub/sub
(D) AMQP has no broker; MQTT requires one

**>> Correct Answer: (B) AMQP is enterprise-grade with routing and reliability**
**Explanation:** AMQP: open standard for enterprise message queuing — supports complex routing (exchanges, queues, bindings), message acknowledgment, transactions, and security. Used in RabbitMQ, Azure Service Bus. MQTT: simpler, smaller footprint, designed for IoT sensors. AMQP is heavier but more feature-rich.

---

**Q7.** The MQTT QoS level that guarantees message delivery exactly once is:

(A) QoS 0 (At most once)
(B) QoS 1 (At least once)
(C) QoS 2 (Exactly once)
(D) QoS 3 (Best effort)

**>> Correct Answer: (C) QoS 2 (Exactly once)**
**Explanation:** MQTT QoS levels: QoS 0: fire-and-forget, no acknowledgment (may lose messages). QoS 1: publisher retries until ACK — may deliver duplicates. QoS 2: 4-step handshake (PUBLISH→PUBREC→PUBREL→PUBCOMP) — exactly once. Higher QoS = higher overhead. Use QoS 2 for billing/alarm systems.

---

## Section C: IoT Wireless Technologies

**Q8.** ZigBee is based on which IEEE standard and operates in which frequency band?

(A) IEEE 802.11, 2.4 GHz
(B) IEEE 802.15.4, 2.4 GHz (and 868/915 MHz)
(C) IEEE 802.16, 5 GHz
(D) IEEE 802.3, 60 GHz

**>> Correct Answer: (B) IEEE 802.15.4, 2.4 GHz**
**Explanation:** ZigBee: low-power, low-data-rate wireless PAN protocol based on IEEE 802.15.4. Frequency: 2.4 GHz (global), 868 MHz (Europe), 915 MHz (USA). Data rate: 250 kbps. Range: 10-100m. Supports mesh networking. Applications: smart home automation (Zigbee-based bulbs/locks), industrial sensors.

---

**Q9.** LoRa/LoRaWAN is best suited for:

(A) High-speed video streaming from IoT cameras
(B) Long-range, low-power, low-data-rate IoT applications
(C) Real-time industrial control with sub-millisecond latency
(D) High-density indoor deployments only

**>> Correct Answer: (B) Long-range, low-power, low-data-rate**
**Explanation:** LoRa (Long Range): spread-spectrum modulation technique. LoRaWAN: the MAC/network layer protocol using LoRa. Range: 2-15 km (rural), 1-5 km (urban). Battery life: years. Data rate: 0.3-50 kbps. Applications: smart agriculture, asset tracking, smart cities, water metering. Sub-GHz ISM bands (868/915 MHz).

---

**Q10.** Bluetooth Low Energy (BLE) differs from Classic Bluetooth because:

(A) BLE operates at 5 GHz; Classic Bluetooth at 2.4 GHz
(B) BLE is optimized for short bursts of data with very low power consumption
(C) BLE supports higher data rates than Classic Bluetooth
(D) BLE requires pairing for all communication

**>> Correct Answer: (B) BLE optimized for short data bursts with ultra-low power**
**Explanation:** BLE (Bluetooth 4.0+): designed for IoT — transmits short packets intermittently. Can operate on a coin cell battery for years. Data rate: ~1 Mbps (vs Classic BT 2-3 Mbps). Range: ~10m. Applications: fitness trackers, medical devices, proximity beacons (iBeacon), smart locks. Uses advertising packets for discovery.

---

**Q11.** NB-IoT (Narrowband IoT) is:

(A) A WiFi standard for IoT
(B) A cellular IoT standard (3GPP) using narrow frequency bands for deep penetration and low power
(C) A satellite-based IoT protocol
(D) An unlicensed spectrum protocol like LoRa

**>> Correct Answer: (B) Cellular IoT standard using narrow bands**
**Explanation:** NB-IoT: 3GPP standard (Release 13, 2016). Uses 200 kHz channel in licensed LTE bands. Features: deep indoor penetration (20 dB better than LTE), long battery life (10+ years), low cost modules. Data rate: ~20-250 kbps. Deployed by cellular operators. Competes with eMTC (Cat-M1) and LoRaWAN.

---

**Q12.** The "hidden node problem" in wireless IoT networks occurs when:

(A) A node cannot be discovered in the network
(B) Two nodes cannot hear each other but both can hear the access point, causing collision
(C) A node encrypts its location from the gateway
(D) Two nodes are too close and interfere with each other

**>> Correct Answer: (B) Two nodes can't hear each other but both reach the AP, causing collisions**
**Explanation:** Hidden node: Node A and Node C can both reach Node B (AP) but cannot hear each other. A and C may transmit simultaneously (collision at B) because neither senses the other's transmission. Solution: RTS/CTS (Request to Send/Clear to Send) handshake in 802.11 — announces pending transmission to all nodes in range.

---

## Section D: Edge, Fog, and Cloud Computing in IoT

**Q13.** Edge computing in IoT means:

(A) Processing all IoT data in a central cloud data center
(B) Processing data at or near the device/sensor, reducing latency and bandwidth
(C) Storing all IoT data on edge storage devices permanently
(D) Using cellular edge towers for network connectivity

**>> Correct Answer: (B) Processing near the device to reduce latency and bandwidth**
**Explanation:** Edge computing: compute happens at the network edge (device itself, gateway, or local server). Benefits: ultra-low latency (critical for autonomous vehicles, industrial control), reduced bandwidth (only send relevant data to cloud), offline operation (continue if cloud connectivity lost), privacy (sensitive data processed locally).

---

**Q14.** The difference between Edge computing and Fog computing is:

(A) Fog computing processes data on the end device; edge on a gateway
(B) Fog is Cisco's term for a multi-layer distributed architecture between device and cloud; edge is any computing near the device
(C) Edge computing uses cloud; Fog computing does not
(D) They are identical terms

**>> Correct Answer: (B) Fog is multi-layer distributed; edge is general near-device compute**
**Explanation:** Edge: general term for compute near the data source. Fog (Cisco's OpenFog Consortium): a distributed architecture with multiple layers — device, gateway (fog node), metropolitan, regional, and cloud. Fog enables horizontal distribution of compute/storage/networking along the continuum from device to cloud.

---

**Q15.** In an IoT cloud platform, a "digital twin" is:

(A) A backup copy of the IoT firmware
(B) A virtual representation of a physical asset that mirrors its real-time state
(C) Two identical IoT devices for redundancy
(D) A duplicate cloud subscription for disaster recovery

**>> Correct Answer: (B) Virtual representation mirroring real-time physical asset state**
**Explanation:** Digital twin: a dynamic virtual model synchronized with real physical asset via IoT sensors. Used for: simulation and testing, predictive maintenance (detect anomalies before failure), remote monitoring, and process optimization. Examples: GE's Predix, Siemens industrial twins, smart building management.

---

## Section E: IoT Security

**Q16.** Which of the following is the most significant security challenge unique to IoT devices?

(A) High computational power enabling complex attacks
(B) Resource constraints (limited CPU/memory) preventing strong encryption and security
(C) Devices connected only via wired networks
(D) IoT devices are always behind firewalls

**>> Correct Answer: (B) Resource constraints prevent strong security**
**Explanation:** IoT security challenges: constrained hardware (limited compute for TLS/AES), large attack surface (millions of devices), difficult to patch/update, often factory-default passwords unchanged, physically accessible, diverse protocols. Common attacks: botnets (Mirai), replay attacks, firmware attacks, MITM. Lightweight cryptography (TLS 1.3, DTLS) addresses constraints.

---

**Q17.** The Mirai botnet attack (2016) exploited IoT devices by:

(A) Breaking RSA encryption on routers
(B) Exploiting default username/password credentials to compromise devices for DDoS
(C) Using zero-day vulnerabilities in cloud platforms
(D) Physically accessing devices in data centers

**>> Correct Answer: (B) Default credentials to build DDoS botnet**
**Explanation:** Mirai: scanned internet for IoT devices (cameras, DVRs, routers) using a list of 60+ default credential pairs (admin/admin, root/root). Compromised ~600,000 devices, launched a 1.2 Tbps DDoS against Dyn DNS, taking down major websites. Lesson: always change default credentials, firmware updates, network segmentation.

---

**Q18.** DTLS (Datagram TLS) is used in IoT instead of TLS because:

(A) DTLS is weaker and easier to implement
(B) DTLS provides TLS-level security over UDP (used by CoAP)
(C) DTLS only encrypts headers
(D) DTLS is used for WiFi specifically

**>> Correct Answer: (B) TLS-level security over UDP**
**Explanation:** TLS runs over TCP. IoT protocols like CoAP use UDP. DTLS (RFC 6347) adapts TLS for UDP: adds handshake retransmission, sequence numbers, and replay protection to handle UDP's unreliability. Provides same security guarantees as TLS (authentication, encryption, integrity) but for datagram-based protocols.

---

## Section F: IoT Standards & Protocols

**Q19.** IEEE 802.15.4 defines the ______ layers for low-rate WPANs:

(A) Application and Network layers
(B) Physical (PHY) and MAC layers
(C) Transport and Session layers
(D) Network and Transport layers

**>> Correct Answer: (B) Physical and MAC layers**
**Explanation:** IEEE 802.15.4: defines PHY and MAC for Low-Rate Wireless Personal Area Networks (LR-WPANs). Upper-layer protocols built on top: ZigBee, 6LoWPAN (IPv6 over Low-power WPANs), Thread, WirelessHART. PHY layer: defines radio, frequency, modulation. MAC: handles frame format, CSMA-CA, beaconing.

---

**Q20.** 6LoWPAN stands for:

(A) 6th generation Low Power Area Network
(B) IPv6 over Low-Power Wireless Personal Area Networks
(C) 6-layer Low Power and Area Network Protocol
(D) Sixth-generation LoRa Protocol for Area Networks

**>> Correct Answer: (B) IPv6 over Low-Power Wireless Personal Area Networks**
**Explanation:** 6LoWPAN (RFC 4944): adaptation layer between IPv6 and IEEE 802.15.4. Provides: header compression (reduce 40-byte IPv6 header to ~2-3 bytes), fragmentation and reassembly (802.15.4 max frame=127 bytes, IPv6 min MTU=1280 bytes), and mesh addressing. Enables direct IPv6 connectivity for constrained IoT devices.

---

**Q21.** The MQTT broker in a publish-subscribe system is responsible for:

(A) Generating IoT device data
(B) Receiving messages from publishers and routing to matching subscribers
(C) Encrypting all IoT traffic
(D) Managing physical sensor hardware

**>> Correct Answer: (B) Receiving from publishers and routing to matching subscribers**
**Explanation:** MQTT broker (e.g., Eclipse Mosquitto, HiveMQ, AWS IoT Core): receives PUBLISH messages on topics, stores retained messages, manages subscriptions, handles authentication/authorization, and forwards messages to all clients subscribed to the matching topic. The broker is the central hub — failure = system failure (use clustering for HA).

---

## Section G: IoT Applications

**Q22.** Smart metering in a smart grid uses IoT to:

(A) Replace all physical meters with virtual meters
(B) Remotely read energy/water/gas consumption and enable dynamic pricing
(C) Eliminate the electrical grid
(D) Only monitor industrial consumption

**>> Correct Answer: (B) Remote reading and dynamic pricing**
**Explanation:** Smart meters use IoT communication (PLC, RF, NB-IoT) to automatically report consumption to utilities. Benefits: no manual meter reading, time-of-use pricing (off-peak incentives), outage detection, tamper detection, remote connect/disconnect, demand response programs. AMI (Advanced Metering Infrastructure) is the complete system.

---

**Q23.** In a smart agriculture IoT system, which sensor is used to measure soil moisture content?

(A) Thermocouple
(B) Capacitive soil moisture sensor or tensiometer
(C) PIR sensor
(D) Barometric pressure sensor

**>> Correct Answer: (B) Capacitive soil moisture sensor or tensiometer**
**Explanation:** Capacitive soil moisture sensors measure dielectric permittivity of soil (changes with water content). Tensiometers measure soil water tension (suction). Used with LoRa/ZigBee to create wireless irrigation systems. Automated irrigation based on soil moisture reduces water usage by 30-50%. Other sensors: NPK sensors, pH sensors, leaf wetness.

---

**Q24.** RFID (Radio Frequency Identification) differs from NFC because:

(A) NFC is longer range; RFID is shorter
(B) RFID can work at longer ranges (up to meters); NFC is limited to ~4 cm
(C) RFID requires batteries; NFC is passive
(D) NFC uses 5 GHz; RFID uses 2.4 GHz

**>> Correct Answer: (B) RFID longer range; NFC very short range (~4 cm)**
**Explanation:** RFID: various frequencies (LF 125 kHz: <10 cm; HF 13.56 MHz: <1m; UHF 860-960 MHz: up to 10m; microwave: longer). Passive tags (no battery) powered by reader's field. NFC: subset of HF RFID at 13.56 MHz, max 4 cm. NFC adds peer-to-peer and card emulation modes (contactless payment). RFID used in supply chain, access control.

---

**Q25.** Industrial IoT (IIoT) uses which communication protocol commonly found in factory automation?

(A) HTTP/REST
(B) OPC-UA (Open Platform Communications Unified Architecture)
(C) FTP
(D) SMTP

**>> Correct Answer: (B) OPC-UA**
**Explanation:** OPC-UA: platform-independent, secure industrial communication standard. Provides: semantic data modeling, security (certificate-based authentication + encryption), both client-server and pub/sub patterns, and time-series data. Supported by all major industrial automation vendors (Siemens, Rockwell, Beckhoff). Foundation of Industrie 4.0 and IIoT.

---

## Section H: IoT Data & Analytics

**Q26.** In IoT time-series data, "data aggregation" at the edge node is done to:

(A) Increase data resolution before sending to cloud
(B) Reduce data volume by summarizing (min/max/avg) before transmission
(C) Encrypt data for security
(D) Convert sensor data to text format

**>> Correct Answer: (B) Reduce data volume by summarizing before transmission**
**Explanation:** IoT devices may generate thousands of readings per second. Transmitting raw data to cloud is expensive (bandwidth, energy, storage). Edge aggregation: compute min/max/avg over a window, detect events/anomalies locally, send only summaries or alerts. Reduces 90%+ of data sent while preserving key information.

---

**Q27.** The primary purpose of a "gateway" in an IoT system is:

(A) Only to provide internet connectivity
(B) Protocol translation, data aggregation, and bridging between local IoT networks and the internet/cloud
(C) Physical device manufacturing
(D) Only power distribution to IoT sensors

**>> Correct Answer: (B) Protocol translation, aggregation, and bridging**
**Explanation:** IoT gateway: aggregates data from local low-power devices (ZigBee, BLE, LoRa) and bridges to IP networks. Functions: protocol translation (ZigBee→MQTT), data aggregation, local processing (edge compute), security (TLS, authentication), device management, and buffering during connectivity loss. Examples: Raspberry Pi gateway, industrial IoT routers.

---

## Section I: IoT Protocols & Architecture Deep Dive

**Q28.** Thread is an IoT networking protocol that:

(A) Replaces TCP/IP entirely
(B) Is built on IEEE 802.15.4 and uses IPv6, forming a mesh network without a single point of failure
(C) Is a proprietary Apple-only protocol
(D) Requires a central hub for all communication

**>> Correct Answer: (B) 802.15.4-based IPv6 mesh, no single point of failure**
**Explanation:** Thread (developed by Google, Apple, ARM, Samsung): low-power wireless mesh protocol based on IEEE 802.15.4 + 6LoWPAN + IPv6. Key feature: no single point of failure — multiple routers can reach the internet via Thread Border Router. Used in Apple HomeKit, Google Home. Competing with ZigBee in smart home.

---

**Q29.** Matter (formerly Project CHIP) is significant in IoT because:

(A) It is a new physical connector standard
(B) It is an application-layer standard for smart home interoperability across ecosystems (Apple, Google, Amazon, Samsung)
(C) It replaces WiFi for IoT devices
(D) It is a cloud platform for industrial IoT

**>> Correct Answer: (B) Smart home interoperability standard across major ecosystems**
**Explanation:** Matter (Connectivity Standards Alliance, 2022): open-source application-layer standard for smart home devices. Devices supporting Matter work with Apple HomeKit, Google Home, Amazon Alexa, and Samsung SmartThings — solving fragmentation. Runs over Thread and WiFi. Uses IPv6 exclusively.

---

**Q30.** The primary difference between a sensor network and IoT is:

(A) Sensor networks use IP addressing; IoT does not
(B) IoT emphasizes internet connectivity, data analytics, and services; sensor networks focus on local sensing
(C) Sensor networks are newer than IoT
(D) IoT only uses wired connections

**>> Correct Answer: (B) IoT adds internet connectivity, analytics, and cloud services**
**Explanation:** Wireless Sensor Networks (WSN): collect environmental data locally, may not connect to internet, focus on data acquisition. IoT = WSN + Internet + Cloud + Analytics + Services + User Applications. IoT emphasizes: IP connectivity, cloud integration, big data analytics, machine learning, REST APIs, and user-facing applications/services. IoT is a superset concept.

---

## Quick Reference: Wireless IoT Technologies

| Technology | Standard | Range | Data Rate | Use Case |
|---|---|---|---|---|
| ZigBee | IEEE 802.15.4 | 10-100m | 250 kbps | Smart home, automation |
| BLE | Bluetooth 4.0+ | ~10m | 1 Mbps | Wearables, beacons |
| LoRaWAN | LoRa | 2-15 km | 0.3-50 kbps | Smart cities, agriculture |
| NB-IoT | 3GPP | Wide (cellular) | 20-250 kbps | Smart metering, tracking |
| WiFi (IoT) | 802.11b/g/n | ~100m | Mbps+ | Home IoT, cameras |
| Z-Wave | — | 30m | 9-100 kbps | Smart home |
| RFID (UHF) | ISO 18000 | Up to 10m | — | Supply chain |
