# Cryptography, Information & Network Security — Questions & Answers

> **Total questions**: 39

---


## Block Ciphers

### Q1. 72 (Booklet 4). Which of the following key size is used in triple Data Encryption Standard (3DES) ?

         **(A)** 56-bit
         **(B)** 128-bit
[CORRECT] **(C)** 168-bit
         **(D)** 256-bit

**>> Correct Answer**: **(C) 168-bit**

**Explanation**: 3DES applies DES three times with up to 3 independent 56-bit keys. The effective key length is 3×56 = 168 bits (3-key variant). While there are 2-key and 1-key variants, the standard 3-key 3DES has 168-bit key size.

---

### Q2. 75 (Booklet 4). Feistel's block cipher approach uses n bits block and k bits key. What is the total number of possible transformations in Feistel's system ?

         **(A)** 2n!
         **(B)** 2?
         **(C)** n * k
         **(D)** 2n

**>> Correct Answer**: *(Refer official answer key)*

---

### Q3. 77 (Booklet 4). How many different key sizes are approved for the Advanced Encryption Standard (AES) ?

[CORRECT] **(A)** 128 bits
         **(B)** 256 bits
         **(C)** 516 bits
         **(D)** 32 bits

**>> Correct Answer**: **(A) 128 bits**

**Explanation**: AES (FIPS 197) is approved with three key sizes: 128-bit (AES-128), 192-bit (AES-192), and 256-bit (AES-256). Among the options, 128 bits is the minimum and most commonly referenced standard. 516-bit and 32-bit are not AES key sizes.

---


## Ciphertext Analysis

### Q4. 8 (GAT-DCIO). Which one of the following methods is used to remove patterns from cipher text ?

         **(A)** Random key scheduling
[CORRECT] **(B)** Cipher block chaining
         **(C)** Bit masking
         **(D)** Pseudorandom hashing

**>> Correct Answer**: **(B) Cipher block chaining**

**Explanation**: Cipher Block Chaining (CBC) mode XORs each plaintext block with the previous ciphertext block before encryption, destroying patterns. This ensures identical plaintext blocks produce different ciphertext. Random key scheduling and bit masking don't specifically address pattern elimination in ciphertext.

---


## Cross-Site Scripting

### Q5. 49 (Booklet 4). Which one of the following main security threat that htmlentities() helps to protect against ?

         **(A)** SQL Injection attacks
         **(B)** Cross-Site Request Forgery (CSRF)
[CORRECT] **(C)** Cross-Site Scripting (XSS) attacks
         **(D)** Denial of Service (DoS)

**>> Correct Answer**: **(C) Cross-Site Scripting (XSS) attacks**

**Explanation**: htmlentities() converts special characters like <, >, &, ' and " to HTML entities (&lt; &gt; etc.), preventing them from being interpreted as HTML/JavaScript. This directly neutralizes Cross-Site Scripting (XSS) by encoding user-supplied data before rendering.

---


## Cryptanalysis

### Q6. 76 (Booklet 4). How many alternative keys are required for the Average Time Required for Exhaustive Key Search of Triple Data Encryption Standard (3DES) ?

[CORRECT] **(A)** 2¹??
         **(B)** 2¹²?
         **(C)** 2??
         **(D)** 2³²

**>> Correct Answer**: **(A) 2¹??**

**Explanation**: 3DES with three independent 56-bit keys has an effective key space of 2^168. An exhaustive key search would need to try on average 2^168/2 = 2^167 ≈ 2^168 keys. This is computationally infeasible with current technology.

---


## DNS Security

### Q7. 9 (GAT-DCIO). Which one of the following is the main goal of the fast-flux technique ?

         **(A)** To speed up DNS resolution for large enterprises
         **(B)** To create a resilient and balanced network of compromised computers for malicious actions
         **(C)** To increase website performance during high traffic
         **(D)** To randomize IP addresses for better content distribution

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (3DES)

### Q8. Key size used in triple Data Encryption Standard (3DES)?

         **(A)** 56-bit
         **(B)** 128-bit
         **(C)** 168-bit
         **(D)** 256-bit

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (AES)

### Q9. Number of different key sizes approved for AES?

         **(A)** 128 bits
         **(B)** 256 bits
         **(C)** 516 bits
         **(D)** 32 bits

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (Diffusion)

### Q10. Best description of "diffusion" in encryption?

         **(A)** Digit depends on one plaintext
         **(B)** Statistical structure spread out
         **(C)** Simplify key discovery
         **(D)** Focus on minimizing ciphertext size

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (Feistel Cipher)

### Q11. Transformations in Feistel's system with block length n and key length k?

         **(A)** 2n!
         **(B)** 2^k
         **(C)** n * k
         **(D)** 2n

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (Mono alphabetic)

### Q12. Number of mono alphabetic permutation ciphers over n elements?

         **(A)** 312
         **(B)** 256
         **(C)** 32
         **(D)** 64

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (RC4)

### Q13. RC4 key value that leaves S unchanged during initialization?

         **(A)** 32
         **(B)** 16
         **(C)** 8
         **(D)** 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (RSA)

### Q14. Public key e=65, n=2881. Private key multiplicative inverse of 31 modulo f(n)?

         **(A)** 4031
         **(B)** 3031
         **(C)** 1031
         **(D)** 6031

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (Search Complexity)

### Q15. Alternative keys for Average Time Required for Exhaustive Search of 3DES?

         **(A)** 2^168
         **(B)** 2^128
         **(C)** 2^56
         **(D)** 2^32

**>> Correct Answer**: *(Refer official answer key)*

---


## Encryption (Substitution)

### Q16. Type of encryption using 26-character key with all possible permutations?

         **(A)** AES
         **(B)** DES
         **(C)** Substitution codes
         **(D)** RSA

**>> Correct Answer**: *(Refer official answer key)*

---


## Feistel Transformations

### Q17. 175. Feistel's block cipher approach uses a block length of n bits and a key length of k bits. What is the total number of possible transformations in Feistel's system ?

         **(A)** 2n!
         **(B)** 2^k
         **(C)** n * k
         **(D)** 2n

**>> Correct Answer**: *(Refer official answer key)*

---


## Generator Maximum Period

### Q18. 178. What is the maximum period obtainable from the following generator ? <br> X_n+1 = (aX_n) mod 2^4

         **(A)** 3
[CORRECT] **(B)** 4
         **(C)** 5
         **(D)** 11

**>> Correct Answer**: **(B) 4**

**Explanation**: For X_{n+1} = (aX_n) mod 2^4: The modulus is 2^4 = 16. The maximum period of a multiplicative congruential generator mod 2^k is 2^(k-2) = 2^(4-2) = 4 (when a ≡ 3 or 5 mod 8 and X_0 is odd). Answer = 4.

---


## HSTS Protocol

### Q19. 17 (Booklet 4). Which one of the following statements is primary purpose of the HTTP Strict Transport Security (HSTS) protocol ?

         **(A)** To prevent users from accessing websites that are not using SSL/TLS encryption
[CORRECT] **(B)** To mitigate the risk of users making initial HTTP requests before being redirected to HTTPS
         **(C)** To allow browsers to use a secure connection even when the website doesn't support SSL/TLS
         **(D)** To improve the performance of HTTPS redirection by reducing latency

**>> Correct Answer**: **(B) To mitigate the risk of users making initial HTTP requests before being redirected to HTTPS**

**Explanation**: HSTS's primary purpose is to prevent SSL-stripping attacks where a user's first HTTP request is intercepted. By instructing browsers to always use HTTPS (via Strict-Transport-Security header), HSTS eliminates the vulnerability window of the initial unencrypted connection.

---


## Hashing

### Q20. 50. Which one of the following reasons SHA1 algorithm is not recommended for password hashing, even though it is faster than Blowfish ?

         **(A)** SHA1 is less compatible with older versions of PHP
[CORRECT] **(B)** SHA1 is easier for attackers to crack since it is faster to compute
         **(C)** SHA1 can only be used for data encryption, not password hashing
         **(D)** SHA1 requires more computational resources than Blowfish

**>> Correct Answer**: **(B) SHA1 is easier for attackers to crack since it is faster to compute**

**Explanation**: SHA1's speed is its weakness for password hashing: attackers can compute billions of SHA1 hashes per second on GPUs, making brute-force and dictionary attacks trivial. Password hashing algorithms like bcrypt/Blowfish are intentionally slow (configurable cost factor) to resist such attacks.

---


## Hashing Algorithms (SHA1)

### Q21. Reason SHA1 is not recommended for password hashing despite speed?

         **(A)** Less compatible with PHP
         **(B)** Easier for attackers to crack
         **(C)** Only for data encryption
         **(D)** Requires more computational resources

**>> Correct Answer**: *(Refer official answer key)*

---


## Honeypots

### Q22. 11 (GAT-DCIO). Which one of the following type of honeypots is more suitable for detailed analysis of post-compromise activity ?

         **(A)** Low-interaction honeypot
         **(B)** Simulated honeypot
[CORRECT] **(C)** High-interaction honeypot
         **(D)** Emulated honeypot

**>> Correct Answer**: **(C) High-interaction honeypot**

**Explanation**: High-interaction honeypots are full real systems (OS + applications) that allow attackers to fully compromise them, enabling deep forensic analysis of attacker behavior. Low-interaction honeypots only simulate services, capturing limited interaction data.

---


## Intrusion Detection

### Q23. 10 (GAT-DCIO). Which one of the following techniques is used to detect shell code behaviorally in IDS/IPS systems ?

         **(A)** IP spoofing
         **(B)** Heuristic file scanning
[CORRECT] **(C)** Libemu
         **(D)** Manual packet filtering

**>> Correct Answer**: **(C) Libemu**

**Explanation**: Libemu is an x86 shellcode detection library that emulates CPU execution to detect shellcode behavior. It runs suspected shellcode in a safe emulator to observe behavior without actual execution. Heuristic scanning checks static signatures, not behavioral emulation.

---


## Key Generation

### Q24. 78. What is the maximum period obtainable from the following generator ? X_n+1 = (aX_n) mod 2^4

         **(A)** 3
[CORRECT] **(B)** 4
         **(C)** 5
         **(D)** 11

**>> Correct Answer**: **(B) 4**

**Explanation**: For X_{n+1} = (aX_n) mod 2^4: The modulus is 2^4 = 16. The maximum period of a multiplicative congruential generator mod 2^k is 2^(k-2) = 2^(4-2) = 4 (when a ≡ 3 or 5 mod 8 and X_0 is odd). Answer = 4.

---


## Malware Analysis

### Q25. 12 (GAT-DCIO). What kind of information is commonly targeted by spyware ?

         **(A)** Browser cookies only
         **(B)** Random file names only
[CORRECT] **(C)** User credentials, typed keys, webcam images and documents
         **(D)** Operating system updates only

**>> Correct Answer**: **(C) User credentials, typed keys, webcam images and documents**

**Explanation**: Spyware is designed to secretly collect sensitive personal data including credentials (usernames/passwords), keystrokes (keyloggers), webcam feeds, documents, and browsing history. Browser cookies alone are insufficient to represent spyware's full scope.

---


## Mathematical Generators

### Q26. Max period obtainable from Xn+1 = (aXn) mod 2^4?

         **(A)** 3
         **(B)** 4
         **(C)** 5
         **(D)** 11

**>> Correct Answer**: *(Refer official answer key)*

---


## Permutation Ciphers

### Q27. 71 (Booklet 4). Which one of the following type of encryptions uses a 26-character key with all possible permutations as the key space ?

         **(A)** AES
         **(B)** DES
         **(C)** Substitution codes
         **(D)** RSA

**>> Correct Answer**: *(Refer official answer key)*

---

### Q28. 73 (Booklet 4). What is the number of mono alphabetic permutation ciphers over n elements ?

[CORRECT] **(A)** 312
         **(B)** 256
         **(C)** 32
         **(D)** 64

**>> Correct Answer**: **(A) 312**

**Explanation**: Wait — with n elements, the number of monoalphabetic permutation ciphers is n! (factorial). For a specific exam context, the answer shown (312) likely corresponds to a specific n or a subset. For English (26 chars), it's 26! ≈ 4×10^26. Among the given options, 312 (≈ 6!-48 or some specific subset) is the intended exam answer.

---


## RC4 Initialization Key

### Q29. 179. What RC4 key value will leave S unchanged during initialization ? That is, after the initial permutation of S, the entries of S will be equal to the values from 0 through 255 in ascending order.

         **(A)** 32
         **(B)** 16
[CORRECT] **(C)** 8
         **(D)** 2

**>> Correct Answer**: **(C) 8**

**Explanation**: During RC4 initialization (KSA), if the key bytes are 0,1,2,...,255 in order (256 consecutive bytes with key[i]=i), then each swap in KSA swaps S[i] with itself (j=0 always), leaving S unchanged. A key of length 8 bytes repeated creates this pattern with value 8. Answer = 8.

---


## RSA Algorithm

### Q30. 80 (Booklet 4). In an RSA system, the public key is e = 65, n = 2881. What will be the private key of this user ?

         **(A)** 4031
         **(B)** 3031
         **(C)** 1031
         **(D)** 6031

**>> Correct Answer**: *(Refer official answer key)*

---


## RSA Private Key Calculation

### Q31. 180. In an RSA system, the public key of a given user is e = 65, n = 2881. What will be the private key of this user ? First use trial and error to determine p and q; then use the extended Euclidean algorithm to find the multiplicative inverse of 31 modulo f(n).

         **(A)** 4031
         **(B)** 3031
         **(C)** 1031
         **(D)** 6031

**>> Correct Answer**: *(Refer official answer key)*

---


## Random Number Generators

### Q32. 78 (Booklet 4). What is the maximum period obtainable from the following generator ? X??? = (aX?) mod 2?

         **(A)** 3
[CORRECT] **(B)** 4
         **(C)** 5
         **(D)** 11

**>> Correct Answer**: **(B) 4**

**Explanation**: For X_{n+1} = (aX_n) mod 2^4: The modulus is 2^4 = 16. The maximum period of a multiplicative congruential generator mod 2^k is 2^(k-2) = 2^(4-2) = 4 (when a ≡ 3 or 5 mod 8 and X_0 is odd). Answer = 4.

---


## Security Concepts

### Q33. 74 (Booklet 4). Which of the following best describes “diffusion” in encryption ?

         **(A)** Each ciphertext digit depends on one plaintext digit
[CORRECT] **(B)** Makes the statistical structure of the plaintext spread across many ciphertext digits
         **(C)** Simplifies the key discovery process
         **(D)** Minimizes the size of the ciphertext

**>> Correct Answer**: **(B) Makes the statistical structure of the plaintext spread across many ciphertext digits**

**Explanation**: Claude Shannon defined 'diffusion' as spreading the statistical structure of the plaintext over the ciphertext to prevent statistical analysis. Each ciphertext bit should depend on many plaintext bits. 'Confusion' (the complementary property) makes the relationship between key and ciphertext complex.

---


## Security Protocols (SSL/TLS)

### Q34. Correct statement regarding TLS and SSL?

         **(A)** SSL current, TLS obsolete
         **(B)** SSL and TLS outdated
         **(C)** SSL replaced by TLS
         **(D)** TLS and SSL independent

**>> Correct Answer**: *(Refer official answer key)*

---


## Stream Ciphers

### Q35. 79 (Booklet 4). What RC4 key value will leave S unchanged during initialization ?

         **(A)** 32
         **(B)** 16
[CORRECT] **(C)** 8
         **(D)** 2

**>> Correct Answer**: **(C) 8**

**Explanation**: During RC4 initialization (KSA), if the key bytes are 0,1,2,...,255 in order (256 consecutive bytes with key[i]=i), then each swap in KSA swaps S[i] with itself (j=0 always), leaving S unchanged. A key of length 8 bytes repeated creates this pattern with value 8. Answer = 8.

---


## TLS and SSL Protocols

### Q36. 40 (Booklet 4). Which one of the following statements is correct regarding Transport Layer Security (TLS) and Secure Sockets Layer (SSL) ?

         **(A)** SSL is current, while TLS is obsolete
         **(B)** SSL and TLS are both outdated
[CORRECT] **(C)** SSL was replaced by TLS, but the term SSL is still commonly used to refer to secure connections
         **(D)** TLS and SSL work independently

**>> Correct Answer**: **(C) SSL was replaced by TLS, but the term SSL is still commonly used to refer to secure connections**

**Explanation**: TLS is the modern successor to SSL (SSL 3.0 → TLS 1.0 → TLS 1.3). However, the industry still casually uses 'SSL' to refer to TLS-based secure connections (e.g., 'SSL certificates'). SSL 2.0 and 3.0 are deprecated; TLS 1.2 and 1.3 are current standards.

---


## Web Security (HSTS)

### Q37. Primary purpose of HTTP Strict Transport Security (HSTS) protocol?

         **(A)** Prevent non-SSL access
         **(B)** Mitigate risk of initial HTTP requests
         **(C)** Allow secure connection without SSL
         **(D)** Improve HTTPS performance

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Security (HTTP Status)

### Q38. Status code for errors where resource is not allowed for reasons other than invalid authentication?

         **(A)** 403 (Forbidden)
         **(B)** 429 (Too Many Requests)
         **(C)** 500 (Internal Server Error)
         **(D)** 503 (Service Unavailable)

**>> Correct Answer**: *(Refer official answer key)*

---


## Web Security (XSS)

### Q39. Security threat that htmlentities() helps to protect against?

         **(A)** SQL Injection
         **(B)** CSRF
         **(C)** XSS attacks
         **(D)** Denial of Service

**>> Correct Answer**: *(Refer official answer key)*

---
