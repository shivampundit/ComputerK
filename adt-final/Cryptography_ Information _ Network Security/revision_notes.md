# Cryptography, Information & Network Security — Revision Notes

## 1. Symmetric Encryption
| Algorithm | Key Size | Block Size | Rounds |
|---|---|---|---|
| DES | 56-bit | 64-bit | 16 |
| **3DES** | **112 or 168-bit** | 64-bit | 48 |
| **AES** | **128 / 192 / 256-bit** | 128-bit | 10/12/14 |
| RC4 | Variable | Stream cipher | — |

## 2. Shannon's Principles of Cipher Design
- **Confusion**: Makes relationship between key and ciphertext complex (substitution).
- **Diffusion**: Spreads statistical structure of plaintext across ciphertext (permutation/transposition).
- Rule of thumb: **Confusion = S-boxes, Diffusion = P-boxes/permutations**

## 3. Feistel Cipher
- Block = n bits; Key = k bits; **Total possible permutations = (2^n)!**
- Each round: L_i = R_{i-1}; R_i = L_{i-1} XOR F(R_{i-1}, K_i)
- Decryption identical to encryption (same structure, reversed key schedule)
- Used in DES (n=64, 16 rounds)

## 4. Asymmetric Encryption (RSA)
- Choose primes p, q; n = p×q; φ(n) = (p-1)(q-1)
- Choose e: gcd(e, φ(n)) = 1; public key = (e, n)
- Find d: d×e ≡ 1 (mod φ(n)); private key = (d, n)
- Encrypt: C = M^e mod n; Decrypt: M = C^d mod n

## 5. Hash Functions
| Algorithm | Output | Recommended |
|---|---|---|
| MD5 | 128-bit | ❌ Broken |
| SHA-1 | 160-bit | ❌ Deprecated |
| SHA-256 | 256-bit | ✅ Yes |
| bcrypt | Variable | ✅ For passwords |

> **SHA-1 is NOT recommended for passwords** — it's too fast (attackers can try billions/sec on GPUs). Use bcrypt/scrypt/Argon2 which have configurable cost.

## 6. Network Security Concepts
- **Cipher Block Chaining (CBC)**: XORs each block with previous ciphertext → removes patterns.
- **Fast-flux**: Rapidly rotates DNS records to thousands of compromised IPs — makes botnets hard to take down.
- **Libemu**: x86 shellcode emulator used in IDS/IPS for behavioral detection.
- **HSTS (HTTP Strict Transport Security)**: Forces HTTPS even on first request; prevents SSL-stripping.
- **High-interaction honeypot**: Full real system; captures detailed attacker behavior post-compromise.
- **Low-interaction honeypot**: Simulated services only; limited data capture.

## 7. Web Security (OWASP Top 10 Relevant)
- **XSS (Cross-Site Scripting)**: htmlentities() / htmlspecialchars() encodes `<>&"'` → prevents injection.
- **SQL Injection**: Use prepared statements / parameterized queries.
- **CSRF**: Use CSRF tokens, SameSite cookies.
- **403 Forbidden**: Access denied for reasons OTHER than authentication (ACL/permissions).
- **401 Unauthorized**: Authentication required.

## 8. SSL/TLS Timeline
SSL 2.0 → SSL 3.0 → **TLS 1.0 → TLS 1.1 → TLS 1.2 → TLS 1.3** (current)
> "SSL" is still commonly used loosely to mean TLS-based connections.

## 9. Diffie-Hellman Key Exchange
- Allows two parties to establish a **shared secret over an insecure channel** without transmitting the key.
- Steps: 1) Agree on public prime p and generator g. 2) Alice picks private a, sends g^a mod p. 3) Bob picks private b, sends g^b mod p. 4) Shared secret = g^(ab) mod p.
- Security: **Discrete Logarithm Problem** (hard to compute a from g^a mod p).
- **Vulnerable to MITM attack** unless authenticated (use with certificates/signatures).

## 10. Digital Signatures
- **Sign**: sender encrypts hash of message with their **private key**.
- **Verify**: receiver decrypts with sender's **public key**, compares hashes.
- Provides: **Authentication + Non-repudiation + Integrity** (but NOT confidentiality alone).
- Algorithms: RSA-PSS, ECDSA, DSA.
- **PKI (Public Key Infrastructure)**: Certificate Authority (CA) signs public keys → creates chain of trust.
- **X.509 certificate**: contains subject, issuer, public key, validity period, CA signature.

## 11. Cipher Modes of Operation
| Mode | Block Chaining | IV Required | Parallelisable (Decrypt) | Use Case |
|---|---|---|---|---|
| ECB | None | No | Yes | Never use (patterns visible) |
| CBC | C_i = E(P_i XOR C_{i-1}) | Yes | Yes | General encryption |
| CFB | Stream-like from block | Yes | Yes | Streaming data |
| OFB | Keystream independent of plaintext | Yes | No | Error-sensitive streams |
| **CTR** | Counter + encrypt = keystream | Yes | **Yes both** | High performance, cloud |
| **GCM** | CTR + GHASH authentication | Yes | Yes | TLS 1.3, authenticated encryption |

> ECB is NEVER secure for more than one block — identical plaintext blocks produce identical ciphertext.

## 12. Public Key Infrastructure (PKI)
- **Root CA** (self-signed) → **Intermediate CA** → **End-entity certificates**.
- Certificate revocation: **CRL** (Certificate Revocation List) or **OCSP** (Online Certificate Status Protocol).
- **Certificate pinning**: hardcoding expected certificate/public key in app — prevents rogue CA attacks.

## 13. Common Security Protocols & Ports
| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Secure remote shell |
| HTTPS (TLS) | 443 | Secure HTTP |
| SMTPS | 465 / 587 | Secure email |
| LDAPS | 636 | Secure directory |
| SFTP | 22 | Secure file transfer (over SSH) |
| FTPS | 990 | FTP over TLS |

## 14. Attack Types
| Attack | Description | Defence |
|---|---|---|
| Brute force | Try all keys | Long keys, slow hash (bcrypt) |
| Dictionary | Try common passwords | Salted hashing, MFA |
| Rainbow table | Pre-computed hash → password | Salting makes tables useless |
| Birthday attack | Find collision in hash | Use SHA-256+ (128-bit collision resistance) |
| MITM | Intercept & relay messages | TLS + certificate validation |
| Replay attack | Record and resend valid packets | Nonce/timestamp, sequence numbers |
| SQL Injection | Inject SQL via input | Prepared statements |
| XSS | Inject JS into web pages | htmlspecialchars(), CSP headers |

## Exam Tips (Enhanced)
- 3DES keys: 2-key=112 bit, 3-key=**168 bit** (tested most often).
- AES approved sizes: **128, 192, 256 bit** (three sizes; NOT 64-bit or 512-bit).
- Diffusion spreads statistical structure; Confusion hides key relationship.
- Fast-flux = DNS cycling for botnet resilience (not content delivery).
- htmlentities() → XSS protection (not SQL injection — that needs prepared statements).
- **ECB mode**: never secure for multiple blocks (patterns visible) — exam trap.
- **Digital signature** = encrypt hash with PRIVATE key; verify with PUBLIC key.
- Diffie-Hellman: establishes shared secret but is **vulnerable to MITM** without authentication.
- **Birthday attack probability**: ~50% chance of collision after ~√N attempts (N = hash space).
- **SHA-1 is broken** (collision found); use SHA-256 or SHA-3.
- **Salting** prevents rainbow table attacks; bcrypt/scrypt/Argon2 are preferred for password storage.
- TLS 1.3: removed RSA key exchange (no forward secrecy) — only ECDHE/DHE allowed.
- **Non-repudiation** requires digital signatures (sender cannot deny signing).