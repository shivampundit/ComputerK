# 🔐 Subject 6: Cyber Security Basics
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Threats, attacks, encryption, certificates, security measures

---

## 📑 Table of Contents
1. [Introduction to Cyber Security](#1-introduction-to-cyber-security)
2. [Types of Threats & Attacks](#2-types-of-threats--attacks)
3. [Malware — Detailed Classification](#3-malware--detailed-classification)
4. [Social Engineering Attacks](#4-social-engineering-attacks)
5. [Network Attacks](#5-network-attacks)
6. [Cryptography & Encryption](#6-cryptography--encryption)
7. [Digital Certificates & PKI](#7-digital-certificates--pki)
8. [Hashing Algorithms](#8-hashing-algorithms)
9. [SSL/TLS](#9-ssltls)
10. [Security Measures & Tools](#10-security-measures--tools)
11. [Authentication & Authorization](#11-authentication--authorization)
12. [Security Standards & Frameworks](#12-security-standards--frameworks)
13. [Quick-Fire MCQ Facts](#13-quick-fire-mcq-facts)

---

## 1. Introduction to Cyber Security

### What is Cyber Security?
Protection of computer systems, networks, and data from **digital attacks, theft, and damage**.

### CIA Triad — Core Principles

```
        ┌─────────────────────┐
        │   CONFIDENTIALITY   │ ← Only authorized access
        └──────────┬──────────┘
                   │
    ┌──────────────┴──────────────┐
    │         CIA TRIAD           │
    │      (Security Goals)       │
    └──────────┬──────────────────┘
               │
  ┌────────────┴────────────┐
  │     INTEGRITY           │ ← Data is accurate and unmodified
  └────────────┬────────────┘
               │
  ┌────────────┴────────────┐
  │     AVAILABILITY        │ ← Systems accessible when needed
  └─────────────────────────┘
```

| Principle | Description | Attack Against It |
|---|---|---|
| **Confidentiality** | Data accessible only to authorized users | Eavesdropping, data breaches |
| **Integrity** | Data not modified without authorization | Man-in-the-middle, tampering |
| **Availability** | Systems/services available when needed | DoS/DDoS attacks |

### Additional Security Properties

| Property | Description |
|---|---|
| **Non-repudiation** | Sender cannot deny sending a message (digital signatures) |
| **Authentication** | Verifying identity |
| **Authorization** | Verifying permissions/access |
| **Accountability** | Actions traced to a person |

---

## 2. Types of Threats & Attacks

### Attack Classification

```
Attacks
├── Passive Attacks (observe/intercept; no modification)
│   ├── Eavesdropping (network sniffing)
│   ├── Traffic Analysis
│   └── Network Scanning
└── Active Attacks (modify data or disrupt service)
    ├── Malware
    ├── DoS/DDoS
    ├── Man-in-the-Middle (MITM)
    ├── SQL Injection
    ├── Phishing
    └── Replay Attack
```

### Passive vs Active Attacks

| Feature | Passive Attack | Active Attack |
|---|---|---|
| Data modified | No | Yes |
| Detection | Hard | Easier (anomalies visible) |
| Goal | Information gathering | Disruption/damage |
| CIA violated | Confidentiality | Integrity, Availability |
| Example | Sniffing, eavesdropping | DoS, MITM, malware |

---

## 3. Malware — Detailed Classification

### Types of Malware

| Malware | How It Spreads | What It Does | Key Characteristic |
|---|---|---|---|
| **Virus** | Attaches to executable files; spreads when file runs | Corrupts files; damages system | Needs host file; user must execute |
| **Worm** | Self-replicates; spreads over network automatically | Consumes bandwidth; drops payloads | **No host needed**; spreads autonomously |
| **Trojan Horse** | Disguised as legitimate software | Creates backdoor; steals data | Does NOT self-replicate; user installs willingly |
| **Ransomware** | Email, malicious links | Encrypts files; demands ransom | Most financially damaging (WannaCry, REvil) |
| **Spyware** | Bundled with software | Monitors user activity; logs keystrokes | Stealth; sends data to attacker |
| **Adware** | Bundled software | Displays unwanted ads | Less harmful; may include spyware |
| **Rootkit** | Exploits vulnerabilities | Hides malware; gains root/admin access | Very hard to detect; persists after reboot |
| **Keylogger** | Various methods | Records every keystroke | Steals passwords/PINs |
| **Botnet** | Malware infection | Turns device into zombie for DDoS/spam | Network of infected machines |
| **Logic Bomb** | Inserted in code | Activates on specific condition/date | Lies dormant until triggered |
| **Fileless Malware** | Memory-only; no files on disk | Hard to detect; lives in RAM | Uses legitimate processes (PowerShell) |
| **Backdoor** | Installed by Trojan/exploit | Provides persistent unauthorized access | — |

### Virus vs Worm vs Trojan — Key Differences

| Feature | Virus | Worm | Trojan |
|---|---|---|---|
| Needs host file | YES | No | No (is the "host file") |
| Self-replicates | Yes | Yes | No |
| Spreads on its own | No | YES | No |
| User interaction needed | Yes (run infected file) | No | Yes (install the program) |
| Damage type | File corruption | Network congestion | Backdoor, data theft |

---

## 4. Social Engineering Attacks

| Attack | Description | Example |
|---|---|---|
| **Phishing** | Fraudulent email/website tricks user into revealing credentials | Fake bank email with login link |
| **Spear Phishing** | Targeted phishing at specific individual/org | Email to CEO pretending to be CFO |
| **Whaling** | Phishing targeting high-level executives (CEO, CFO) | "Whale" = big target |
| **Vishing** | Voice phishing — phone call pretending to be bank/IRS | "Your account is suspended, call us" |
| **Smishing** | SMS phishing | Fake SMS with malicious link |
| **Pretexting** | Creating a fake scenario to extract info | "IT support" asking for password |
| **Baiting** | Leaving infected USB drive hoping someone uses it | USB left in parking lot |
| **Tailgating/Piggybacking** | Following authorized person into restricted area | Walking through door behind employee |
| **Quid Pro Quo** | Offering service in exchange for info | Fake IT support in exchange for credentials |

---

## 5. Network Attacks

### DoS vs DDoS

| Feature | DoS (Denial of Service) | DDoS (Distributed DoS) |
|---|---|---|
| Source | Single attacker machine | Many machines (botnet) |
| Difficulty to stop | Easier (block one IP) | Hard (thousands of IPs) |
| Scale | Smaller | Massive |
| Example | Ping flood from one PC | Mirai botnet attacking Dyn DNS |

### Types of DoS Attacks

| Attack | Method |
|---|---|
| **Ping of Death** | Oversized ICMP packet causes target to crash |
| **SYN Flood** | Sends many TCP SYN packets; server holds open half-connections |
| **UDP Flood** | Sends many UDP packets to random ports |
| **HTTP Flood** | Overwhelming HTTP requests to web server |
| **Amplification Attack** | Small request → large response aimed at victim (DNS amplification) |
| **Slowloris** | Sends partial HTTP requests; holds connections open |

### Other Network Attacks

| Attack | Description |
|---|---|
| **Man-in-the-Middle (MITM)** | Attacker intercepts communication between two parties |
| **Replay Attack** | Intercepts valid authentication data; re-sends it to gain access |
| **IP Spoofing** | Forging source IP address to impersonate another host |
| **ARP Spoofing/Poisoning** | Associates attacker's MAC with legitimate IP to intercept traffic |
| **DNS Spoofing/Poisoning** | Injects false DNS records; redirects to malicious site |
| **Session Hijacking** | Steals session token to take over authenticated session |
| **SQL Injection** | Inserts malicious SQL into input fields to manipulate database |
| **XSS (Cross-Site Scripting)** | Injects malicious scripts into trusted websites |
| **CSRF** | Cross-Site Request Forgery — tricks user into unwanted actions |
| **Buffer Overflow** | Writes beyond buffer boundary; overwrites adjacent memory |
| **Zero-Day Exploit** | Attacks unknown/unpatched vulnerability |
| **Port Scanning** | Probes ports to find open services (reconnaissance) |

---

## 6. Cryptography & Encryption

### What is Cryptography?
The science of securing communication using mathematical algorithms to transform readable data (plaintext) into unreadable form (ciphertext).

```
ENCRYPTION:  Plaintext + Key → [Cipher Algorithm] → Ciphertext
DECRYPTION:  Ciphertext + Key → [Cipher Algorithm] → Plaintext
```

### Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | Same key for encrypt/decrypt | Public key (encrypt) + Private key (decrypt) |
| **Speed** | Fast | Slow |
| **Key sharing** | Key must be shared securely | Public key can be shared freely |
| **Use case** | Bulk data encryption | Key exchange, digital signatures |
| **Key size** | Smaller (128/256 bits) | Larger (2048/4096 bits) |
| **Examples** | AES, DES, 3DES, RC4 | RSA, ECC, DSA, Diffie-Hellman |

### Symmetric Encryption Algorithms

| Algorithm | Key Size | Block Size | Status |
|---|---|---|---|
| **DES** | 56 bits | 64 bits | Broken/deprecated |
| **3DES (Triple DES)** | 112/168 bits | 64 bits | Deprecated (slow) |
| **AES** | 128/192/256 bits | 128 bits | Current standard (recommended) |
| **RC4** | 40–2048 bits | Stream cipher | Deprecated (WEP used it) |
| **Blowfish** | 32–448 bits | 64 bits | Still secure |
| **ChaCha20** | 256 bits | Stream | Modern, fast |

### Asymmetric Encryption Algorithms

| Algorithm | Key Size | Use |
|---|---|---|
| **RSA** | 1024–4096 bits | Key exchange, digital signatures, HTTPS |
| **DSA** | 1024–3072 bits | Digital signatures only |
| **ECC** | 256 bits ≈ RSA 3072 bits | Mobile, IoT (same security, smaller key) |
| **Diffie-Hellman** | — | Secure key exchange over insecure channel |
| **ElGamal** | — | Encryption and signatures |

> **AES-256 is the current gold standard** for symmetric encryption.  
> **RSA-2048** is minimum recommended for asymmetric.

### Hybrid Encryption (Used in HTTPS/TLS)

```
1. Asymmetric (RSA/ECC): Securely exchange symmetric key
2. Symmetric (AES): Encrypt actual data (fast)

HTTPS = RSA (key exchange) + AES (data encryption) + SHA (integrity)
```

### Types of Ciphers

| Type | Description | Example |
|---|---|---|
| **Substitution Cipher** | Replace each letter/group with another | Caesar cipher (shift by n) |
| **Transposition Cipher** | Rearrange order of letters/bits | Rail fence cipher |
| **Block Cipher** | Encrypt fixed blocks of data | AES, DES |
| **Stream Cipher** | Encrypt one bit/byte at a time | RC4, ChaCha20 |

---

## 7. Digital Certificates & PKI

### Digital Certificate

A **digital certificate** binds a public key to an identity, issued by a **Certificate Authority (CA)**.

```
Certificate contains:
- Subject name (owner)
- Subject's Public Key
- Issuer (CA) name
- Validity period (from/to)
- Serial number
- CA's Digital Signature (proves certificate is authentic)
- Certificate version (X.509 v3)
```

### PKI (Public Key Infrastructure)

```
┌────────────────────────────────────────────────────┐
│                    PKI COMPONENTS                   │
│                                                     │
│  CA (Certificate Authority)                         │
│  └── Issues and signs digital certificates         │
│  └── Maintains Certificate Revocation List (CRL)   │
│                                                     │
│  RA (Registration Authority)                        │
│  └── Verifies identity before cert issued           │
│                                                     │
│  Certificate Store                                  │
│  └── Repository of issued certificates              │
│                                                     │
│  CRL/OCSP                                          │
│  └── List of revoked certificates                   │
└────────────────────────────────────────────────────┘
```

### Digital Signature Process

```
SIGNING:
  Message → [Hash Function] → Hash → [Encrypt with PRIVATE key] → Signature

VERIFICATION:
  Message → [Hash Function] → Hash₁
  Signature → [Decrypt with PUBLIC key] → Hash₂
  If Hash₁ == Hash₂ → Signature VALID (message not tampered)
```

| Property Provided | By |
|---|---|
| **Integrity** | Hash function |
| **Authentication** | Encrypted with sender's private key |
| **Non-repudiation** | Only sender has private key |

### Certificate Hierarchy

```
Root CA (Self-signed; highest trust)
    └── Intermediate CA (Signed by Root CA)
            └── End-Entity Certificate (Signed by Intermediate CA)
                    └── Your website certificate
```

---

## 8. Hashing Algorithms

### What is Hashing?
One-way function that converts any input into a fixed-size output (digest/hash).

```
"Hello" → [SHA-256] → "185f8db32921bd46d35980572b6..."  (256 bits)
Properties:
1. Deterministic: Same input always → same hash
2. One-way: Cannot reverse hash to get input
3. Avalanche effect: Tiny input change → completely different hash
4. Collision resistant: Very hard to find two inputs with same hash
```

### Common Hashing Algorithms

| Algorithm | Output Size | Status | Use |
|---|---|---|---|
| **MD5** | 128 bits (32 hex) | **BROKEN** (vulnerable to collisions) | Legacy only; file checksums (not security) |
| **SHA-1** | 160 bits (40 hex) | **DEPRECATED** (broken in 2017) | No longer recommended |
| **SHA-256** | 256 bits (64 hex) | **Secure** | Digital signatures, TLS, Bitcoin |
| **SHA-512** | 512 bits (128 hex) | **Very Secure** | High-security applications |
| **SHA-3** | Variable | Secure | Latest NIST standard |
| **bcrypt** | 184 bits | Secure (slow by design) | Password hashing |
| **PBKDF2** | Variable | Secure | Password-based key derivation |
| **HMAC** | Variable | Secure | Message authentication (keyed hash) |

> **For password storage:** Use bcrypt, Argon2, or PBKDF2 — these are intentionally slow to prevent brute-force attacks.  
> **Never store plaintext passwords or MD5/SHA-1 hashes.**

### Hashing vs Encryption

| Feature | Hashing | Encryption |
|---|---|---|
| Reversible | No (one-way) | Yes (with key) |
| Key needed | No | Yes |
| Same input/output | Same input → same hash | Same input + same key → same ciphertext |
| Purpose | Integrity verification | Confidentiality |
| Use | Password storage, checksums | Data protection |

---

## 9. SSL/TLS

### What is SSL/TLS?
**SSL (Secure Sockets Layer)** / **TLS (Transport Layer Security)** — protocols that provide:
- **Encryption** (confidentiality)
- **Authentication** (server certificate verification)
- **Integrity** (message authentication codes)

> **SSL is deprecated** (SSL 2.0, 3.0 are broken). Use **TLS 1.2 or TLS 1.3**.

### TLS Handshake

```
Client                          Server
  │──── Client Hello ────────────▶│  (TLS version, cipher suites, random)
  │◀─── Server Hello ─────────────│  (chosen cipher suite, server certificate)
  │◀─── Certificate ──────────────│  (server's digital certificate)
  │                               │
  │ [Client verifies certificate with trusted CA]
  │                               │
  │──── Pre-Master Secret ────────▶│  (encrypted with server's public key)
  │                               │
  │ [Both compute Session Key from pre-master secret]
  │                               │
  │──── Finished (encrypted) ────▶│
  │◀─── Finished (encrypted) ─────│
  │                               │
  │◀═══════ Encrypted Data ══════▶│
```

### SSL/TLS Versions

| Version | Status |
|---|---|
| SSL 2.0 | Broken — do not use |
| SSL 3.0 | Broken (POODLE attack) — do not use |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Acceptable (widely used) |
| **TLS 1.3** | **Current standard** — faster, more secure |

### HTTPS vs HTTP

| Feature | HTTP | HTTPS |
|---|---|---|
| Protocol | HTTP only | HTTP + TLS |
| Port | 80 | 443 |
| Encryption | None | AES/ChaCha20 |
| Certificate | None | Required (X.509) |
| Data protection | None | Encrypted in transit |
| SEO | Lower | Higher (Google preference) |

---

## 10. Security Measures & Tools

### Firewall

A system that monitors and controls incoming/outgoing network traffic based on security rules.

| Type | Description |
|---|---|
| **Packet Filter Firewall** | Inspects IP/port in each packet; stateless |
| **Stateful Inspection Firewall** | Tracks connection state; more secure |
| **Application Firewall (WAF)** | Inspects application layer; blocks SQL injection, XSS |
| **Next-Gen Firewall (NGFW)** | Deep packet inspection + IPS + application awareness |
| **Personal Firewall** | Software on individual device (Windows Firewall) |

### IDS vs IPS

| Feature | IDS | IPS |
|---|---|---|
| Full Form | Intrusion Detection System | Intrusion Prevention System |
| Action | Detects and alerts | Detects and **blocks** |
| Mode | Passive (out of band) | Inline (in-band) |
| Response | Alert only | Block + Alert |
| Placement | Monitors copy of traffic | In direct traffic path |

### Antivirus

- Scans for known malware signatures
- **Signature-based**: Compares against known malware database
- **Heuristic-based**: Analyzes behavior to detect unknown malware
- **Sandboxing**: Runs suspicious files in isolated environment

### Security Best Practices

| Practice | Description |
|---|---|
| **Least Privilege** | Give users/programs minimum access needed |
| **Defense in Depth** | Multiple layers of security |
| **Patch Management** | Keep software updated to fix vulnerabilities |
| **Backup (3-2-1 Rule)** | 3 copies, 2 different media, 1 offsite |
| **Strong Passwords** | Long, complex, unique; use password manager |
| **MFA** | Multi-Factor Authentication — something you know/have/are |
| **Encryption at Rest** | Encrypt stored data |
| **Encryption in Transit** | Use TLS/HTTPS for data in movement |
| **Network Segmentation** | Isolate sensitive systems on separate VLANs |

---

## 11. Authentication & Authorization

### Authentication Factors

| Factor | Type | Example |
|---|---|---|
| **Something you KNOW** | Knowledge | Password, PIN, security question |
| **Something you HAVE** | Possession | OTP token, smart card, phone |
| **Something you ARE** | Inherence | Fingerprint, retina, face recognition |
| **Somewhere you ARE** | Location | GPS location, IP address |

### Multi-Factor Authentication (MFA)

- Requires **2 or more** different factors
- **2FA (Two-Factor Authentication)**: 2 factors (e.g., password + OTP)
- More secure than single-factor
- Common: password + SMS OTP, password + authenticator app

### Authentication Protocols

| Protocol | Description |
|---|---|
| **LDAP** | Lightweight Directory Access Protocol — authenticate against directory service |
| **Kerberos** | Ticket-based authentication; used in Windows Active Directory |
| **OAuth 2.0** | Authorization framework (not authentication) — "Login with Google" |
| **SAML** | Security Assertion Markup Language — SSO (Single Sign-On) |
| **OpenID Connect** | Authentication layer on top of OAuth 2.0 |
| **RADIUS** | Remote Authentication Dial-In User Service — VPN/network access |

### Password Security

| Concept | Description |
|---|---|
| **Salting** | Add random value to password before hashing; prevents rainbow table attacks |
| **Rainbow Table Attack** | Pre-computed hash table to crack passwords |
| **Dictionary Attack** | Try common words/combinations |
| **Brute Force** | Try all possible combinations |
| **Credential Stuffing** | Use leaked username/password pairs from other breaches |

---

## 12. Security Standards & Frameworks

| Standard/Framework | Purpose |
|---|---|
| **ISO 27001** | International standard for information security management |
| **NIST Cybersecurity Framework** | Guide for managing cyber risk |
| **OWASP Top 10** | Top 10 web application security risks |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **HIPAA** | Health insurance data protection (USA) |
| **GDPR** | EU data protection regulation |

### OWASP Top 10 (Key Web Vulnerabilities)

| Rank | Vulnerability | Description |
|---|---|
| A01 | Broken Access Control | Users can access unauthorized resources |
| A02 | Cryptographic Failures | Weak/missing encryption |
| A03 | **Injection (SQL, LDAP)** | Malicious input modifies queries |
| A04 | Insecure Design | Security not considered in design phase |
| A05 | Security Misconfiguration | Default passwords, unnecessary features enabled |
| A06 | Vulnerable Components | Using outdated libraries with known CVEs |
| A07 | Authentication Failures | Weak passwords, no MFA |
| A08 | Data Integrity Failures | Deserializing untrusted data |
| A09 | Logging Failures | Insufficient audit trail |
| A10 | SSRF | Server-Side Request Forgery |

---

## 13. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | CIA Triad: Confidentiality, Integrity, Availability |
| 2 | Virus = needs host file; Worm = spreads on its own; Trojan = disguised software |
| 3 | Ransomware encrypts files and demands payment |
| 4 | Phishing = fraudulent email; Vishing = voice; Smishing = SMS |
| 5 | DoS = single source; DDoS = distributed (botnet) |
| 6 | Symmetric: same key for encrypt/decrypt (AES, DES); Asymmetric: key pair (RSA) |
| 7 | AES is the current standard symmetric encryption (128/192/256-bit) |
| 8 | MD5 = 128-bit hash; SHA-1 = 160-bit; SHA-256 = 256-bit |
| 9 | MD5 and SHA-1 are broken — not recommended for security |
| 10 | Digital signature: sign with PRIVATE key; verify with PUBLIC key |
| 11 | TLS 1.3 is the current standard; SSL is deprecated |
| 12 | HTTPS = HTTP + TLS; port 443 |
| 13 | PKI: CA issues and signs digital certificates (X.509) |
| 14 | Hashing is one-way; encryption is reversible with key |
| 15 | Firewall: packet filter (stateless) vs stateful inspection |
| 16 | IDS detects; IPS detects and blocks |
| 17 | Salting prevents rainbow table attacks on passwords |
| 18 | 3-way handshake: SYN → SYN-ACK → ACK |
| 19 | SQL Injection: malicious SQL in input; prevention = prepared statements |
| 20 | XSS: malicious scripts in web pages; CSRF: forged cross-site requests |
| 21 | MFA requires 2+ different factors (know + have + are) |
| 22 | Non-repudiation: sender cannot deny sending (provided by digital signatures) |
| 23 | Spear phishing = targeted; Whaling = targets executives |
| 24 | Zero-day exploit: attacks unknown vulnerability before patch exists |
| 25 | OWASP Top 10: Most critical web security risks (Injection, Broken Access, etc.) |

---

*Subject 6 Complete | Next: Programming Fundamentals*
