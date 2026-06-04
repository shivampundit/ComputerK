# Data Communication & Computer Networks — Questions & Answers

> **Total questions**: 63

---


## 802.11b Frame Damage

### Q1. 168. Consider that an 11-Mbps 802.11b LAN is transmitting 64-byte frames back-to-back over a radio channel with a bit error rate of 10^-7. How many frames per second will be damaged on average ?

         **(A)** 9 frames
         **(B)** 1 frame
         **(C)** 7 frames
         **(D)** 5 frames

**>> Correct Answer**: *(Refer official answer key)*

---


## Antenna Theory (Horn Antennas)

### Q2. Consider statements regarding polarization in horn antennas:<br>1. Max coupling when co-polarized.<br>2. When rotated 90 degrees, they are cross-polarized and max energy transfer occurs.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Bit Error Rate Analysis

### Q3. 68 (Booklet 4). Consider an 11-Mbps 802.11b LAN transmitting 64-byte frames with a BER of 10??. How many frames per second will be damaged on average ?

         **(A)** 9 frames
         **(B)** 1 frame
         **(C)** 7 frames
         **(D)** 5 frames

**>> Correct Answer**: *(Refer official answer key)*

---


## Channel Access (ALOHA)

### Q4. Max value of N for group sharing 56-kbps pure ALOHA channel?

         **(A)** 130 stations
         **(B)** 1030 stations
         **(C)** 2010 stations
         **(D)** 1230 stations

**>> Correct Answer**: *(Refer official answer key)*

---


## Channel Capacity

### Q5. 65 (Booklet 4). If a binary signal is sent over a 3-kHz channel whose signal-to-noise ratio is 20 dB, what is the maximum achievable data rate ?

         **(A)** 6 kbps
         **(B)** 16 kbps
         **(C)** 26 kbps
         **(D)** 36 kbps

**>> Correct Answer**: *(Refer official answer key)*

---


## Circuit Switching

### Q6. 6 (GAT-DCIO). Which one of the following statements is the disadvantage of circuit switching ?

         **(A)** The network resources required for a transfer are reserved before the transmission takes place. This ensures that packets will not be dropped and their delivery would satisfy quality of service requirements
[CORRECT] **(B)** It requires a round-trip message to set-up the reservations and it also might overprovision resources, thereby resulting in suboptimal use of the resources
         **(C)** Viable strategy for applications that have constant demands regarding network resources and would require the resources for long periods of time, thereby amortizing the initial overheads
         **(D)** The distributed file system appears to the user as a single file system but in reality it may be distributed across a network

**>> Correct Answer**: **(B) It requires a round-trip message to set-up the reservations and it also might overprovision resources, thereby resulting in suboptimal use of the resources**

**Explanation**: Circuit switching reserves resources upfront (bandwidth, switches) for the entire call duration. The disadvantage is this reservation may be wasteful — you need a round-trip setup message, and resources sit idle during silence. Packet switching is more efficient for bursty data.

---


## Clock-driven Resynchronization

### Q7. 169. Suppose a clock-driven scheme is used to generate initial sequence numbers with a 15-bit wide clock counter. The clock ticks every 100 milliseconds, and the maximum packet lifetime is 60 seconds. How frequently does resynchronization need to occur if the data consumes 240 sequence numbers per minute ?

         **(A)** 5361.3 sec
         **(B)** 6531.5 sec
         **(C)** 6153.3 sec
         **(D)** 5611.5 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## Computer Networks

### Q8. Network used to connect new regional supercomputing centers?

         **(A)** CSN
         **(B)** ARPANET
         **(C)** TCP/IP
         **(D)** NSFNET

**>> Correct Answer**: *(Refer official answer key)*

---


## Convolutional Codes

### Q9. 66 (GAT-DCIO). Consider the following statements regarding convolutional codes: <br> 1. Convolutional codes that are realized using feedback shift registers are called recursive convolutional codes (RCCs). <br> 2. In general systematic non-recursive convolutional codes cannot achieve the highest free distance possible with nonsystematic non-recursive convolutional codes of the same rate and constraint length. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 ✓: Recursive Convolutional Codes use feedback shift registers (as opposed to feedforward). Statement 2 ✓: Non-systematic non-recursive convolutional codes (NSC) generally achieve higher free distance d_free than systematic recursive or systematic non-recursive codes of the same rate and constraint length.

---

### Q10. 66. Consider the following statements regarding convolutional codes : 1. Convolutional codes that are realized using feedback shift registers are called recursive convolutional codes (RCCs). 2. In general systematic non-recursive convolutional codes cannot achieve the highest free distance possible with nonsystematic non-recursive convolutional codes of the same rate and constraint length. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 ✓: Recursive Convolutional Codes use feedback shift registers (as opposed to feedforward). Statement 2 ✓: Non-systematic non-recursive convolutional codes (NSC) generally achieve higher free distance d_free than systematic recursive or systematic non-recursive codes of the same rate and constraint length.

---


## Error Analysis (Bit Error)

### Q11. 11-Mbps 802.11b LAN transmitting 64-byte frames. Frames damaged on average?

         **(A)** 9 frames
         **(B)** 1 frame
         **(C)** 7 frames
         **(D)** 5 frames

**>> Correct Answer**: *(Refer official answer key)*

---


## Error Control Coding

### Q12. 43 (GAT-DCIO). Error detection and correction code provides ‘t’ error correction plus detection of ‘s’ additional errors if and only if which one of the following inequality is satisfied (if the code is having minimum distance ‘d_min’)?

         **(A)** t + s + 1 ? d_min
[CORRECT] **(B)** 2t + s + 1 ? d_min
         **(C)** t + s - 1 ? d_min
         **(D)** 2t + s - 1 ? d_min

**>> Correct Answer**: **(B) 2t + s + 1 ? d_min**

**Explanation**: For a code with minimum Hamming distance d_min, to correct t errors AND detect s additional errors (beyond t), we need: 2t + s + 1 ≤ d_min. For pure detection of t errors: t+1 ≤ d_min. For correction only: 2t+1 ≤ d_min.

---


## HTTP Methods

### Q13. 85. Consider the following statements regarding TRACE Standard HTTP/1.1 Method : 1. Return the resource specified by the Request-URI as the body of a response message. 2. Pass the body of this request message on as data to be processed by the resource specified by the Request-URI. 3. Return a copy of the complete HTTP request message, including start line, header fields, and body, received by the server. Used primarily for test purposes. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** 3 only
         **(D)** 1, 2 and 3

**>> Correct Answer**: **(C) 3 only**

**Explanation**: HTTP TRACE echoes back the received request to the client (for diagnostic/loopback testing), not GET (retrieve resource) or POST (process data). Statement 3 correctly describes TRACE. Statements 1 and 2 describe GET and POST respectively.

---


## HTTP Protocol

### Q14. 85 (Booklet 4). Consider the following statements regarding TRACE Standard HTTP/1.1 Method : <br> 3. Return a copy of the complete HTTP request message received by the server. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** 3 only
         **(D)** 1, 2 and 3

**>> Correct Answer**: **(C) 3 only**

**Explanation**: HTTP TRACE echoes back the received request to the client (for diagnostic/loopback testing), not GET (retrieve resource) or POST (process data). Statement 3 correctly describes TRACE. Statements 1 and 2 describe GET and POST respectively.

---


## HTTP Status Codes

### Q15. 48 (Booklet 4). Which one of the following HTTP status codes is used for errors, i.e., when access to the resource is not allowed for reasons other than invalid authentication ?

[CORRECT] **(A)** 403 (Forbidden)
         **(B)** 429 (Too Many Requests)
         **(C)** 500 (Internal Server Error)
         **(D)** 503 (Service Unavailable)

**>> Correct Answer**: **(A) 403 (Forbidden)**

**Explanation**: HTTP 403 Forbidden means the server understood the request but refuses to authorize it — not due to authentication failure (that's 401 Unauthorized) but due to permissions/ACL. 429 = too many requests; 500 = server error; 503 = service unavailable.

---


## HTTP TRACE Method

### Q16. 185. Consider the following statements regarding TRACE Standard HTTP/1.1 Method : <br> 1. Return the resource specified by the Request-URI as the body of a response message. <br> 2. Pass the body of this request message on as data to be processed by the resource specified by the Request-URI. <br> 3. Return a copy of the complete HTTP request message, including start line, header fields, and body, received by the server. Used primarily for test purposes. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** 3 only
         **(D)** 1, 2 and 3

**>> Correct Answer**: **(C) 3 only**

**Explanation**: HTTP TRACE echoes back the received request to the client (for diagnostic/loopback testing), not GET (retrieve resource) or POST (process data). Statement 3 correctly describes TRACE. Statements 1 and 2 describe GET and POST respectively.

---


## Hamming Code

### Q17. 45 (GAT-DCIO). Assume k parity bits p?, p?, ..., p? are added to the n-bit message to form an (n + k) bit code. The value of k must be chosen in such a way so as to be able to describe the location of any of the n + k possible error bit locations and also “no error” condition. On which one of the following conditions, k must satisfy the inequality ?

         **(A)** n - k + 1 ? 2?
         **(B)** n - k + 1 ? 2?
[CORRECT] **(C)** 2? ? n + k + 1
         **(D)** 2? ? n + k + 1

**>> Correct Answer**: **(C) 2? ? n + k + 1**

**Explanation**: Hamming code requires k parity bits such that 2^k can identify all n+k bit positions PLUS 'no error'. So 2^k ≥ n+k+1. This inequality ensures every error location (including no error) has a unique syndrome.

---

### Q18. 46 (GAT-DCIO). By using Hamming code, how many number of parity bits must be appended to the code to make it an error-correcting code ? (The parity bits p?, p?, ..., p? are placed in locations 1, 2, 4, ..., 2??¹)

         **(A)** 2
         **(B)** 3
         **(C)** 4
         **(D)** 5

**>> Correct Answer**: *(Refer official answer key)*

---

### Q19. 46. By using Hamming code, how many number of parity bits must be appended to the code to make it an error-correcting code ? (The parity bits p1, p2, ..., pk are placed in locations 1, 2, 4, ..., 2^(k-1))

         **(A)** 2
         **(B)** 3
         **(C)** 4
         **(D)** 5

**>> Correct Answer**: *(Refer official answer key)*

---


## IP Addressing

### Q20. 17 (GAT-DCIO). In a block of IP addresses, the IP address of one host is 25.34.12.56/16. What are the first address (network address) and the last address (limited broadcast address) in this block respectively ?

         **(A)** 25.34.0.0 and 25.34.255.255
         **(B)** 25.34.4.0 and 25.34.0.255
         **(C)** 25.34.0.4 and 25.34.255.0
         **(D)** 25.34.4.4 and 25.34.0.255

**>> Correct Answer**: *(Refer official answer key)*

---


## IPv4 Header

### Q21. 18 (GAT-DCIO). What is the protocol value set in the IPv4 header to indicate it is carrying an IPv6 packet ?

         **(A)** 4
         **(B)** 6
         **(C)** 17
[CORRECT] **(D)** 41

**>> Correct Answer**: **(D) 41**

**Explanation**: IPv4 protocol field 41 (0x29) is assigned to IPv6 encapsulation — this enables 6in4 tunneling where IPv6 packets are encapsulated inside IPv4 packets. Protocol 6 = TCP, 17 = UDP, 4 = IP-in-IP (IPv4 in IPv4).

---


## Line Codes

### Q22. 59. Consider the following statements regarding the line codes : 1. Unipolar return-to-zero (RZ) signaling is also called alternate mark inversion (AMI) signaling. 2. Disadvantage of unipolar return-to-zero (RZ) signaling is that it requires 3 dB more power than polar return-to-zero signaling for the same probability of symbol error. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
[CORRECT] **(D)** Neither 1 nor 2

**>> Correct Answer**: **(D) Neither 1 nor 2**

**Explanation**: Statement 1 is FALSE: Unipolar RZ is NOT the same as AMI (Alternate Mark Inversion). AMI is a bipolar encoding where successive 1s alternate between +V and -V. Statement 2 is FALSE: Unipolar NRZ requires 3dB more power than polar NRZ, not unipolar RZ vs polar RZ. Neither statement is correct.

---


## Line Coding

### Q23. 59 (GAT-DCIO). Consider the following statements regarding the line codes: <br> 1. Unipolar return-to-zero (RZ) signaling is also called alternate mark inversion (AMI) signaling. <br> 2. Disadvantage of unipolar return-to-zero (RZ) signaling is that it requires 3 dB more power than polar return-to-zero signaling for the same probability of symbol error. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
[CORRECT] **(D)** Neither 1 nor 2

**>> Correct Answer**: **(D) Neither 1 nor 2**

**Explanation**: Statement 1 is FALSE: Unipolar RZ is NOT the same as AMI (Alternate Mark Inversion). AMI is a bipolar encoding where successive 1s alternate between +V and -V. Statement 2 is FALSE: Unipolar NRZ requires 3dB more power than polar NRZ, not unipolar RZ vs polar RZ. Neither statement is correct.

---


## Microwave Components (Couplers)

### Q24. Consider statements regarding directional and hybrid couplers:<br>1. In ideal directional coupler, directivity and isolation are infinite.<br>2. Hybrid coupler is a directional coupler with coupling factor of 6 dB.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Microwave Components (Moreno)

### Q25. Consider statements regarding Moreno crossed-guide coupler:<br>1. Consists of two waveguides at right angles.<br>2. Apertures usually consist of crossed slots.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Modulation

### Q26. 57 (GAT-DCIO). Consider the following statements regarding modulations: <br> 1. Phase modulation is that form of angle modulation in which the angle is varied linearly with the message signal. <br> 2. Frequency modulation is that form of angle modulation in which the instantaneous frequency is varied linearly with the message signal. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 (Phase Modulation): PM varies the instantaneous phase linearly with m(t) → angle θ(t) = kp·m(t). Since angle=phase, this IS angle modulation. ✓ Statement 2 (Frequency Modulation): FM varies instantaneous frequency linearly with m(t) → f_i(t) = f_c + kf·m(t). ✓ Both correct.

---

### Q27. 58 (GAT-DCIO). Consider the following statements regarding VSB and SSB modulations: <br> 1. Vestigial sideband (VSB) modulation, in which almost all of one sideband and a vestige of other sideband are transmitted in a prescribed complementary fashion. <br> 2. Single sideband (SSB) and Vestigial sideband (VSB) modulations are example of linear modulation. Double sideband-suppressed carrier (DSB-SC) modulation is an example of non-linear modulation. <br> Which of the above statements is/are correct ?

[CORRECT] **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 (VSB): ✓ VSB transmits one full sideband plus a vestige of the other sideband. Statement 2 is FALSE: DSB-SC IS a linear modulation (it's a product of carrier and message — linear in message). The claim that DSB-SC is non-linear is incorrect.

---

### Q28. 57. Consider the following statements regarding modulations : 1. Phase modulation is that form of angle modulation in which the angle is varied linearly with the message signal. 2. Frequency modulation is that form of angle modulation in which the instantaneous frequency is varied linearly with the message signal. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 (Phase Modulation): PM varies the instantaneous phase linearly with m(t) → angle θ(t) = kp·m(t). Since angle=phase, this IS angle modulation. ✓ Statement 2 (Frequency Modulation): FM varies instantaneous frequency linearly with m(t) → f_i(t) = f_c + kf·m(t). ✓ Both correct.

---

### Q29. 58. Consider the following statements regarding VSB and SSB modulations : 1. Vestigial sideband (VSB) modulation, in which almost all of one sideband and a vestige of other sideband are transmitted in a prescribed complementary fashion. 2. Single sideband (SSB) and Vestigial sideband (VSB) modulations are example of linear modulation. Double sideband-suppressed carrier (DSB-SC) modulation is an example of non-linear modulation. Which of the above statements is/are correct ?

[CORRECT] **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 (VSB): ✓ VSB transmits one full sideband plus a vestige of the other sideband. Statement 2 is FALSE: DSB-SC IS a linear modulation (it's a product of carrier and message — linear in message). The claim that DSB-SC is non-linear is incorrect.

---


## Network History

### Q30. 84 (Booklet 4). Which one of the following networks is used to connect the new regional supercomputing centers ?

         **(A)** Computer Science Network
         **(B)** ARPANET
         **(C)** TCP/IP
[CORRECT] **(D)** NSFNET

**>> Correct Answer**: **(D) NSFNET**

**Explanation**: NSFNET (National Science Foundation Network) was created in 1985 to connect NSF supercomputing centers. It evolved into the Internet backbone. ARPANET was the predecessor; CSNet connected computer science departments.

---


## Network Reference Models

### Q31. 61 (Booklet 4). Which one of the following is a fundamental similarity between the OSI and TCP/IP reference models ?

         **(A)** Both models have identical transport protocols
         **(B)** Both models define protocols only for data transmission
[CORRECT] **(C)** Both models define a stack of independent layers that serve similar purposes
         **(D)** Both models are designed exclusively for network security

**>> Correct Answer**: **(C) Both models define a stack of independent layers that serve similar purposes**

**Explanation**: Both OSI and TCP/IP are layered models where each layer provides services to the layer above and uses services from the layer below. The layers are independent (can be changed without affecting others). Their specific protocols and number of layers differ significantly.

---


## Network Topology Inspection

### Q32. 63 (Booklet 4). Five routers are to be connected in a point-to-point subnet. If it takes 100 ms of computer time to generate and inspect each topology, how long will it take to inspect all of them ?

         **(A)** 101,857.6 sec
         **(B)** 104,857.6 sec
         **(C)** 120,857.6 sec
         **(D)** 100,857.6 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## Optical Networks

### Q33. 64 (Booklet 4). Consider a scenario where a user desires to send computer screen images (2560 x 1600 pixels, 24 bits, 60 fps). How many microns of wavelength are needed for this band at 1.30 microns ?

         **(A)** 2.5 × 10² microns
         **(B)** 4.5 × 10?? microns
         **(C)** 1.5 × 10?² microns
         **(D)** 3.3 × 10?? microns

**>> Correct Answer**: *(Refer official answer key)*

---

### Q34. Microns of wavelength for band at 1.30 microns for 2560x1600 images?

         **(A)** 2.5 x 10^2 microns
         **(B)** 4.5 x 10^-5 microns
         **(C)** 1.5 x 10^-2 microns
         **(D)** 3.3 x 10^-5 microns

**>> Correct Answer**: *(Refer official answer key)*

---


## PCM Systems

### Q35. 60 (GAT-DCIO). Consider the following statements regarding PCM systems: <br> 1. Quantization noise is signal dependent in the sense that it disappears when the message signal is switched off. <br> 2. The fidelity of information transmission by PCM in the presence of channel noise may be measured in terms of average probability of symbol error. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 ✓: Quantization noise is signal-dependent — it's generated by the quantization error in sampling; when message=0 (idle), quantization noise vanishes. Statement 2 ✓: PCM fidelity in noisy channels is measured by average probability of symbol error Pe.

---

### Q36. 60. Consider the following statements regarding PCM systems : 1. Quantization noise is signal dependent in the sense that it disappears when the message signal is switched off. 2. The fidelity of information transmission by PCM in the presence of channel noise may be measured in terms of average probability of symbol error. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1 ✓: Quantization noise is signal-dependent — it's generated by the quantization error in sampling; when message=0 (idle), quantization noise vanishes. Statement 2 ✓: PCM fidelity in noisy channels is measured by average probability of symbol error Pe.

---


## Parity Bits

### Q37. 45. Assume k parity bits p1, p2, ..., pk are added to the n-bit message to form an (n + k) bit code. The value of k must be chosen in such a way so as to be able to describe the location of any of the n + k possible error bit locations and also "no error" condition. On which one of the following conditions, k must satisfy the inequality ?

         **(A)** n - k + 1 ? 2^k
         **(B)** n - k + 1 ? 2^k
[CORRECT] **(C)** 2^k ? n + k + 1
         **(D)** 2^k ? n + k + 1

**>> Correct Answer**: **(C) 2^k ? n + k + 1**

**Explanation**: Hamming code requires k parity bits such that 2^k can identify all n+k bit positions PLUS 'no error'. So 2^k ≥ n+k+1. This inequality ensures every error location (including no error) has a unique syndrome.

---


## Propagation (Ground-wave)

### Q38. Consider statements regarding ground-wave propagation:<br>1. Dominant in MF band (0.3 MHz to 3 MHz).<br>2. In AM broadcasting, signals can be received up to 500 km.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Protocol Overhead (MTU)

### Q39. Size of minimum TCP MTU including TCP and IP overhead?

         **(A)** 236 bytes
         **(B)** 536 bytes
         **(C)** 576 bytes
         **(D)** 675 bytes

**>> Correct Answer**: *(Refer official answer key)*

---


## Pure ALOHA

### Q40. 66 (Booklet 4). Consider a group of N stations share a 56-kbps pure ALOHA channel. Each sends a 1000-bit frame every 100s. What is the maximum value of N ?

         **(A)** 130 stations
         **(B)** 1030 stations
         **(C)** 2010 stations
         **(D)** 1230 stations

**>> Correct Answer**: *(Refer official answer key)*

---


## Pure ALOHA Max Stations

### Q41. 166. Consider a group of N stations share a 56-kbps pure ALOHA channel. Each station sends a 1000-bit frame on average once every 100 seconds, regardless of whether the previous frame has been transmitted (i.e., the stations can buffer outgoing frames). What is the maximum value of N ?

         **(A)** 130 stations
         **(B)** 1030 stations
         **(C)** 2010 stations
         **(D)** 1230 stations

**>> Correct Answer**: *(Refer official answer key)*

---


## Radio Propagation

### Q42. Consider statements regarding radio wave propagation:<br>1. Refers to process by which signals travel from station to antenna.<br>2. Radio waves belong to electromagnetic spectrum, including visible light and X-rays.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Reference Models

### Q43. Fundamental similarity between OSI and TCP/IP reference models?

         **(A)** Identical transport protocols
         **(B)** Protocols only for data transmission
         **(C)** Stack of independent layers for similar purposes
         **(D)** Designed exclusively for security

**>> Correct Answer**: *(Refer official answer key)*

---


## Resonators (Coupling)

### Q44. Consider statements regarding coupling in resonator applications:<br>1. Loose coupling used in frequency meters to maintain high quality factor.<br>2. Critically coupled when matched to line at resonant frequency.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Resynchronization

### Q45. Clock-driven scheme resynchronization necessity for 240 sequence numbers per minute?

         **(A)** 5361.3 sec
         **(B)** 6531.5 sec
         **(C)** 6153.3 sec
         **(D)** 5611.5 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## Router Topology Inspection

### Q46. 163. Five routers are to be connected in a point-to-point subnet. Between each pair of routers, the designers may put a high-speed line, a medium-speed line, a low-speed line, or no line. If it takes 100 ms of computer time to generate and inspect each topology, how long will it take to inspect all of them ?

         **(A)** 101,857.6 sec
         **(B)** 104,857.6 sec
         **(C)** 120,857.6 sec
         **(D)** 100,857.6 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## Satellite Propagation Delay

### Q47. 62 (Booklet 4). A client-server system uses a satellite network, with the satellite at a height of 40,000 km. What is the best-case delay in response to a request ?

         **(A)** 533 msec
         **(B)** 233 msec
         **(C)** 733 msec
         **(D)** 1033 msec

**>> Correct Answer**: *(Refer official answer key)*

---


## Server Feature Exclusions

### Q48. 186. Which one of the following statements is/are NOT relevant to server feature ?

         **(A)** The server calls on TCP software and waits for connection requests to one or more ports
         **(B)** The virtual host software maps the Request-URI field of the HTTP request start line to a resource on the server
         **(C)** If the resource is a file, the host software determines the MIME type of the file (usually by a mapping from the file-name extension portion of the Request-URI), and creates an HTTP response that contains the file in the body of the response message
         **(D)** If the user has entered a URL in the Location bar and begins to type it again (within the next several days), the URL will be completed automatically by the browser

**>> Correct Answer**: *(Refer official answer key)*

---


## Signal Analysis (Data Rate)

### Q49. Max achievable data rate for 3-kHz channel with signal-to-noise ratio 20 dB?

         **(A)** 6 kbps
         **(B)** 16 kbps
         **(C)** 26 kbps
         **(D)** 36 kbps

**>> Correct Answer**: *(Refer official answer key)*

---


## Signal Processing

### Q50. 55 (GAT-DCIO). Consider the following statements regarding the power spectral density of a stationary process: <br> 1. The zero-frequency value of the power spectral density of a stationary process equals the total area under the graph of the power spectral density. <br> 2. The power spectral density of a real-valued random process is an even function of frequency. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
[CORRECT] **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(B) 2 only**

**Explanation**: Statement 1 is FALSE: The zero-frequency value of PSD equals the MEAN SQUARE value when DC term exists, not total area (total area = total power). Statement 2 is TRUE: PSD of a real-valued process is always an even (symmetric) function of frequency by the Wiener-Khinchin theorem.

---


## Subnet Analysis

### Q51. Router point-to-point subnet problem. Generation and inspection time?

         **(A)** 101,857.6 sec
         **(B)** 104,857.6 sec
         **(C)** 120,857.6 sec
         **(D)** 100,857.6 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## Subnetting

### Q52. 67 (Booklet 4). A network on the Internet has a subnet mask of 255.255.240.0. What is the maximum number of hosts it can handle ?

         **(A)** 4096
         **(B)** 4086
         **(C)** 4069
         **(D)** 4068

**>> Correct Answer**: *(Refer official answer key)*

---


## Subnetting (Masks)

### Q53. Max number of hosts for subnet mask 255.255.240.0?

         **(A)** 4096
         **(B)** 4086
         **(C)** 4069
         **(D)** 4068

**>> Correct Answer**: *(Refer official answer key)*

---


## Synchronization

### Q54. 65 (GAT-DCIO). Consider the following statements regarding symbol synchronization in digital communication systems: <br> 1. The demodulator output must be sampled periodically at the symbol rate, at sampling time instants t? = mT + ?, where T is the symbol interval and ? is a nominal time delay. <br> 2. Symbol synchronization is the process of extracting a sampling clock signal at the transmitter. <br> Which of the above statements is/are correct ?

[CORRECT] **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 ✓: Correct mathematical description — demodulator samples at t_m = mT + τ. Statement 2 is FALSE: Symbol synchronization extracts the sampling clock at the RECEIVER (not transmitter) to align demodulation with incoming symbol boundaries.

---

### Q55. 65. Consider the following statements regarding symbol synchronization in digital communication systems : 1. The demodulator output must be sampled periodically at the symbol rate, at sampling time instants tm = mT + tau, where T is the symbol interval and tau is a nominal time delay. 2. Symbol synchronization is the process of extracting a sampling clock signal at the transmitter. Which of the above statements is/are correct ?

[CORRECT] **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 ✓: Correct mathematical description — demodulator samples at t_m = mT + τ. Statement 2 is FALSE: Symbol synchronization extracts the sampling clock at the RECEIVER (not transmitter) to align demodulation with incoming symbol boundaries.

---


## TCP MTU

### Q56. 70 (Booklet 4). What is the total size of the minimum TCP MTU, including TCP and IP overhead but not including data link layer overhead ?

         **(A)** 236 bytes
         **(B)** 536 bytes
         **(C)** 576 bytes
         **(D)** 675 bytes

**>> Correct Answer**: *(Refer official answer key)*

---


## TCP Sequence Numbers

### Q57. 69 (Booklet 4). Suppose a clock-driven scheme is used to generate sequence numbers with a 15-bit wide clock. How frequently does resynchronization need to occur ?

         **(A)** 5361.3 sec
         **(B)** 6531.5 sec
         **(C)** 6153.3 sec
         **(D)** 5611.5 sec

**>> Correct Answer**: *(Refer official answer key)*

---


## TCP/IP vs OSI

### Q58. 7 (GAT-DCIO). Which one of the following layers is not available in the TCP/IP reference model compared to OSI reference model ?

         **(A)** Application, Network, and Data link
         **(B)** Network, Data link, and Presentation
[CORRECT] **(C)** Presentation, Physical, and Session
         **(D)** Transport, Network, and Data link

**>> Correct Answer**: **(C) Presentation, Physical, and Session**

**Explanation**: The TCP/IP model has 4 layers: Application, Transport, Internet, Network Access. OSI has 7. TCP/IP lacks separate Presentation (layer 6) and Session (layer 5) layers (merged into Application), and Physical is part of the Network Access layer rather than separate. The missing distinct layers are Presentation, Session, and Physical.

---


## Transmission Lines (Coupled)

### Q59. Consider statements regarding coupled transmission lines:<br>1. Usually consist of three or more conductors in close proximity.<br>2. TEM mode valid for micro-strip and slot-line but not coaxial/strip-line.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Transmission Lines (Stub Matching)

### Q60. Consider statements regarding stub matching:<br>1. Single-stub circuit uses short/open-circuited line connected in parallel/series.<br>2. Shunt stubs preferred for slot-line or coplanar implementations.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Virtual-Circuit Networks

### Q61. 16 (GAT-DCIO). A virtual-circuit network is normally implemented in which one of the following layers ?

         **(A)** Physical layer
         **(B)** Network layer
         **(C)** Application layer
         **(D)** Data link layer

**>> Correct Answer**: *(Refer official answer key)*

---


## Waveguides (Dielectric Resonator)

### Q62. Consider statements regarding TE01? mode in cylindrical dielectric resonator:<br>1. Lowest order TE mode is TE01, equal to TM01 mode of circular waveguide.<br>2. Resonant length is less than ?g/2.

         **(A)** 1 only
         **(B)** 2 only
         **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Wavelength Band Calculation

### Q63. 164. Consider a scenario where a user desires to send a sequence of computer screen images over an optical fiber. The screen resolution is 2560 x 1600 pixels, with each pixel being 24 bits. There are 60 screen images per second. How many microns of wavelength are needed for this band at 1.30 microns ?

         **(A)** 2.5 x 10^2 microns
         **(B)** 4.5 x 10^-5 microns
         **(C)** 1.5 x 10^-2 microns
         **(D)** 3.3 x 10^-5 microns

**>> Correct Answer**: *(Refer official answer key)*

---
