# Cryptography, Information & Network Security — Practice Questions

> 35 questions covering encryption, hashing, PKI, network attacks, web security, and protocols.

---

## Section A: Classical & Symmetric Cryptography

**Q1.** In the Caesar cipher, the letter 'E' is encrypted to 'H'. What is the shift key used?

(A) 2
(B) 3
(C) 4
(D) 5

**>> Correct Answer: (B) 3**
**Explanation:** Caesar cipher shifts each letter by a fixed amount. E(4) + 3 = H(7). ✓ Julius Caesar historically used a shift of 3. The key space is only 25, making it trivially breakable by brute force.

---

**Q2.** Which of the following properties does a Vigenère cipher improve over the Caesar cipher?

(A) It uses a polyalphabetic substitution, defeating simple frequency analysis
(B) It uses transposition instead of substitution
(C) It requires a public key
(D) It produces ciphertext of different length than plaintext

**>> Correct Answer: (A) Polyalphabetic substitution defeating frequency analysis**
**Explanation:** Vigenère uses a keyword — each letter of the keyword corresponds to a different Caesar shift. This disrupts single-letter frequency analysis. However, Kasiski analysis (finding repeated ciphertext patterns) can break it by finding the keyword length.

---

**Q3.** The Data Encryption Standard (DES) uses a Feistel network with:

(A) 8 rounds, 64-bit block, 64-bit key
(B) 16 rounds, 64-bit block, 56-bit key
(C) 32 rounds, 128-bit block, 128-bit key
(D) 10 rounds, 128-bit block, 56-bit key

**>> Correct Answer: (B) 16 rounds, 64-bit block, 56-bit key**
**Explanation:** DES: 64-bit plaintext block, 56-bit effective key (64-bit with 8 parity bits), 16 Feistel rounds. DES is now deprecated due to 56-bit key being brute-forceable. 3DES (Triple DES) applies DES three times with 112 or 168-bit keys.

---

**Q4.** AES (Advanced Encryption Standard) is based on which cipher design (NOT Feistel)?

(A) SP-Network (Substitution-Permutation Network)
(B) Feistel Network
(C) Stream cipher
(D) One-time pad

**>> Correct Answer: (A) SP-Network (Substitution-Permutation Network)**
**Explanation:** Unlike DES (Feistel), AES uses an SP-network (Rijndael design). It operates on a 4×4 byte matrix using: SubBytes (S-box substitution), ShiftRows (row rotation), MixColumns (matrix multiplication in GF(2^8)), AddRoundKey (XOR with round key).

---

**Q5.** In CBC (Cipher Block Chaining) mode, if one ciphertext block is corrupted during transmission, which plaintext blocks will be affected upon decryption?

(A) Only the corresponding plaintext block
(B) The corresponding block and the next block
(C) All subsequent blocks
(D) The previous block only

**>> Correct Answer: (B) The corresponding block and the next block**
**Explanation:** In CBC decryption, each block is XORed with the previous ciphertext block. A corrupted ciphertext block Ci affects: Pi (its own decryption) and Pi+1 (which uses Ci as the XOR input). The error does NOT propagate beyond two blocks — this is CBC's self-synchronising property.

---

**Q6.** Which cipher operation mode converts a block cipher into a stream cipher?

(A) ECB (Electronic Codebook)
(B) CBC (Cipher Block Chaining)
(C) CTR (Counter) mode
(D) CFB (Cipher Feedback)

**>> Correct Answer: (C) CTR (Counter) mode**
**Explanation:** CTR mode encrypts successive counter values (nonce + counter) with the block cipher, producing a keystream that is XORed with plaintext. It generates keystream blocks independently (parallelizable), turning a block cipher into a synchronous stream cipher.

---

## Section B: Asymmetric Cryptography

**Q7.** RSA security relies on the computational difficulty of:

(A) Solving the discrete logarithm problem
(B) Factoring the product of two large prime numbers
(C) Finding hash collisions
(D) Breaking a 56-bit symmetric key

**>> Correct Answer: (B) Factoring the product of two large prime numbers**
**Explanation:** RSA: n = p × q (two large primes). The public key (e, n) is known; the private key d is derived from φ(n) = (p-1)(q-1). Without knowing p and q separately, computing d is computationally infeasible. Factoring a 2048-bit number is currently impractical.

---

**Q8.** In public key cryptography, if Alice wants to send a confidential message to Bob, she should encrypt it with:

(A) Alice's private key
(B) Alice's public key
(C) Bob's public key
(D) Bob's private key

**>> Correct Answer: (C) Bob's public key**
**Explanation:** Confidentiality: encrypt with recipient's PUBLIC key → only recipient's PRIVATE key can decrypt. Digital signature (authentication): sign with sender's PRIVATE key → verify with sender's PUBLIC key. Remember: public key = lock (anyone can lock), private key = key (only owner can unlock).

---

**Q9.** The Diffie-Hellman key exchange protocol is vulnerable to which attack?

(A) Brute-force attack
(B) Man-in-the-middle attack
(C) Birthday attack
(D) Replay attack

**>> Correct Answer: (B) Man-in-the-middle attack**
**Explanation:** In basic DH, there is no authentication of the parties. An attacker can intercept and substitute their own public values, establishing separate shared secrets with Alice and Bob. Solution: authenticated DH, certificates (PKI), or Station-to-Station protocol.

---

**Q10.** Which algorithm is used for digital signatures based on the discrete logarithm problem?

(A) RSA
(B) AES
(C) DSA (Digital Signature Algorithm)
(D) SHA-256

**>> Correct Answer: (C) DSA (Digital Signature Algorithm)**
**Explanation:** DSA (FIPS 186) uses the discrete logarithm problem for digital signatures. RSA signatures use factorization. ECDSA (Elliptic Curve DSA) uses elliptic curve discrete log — smaller keys, same security. SHA-256 is a hash function, not a signature algorithm.

---

## Section C: Hashing & Message Integrity

**Q11.** A cryptographic hash function must satisfy which property that makes it computationally infeasible to find two different inputs producing the same hash output?

(A) Preimage resistance
(B) Second preimage resistance
(C) Collision resistance
(D) Avalanche effect

**>> Correct Answer: (C) Collision resistance**
**Explanation:** Collision resistance: infeasible to find (M1, M2) such that H(M1) = H(M2). Preimage resistance: given h, infeasible to find M where H(M) = h. Second preimage: given M1, infeasible to find M2 ≠ M1 with H(M1) = H(M2). All three are required for security.

---

**Q12.** SHA-256 produces a hash of size:

(A) 128 bits
(B) 160 bits
(C) 256 bits
(D) 512 bits

**>> Correct Answer: (C) 256 bits**
**Explanation:** SHA-2 family: SHA-224 (224b), SHA-256 (256b), SHA-384 (384b), SHA-512 (512b). SHA-256 produces a 32-byte (256-bit) digest. SHA-3 (Keccak) uses a sponge construction. MD5 = 128-bit (broken). SHA-1 = 160-bit (deprecated).

---

**Q13.** A Message Authentication Code (MAC) provides:

(A) Confidentiality only
(B) Integrity and authentication
(C) Non-repudiation
(D) Key exchange

**>> Correct Answer: (B) Integrity and authentication**
**Explanation:** MAC = Hash(message + shared secret key). Verifies (1) the message has not been altered (integrity) and (2) it came from someone with the shared key (authentication). MACs do NOT provide non-repudiation (both parties have the same key). HMAC is a widely used MAC based on hash functions.

---

**Q14.** The "birthday attack" on hash functions exploits:

(A) The weak key in DES
(B) The probability that two messages produce the same hash (collision) is much higher than expected
(C) Buffer overflow in hash implementation
(D) Weak IV in CBC mode

**>> Correct Answer: (B) Collision probability higher than expected**
**Explanation:** Birthday paradox: in a group of just 23 people, probability >50% that two share a birthday. For an n-bit hash, a collision is found after approximately 2^(n/2) hash computations (not 2^n). This halves the effective security bits — SHA-256 has 128-bit collision security.

---

## Section D: Public Key Infrastructure & Certificates

**Q15.** An X.509 digital certificate binds a:

(A) Public key to a domain name using a CA's signature
(B) Private key to a user identity
(C) Symmetric key to a session
(D) Hash function to a block cipher

**>> Correct Answer: (A) Public key to a domain name via CA's signature**
**Explanation:** X.509 certificate contains: subject name, subject's public key, issuer (CA) name, validity period, serial number, and CA's digital signature. The CA signature binds the public key to the identity. Browser trusts CA → trusts the certificate chain.

---

**Q16.** SSL/TLS handshake uses asymmetric cryptography to:

(A) Encrypt all application data
(B) Exchange/agree on a session key, then switch to symmetric encryption for data
(C) Generate hash values for integrity
(D) Compress transmitted data

**>> Correct Answer: (B) Exchange session key, then use symmetric encryption**
**Explanation:** TLS handshake: (1) Server sends certificate (RSA/ECDH public key). (2) Client verifies certificate and sends pre-master secret encrypted with server's public key (or ECDH exchange). (3) Both derive session keys. (4) All subsequent data encrypted with fast symmetric cipher (AES). Hybrid approach balances security and performance.

---

## Section E: Network Attacks & Defense

**Q17.** In an SQL injection attack, which input would be most likely to bypass a login query like: SELECT * FROM users WHERE user='$u' AND pass='$p'?

(A) user = "admin", pass = "password"
(B) user = "admin'--", pass = "anything"
(C) user = "<script>alert(1)</script>", pass = "x"
(D) user = "'; DROP TABLE users;--", pass = "x"

**>> Correct Answer: (B) user = "admin'--"**
**Explanation:** Single quote closes the string; -- comments out the rest: SELECT * FROM users WHERE user='admin'-- ' AND pass='anything'. The password check is commented out. The attacker logs in as admin without knowing the password. Prevention: use prepared statements / parameterized queries.

---

**Q18.** Cross-Site Request Forgery (CSRF) attacks trick:

(A) The server into executing malicious scripts
(B) An authenticated user's browser into sending unauthorized requests to a web application
(C) The DNS server into returning malicious IP addresses
(D) The web application into disclosing database contents

**>> Correct Answer: (B) Authenticated user's browser into sending unauthorized requests**
**Explanation:** CSRF exploits the browser's automatic inclusion of cookies. If a user is logged into bank.com and visits attacker.com which has a hidden form POSTing to bank.com/transfer, the browser sends the legitimate session cookie. Prevention: CSRF tokens, SameSite cookie attribute, origin header checking.

---

**Q19.** A Distributed Denial of Service (DDoS) attack differs from a DoS attack because:

(A) DDoS targets only web servers
(B) DDoS uses multiple attacking machines (botnet) simultaneously
(C) DDoS exploits encryption vulnerabilities
(D) DDoS is slower but more persistent

**>> Correct Answer: (B) Multiple attacking machines simultaneously**
**Explanation:** DoS uses one machine to flood a target. DDoS coordinates thousands/millions of compromised machines (bots/zombies) to overwhelm the target's bandwidth or processing capacity, making it much harder to block by IP filtering.

---

**Q20.** DNS cache poisoning (DNS spoofing) aims to:

(A) Overload DNS servers with requests
(B) Insert false DNS records to redirect users to malicious IP addresses
(C) Encrypt DNS traffic to prevent eavesdropping
(D) Steal DNS server private keys

**>> Correct Answer: (B) Insert false DNS records to redirect users**
**Explanation:** DNS cache poisoning inserts malicious DNS records into a resolver's cache. Users querying that resolver get the attacker's IP instead of the legitimate server. Used for phishing, pharming, and man-in-the-middle attacks. DNSSEC provides cryptographic verification of DNS records.

---

**Q21.** ARP spoofing/poisoning allows an attacker to:

(A) Intercept network traffic by associating their MAC address with a legitimate IP
(B) Crash network switches by flooding them with MAC addresses
(C) Break WPA2 encryption on wireless networks
(D) Perform a password brute-force attack

**>> Correct Answer: (A) Associate attacker MAC with legitimate IP for interception**
**Explanation:** ARP (Address Resolution Protocol) maps IP to MAC. An attacker broadcasts fake ARP replies mapping the gateway's IP to their MAC. All traffic destined for the gateway flows through the attacker — enabling MITM attacks. Solution: Dynamic ARP Inspection (DAI) on switches.

---

**Q22.** Which of the following BEST describes a zero-day vulnerability?

(A) A vulnerability that has been patched but not deployed
(B) A vulnerability exploited before the vendor is aware or has released a patch
(C) A vulnerability that only exists on day zero of software deployment
(D) A vulnerability that requires zero technical skill to exploit

**>> Correct Answer: (B) Exploited before vendor is aware or has released a patch**
**Explanation:** Zero-day: the vendor has had "zero days" to fix the vulnerability. Especially dangerous because no patch is available. Exploits are highly valuable (sold on dark web) and used by nation-states and APT groups. Detection relies on behavioral analysis, not signatures.

---

## Section F: Firewalls, IDS/IPS & VPN

**Q23.** A stateful firewall differs from a stateless (packet-filtering) firewall because it:

(A) Inspects application-layer content (HTTP, FTP)
(B) Tracks the state of TCP connections and allows return traffic automatically
(C) Works exclusively at the network layer
(D) Requires a proxy server

**>> Correct Answer: (B) Tracks TCP connection state**
**Explanation:** Stateful firewalls maintain a connection state table (source/dest IP, ports, TCP flags, sequence numbers). Established connections' return traffic is allowed automatically without separate rules. Stateless firewalls check each packet independently — cannot distinguish reply from attack packet.

---

**Q24.** An Intrusion Detection System (IDS) differs from an Intrusion Prevention System (IPS) primarily because:

(A) IDS uses signatures; IPS uses anomaly detection
(B) IDS only detects and alerts; IPS actively blocks malicious traffic
(C) IDS is deployed inline; IPS is deployed out-of-band
(D) IDS works at Layer 7; IPS works at Layer 3

**>> Correct Answer: (B) IDS detects/alerts; IPS actively blocks**
**Explanation:** IDS is passive — monitors traffic, generates alerts (like a burglar alarm). IPS is active/inline — monitors AND can drop packets, reset connections, or modify traffic in real time (like a security guard). Both can use signature-based or anomaly-based detection.

---

**Q25.** VPN (Virtual Private Network) provides security primarily through:

(A) Physical network isolation
(B) Tunneling with encryption and authentication
(C) MAC address filtering
(D) Content filtering

**>> Correct Answer: (B) Tunneling with encryption and authentication**
**Explanation:** VPN creates an encrypted tunnel over a public network (Internet). Protocols: IPSec (Layer 3), SSL/TLS (Layer 4-7, used in OpenVPN), L2TP/IPSec (Layer 2+3). Provides confidentiality (encryption), integrity (HMAC), and authentication (certificates/PSK).

---

## Section G: Web Security & Protocols

**Q26.** Which HTTP response header prevents browsers from loading resources from unexpected origins, mitigating XSS?

(A) X-Frame-Options
(B) Content-Security-Policy (CSP)
(C) Strict-Transport-Security (HSTS)
(D) X-Content-Type-Options

**>> Correct Answer: (B) Content-Security-Policy (CSP)**
**Explanation:** CSP tells the browser which sources are trusted for scripts, styles, images, etc. (e.g., script-src 'self'). Malicious inline scripts or external scripts from attacker.com are blocked. X-Frame-Options prevents clickjacking. HSTS forces HTTPS. X-Content-Type-Options prevents MIME sniffing.

---

**Q27.** HTTPS protects against which of the following threats? (Select the most complete answer)

(A) Eavesdropping only
(B) Eavesdropping and tampering only
(C) Eavesdropping, tampering, and server impersonation (via certificate validation)
(D) All attacks including SQL injection and XSS

**>> Correct Answer: (C) Eavesdropping, tampering, and server impersonation**
**Explanation:** HTTPS (TLS) provides: Confidentiality (encryption against eavesdropping), Integrity (MAC against tampering), and Server authentication (certificate validates server identity). It does NOT protect against application-layer attacks like SQL injection or XSS — those are in the application code.

---

**Q28.** Which OAuth 2.0 grant type is most secure for server-side web applications?

(A) Implicit Grant
(B) Resource Owner Password Credentials
(C) Authorization Code Grant
(D) Client Credentials Grant

**>> Correct Answer: (C) Authorization Code Grant**
**Explanation:** Authorization Code flow: user authenticates at authorization server → receives short-lived authorization code → server exchanges code for access token (token never exposed to browser). PKCE (Proof Key for Code Exchange) extends this for public clients. Implicit Grant (tokens in URL) is deprecated for security reasons.

---

**Q29.** Which of the following is a key feature of DNSSEC?

(A) Encrypts DNS queries to prevent eavesdropping
(B) Adds digital signatures to DNS records for authenticity verification
(C) Prevents DDoS attacks on DNS servers
(D) Enables DNS resolution over HTTPS

**>> Correct Answer: (B) Digital signatures on DNS records**
**Explanation:** DNSSEC uses asymmetric cryptography to sign DNS zone data. Resolvers can verify the signature chain up to the root zone. DNSSEC does NOT encrypt DNS traffic (that's DoH — DNS over HTTPS). It prevents cache poisoning by ensuring record authenticity.

---

**Q30.** Which protocol provides authentication and key agreement for IPSec VPN connections?

(A) SSL/TLS
(B) IKE (Internet Key Exchange)
(C) RADIUS
(D) LDAP

**>> Correct Answer: (B) IKE (Internet Key Exchange)**
**Explanation:** IPSec uses IKE (IKEv1 or IKEv2) to negotiate security associations (SAs) — agreeing on algorithms, exchange keys (Diffie-Hellman), and authenticate peers (certificates or pre-shared keys). AH provides integrity; ESP provides confidentiality. IKE operates on UDP port 500.

---

## Section H: Steganography & Advanced Topics

**Q31.** Steganography differs from cryptography in that:

(A) Steganography uses stronger encryption algorithms
(B) Steganography hides the existence of the message, not just its content
(C) Steganography is used only for images
(D) Steganography requires a shared key

**>> Correct Answer: (B) Hides existence of the message**
**Explanation:** Cryptography: message existence is known, but content is unreadable. Steganography: message is hidden within an innocuous carrier (image, audio, video) — no one knows a message exists. Combining both provides defense in depth. LSB (Least Significant Bit) image steganography is the most common technique.

---

**Q32.** Elliptic Curve Cryptography (ECC) achieves equivalent security to RSA with:

(A) Larger key sizes
(B) Much smaller key sizes
(C) No key at all (keyless cipher)
(D) Symmetric keys only

**>> Correct Answer: (B) Much smaller key sizes**
**Explanation:** ECC provides same security as RSA with far smaller keys: 256-bit ECC ≈ 3072-bit RSA security. This makes ECC ideal for mobile devices, IoT, and TLS (ECDHE for perfect forward secrecy). ECDH, ECDSA, and Ed25519 are popular ECC algorithms.

---

**Q33.** Perfect Forward Secrecy (PFS) ensures that:

(A) All past and future sessions are protected if one session key is compromised
(B) Compromise of the long-term private key does not expose past session keys
(C) Encryption keys are never stored on disk
(D) Each message uses a different encryption algorithm

**>> Correct Answer: (B) Long-term key compromise doesn't expose past sessions**
**Explanation:** PFS: session keys are generated using ephemeral Diffie-Hellman (DHE or ECDHE) and discarded after the session. If an attacker later obtains the server's private key, they cannot decrypt recorded past traffic because each session had an independent ephemeral key. TLS 1.3 mandates PFS.

---

**Q34.** The principle of "least privilege" in security means:

(A) Users should have minimum hardware resources
(B) Each entity should have only the permissions necessary to perform its function
(C) Passwords should be as short as possible
(D) Firewall rules should be as simple as possible

**>> Correct Answer: (B) Only necessary permissions for its function**
**Explanation:** Principle of least privilege (PoLP): grant users/processes only the minimum access rights needed. Reduces attack surface — a compromised account with limited privileges causes less damage. Related concepts: need-to-know, zero trust, separation of duties.

---

**Q35.** In the context of malware, a "rootkit" is characterized by:

(A) Encrypting user files and demanding ransom
(B) Hiding its presence by modifying OS components while maintaining privileged access
(C) Replicating across networks like a worm
(D) Displaying unwanted advertisements

**>> Correct Answer: (B) Hiding presence by modifying OS components**
**Explanation:** Rootkits operate at kernel level, hooking system calls to hide files, processes, and network connections. They maintain persistent privileged (root) access. Extremely difficult to detect from within the compromised OS. Detection requires external trusted bootable media. Types: kernel rootkits, bootloader rootkits (bootkits), memory rootkits.

---

## Quick Reference

| Algorithm | Type | Key Size | Security Status |
|---|---|---|---|
| DES | Block cipher (Feistel) | 56-bit | Broken (brute-force) |
| 3DES | Block cipher | 112/168-bit | Deprecated (slow) |
| AES-128/192/256 | Block cipher (SP-net) | 128/192/256-bit | Secure |
| RSA | Asymmetric | 2048-4096-bit | Secure |
| ECC | Asymmetric | 256-521-bit | Secure (efficient) |
| SHA-1 | Hash | 160-bit | Deprecated |
| SHA-256 | Hash | 256-bit | Secure |
| MD5 | Hash | 128-bit | Broken |
| HMAC | MAC | Variable | Secure |
