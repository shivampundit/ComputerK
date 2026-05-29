# [Back to Index](README.md)

# 🔐 CRYPTOGRAPHY, INFORMATION & NETWORK SECURITY — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Cryptography Fundamentals
2. Symmetric Key Cryptography
3. Asymmetric Key Cryptography
4. Hash Functions & Digital Signatures
5. PKI & Key Management
6. Network Security Protocols
7. Common Attacks & Defenses
8. Information Security Principles

---

# 🔑 MODULE 1: CRYPTOGRAPHY FUNDAMENTALS

## 1.1 Basic Terms

| Term | Definition |
|------|------------|
| **Plaintext** | Original, readable message |
| **Ciphertext** | Encrypted, unreadable message |
| **Encryption** | Transform plaintext → ciphertext using key |
| **Decryption** | Transform ciphertext → plaintext using key |
| **Key** | Secret value used in encryption/decryption |
| **Cipher** | Encryption algorithm |
| **Cryptanalysis** | Art of breaking ciphers |
| **Cryptology** | Cryptography + Cryptanalysis |

## 1.2 Security Goals (CIA Triad + Non-Repudiation)

| Goal | Meaning | Threat |
|------|---------|--------|
| **Confidentiality** | Data not disclosed to unauthorized users | Eavesdropping |
| **Integrity** | Data not tampered with | Modification attack |
| **Availability** | System accessible when needed | DoS attack |
| **Authentication** | Verify identity of sender | Spoofing |
| **Non-Repudiation** | Sender cannot deny sending message | Repudiation |

## 1.3 Types of Ciphers

| Type | Mechanism | Examples |
|------|-----------|---------|
| **Substitution Cipher** | Replace characters with others | Caesar, Vigenère, ROT13 |
| **Transposition Cipher** | Rearrange positions of characters | Rail fence, columnar |
| **Stream Cipher** | Encrypt bit by bit | RC4 |
| **Block Cipher** | Encrypt fixed-size blocks | DES, AES |
| **Product Cipher** | Combine substitution + transposition | Modern ciphers |

---

### MCQs — Section 1

## Q1. CIA triad in information security stands for:
A. Cryptography, Integrity, Authentication  
B. Confidentiality, Integrity, Availability  
C. Ciphering, Interoperability, Authorization  
D. Confidentiality, Identification, Authenticity

> **Correct Option: B**
> **Explanation:** The three core goals of information security: Confidentiality (secrecy), Integrity (no tampering), Availability (accessible when needed).

---

# 🔒 MODULE 2: SYMMETRIC KEY CRYPTOGRAPHY

## 2.1 Symmetric Key Concept
- **Same key** used for both encryption and decryption.
- **Problem:** Key distribution — how to securely share the secret key?
- **Advantage:** Fast; suitable for bulk data encryption.

## 2.2 Key Symmetric Algorithms

| Algorithm | Key Size | Block Size | Structure | Status |
|-----------|----------|------------|-----------|--------|
| **DES** | 56-bit | 64-bit | Feistel | Broken (brute force) |
| **3DES (Triple DES)** | 112/168-bit | 64-bit | 3× DES | Deprecated, slow |
| **AES (Rijndael)** | 128/192/256-bit | 128-bit | SP-Network | Current standard |
| **RC4** | Variable | Stream | Stream cipher | Vulnerable (deprecated) |
| **Blowfish** | 32–448-bit | 64-bit | Feistel | Legacy |
| **ChaCha20** | 256-bit | Stream | ARX cipher | Modern, fast |

## 2.3 AES (Advanced Encryption Standard)
- **Selected:** NIST competition (2001), designed by Rijmen & Daemen.
- **Rounds:** 10 (128-bit key), 12 (192-bit), 14 (256-bit).
- **Operations per round:** SubBytes, ShiftRows, MixColumns, AddRoundKey.
- **Used in:** HTTPS, WPA2, encrypted file systems.

## 2.4 Block Cipher Modes of Operation

| Mode | Description | IV Needed | Parallelizable | Use |
|------|-------------|-----------|---------------|-----|
| **ECB** | Each block encrypted independently | No | Yes | ❌ Insecure (patterns visible) |
| **CBC** | XOR with previous ciphertext block | Yes | Decrypt only | General purpose |
| **CTR** | Turn block cipher into stream cipher | Yes (nonce) | Yes | Streaming data |
| **GCM** | CTR + authentication | Yes | Yes | HTTPS (provides AEAD) |
| **CFB/OFB** | Feedback modes | Yes | OFB only | Legacy |

---

### MCQs — Section 2

## Q2. AES uses a key size of:
A. 64-bit only  
B. 128-bit only  
C. 128, 192, or 256 bits  
D. 56-bit

> **Correct Option: C**
> **Explanation:** AES supports three key sizes: 128, 192, or 256 bits, with 10, 12, and 14 rounds respectively.

## Q3. ECB (Electronic Codebook) mode is considered insecure because:
A. It cannot handle large files  
B. Same plaintext blocks produce same ciphertext blocks, revealing patterns  
C. It requires a very large key  
D. It is too slow for practical use

> **Correct Option: B**
> **Explanation:** ECB encrypts each block independently — identical plaintext blocks produce identical ciphertext, leaking pattern information.

---

# 🔓 MODULE 3: ASYMMETRIC KEY CRYPTOGRAPHY

## 3.1 Public Key Cryptography Concept
- **Two keys:** Public key (share freely) + Private key (keep secret).
- **Encrypt with public key → Decrypt with private key** (Confidentiality).
- **Encrypt (sign) with private key → Verify with public key** (Authentication/Signature).
- **Advantage:** Solves key distribution problem.
- **Disadvantage:** Much slower than symmetric; used to exchange session keys.

## 3.2 RSA Algorithm
- **Based on:** Difficulty of factoring product of two large primes.
- **Key Generation:**
  1. Choose two large primes p, q.
  2. n = p × q (modulus)
  3. φ(n) = (p-1)(q-1)
  4. Choose e such that 1 < e < φ(n) and gcd(e, φ(n)) = 1
  5. Find d: e × d ≡ 1 (mod φ(n))
  6. Public key = (e, n), Private key = (d, n)
- **Encryption:** C = M^e mod n
- **Decryption:** M = C^d mod n
- **Key size:** 2048-bit minimum recommended; 4096-bit for high security.

## 3.3 Other Asymmetric Algorithms

| Algorithm | Based On | Key Size | Use |
|-----------|----------|----------|-----|
| **RSA** | Integer factorization | 2048–4096 bit | Encryption, signatures |
| **DSA** | Discrete logarithm | 1024–3072 bit | Digital signatures only |
| **ECDSA** | Elliptic curve discrete log | 256–521 bit | Signatures (efficient) |
| **ECDH** | Elliptic curve Diffie-Hellman | 256–521 bit | Key exchange |
| **ElGamal** | Discrete logarithm | 1024+ bit | Encryption, signatures |
| **Diffie-Hellman** | Discrete logarithm | 2048+ bit | Key exchange only |

## 3.4 Diffie-Hellman Key Exchange
- Allows two parties to establish shared secret over insecure channel.
- **Does not encrypt;** establishes shared symmetric key.
- **Vulnerable to man-in-the-middle (MITM)** without authentication.

---

### MCQs — Section 3

## Q4. RSA security relies on the computational difficulty of:
A. Solving polynomial equations  
B. Factoring the product of two large prime numbers  
C. Computing discrete logarithms  
D. Solving the knapsack problem

> **Correct Option: B**
> **Explanation:** RSA's security depends on the computational infeasibility of factoring n = p×q into its prime factors p and q.

## Q5. In RSA, if you want to send an encrypted message to someone, you use their:
A. Private key  
B. Your own public key  
C. Their public key  
D. A shared symmetric key

> **Correct Option: C**
> **Explanation:** Encrypt with recipient's public key → only recipient (with private key) can decrypt. This ensures confidentiality.

---

# #️⃣ MODULE 4: HASH FUNCTIONS & DIGITAL SIGNATURES

## 4.1 Hash Functions
- **One-way function:** Easy to compute H(m), infeasible to find m from H(m).
- **Properties required:**
  - **Pre-image resistance:** Can't find m from H(m).
  - **Second pre-image resistance:** Can't find m' ≠ m with H(m')=H(m).
  - **Collision resistance:** Hard to find any two m, m' with H(m)=H(m').
- **Fixed output size** regardless of input size.

## 4.2 Hash Algorithms

| Algorithm | Output Size | Status |
|-----------|-------------|--------|
| **MD5** | 128-bit | Broken — collision attacks known |
| **SHA-1** | 160-bit | Broken — deprecated |
| **SHA-256** | 256-bit | Current standard |
| **SHA-3 (Keccak)** | 224/256/384/512-bit | Latest NIST standard |
| **BLAKE2/3** | 256/512-bit | Fast, modern |
| **RIPEMD-160** | 160-bit | Used in Bitcoin |

## 4.3 Digital Signatures

```
Signing:
Message → Hash → [Encrypt with PRIVATE KEY] → Signature

Verification:
Message → Hash ──────────────────────────────────┐
Signature → [Decrypt with PUBLIC KEY] → Hash ──── Compare (must match)
```

- **Provides:** Authentication + Integrity + Non-repudiation.
- **Does NOT provide:** Confidentiality.
- **Standards:** RSA-PSS, ECDSA, DSA, Ed25519.

## 4.4 MAC (Message Authentication Code)
- **HMAC:** H(key || message) — provides both integrity and authentication.
- **Requires shared secret key** (unlike digital signatures with public key).
- Used in: TLS, JWTs, API authentication.

---

### MCQs — Section 4

## Q6. A digital signature uses:
A. Sender's public key to sign, receiver's private key to verify  
B. Sender's private key to sign, receiver's public key to verify  
C. Sender's private key to sign, sender's public key to verify  
D. Symmetric key to sign and verify

> **Correct Option: C**
> **Explanation:** Sign with YOUR OWN private key → anyone with your public key can verify the signature was made by you.

## Q7. MD5 is considered insecure for cryptographic use because:
A. It produces very short hashes  
B. It is too slow  
C. Collision attacks have been demonstrated  
D. It requires too large a key

> **Correct Option: C**
> **Explanation:** Practical collision attacks on MD5 were demonstrated in 2004–2005, making it unsuitable for cryptographic integrity verification.

---

# 🔏 MODULE 5: PKI & KEY MANAGEMENT

## 5.1 Public Key Infrastructure (PKI)
- **PKI:** Framework for creating, distributing, managing, and revoking digital certificates.

| Component | Role |
|-----------|------|
| **Certificate Authority (CA)** | Issues and signs digital certificates |
| **Registration Authority (RA)** | Verifies identity before CA issues cert |
| **Digital Certificate (X.509)** | Binds public key to identity (signed by CA) |
| **Certificate Revocation List (CRL)** | List of revoked certificates |
| **OCSP** | Online Certificate Status Protocol — real-time cert status |

## 5.2 X.509 Certificate Fields
- Version, Serial Number
- Issuer (CA name)
- Validity period (NotBefore, NotAfter)
- Subject (owner's name)
- Subject Public Key Info
- CA's digital signature

## 5.3 TLS/SSL Handshake (Simplified)
1. **ClientHello:** Client sends supported cipher suites, TLS version.
2. **ServerHello:** Server selects cipher suite, sends certificate.
3. **Client verifies certificate** (trust chain to root CA).
4. **Key Exchange:** Client generates premaster secret; encrypts with server's public key.
5. **Both derive session keys** from premaster secret.
6. **Secure communication** begins with symmetric encryption.

---

### MCQs — Section 5

## Q8. X.509 certificates are used to:
A. Encrypt messages directly  
B. Bind a public key to an identity verified by a CA  
C. Store passwords securely  
D. Generate session keys

> **Correct Option: B**
> **Explanation:** X.509 certificate binds an entity's public key to its identity, signed by a trusted Certificate Authority.

---

# 🛡️ MODULE 6: NETWORK SECURITY PROTOCOLS

## 6.1 Protocol Security Summary

| Protocol | Purpose | Layer | Replaces |
|----------|---------|-------|---------|
| **TLS (1.3)** | Transport security; HTTPS | Transport | SSL |
| **IPSec** | IP-level security; VPNs | Network | Plaintext IP |
| **SSH** | Secure remote access | Application | Telnet |
| **PGP/GPG** | Email encryption | Application | Plaintext email |
| **S/MIME** | Email security standard | Application | Plaintext email |
| **DNSSEC** | DNS integrity | Application | Plain DNS |
| **WPA3** | WiFi security | Data Link | WEP, WPA2 |
| **HTTPS** | HTTP over TLS | Application | HTTP |
| **Kerberos** | Network authentication | Application | Password-based |

## 6.2 IPSec Modes

| Mode | What's Protected | Use |
|------|-----------------|-----|
| **Transport Mode** | IP payload (data) only; IP header unprotected | Host-to-host |
| **Tunnel Mode** | Entire original IP packet; new IP header added | VPN gateway |

- **IPSec Protocols:**
  - **AH (Authentication Header):** Integrity + Authentication only.
  - **ESP (Encapsulating Security Payload):** Confidentiality + Integrity + Authentication.

## 6.3 Firewalls

| Type | Inspection | Level |
|------|-----------|-------|
| **Packet Filter** | IP/Port headers | Layer 3-4 |
| **Stateful Inspection** | Connection state | Layer 3-4 |
| **Application Layer (WAF)** | Application content | Layer 7 |
| **Next-Gen Firewall (NGFW)** | Deep packet inspection + IPS | Layer 3-7 |

---

### MCQs — Section 6

## Q9. IPSec Tunnel Mode protects:
A. Only the data payload  
B. Only the IP header  
C. The entire original IP packet including header  
D. The application layer data only

> **Correct Option: C**
> **Explanation:** Tunnel mode encapsulates the entire original IP packet (header + payload) within a new IP packet — used for VPNs.

---

# ⚠️ MODULE 7: COMMON ATTACKS & DEFENSES

## 7.1 Attack Categories

| Category | Examples |
|----------|---------|
| **Passive Attacks** | Eavesdropping, traffic analysis |
| **Active Attacks** | Replay, modification, MITM, DoS |
| **Insider Attacks** | Authorized user abuses access |
| **Social Engineering** | Phishing, pretexting, baiting |

## 7.2 Common Attacks

| Attack | Description | Defense |
|--------|-------------|---------|
| **SQL Injection** | Inject SQL into input fields | Parameterized queries, prepared statements |
| **XSS (Cross-Site Scripting)** | Inject malicious scripts into web pages | Input sanitization, CSP |
| **CSRF (Cross-Site Request Forgery)** | Trick user's browser into sending requests | CSRF tokens, SameSite cookies |
| **Man-in-the-Middle (MITM)** | Intercept communications | TLS/HTTPS, certificate pinning |
| **Phishing** | Fake website/email to steal credentials | User education, MFA |
| **Brute Force** | Try all possible passwords | Rate limiting, account lockout, MFA |
| **Dictionary Attack** | Try common passwords | Strong password policy, hashing |
| **Rainbow Table** | Pre-computed hash table | Password salting |
| **DoS/DDoS** | Flood server with traffic | Rate limiting, CDN, traffic scrubbing |
| **Replay Attack** | Reuse captured valid packets | Timestamps, nonces, sequence numbers |
| **Buffer Overflow** | Write beyond buffer bounds; execute code | Input validation, stack canaries, ASLR |
| **Zero-Day** | Exploit unknown vulnerability | Patch management, intrusion detection |

## 7.3 OWASP Top 10 (2021)
1. Broken Access Control
2. Cryptographic Failures
3. Injection
4. Insecure Design
5. Security Misconfiguration
6. Vulnerable and Outdated Components
7. Identification and Authentication Failures
8. Software and Data Integrity Failures
9. Security Logging and Monitoring Failures
10. Server-Side Request Forgery (SSRF)

---

### MCQs — Section 7

## Q10. SQL Injection attacks are best prevented by:
A. Using HTTPS  
B. Parameterized queries / Prepared statements  
C. Firewalls only  
D. Strong passwords

> **Correct Option: B**
> **Explanation:** Parameterized queries separate SQL code from data, preventing malicious input from being interpreted as SQL commands.

## Q11. Password salting is used to defend against:
A. Brute force attacks  
B. Man-in-the-middle attacks  
C. Rainbow table attacks  
D. SQL injection

> **Correct Option: C**
> **Explanation:** A salt is a random value added to password before hashing, making pre-computed rainbow table lookups ineffective.

---

# 📋 MODULE 8: INFORMATION SECURITY PRINCIPLES

## 8.1 Security Principles

| Principle | Meaning |
|-----------|---------|
| **Least Privilege** | Grant minimum permissions needed |
| **Defense in Depth** | Multiple security layers |
| **Fail Secure** | On failure, default to secure state (deny) |
| **Separation of Duties** | No single person has total control |
| **Security by Design** | Build security in from the start |
| **Zero Trust** | "Never trust, always verify" — no implicit trust |
| **Kerckhoffs' Principle** | Security should depend only on key secrecy, not algorithm secrecy |

## 8.2 Security Standards & Frameworks

| Standard/Framework | Organization | Focus |
|-------------------|-------------|-------|
| **ISO 27001** | ISO | Information Security Management System (ISMS) |
| **NIST Cybersecurity Framework** | NIST | Identify, Protect, Detect, Respond, Recover |
| **PCI-DSS** | Payment Card Industry | Credit card data security |
| **HIPAA** | US Law | Healthcare data protection |
| **GDPR** | EU Law | Personal data protection |
| **SOC 2** | AICPA | Cloud service security |

## 8.3 Intrusion Detection/Prevention

| Type | Function |
|------|----------|
| **IDS (Intrusion Detection System)** | Monitor and alert on suspicious activity |
| **IPS (Intrusion Prevention System)** | Monitor and BLOCK suspicious activity |
| **SIEM** | Security Info & Event Management — aggregate logs |
| **Honeypot** | Decoy system to attract/study attackers |

---

### MCQs — Section 8

## Q12. Kerckhoffs' Principle states that:
A. Security depends on keeping the algorithm secret  
B. Only the key needs to be secret; the algorithm should be public  
C. Both key and algorithm should be secret  
D. Keys should be shared publicly

> **Correct Option: B**
> **Explanation:** Kerckhoffs' Principle: A cryptosystem should be secure even if everything about the system, except the key, is public knowledge.

## Q13. Zero Trust security model assumes:
A. All users inside the network are trusted  
B. No implicit trust for any user or device; verify everything  
C. Security is only at the network perimeter  
D. Internal networks are always secure

> **Correct Option: B**
> **Explanation:** Zero Trust: "Never trust, always verify" — treats all users, devices, and networks as potentially compromised, requiring continuous authentication.

---

*End of Topic 09 — Cryptography, Information & Network Security*  
*[← Back to Index](README.md)*
