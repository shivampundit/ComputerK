# Computer Organization & Architecture — Questions & Answers

> **Total questions**: 11

---


## Boolean Algebra

### Q1. 47 (GAT-DCIO). Simplify the following expression using Boolean Theorems: (B + BC)(B + B(\bar{C}))(B + D)

[CORRECT] **(A)** B
         **(B)** B + C
         **(C)** B(C + D)
         **(D)** BC

**>> Correct Answer**: **(A) B**

**Explanation**: (B+BC)(B+B'C)(B+D). Step 1: B+BC = B(1+C) = B. Step 2: B+B'C = B+C (absorption). Step 3: (B)(B+C)(B+D) = B(B+C) = B. Final: B. All other terms absorb.

---


## Boolean Theorems

### Q2. 47. Simplify the following expression using Boolean Theorems : (B + BC)(B + B-bar C)(B + D)

[CORRECT] **(A)** B
         **(B)** B + C
         **(C)** B(C + D)
         **(D)** BC

**>> Correct Answer**: **(A) B**

**Explanation**: (B+BC)(B+B'C)(B+D). Step 1: B+BC = B(1+C) = B. Step 2: B+B'C = B+C (absorption). Step 3: (B)(B+C)(B+D) = B(B+C) = B. Final: B. All other terms absorb.

---


## Counters

### Q3. 44. Consider the following statements regarding counters : 1. An n-stage Johnson counter will produce a modulus of 2 x n, where n is the number of stages in the counter. 2. Ring counter is referred to as a divided-by-N-counter or an N : 1 scalar. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1: Johnson counter (twisted-ring counter) has modulus = 2n where n = number of flip-flops. ✓ Statement 2: Ring counter circulates a single 1 (or 0) through n stages; it divides the clock by N hence called N:1 scalar. ✓ Both statements are correct.

---


## Digital Counters

### Q4. 44 (GAT-DCIO). Consider the following statements regarding counters: <br> 1. An n-stage Johnson counter will produce a modulus of 2 × n, where n is the number of stages in the counter. <br> 2. Ring counter is referred to as a divided-by-N-counter or an N : 1 scalar. <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1: Johnson counter (twisted-ring counter) has modulus = 2n where n = number of flip-flops. ✓ Statement 2: Ring counter circulates a single 1 (or 0) through n stages; it divides the clock by N hence called N:1 scalar. ✓ Both statements are correct.

---


## Hardware Components (Counters)

### Q5. Consider the following statements regarding counters:<br>1. An n-stage Johnson counter will produce a modulus of 2 x n, where n is the number of stages.<br>2. Ring counter is referred to as a divided-by-N-counter or an N:1 scalar.<br>Which are correct?

         **(A)** 1 only
         **(B)** 2 only
[CORRECT] **(C)** Both 1 and 2
         **(D)** Neither 1 nor 2

**>> Correct Answer**: **(C) Both 1 and 2**

**Explanation**: Statement 1: Johnson counter (twisted-ring counter) has modulus = 2n where n = number of flip-flops. ✓ Statement 2: Ring counter circulates a single 1 (or 0) through n stages; it divides the clock by N hence called N:1 scalar. ✓ Both statements are correct.

---


## Hardware Error Detection (Distance)

### Q6. Error detection and correction code provides 't' error correction plus detection of 's' additional errors if and only if which one of the following inequality is satisfied (if code is having minimum distance 'dmin')?

         **(A)** t + s + 1 <= dmin
[CORRECT] **(B)** 2t + s + 1 <= dmin
         **(C)** t + s - 1 <= dmin
         **(D)** 2t + s - 1 <= dmin

**>> Correct Answer**: **(B) 2t + s + 1 <= dmin**

**Explanation**: For a code with minimum Hamming distance d_min, to correct t errors AND detect s additional errors (beyond t), we need: 2t + s + 1 ≤ d_min. For pure detection of t errors: t+1 ≤ d_min. For correction only: 2t+1 ≤ d_min.

---


## Hardware Error Detection (Hamming)

### Q7. By using Hamming code, how many number of parity bits must be appended to the code to make it an error-correcting code? (The parity bits are placed in locations 1, 2, 4, ..., 2^(k-1))

         **(A)** 2
         **(B)** 3
         **(C)** 4
         **(D)** 5

**>> Correct Answer**: *(Refer official answer key)*

---


## Hardware Error Detection (Parity)

### Q8. Assume k parity bits p1, p2, ..., pk are added to n-bit message to form (n+k) bit code. The value of k must satisfy the inequality:

         **(A)** n-k+1 >= 2^k
         **(B)** n-k+1 <= 2^k
[CORRECT] **(C)** 2^k >= n+k+1
         **(D)** 2^k <= n+k+1

**>> Correct Answer**: **(C) 2^k >= n+k+1**

**Explanation**: Hamming code requires k parity bits such that 2^k can identify all n+k bit positions PLUS 'no error'. So 2^k ≥ n+k+1. This inequality ensures every error location (including no error) has a unique syndrome.

---


## K-Maps

### Q9. 48 (GAT-DCIO). Simplify the following expression using Karnaugh map: f(A, B, C, D) = ?m(0, 1, 4, 5, 9, 11, 14, 15) + d(2, 10, 13) is

         **(A)** (\bar{A})(\bar{C}) + (\bar{C})(\bar{D}) + AC
         **(B)** (\bar{A})(\bar{C}) + (\bar{C})(\bar{D}) + (\bar{B})C(D + AC)
         **(C)** (\bar{A})(\bar{C}) + (\bar{C})(\bar{D}) + AD + AC
         **(D)** (\bar{C})(\bar{D}) + AD + AC

**>> Correct Answer**: *(Refer official answer key)*

---


## Karnaugh Map

### Q10. 48. Simplify the following expression using Karnaugh map : f(A, B, C, D) = Sum_m(0, 1, 4, 5, 9, 11, 14, 15) + d(2, 10, 13) is

         **(A)** A-bar C-bar + C-bar D-bar + AC
         **(B)** AC-bar + CD-bar + BC-bar(D + AC-bar)
         **(C)** AC-bar + CD-bar + AD + AC
         **(D)** CD-bar + AD + AC

**>> Correct Answer**: *(Refer official answer key)*

---


## Storage Systems (RAID)

### Q11. Which one of the following techniques is used to avoid the high rate of data loss in structuring RAID?

[CORRECT] **(A)** Mirroring
         **(B)** Boot strapping
         **(C)** Mapping data
         **(D)** Burping data

**>> Correct Answer**: **(A) Mirroring**

**Explanation**: RAID uses disk mirroring (RAID-1) to duplicate data across drives, eliminating single points of failure. Bootstrapping is OS startup, mapping data is addressing, and burping is not a real technique.

---
