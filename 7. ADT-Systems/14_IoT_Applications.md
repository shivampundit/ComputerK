# [Back to Index](README.md)

# 🌐 INTERNET OF THINGS & APPLICATIONS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. IoT Fundamentals & Architecture
2. IoT Protocols & Standards
3. Sensors & Actuators
4. IoT Connectivity Technologies
5. IoT Platforms & Cloud Integration
6. IoT Applications & Domains
7. IoT Security & Privacy
8. Edge Computing & Fog Computing

---

# 🌍 MODULE 1: IOT FUNDAMENTALS & ARCHITECTURE

## 1.1 What is IoT?
- **IoT (Internet of Things):** Network of physical objects embedded with sensors, software, and connectivity to collect and exchange data over the internet without human intervention.
- **Origin:** Kevin Ashton coined the term in 1999 at MIT Auto-ID Center.
- **Scale:** ~15–30 billion connected devices by 2030 (estimates vary).

## 1.2 IoT Characteristics
- **Interconnectivity:** Any object can connect to global information infrastructure.
- **Things-Related Services:** IoT can provide services related to the "things".
- **Heterogeneity:** Devices are diverse; different hardware, software, networks.
- **Dynamic Changes:** Device state changes dynamically.
- **Enormous Scale:** Large number of devices interconnected.
- **Safety & Security:** Challenging due to many devices.

## 1.3 IoT Architecture (4-Layer Model)

```
┌─────────────────────────────────────────┐
│ 4. Application Layer                    │  Smart home, health, industry apps
│   (Smart Services & Applications)       │
├─────────────────────────────────────────┤
│ 3. Processing / Middleware Layer        │  Cloud, analytics, databases
│   (Data Processing & Storage)          │
├─────────────────────────────────────────┤
│ 2. Network Layer                        │  WiFi, 4G/5G, Zigbee, LPWAN
│   (Connectivity & Transmission)        │
├─────────────────────────────────────────┤
│ 1. Perception / Sensing Layer           │  Sensors, RFID, actuators
│   (Physical Devices & Sensors)         │
└─────────────────────────────────────────┘
```

## 1.4 IoT Reference Architecture (ITU-T)

| Layer | Name | Function |
|-------|------|----------|
| **Device** | Sensing + Actuating | Collect data; execute actions |
| **Network** | Communication | Transmit data to cloud/processing |
| **Service Support** | Capability Exposure | Data management, generic APIs |
| **Management** | Device & Network Management | Provisioning, monitoring |
| **Security** | Cross-layer Security | Authentication, encryption |
| **Application** | Vertical Applications | Smart city, healthcare, etc. |

---

### MCQs — Section 1

## Q1. The term "Internet of Things" was coined by:
A. Tim Berners-Lee  
B. Kevin Ashton  
C. Vint Cerf  
D. Mark Weiser

> **Correct Option: B**
> **Explanation:** Kevin Ashton coined "Internet of Things" in 1999 while working on RFID supply chain management at MIT Auto-ID Center.

---

# 📡 MODULE 2: IOT PROTOCOLS & STANDARDS

## 2.1 IoT Protocol Stack

| Layer | Protocols |
|-------|----------|
| **Application** | MQTT, CoAP, AMQP, HTTP/REST, XMPP |
| **Transport** | TCP, UDP |
| **Network** | IPv6, 6LoWPAN |
| **Data Link** | Zigbee, Bluetooth, LoRa, WiFi |
| **Physical** | Radio, light, etc. |

## 2.2 Key IoT Protocols Comparison

| Protocol | Full Name | Transport | Pattern | Best For |
|----------|-----------|-----------|---------|---------|
| **MQTT** | Message Queue Telemetry Transport | TCP | Pub-Sub | IoT messaging; constrained devices |
| **CoAP** | Constrained Application Protocol | UDP | Request-Response | Resource-constrained devices |
| **AMQP** | Advanced Message Queuing Protocol | TCP | Pub-Sub / Request-Reply | Enterprise messaging |
| **HTTP/REST** | Hypertext Transfer Protocol | TCP | Request-Response | Web APIs; less constrained devices |
| **XMPP** | Extensible Messaging and Presence Protocol | TCP | Pub-Sub | Chat, real-time messaging |
| **DDS** | Data Distribution Service | UDP | Pub-Sub | Real-time, industrial IoT |

## 2.3 MQTT (Most Important for IoT)
- **Lightweight publish-subscribe protocol** for constrained devices and low-bandwidth networks.
- **Components:**
  - **Broker:** Central server; routes messages (e.g., Mosquitto, AWS IoT Core).
  - **Publisher:** Sends messages to topics.
  - **Subscriber:** Receives messages from subscribed topics.
- **QoS Levels:**

| Level | Guarantee | Use |
|-------|----------|-----|
| QoS 0 | At most once (fire and forget) | Non-critical telemetry |
| QoS 1 | At least once (may duplicate) | Most IoT use |
| QoS 2 | Exactly once | Billing, transactions |

- **Port:** 1883 (plain), 8883 (TLS).

## 2.4 CoAP
- Designed for **machine-to-machine (M2M)** communication.
- Runs over **UDP** (unreliable but fast).
- Methods: GET, POST, PUT, DELETE (like HTTP).
- Built-in observe (subscribe to resource changes).
- **6LoWPAN:** IPv6 adaptation layer for low-power networks (Zigbee, etc.).

---

### MCQs — Section 2

## Q2. MQTT protocol uses which communication model?
A. Request-Response  
B. Publish-Subscribe  
C. Client-Server  
D. Peer-to-Peer

> **Correct Option: B**
> **Explanation:** MQTT is a publish-subscribe protocol: publishers push messages to topics on a broker; subscribers receive messages for topics they're subscribed to.

## Q3. CoAP protocol differs from HTTP primarily in that:
A. CoAP uses TCP instead of UDP  
B. CoAP runs over UDP and is designed for constrained devices  
C. CoAP does not support GET/POST methods  
D. CoAP requires encryption always

> **Correct Option: B**
> **Explanation:** CoAP is designed for resource-constrained devices using UDP for low overhead, unlike HTTP which uses TCP and is heavier.

---

# 🔬 MODULE 3: SENSORS & ACTUATORS

## 3.1 Sensors
- **Sensor:** Device that detects/measures physical conditions and converts to data.

| Sensor Type | Measures | Examples |
|------------|---------|---------|
| **Temperature** | Heat | Thermistors, DHT11, DS18B20 |
| **Humidity** | Moisture | DHT22, SHT31 |
| **Pressure** | Air/fluid pressure | BMP280, MPX |
| **Motion/Accelerometer** | Movement, tilt, vibration | MPU6050, ADXL345 |
| **Proximity** | Distance | IR sensor, ultrasonic (HC-SR04) |
| **Light** | Illuminance | LDR, BH1750 |
| **GPS** | Location | NEO-6M GPS |
| **Gas/Air Quality** | CO, CO2, VOC | MQ-2, MQ135 |
| **Gyroscope** | Angular velocity | MPU6050 |
| **ECG/EEG** | Biomedical signals | ADS1292 |

## 3.2 Actuators
- **Actuator:** Device that receives a signal and performs a physical action.

| Actuator | Action |
|----------|--------|
| **Servo Motor** | Precise angular position |
| **Stepper Motor** | Incremental rotation |
| **Solenoid** | Linear electromagnetic force |
| **Relay** | Electrically controlled switch |
| **LED** | Light output |
| **Speaker/Buzzer** | Sound output |
| **Display (LCD/OLED)** | Visual output |

## 3.3 Microcontrollers & Microprocessors in IoT

| Platform | Type | Key Feature | Language |
|----------|------|-------------|----------|
| **Arduino** | Microcontroller | Low cost; simple; low power | C/C++ |
| **Raspberry Pi** | Microprocessor (SBC) | Full Linux OS; higher power | Python, C++ |
| **ESP8266/ESP32** | Microcontroller + WiFi | Built-in WiFi/BT; cheap | C++, MicroPython |
| **STM32** | Microcontroller | Industrial grade; low power | C/C++ |
| **BeagleBone** | Microprocessor (SBC) | Real-time PRUs | Python, C++ |

---

### MCQs — Section 3

## Q4. An actuator in an IoT system:
A. Measures environmental conditions  
B. Processes and stores data  
C. Receives signals and performs physical actions  
D. Transmits data wirelessly

> **Correct Option: C**
> **Explanation:** Actuators convert electrical signals into physical actions — motors, relays, valves, displays are actuators.

---

# 📶 MODULE 4: IOT CONNECTIVITY TECHNOLOGIES

## 4.1 Short Range vs Long Range

| Category | Technologies | Range | Power | Data Rate |
|----------|-------------|-------|-------|-----------|
| **Short Range** | WiFi, Bluetooth, Zigbee, Z-Wave, NFC | < 100m | Medium–High | High |
| **LPWAN** | LoRa, Sigfox, NB-IoT, LTE-M | km range | Very Low | Low |
| **Cellular** | 4G LTE, 5G, LTE-M, NB-IoT | Wide area | High | High |
| **Wired** | Ethernet, RS-485, CAN bus | Limited | N/A | High |

## 4.2 LPWAN Technologies (Low Power Wide Area Network)

| Technology | Range | Data Rate | Battery Life | Best For |
|-----------|-------|-----------|-------------|---------|
| **LoRa / LoRaWAN** | 15 km rural | 0.3–50 Kbps | 10+ years | Agriculture, tracking |
| **Sigfox** | 50 km rural | 100–600 bps | 10+ years | Simple telemetry |
| **NB-IoT** | Cellular coverage | 20–250 Kbps | 10+ years | Urban IoT; 4G+ coverage |
| **LTE-M (Cat-M1)** | Cellular coverage | 1 Mbps | 5–10 years | Mobile IoT; voice capable |

## 4.3 Comparison for IoT Application Choice

| Application | Best Technology |
|-------------|----------------|
| Smart home automation | Zigbee, Z-Wave, WiFi |
| Asset tracking (city) | NB-IoT, LTE-M |
| Agricultural sensors | LoRaWAN |
| Industrial sensors | Ethernet, WiFi, LTE |
| Wearables | Bluetooth, WiFi |
| Contactless payment | NFC |
| Smart metering | NB-IoT, LoRaWAN |

---

### MCQs — Section 4

## Q5. LoRaWAN is best suited for:
A. High-bandwidth video streaming  
B. Low-power, long-range, infrequent data transmission  
C. Real-time video surveillance  
D. High-speed mobile internet

> **Correct Option: B**
> **Explanation:** LoRaWAN is a LPWAN protocol — designed for battery-powered devices sending small amounts of data over long distances (smart agriculture, tracking, metering).

---

# ☁️ MODULE 5: IOT PLATFORMS & CLOUD INTEGRATION

## 5.1 IoT Platform Components

| Component | Purpose |
|-----------|---------|
| **Device Management** | Register, provision, monitor, update devices |
| **Connectivity Management** | Handle diverse protocols (MQTT, CoAP, HTTP) |
| **Data Ingestion** | Collect high-volume sensor data |
| **Data Storage** | Time-series DB, data lake |
| **Analytics** | Real-time and historical analysis |
| **Security** | Authentication, authorization, encryption |
| **API/Integration** | Connect to enterprise systems |

## 5.2 Major IoT Platforms

| Platform | Provider | Key Feature |
|----------|---------|------------|
| **AWS IoT Core** | Amazon | MQTT broker; rules engine; device shadow |
| **Azure IoT Hub** | Microsoft | Device management; twin; DPS |
| **Google Cloud IoT** | Google | Pub/Sub; BigQuery integration |
| **IBM Watson IoT** | IBM | AI-powered analytics |
| **Bosch IoT Suite** | Bosch | Industrial IoT |
| **ThingsBoard** | Open source | Self-hosted; dashboards |
| **Losant** | Losant | No-code IoT workflows |

## 5.3 Device Shadow / Digital Twin
- **Device Shadow:** Virtual representation of device state in cloud.
- Allows apps to interact with device even when offline.
- **Digital Twin:** Comprehensive virtual model of a physical system; used in manufacturing, smart cities.

---

### MCQs — Section 5

## Q6. A "Device Shadow" (Digital Twin) in IoT:
A. Copies all hardware components  
B. Maintains a virtual representation of device state in the cloud  
C. Shadows another device for backup  
D. Provides physical security for the device

> **Correct Option: B**
> **Explanation:** Device Shadow = virtual representation of a physical device's current state in the cloud, enabling interaction even when the device is offline.

---

# 🏙️ MODULE 6: IOT APPLICATIONS & DOMAINS

## 6.1 IoT Application Domains

| Domain | Applications |
|--------|-------------|
| **Smart Home** | Smart lighting, thermostats, locks, appliances, security cameras |
| **Smart City** | Smart parking, traffic management, waste management, street lighting |
| **Healthcare** | Remote patient monitoring, wearable health devices, smart hospital |
| **Industrial IoT (IIoT)** | Predictive maintenance, asset tracking, process automation |
| **Smart Agriculture** | Precision irrigation, soil monitoring, livestock tracking |
| **Smart Grid** | Smart meters, demand response, renewable integration |
| **Transportation** | Connected vehicles, fleet management, autonomous driving |
| **Retail** | Smart shelves, inventory, customer behavior analytics |
| **Environment** | Air quality, flood detection, pollution monitoring |

## 6.2 Smart City Components
- **Smart Parking:** Sensors detect vacancy; direct drivers via app.
- **Smart Traffic:** Adaptive signal control based on real-time traffic.
- **Smart Waste:** Sensors in bins alert when full for optimized collection.
- **Public Safety:** Smart surveillance, gunshot detection, emergency response.
- **Smart Street Lighting:** Dim/brighten based on occupancy and time.

## 6.3 Healthcare IoT
- **Wearables:** Smartwatches (ECG, SpO2, activity).
- **Remote Patient Monitoring:** Continuous vital signs (BP, glucose) transmitted to doctors.
- **Smart Pills:** Ingestible sensors that confirm medication taken.
- **Hospital Asset Tracking:** RFID for equipment location.

---

### MCQs — Section 6

## Q7. IIoT (Industrial Internet of Things) is primarily focused on:
A. Consumer electronics connectivity  
B. Industrial automation, monitoring, and predictive maintenance  
C. Social media integration  
D. Entertainment devices

> **Correct Option: B**
> **Explanation:** IIoT applies IoT to industrial settings — manufacturing, energy, oil & gas — for automation, predictive maintenance, quality control.

---

# 🔐 MODULE 7: IOT SECURITY & PRIVACY

## 7.1 IoT Security Challenges

| Challenge | Description |
|-----------|-------------|
| **Heterogeneity** | Diverse devices; difficult unified security |
| **Resource constraints** | Limited CPU/memory for crypto operations |
| **Physical access** | Devices often unattended; physical tampering risk |
| **Firmware vulnerabilities** | Rarely updated; old vulnerabilities persist |
| **Default credentials** | Many devices with default admin/admin |
| **Massive scale** | Millions of devices = huge attack surface |
| **Lifecycle management** | Long device lifespans; support ends before device |

## 7.2 Common IoT Attacks

| Attack | Description |
|--------|-------------|
| **Mirai Botnet** | Compromised IoT devices (DVRs, cameras) launch DDoS |
| **Firmware exploitation** | Extract and reverse firmware; find vulnerabilities |
| **Man-in-the-Middle** | Intercept unencrypted communication |
| **Replay Attack** | Capture and replay sensor data or commands |
| **Side Channel Attack** | Power analysis, timing to extract keys |
| **Physical Tampering** | JTAG access, memory dump |
| **Jamming** | Disrupt wireless communication |

## 7.3 IoT Security Best Practices
- Use **TLS/DTLS** for encrypted communication.
- **Mutual authentication** (device AND server verify each other).
- **Secure boot:** Verify firmware integrity before running.
- **OTA updates:** Enable over-the-air firmware updates.
- **Unique credentials** per device (not default passwords).
- **Network segmentation:** IoT devices on separate VLAN.
- **Principle of least privilege** for device permissions.

## 7.4 IoT Privacy Concerns
- Continuous data collection raises privacy issues.
- **GDPR (EU):** Consent and purpose limitation for personal data.
- **Data minimization:** Collect only what's necessary.
- Edge processing helps privacy (sensitive data processed locally).

---

### MCQs — Section 7

## Q8. The Mirai botnet attack demonstrated:
A. SQL injection on IoT databases  
B. That poorly secured IoT devices could be weaponized for large DDoS attacks  
C. Physical tampering with IoT devices  
D. Cryptographic weaknesses in MQTT

> **Correct Option: B**
> **Explanation:** Mirai (2016) infected hundreds of thousands of IoT devices (cameras, DVRs) using default credentials, then used them to launch record-breaking DDoS attacks.

---

# 🏭 MODULE 8: EDGE COMPUTING & FOG COMPUTING

## 8.1 Processing Architecture Spectrum
```
Cloud Computing ←→ Fog Computing ←→ Edge Computing ←→ IoT Device
(Centralized)     (Network edge)    (Device/gateway)    (Sensor)
High latency      Medium latency    Low latency          Ultra-low
High compute      Moderate          Limited               Minimal
```

## 8.2 Edge Computing

| Feature | Description |
|---------|-------------|
| **Location** | At or near data source (device or local gateway) |
| **Latency** | Milliseconds (vs seconds for cloud) |
| **Bandwidth** | Reduces data sent to cloud (only relevant data forwarded) |
| **Privacy** | Sensitive data processed locally; less exposure |
| **Offline operation** | Works even without cloud connectivity |
| **Use cases** | Real-time control, autonomous vehicles, AR/VR |

## 8.3 Fog Computing vs Edge Computing

| Aspect | Edge Computing | Fog Computing |
|--------|---------------|---------------|
| Location | Right at device or first gateway | Between edge and cloud (nodes in network) |
| Term by | Various | Cisco |
| Scope | Narrower | Broader network fabric |
| Intelligence | At device | Distributed across fog nodes |
| Use case | Local real-time | Regional/building-level analytics |

## 8.4 Benefits of Edge/Fog vs Cloud

| Metric | Cloud | Fog | Edge |
|--------|-------|-----|------|
| Latency | High (ms–sec) | Medium | Ultra-low |
| Bandwidth use | High | Reduced | Minimal |
| Privacy | Lower | Better | Best |
| Reliability | Needs internet | Partial | Fully local |
| Compute power | Unlimited | Moderate | Limited |

---

### MCQs — Section 8

## Q9. Edge computing is preferred over cloud computing for IoT applications that require:
A. Large-scale storage  
B. Complex ML model training  
C. Ultra-low latency real-time processing  
D. Global accessibility

> **Correct Option: C**
> **Explanation:** Edge computing processes data at or near the source, achieving ultra-low latency — critical for real-time control (autonomous vehicles, industrial automation).

## Q10. Fog computing was introduced by which company?
A. Google  
B. Amazon  
C. Cisco  
D. IBM

> **Correct Option: C**
> **Explanation:** Cisco coined the term "Fog Computing" in 2014 to describe a distributed computing paradigm extending cloud services to the network edge.

---

*End of Topic 14 — Internet of Things & Applications*  
*[← Back to Index](README.md)*
