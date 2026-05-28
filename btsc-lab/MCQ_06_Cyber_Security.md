# 🔐 MCQ Practice — Subject 6: Cyber Security
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What are the three core components of the CIA Triad?

- A) Cryptography, Integrity, Availability
- B) Confidentiality, Integrity, Availability
- C) Control, Isolation, Authentication
- D) Confidentiality, Identity, Authorization

**Answer: B**
**Explanation:** CIA Triad: Confidentiality (only authorized parties can access data), Integrity (data is accurate and not tampered), Availability (systems accessible when needed). These are the foundational goals of information security. Attacks threaten one or more of these: wiretapping → Confidentiality, data modification → Integrity, DoS → Availability.

---

**Q2.** Which type of attack involves intercepting communications between two parties without their knowledge?

- A) DoS attack
- B) SQL Injection
- C) Man-in-the-Middle (MITM) attack
- D) Phishing

**Answer: C**
**Explanation:** MITM (Man-in-the-Middle) attack: Attacker secretly intercepts and potentially alters communications between two parties who believe they are communicating directly. Examples: ARP poisoning, SSL stripping, Evil twin Wi-Fi. Prevention: End-to-end encryption (TLS), certificate pinning, VPN.

---

**Q3.** Which malware type replicates itself and spreads across networks WITHOUT needing a host file?

- A) Virus
- B) Trojan
- C) Worm
- D) Spyware

**Answer: C**
**Explanation:** Worm: Self-replicating malware that spreads independently over networks without needing to attach to a file or human interaction. Consumes bandwidth, drops payloads. Famous worms: ILOVEYOU, WannaCry (also ransomware), Conficker. Virus needs a host file; Trojan requires user to execute it.

---

**Q4.** What distinguishes a Trojan Horse from a virus?

- A) Trojans spread via email; viruses don't
- B) Trojans disguise themselves as legitimate software but do NOT self-replicate; viruses attach to files and replicate
- C) Viruses are more dangerous than Trojans
- D) Trojans require OS vulnerabilities; viruses don't

**Answer: B**
**Explanation:** Trojan: Disguised as legitimate software (games, tools). User installs it willingly. Does NOT self-replicate. Creates backdoors, steals data. Virus: Attaches to executable files, replicates when the infected file is executed, spreads to other files/systems. Key distinction: Trojans rely on social engineering; viruses spread through file execution.

---

**Q5.** What is ransomware?

- A) Software that slows down a computer to demand payment for "speed boost"
- B) Malware that encrypts victim's files and demands payment for decryption key
- C) Software that holds user passwords hostage
- D) A type of DoS attack requiring ransom

**Answer: B**
**Explanation:** Ransomware encrypts files on the victim's system, making them inaccessible, then demands payment (usually cryptocurrency) for the decryption key. Famous attacks: WannaCry (2017), REvil, LockBit. Prevention: Regular backups (offline), patch systems, don't click suspicious links, endpoint security.

---

**Q6.** A phishing attack primarily targets:

- A) Network infrastructure vulnerabilities
- B) Software bugs and code vulnerabilities
- C) Human psychology and deception to steal credentials
- D) Physical security controls

**Answer: C**
**Explanation:** Phishing is a social engineering attack that tricks users into revealing sensitive information (passwords, credit card numbers) through deceptive emails/websites that impersonate legitimate entities. It exploits human trust, not technical vulnerabilities. Prevention: User education, email filtering, MFA, verify sender domain.

---

**Q7.** What is "spear phishing"?

- A) Phishing using spear-shaped USB drives
- B) Targeted phishing attack aimed at a specific individual or organization
- C) Phishing via SMS
- D) Automated mass phishing campaign

**Answer: B**
**Explanation:** Spear phishing targets a specific person/organization with personalized content (using their name, job role, colleagues' names) to appear legitimate. Much more convincing than mass phishing. Whaling = spear phishing targeting executives (CEO, CFO). Business Email Compromise (BEC) is a type of spear phishing.

---

**Q8.** What is vishing?

- A) Video-based phishing
- B) Voice phishing — fraudulent phone calls impersonating trusted entities
- C) Phishing via VPN
- D) Phishing via video games

**Answer: B**
**Explanation:** Vishing (voice phishing): Fraudulent phone calls where attackers impersonate banks, IRS, tech support to extract personal information or money. Common scenario: "Your account is compromised, give us your OTP to secure it." Prevention: Never provide sensitive info over unsolicited calls; hang up and call the official number.

---

**Q9.** The symmetric encryption algorithm that is the current US government standard is:

- A) DES
- B) 3DES
- C) AES
- D) RC4

**Answer: C**
**Explanation:** AES (Advanced Encryption Standard) replaced DES as the US government standard in 2001. AES supports 128, 192, or 256-bit keys. AES-256 is considered unbreakable with current technology (2²⁵⁶ key combinations). DES (56-bit) was broken in 1999. 3DES applies DES three times (168-bit) — slow, deprecated.

---

**Q10.** In asymmetric encryption, a message is encrypted with:

- A) The recipient's private key
- B) The sender's private key
- C) The recipient's public key
- D) A shared secret key

**Answer: C**
**Explanation:** Asymmetric encryption for confidentiality: Encrypt with recipient's PUBLIC key → Only the recipient can decrypt with their PRIVATE key. For digital signatures: Sign with sender's PRIVATE key → Anyone can verify with sender's PUBLIC key. The private key is never shared; the public key is freely distributed.

---

**Q11.** RSA is an example of which type of encryption?

- A) Symmetric encryption
- B) Asymmetric encryption
- C) Hashing
- D) Stream cipher

**Answer: B**
**Explanation:** RSA (Rivest-Shamir-Adleman) is an asymmetric encryption algorithm based on the mathematical difficulty of factoring the product of two large prime numbers. Used for: digital signatures, key exchange, HTTPS certificates. Key sizes: 2048 or 4096 bits recommended. Slower than symmetric encryption.

---

**Q12.** What is a digital signature used for?

- A) Encrypting files
- B) Verifying the authenticity and integrity of a message/document
- C) Compressing data
- D) Storing passwords

**Answer: B**
**Explanation:** Digital signature: Created by hashing the message and encrypting the hash with the sender's PRIVATE key. Verification: Decrypt signature with sender's PUBLIC key to get hash₁, independently hash the received message to get hash₂. If hash₁ = hash₂ → authentic and unmodified. Provides non-repudiation, authenticity, and integrity.

---

**Q13.** Which hashing algorithm is considered BROKEN and should NOT be used for security?

- A) SHA-256
- B) SHA-512
- C) MD5
- D) bcrypt

**Answer: C**
**Explanation:** MD5 (128-bit) is broken — known collision attacks (two different inputs producing the same MD5 hash). SHA-1 (160-bit) is also broken (collision demonstrated in 2017). Use SHA-256 or SHA-3 for security. For password storage: use bcrypt, Argon2, or PBKDF2 (slow by design to resist brute force).

---

**Q14.** What is the purpose of "salting" passwords?

- A) Adding complexity requirements to passwords
- B) Adding a random value to each password before hashing to prevent rainbow table attacks
- C) Encrypting passwords before storing
- D) Compressing passwords to save space

**Answer: B**
**Explanation:** Salt: A unique random value added to each password before hashing. Example: Password "abc123" → salt "xY7q" → hash("abc123xY7q"). Even if two users have the same password, their stored hashes differ (different salts). Prevents rainbow table attacks (precomputed hash tables). Salt is stored alongside the hash (not secret, just random).

---

**Q15.** A rainbow table attack is used to:

- A) Flood a server with requests
- B) Crack password hashes using precomputed hash-to-password mappings
- C) Intercept network traffic
- D) Inject malicious code into databases

**Answer: B**
**Explanation:** Rainbow tables are precomputed tables of hash values for common passwords. Attacker gets a hash from database, looks it up in the rainbow table, finds the original password. Defeated by: Salting (unique salt per password makes precomputed tables useless), bcrypt/Argon2 (slow hashing).

---

**Q16.** What is SQL Injection?

- A) Injecting SQL virus into database
- B) Inserting malicious SQL code into input fields to manipulate the database
- C) Adding unauthorized columns to a table
- D) A DoS attack targeting database servers

**Answer: B**
**Explanation:** SQL Injection: Attacker inserts malicious SQL code into input fields that is executed by the database. Example: Username `admin' OR '1'='1` bypasses login by making the query always true. Prevention: Parameterized queries/prepared statements, input validation, ORMs, principle of least privilege for DB users.

---

**Q17.** XSS stands for and involves:

- A) Cross-Site Scripting — injecting malicious scripts into trusted web pages viewed by other users
- B) Cross-Site Spoofing — impersonating a website
- C) Extended Security Scanning — finding vulnerabilities
- D) Cross-Server Synchronization — data sharing

**Answer: A**
**Explanation:** XSS (Cross-Site Scripting): Attacker injects malicious JavaScript into web pages. When other users view the page, the script executes in their browser, stealing cookies/session tokens, redirecting to malicious sites. Types: Stored (persistent), Reflected, DOM-based. Prevention: Input validation, output encoding, Content Security Policy (CSP).

---

**Q18.** What does CSRF attack do?

- A) Steals user cookies from the browser
- B) Tricks user's browser into making unintended requests to a site where the user is authenticated
- C) Injects scripts into web pages
- D) Bypasses SSL encryption

**Answer: B**
**Explanation:** CSRF (Cross-Site Request Forgery): Attacker tricks authenticated user into unknowingly submitting a forged request (e.g., clicking a malicious link that triggers a bank transfer). The site sees a valid request from authenticated user's browser. Prevention: CSRF tokens, SameSite cookies, re-authentication for sensitive actions.

---

**Q19.** What is a Denial of Service (DoS) attack?

- A) Denying access to a service based on user privileges
- B) Flooding a target with traffic/requests to make it unavailable to legitimate users
- C) Stealing service credentials
- D) Disabling antivirus software

**Answer: B**
**Explanation:** DoS: Overwhelming a target (server, network) with traffic or requests so it cannot respond to legitimate users. DDoS (Distributed DoS) uses multiple systems (botnets) to amplify the attack, making it harder to block. Types: Volumetric (bandwidth flood), Protocol (SYN flood), Application layer (HTTP flood).

---

**Q20.** What differentiates DoS from DDoS?

- A) DoS is more dangerous than DDoS
- B) DDoS uses multiple distributed attacking machines; DoS uses a single machine
- C) DoS targets applications; DDoS targets networks
- D) There is no difference

**Answer: B**
**Explanation:** DoS = Single source attacks target. DDoS = Distributed, using many machines (often a botnet of compromised computers) to attack simultaneously. DDoS is much harder to defend because blocking one IP doesn't help — there are thousands of sources. Famous DDoS: Mirai botnet (2016) took down major DNS provider Dyn.

---

**Q21.** A keylogger is malware that:

- A) Encrypts the keyboard input
- B) Records every keystroke made on the keyboard
- C) Locks the keyboard remotely
- D) Replaces keyboard drivers

**Answer: B**
**Explanation:** Keylogger records all keystrokes — captures passwords, credit card numbers, personal messages, even if displayed as asterisks on screen. Can be software-based (process running on OS) or hardware-based (physical device between keyboard and computer). Detection: Antivirus, anti-keylogger software, behavior analysis.

---

**Q22.** What is a rootkit?

- A) Malware that shows root cause of system errors
- B) Malware designed to hide its presence and other malware from the OS, gaining privileged access
- C) A tool for rooting Android phones
- D) A hardware device for gaining root access

**Answer: B**
**Explanation:** Rootkit: Malware that hides itself and other malicious components by modifying OS functions (intercepting API calls, hiding files/processes/registry entries). Very difficult to detect since it subverts the OS. Often installed after initial compromise for persistence. Removal may require offline scanning or OS reinstall.

---

**Q23.** SSL/TLS is used to:

- A) Speed up HTTPS connections
- B) Provide encrypted, authenticated communication over networks
- C) Compress web page data
- D) Manage SSL certificates only

**Answer: B**
**Explanation:** SSL (Secure Sockets Layer) / TLS (Transport Layer Security) provides: Encryption (confidentiality of data in transit), Authentication (server certificate verification), Integrity (MAC ensures data not tampered). TLS is the successor to SSL. SSL 2.0/3.0 and TLS 1.0/1.1 are deprecated. Use TLS 1.2 or 1.3.

---

**Q24.** What is the current recommended version of TLS?

- A) SSL 3.0
- B) TLS 1.0
- C) TLS 1.2 or 1.3
- D) TLS 2.0

**Answer: C**
**Explanation:** TLS 1.3 (2018) is the current standard — faster (1-RTT handshake vs 2-RTT in TLS 1.2), more secure (removed weak cipher suites, mandatory forward secrecy). TLS 1.2 still widely used and acceptable. SSL 2.0/3.0, TLS 1.0/1.1 are deprecated and disabled in modern browsers.

---

**Q25.** IDS differs from IPS in that:

- A) IDS monitors and alerts; IPS also actively blocks detected threats
- B) IDS blocks attacks; IPS only monitors
- C) IDS is hardware; IPS is software
- D) IPS uses signatures; IDS uses anomaly detection

**Answer: A**
**Explanation:** IDS (Intrusion Detection System): Passive — monitors traffic and generates alerts. Does not block. IPS (Intrusion Prevention System): Active/Inline — monitors AND actively blocks detected threats. IPS is placed inline in the traffic path. Both use signature-based and anomaly-based detection.

---

**Q26.** What is a "zero-day exploit"?

- A) An exploit that works in zero seconds
- B) An attack exploiting an unknown vulnerability for which no patch exists yet
- C) A first-time attack on a system
- D) An attack on day zero of software release

**Answer: B**
**Explanation:** Zero-day: Security vulnerability unknown to the software vendor (hence zero days of protection). Attackers can exploit it without patches being available. Zero-day exploits are extremely valuable (sold on dark web). Defense: Defense in depth, behavioral monitoring, WAF, network segmentation, patch quickly when patches do release.

---

**Q27.** What is two-factor authentication (2FA)?

- A) Requiring two passwords to log in
- B) Using two different authentication factors from different categories (something you know + have/are)
- C) Two-step password reset
- D) Two separate usernames for one account

**Answer: B**
**Explanation:** 2FA requires two different factor types: Something you KNOW (password/PIN) + Something you HAVE (OTP via SMS/app, hardware token) or Something you ARE (biometric). Even if password is stolen, attacker needs the second factor. Common: Password + Google Authenticator TOTP, Password + SMS OTP.

---

**Q28.** Which principle states that users and processes should have only the minimum access rights needed?

- A) Defense in depth
- B) Principle of Least Privilege
- C) Need-to-know principle
- D) Zero trust principle

**Answer: B**
**Explanation:** Principle of Least Privilege (PoLP): Grant only the minimum permissions necessary for a user/process to perform their function. Reduces attack surface — if an account is compromised, damage is limited. Application: Use regular user account (not admin) for daily tasks; database users should only have SELECT/INSERT, not DBA privileges.

---

**Q29.** What does "non-repudiation" mean in security?

- A) Data cannot be altered
- B) Sender cannot deny having sent the message
- C) Data is always available
- D) Access is limited to authorized users

**Answer: B**
**Explanation:** Non-repudiation: Proof that an action was performed by a specific entity, preventing them from falsely denying it. Achieved through digital signatures (sender signs with private key — only they possess it). Important in: legal documents, financial transactions, email authentication (DKIM).

---

**Q30.** A firewall operating at Layer 7 (Application Layer) is called:

- A) Packet filter firewall
- B) Stateful firewall
- C) Web Application Firewall (WAF)
- D) Personal firewall

**Answer: C**
**Explanation:** WAF (Web Application Firewall) operates at Layer 7, inspecting HTTP/HTTPS traffic for application-level attacks: SQL injection, XSS, CSRF, OWASP Top 10. Packet filter firewalls work at Layer 3/4 (IP/port level). Stateful firewalls track connection state (Layer 4). WAF is essential for web applications.

---

**Q31.** What type of malware masquerades as a legitimate program?

- A) Virus
- B) Worm
- C) Trojan Horse
- D) Adware

**Answer: C**
**Explanation:** Trojan Horse (named after Greek mythology): Appears to be a useful/legitimate program (game, utility, fake antivirus) but contains malicious code. Unlike viruses and worms, it doesn't self-replicate. Once installed (by deceived user), it can create backdoors, steal data, install other malware. Prevention: Only download from trusted sources.

---

**Q32.** What is the OWASP Top 10?

- A) Top 10 programming languages for security
- B) Top 10 most critical web application security risks
- C) Top 10 network security vulnerabilities
- D) Top 10 security certifications

**Answer: B**
**Explanation:** OWASP (Open Web Application Security Project) Top 10 is a standard document listing the 10 most critical web application security risks. Used as a baseline for web security testing. Current top include: Broken Access Control (#1), Cryptographic Failures (#2), Injection (#3), Insecure Design (#4), Security Misconfiguration (#5).

---

**Q33.** What is social engineering?

- A) Hacking using automated tools
- B) Manipulating people psychologically to divulge confidential information or perform actions
- C) Engineering secure software systems
- D) Social media security management

**Answer: B**
**Explanation:** Social engineering exploits human psychology rather than technical vulnerabilities. Techniques: Phishing, pretexting (creating fake scenarios), baiting (infected USB drives), tailgating (following someone through secured door), quid pro quo. Most effective attacks combine technical and social engineering. Prevention: Security awareness training.

---

**Q34.** PKI stands for and is used for:

- A) Private Key Infrastructure — managing encryption keys for VPNs
- B) Public Key Infrastructure — framework for managing digital certificates and public/private key pairs
- C) Protocol Key Interface — standardizing network protocols
- D) Protected Key Index — indexing encryption keys

**Answer: B**
**Explanation:** PKI (Public Key Infrastructure): Framework for creating, managing, distributing, using, storing, and revoking digital certificates and managing public-key encryption. Components: Certificate Authority (CA, issues certificates), Registration Authority (RA, verifies identities), Certificate store, CRL/OCSP (revocation). Enables HTTPS, S/MIME, code signing.

---

**Q35.** What does a Certificate Authority (CA) do?

- A) Generate private keys for users
- B) Issue and sign digital certificates that bind public keys to identities
- C) Encrypt web traffic
- D) Manage firewall rules

**Answer: B**
**Explanation:** CA (Certificate Authority): Trusted third party that issues digital certificates. Verifies the identity of the certificate applicant, signs the certificate with the CA's private key. Examples: DigiCert, Let's Encrypt, Comodo, VeriSign. Browsers have a built-in list of trusted root CAs. If a CA is compromised, all its certificates are potentially untrustworthy.

---

**Q36.** What is ARP spoofing/poisoning?

- A) Flooding ARP requests to overwhelm a network
- B) Sending fake ARP replies to associate attacker's MAC with a legitimate IP, enabling traffic interception
- C) Stealing ARP table entries
- D) Preventing ARP from resolving addresses

**Answer: B**
**Explanation:** ARP poisoning: Attacker sends forged ARP replies claiming their MAC address corresponds to a legitimate IP (e.g., default gateway). Other devices update their ARP cache with wrong mapping. Now traffic meant for the gateway goes to the attacker (enables MITM). Prevention: Dynamic ARP Inspection (DAI) on switches, static ARP entries.

---

**Q37.** What is a "botnet"?

- A) A network designed for bots (automated programs)
- B) A network of compromised computers controlled by an attacker for malicious purposes
- C) A legitimate network of automated testing tools
- D) A cloud computing resource

**Answer: B**
**Explanation:** Botnet: Network of Internet-connected devices (computers, IoT devices) infected with malware and remotely controlled by an attacker (bot herder) without owners' knowledge. Used for: DDoS attacks, spam, cryptocurrency mining, credential stuffing. Mirai botnet (2016) used IoT devices (cameras, routers) to launch massive DDoS.

---

**Q38.** What is a "buffer overflow" vulnerability?

- A) Network buffer being too small for large packets
- B) Writing data beyond the allocated buffer boundary, overwriting adjacent memory
- C) Memory buffer running out during normal program execution
- D) Database buffer overflow during large queries

**Answer: B**
**Explanation:** Buffer overflow: When a program writes more data to a fixed-size buffer than it can hold, the excess overwrites adjacent memory. Attackers craft input to overwrite the return address with their shellcode address. Classic vulnerability in C/C++ (unsafe functions like strcpy, gets). Prevention: Input validation, stack canaries, ASLR, DEP/NX, safe functions.

---

**Q39.** What is difference between symmetric and asymmetric encryption?

- A) Symmetric uses hardware; asymmetric uses software
- B) Symmetric: same key for encrypt/decrypt (fast); Asymmetric: key pair (slow but secure key distribution)
- C) Asymmetric is older than symmetric
- D) Symmetric supports more users simultaneously

**Answer: B**
**Explanation:** Symmetric: One key for both encryption and decryption. Fast, efficient for large data. Problem: Secure key distribution (how to share the key?). Examples: AES, DES. Asymmetric: Key pair (public/private). Slower but solves key distribution — public key freely shared. Examples: RSA, ECC. Hybrid: Use asymmetric to exchange symmetric key, then symmetric for data.

---

**Q40.** What is "defense in depth"?

- A) Using only the strongest single security control
- B) Multiple layers of security controls so if one fails, others still protect
- C) Deep scanning of network packets
- D) Storing backups deep in secure storage

**Answer: B**
**Explanation:** Defense in depth: Security strategy using multiple overlapping layers of protection. If attacker penetrates one layer, they encounter more. Layers: Physical security, network firewall, IDS/IPS, host firewall, antivirus, application security, encryption, data backups, user authentication, security monitoring. No single point of failure.

---

**Q41.** Which of the following is a passive attack?

- A) DoS attack
- B) SQL injection
- C) Eavesdropping/network sniffing
- D) ARP poisoning

**Answer: C**
**Explanation:** Passive attacks: Observe/intercept communications without modifying them. Goal: Information gathering (confidentiality breach). Examples: Eavesdropping, traffic analysis, network sniffing. Hard to detect (no modification to data). Active attacks: Modify data or disrupt services (DoS, MITM, SQL injection). Encryption thwarts passive attacks.

---

**Q42.** What is a honeypot in cybersecurity?

- A) A sweet reward for security researchers
- B) A decoy system designed to attract and trap attackers for study and detection
- C) An encrypted storage container for sensitive data
- D) A security measure against SQL injection

**Answer: B**
**Explanation:** Honeypot: A fake system/service designed to look like a real target, placed to attract attackers. Purpose: detect intrusions, gather intelligence on attack techniques, delay attacker, divert from real systems. The attacker's activities are monitored. Honeynet: Network of honeypots.

---

**Q43.** What does HTTPS ensure that HTTP alone does not?

- A) Faster page loading
- B) Encrypted communication, server authentication, and data integrity
- C) Better SEO ranking
- D) Support for all browsers

**Answer: B**
**Explanation:** HTTPS (HTTP + TLS) provides: Encryption (all data encrypted in transit, prevents eavesdropping), Authentication (server certificate proves you're talking to the real server, not an impersonator), Integrity (data not tampered in transit). HTTP transmits everything in plaintext — passwords, cookies, content all visible to network observers.

---

**Q44.** What is a "logic bomb"?

- A) Malware that uses logical encryption
- B) Malicious code that triggers (executes payload) when specific conditions are met
- C) A bomb that disrupts server logic
- D) A script that detects logical vulnerabilities

**Answer: B**
**Explanation:** Logic bomb: Malicious code hidden in legitimate software that "detonates" when specific conditions are met (specific date/time, user action, when a specific employee is deleted from HR system). Example: Disgruntled employee plants logic bomb to delete data if they're fired. Difficult to detect until triggered.

---

**Q45.** What is the function of hashing in data security?

- A) Encrypt data for confidentiality
- B) Generate a fixed-size fingerprint of data for integrity verification
- C) Compress data for storage
- D) Generate encryption keys

**Answer: B**
**Explanation:** Hashing produces a fixed-size digest/fingerprint of data. Any change in input produces completely different hash (avalanche effect). Used for: Data integrity verification (checksum), password storage (store hash, not plaintext), digital signatures (sign the hash, not the whole document). Hashing is one-way — cannot reverse to get original.

---

**Q46.** Which security principle ensures that more than one person must authorize critical actions?

- A) Least Privilege
- B) Separation of Duties
- C) Defense in Depth
- D) Need to Know

**Answer: B**
**Explanation:** Separation of Duties: Critical tasks require multiple people — no single person can complete a sensitive action alone. Prevents fraud and error. Examples: In finance, person who requests payment ≠ person who approves payment ≠ person who processes payment. Two-man rule in nuclear: two people required to authorize launch.

---

**Q47.** What is meant by "credential stuffing"?

- A) Stuffing as many credentials as possible into a single login attempt
- B) Using stolen username/password pairs from data breaches to try logging into other services
- C) Creating fake credentials for penetration testing
- D) Compressing credential databases

**Answer: B**
**Explanation:** Credential stuffing: Attackers use leaked username/password combinations from one breach to attempt login on other services, exploiting password reuse. If someone uses same password on breach-site and their bank, both are compromised. Prevention: Unique passwords per site (password manager), MFA, monitor for credential-stuffing patterns.

---

**Q48.** In cybersecurity, what is "social engineering" NOT?

- A) Phishing
- B) Pretexting
- C) Buffer overflow
- D) Tailgating

**Answer: C**
**Explanation:** Buffer overflow is a technical vulnerability (code-level), NOT social engineering. Social engineering attacks exploit human psychology: Phishing (deceptive email), Pretexting (fabricated story to extract info), Tailgating (following someone through a restricted door), Vishing (voice deception), Baiting (infected USB).

---

**Q49.** What is smishing?

- A) Phishing via social media
- B) SMS-based phishing attacks
- C) Phishing targeting SME businesses
- D) A type of spear phishing via email

**Answer: B**
**Explanation:** Smishing (SMS phishing): Fraudulent SMS messages urging recipients to click malicious links or call fake numbers. Example: "Your bank account is suspended. Click here to verify: [malicious link]." Increasingly common as people trust SMS more than email. Prevention: Don't click links in unsolicited texts; go directly to official websites.

---

**Q50.** Port scanning is classified as:

- A) Active attack (modifies data)
- B) Passive reconnaissance technique
- C) Active reconnaissance (sends probe packets to identify open ports)
- D) A type of DoS attack

**Answer: C**
**Explanation:** Port scanning sends probe packets to a target host to identify open ports and running services. It's active reconnaissance (probes are sent) but doesn't directly damage — it's information gathering preceding an attack. Common tools: Nmap. Legal when used on your own systems; illegal without authorization on others.

---

**Q51.** What does SSL stripping do?

- A) Removes SSL certificates from websites
- B) Downgrades HTTPS connections to HTTP, enabling plaintext interception
- C) Strips encryption from SSL VPNs
- D) Removes expired SSL certificates

**Answer: B**
**Explanation:** SSL stripping (HTTPS downgrade attack): MITM attacker intercepts HTTPS request, connects to server via HTTPS themselves, but serves HTTP to the victim. Victim sees HTTP (no padlock) or may not notice. Attacker can see all plaintext communication. Prevention: HSTS (HTTP Strict Transport Security) — browser refuses to connect via HTTP.

---

**Q52.** What is DNS poisoning/spoofing?

- A) Flooding DNS servers with requests
- B) Injecting forged DNS records to redirect users to malicious IP addresses
- C) Deleting DNS entries from cache
- D) Using fake DNS server addresses

**Answer: B**
**Explanation:** DNS poisoning: Attacker injects forged DNS records into a DNS resolver's cache. When victims query that DNS server for a domain (e.g., mybank.com), they get the attacker's IP instead of the real server. Victims are redirected to fake sites (pharming). Prevention: DNSSEC (DNS Security Extensions) adds digital signatures to DNS records.

---

**Q53.** What is a "replay attack"?

- A) Replaying a video file to extract credentials
- B) Capturing valid authentication data and retransmitting it to gain unauthorized access
- C) Replaying (DDoS) traffic multiple times
- D) Reusing old passwords

**Answer: B**
**Explanation:** Replay attack: Attacker captures valid authentication tokens or transactions and re-sends them to authenticate. Example: Capture login packet and resend it to get authenticated. Prevention: Timestamps (reject old messages), nonces (one-time-use values), session tokens that expire, TLS prevents replay by design.

---

**Q54.** Which of the following best describes "ethical hacking" or "penetration testing"?

- A) Hacking with ethical intentions only
- B) Authorized testing of security controls by simulating real attacks to find vulnerabilities
- C) Developing ethical guidelines for hackers
- D) Security training for hackers to become ethical

**Answer: B**
**Explanation:** Penetration testing (ethical hacking): Authorized (written permission required), systematic attempt to find and exploit security vulnerabilities before malicious hackers do. Steps: Reconnaissance, Scanning, Exploitation, Post-exploitation, Reporting. Conducted by ethical hackers/penetration testers. Results in a report with findings and remediation advice.

---

**Q55.** Which encryption uses the same key length as the data being encrypted?

- A) RSA
- B) AES
- C) One-Time Pad (OTP)
- D) DES

**Answer: C**
**Explanation:** One-Time Pad (OTP): Key is the same length as the plaintext; key is truly random; key is used only once. Mathematically proven to be unbreakable (perfect secrecy). Impractical for most uses (secure key distribution, key management of same-size keys). AES/DES use fixed key sizes regardless of data length.

---

**Q56.** What is "HTTPS Everywhere" browser plugin designed to do?

- A) Make all websites load faster
- B) Automatically upgrade HTTP connections to HTTPS where available
- C) Block all non-HTTPS sites
- D) Scan HTTPS traffic for malware

**Answer: B**
**Explanation:** "HTTPS Everywhere" (EFF project) automatically upgrades HTTP requests to HTTPS where the website supports it. Modern browsers have built-in HTTPS upgrades. HSTS (HTTP Strict Transport Security) is a server header that tells browsers to always use HTTPS for that domain.

---

**Q57.** What is the key difference between a vulnerability, threat, and risk?

- A) They all mean the same thing
- B) Vulnerability = weakness; Threat = potential danger; Risk = likelihood of threat exploiting vulnerability × impact
- C) Vulnerability = attack; Threat = defense; Risk = outcome
- D) Threat = weakness; Vulnerability = attacker; Risk = damage

**Answer: B**
**Explanation:** Vulnerability: A weakness in a system (unpatched software, weak password). Threat: A potential danger that could exploit a vulnerability (hacker, malware, insider). Risk: The probability of a threat exploiting a vulnerability, multiplied by the potential impact. Risk management reduces risk by patching vulnerabilities or reducing impact.

---

**Q58.** Which type of firewall is most basic and examines individual packets based only on IP/port?

- A) Stateful inspection firewall
- B) Application firewall
- C) Packet filter firewall
- D) Next-generation firewall

**Answer: C**
**Explanation:** Packet filter (stateless) firewall: Examines individual packets based on IP addresses, port numbers, and protocol. Does not track connection state. Simple and fast but can be bypassed. Stateful firewall tracks TCP connections (state table) — more secure. Application/WAF inspects content. NGFW combines all three plus IPS.

---

**Q59.** What does "PII" stand for in the context of data protection?

- A) Private Internet Infrastructure
- B) Personally Identifiable Information
- C) Protected Information Interface
- D) Public Internet Identity

**Answer: B**
**Explanation:** PII (Personally Identifiable Information): Any data that can identify a specific individual — name, SSN, email, phone number, biometrics, IP address, location data. PII must be protected under regulations like GDPR, HIPAA. Data breaches exposing PII lead to identity theft and significant legal penalties.

---

**Q60.** What is the purpose of GDPR?

- A) Global Database Privacy Regulation — standardize database encryption
- B) General Data Protection Regulation — EU regulation protecting personal data of EU citizens
- C) Government Data Protection Requirements — US government data security law
- D) Global Digital Privacy Rights — international privacy treaty

**Answer: B**
**Explanation:** GDPR (General Data Protection Regulation): EU regulation effective May 2018. Protects personal data rights of EU citizens: right to access, right to be forgotten, data portability, consent requirements. Applies to any organization handling EU citizens' data, worldwide. Penalties: up to €20 million or 4% of annual global turnover. Inspired similar laws globally (CCPA in California).

---
*End of MCQ Set — Cyber Security | 60 Questions*
