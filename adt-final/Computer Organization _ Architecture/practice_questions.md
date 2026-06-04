# Computer Organization & Architecture — Practice Questions

> 30 questions covering number systems, Boolean algebra, digital circuits, CPU, memory, and I/O.

---

## Section A: Number Systems & Data Representation

**Q1.** Convert the decimal number 105 to its 8-bit binary equivalent.

(A) 01101001
(B) 01101100
(C) 01100101
(D) 01110001

**>> Correct Answer: (A) 01101001**
**Explanation:** 105 = 64+32+8+1 = 2^6+2^5+2^3+2^0 → 01101001.

---

**Q2.** The 2's complement representation of -45 in 8 bits is:

(A) 11010011
(B) 11010010
(C) 10101011
(D) 11101011

**>> Correct Answer: (A) 11010011**
**Explanation:** +45 = 00101101. 1's complement = 11010010. Add 1 → 11010011. Verify: 11010011 = -128+64+16+2+1 = -45. ✓

---

**Q3.** Which number system is used internally by computers for all arithmetic and logic operations?

(A) Octal
(B) Hexadecimal
(C) Decimal
(D) Binary

**>> Correct Answer: (D) Binary**
**Explanation:** All digital circuits operate on binary (0 and 1 voltage levels). Hexadecimal and octal are used for human-readable representation of binary data, but actual operations are binary at the hardware level.

---

**Q4.** In IEEE 754 single-precision floating point, the number of bits allocated to the mantissa (significand) is:

(A) 8
(B) 16
(C) 23
(D) 24

**>> Correct Answer: (C) 23**
**Explanation:** IEEE 754 single-precision (32-bit): 1 sign bit + 8 exponent bits + 23 mantissa bits. The leading 1 of the mantissa is implicit (not stored), giving 24 bits of precision. Double-precision: 1+11+52 = 64 bits.

---

**Q5.** The operation "XOR" of two bits produces 1 when:

(A) Both bits are 1
(B) Both bits are 0
(C) The bits are different
(D) At least one bit is 1

**>> Correct Answer: (C) The bits are different**
**Explanation:** XOR (Exclusive OR): 0⊕0=0, 0⊕1=1, 1⊕0=1, 1⊕1=0. Produces 1 only when inputs differ. Used in parity checking, encryption, and binary addition (sum bit without carry).

---

## Section B: Boolean Algebra & Logic Gates

**Q6.** Which Boolean expression is equivalent to A⊕B (XOR)?

(A) AB + A'B'
(B) AB' + A'B
(C) (A+B)(A'+B')
(D) Both (B) and (C)

**>> Correct Answer: (D) Both (B) and (C)**
**Explanation:** A⊕B = AB'+A'B (sum of minterms where inputs differ). Also = (A+B)(A'+B') = (A+B)(AB)' — XOR can be expressed multiple ways. Both are correct and are tested in exams.

---

**Q7.** A NAND gate is called a "universal gate" because:

(A) It works at all voltage levels
(B) Any Boolean function can be implemented using only NAND gates
(C) It consumes the least power
(D) It has the highest fan-out

**>> Correct Answer: (B) Any Boolean function can be implemented using only NAND gates**
**Explanation:** NAND and NOR are universal gates. NOT = NAND(A,A); AND = NOT(NAND(A,B)); OR = NAND(NOT(A), NOT(B)). Since {NOT, AND, OR} is functionally complete, NAND alone is sufficient to build any circuit.

---

**Q8.** Simplify: A + A'B using Boolean algebra.

(A) A + B
(B) AB
(C) A'B
(D) A'+ B

**>> Correct Answer: (A) A + B**
**Explanation:** A + A'B = (A + A')(A + B) [by distributive law] = 1·(A+B) = A+B. This is a standard simplification. Alternatively: if A=1, result=1=A+B. If A=0, result=B=A+B. ✓

---

**Q9.** The minimum number of 2-input NAND gates required to implement a 2-input XOR gate is:

(A) 3
(B) 4
(C) 5
(D) 6

**>> Correct Answer: (B) 4**
**Explanation:** XOR using NAND: Let G1=NAND(A,B). G2=NAND(A,G1). G3=NAND(B,G1). G4=NAND(G2,G3). Output=G4=A⊕B. Requires exactly 4 NAND gates.

---

**Q10.** A Karnaugh map for a 4-variable function has:

(A) 8 cells
(B) 16 cells
(C) 32 cells
(D) 64 cells

**>> Correct Answer: (B) 16 cells**
**Explanation:** A K-map for n variables has 2^n cells. For 4 variables (A,B,C,D): 2^4 = 16 cells arranged in a 4×4 grid. Adjacent cells differ by exactly one variable (Gray code ordering).

---

## Section C: Combinational Circuits

**Q11.** A full adder produces sum and carry outputs. The carry-out (Cout) of a full adder with inputs A, B, and Cin is:

(A) A⊕B⊕Cin
(B) AB + ACin + BCin
(C) A+B+Cin
(D) (A⊕B)·Cin

**>> Correct Answer: (B) AB + ACin + BCin**
**Explanation:** Full adder: Sum = A⊕B⊕Cin; Cout = AB + Cin(A⊕B) = AB + ACin + BCin. This is the majority function — carry is generated when 2 or more of 3 inputs are 1.

---

**Q12.** A multiplexer (MUX) is also known as:

(A) Data distributor
(B) Data selector
(C) Priority encoder
(D) Parity generator

**>> Correct Answer: (B) Data selector**
**Explanation:** A multiplexer selects one of N data inputs and routes it to the output based on the select lines. A 2^n-to-1 MUX needs n select lines. Conversely, a demultiplexer (DEMUX) is the data distributor.

---

**Q13.** How many select lines does a 16-to-1 multiplexer require?

(A) 2
(B) 4
(C) 8
(D) 16

**>> Correct Answer: (B) 4**
**Explanation:** A 2^n-to-1 MUX needs n select lines. For 16-to-1: 16 = 2^4 → 4 select lines are needed to address all 16 inputs.

---

**Q14.** A decoder with n input lines has how many output lines?

(A) n
(B) 2n
(C) 2^n
(D) n²

**>> Correct Answer: (C) 2^n**
**Explanation:** A decoder activates exactly one of its 2^n output lines corresponding to the n-bit binary input. A 3-to-8 decoder has 3 inputs and 8 outputs. It implements all minterms of n variables.

---

## Section D: Sequential Circuits

**Q15.** A D flip-flop stores the value at input D when:

(A) The clock is at logic HIGH
(B) The clock makes a rising edge transition
(C) The clear input is activated
(D) The preset input is activated

**>> Correct Answer: (B) Clock rising edge transition**
**Explanation:** An edge-triggered D flip-flop captures (latches) the value at D only at the clock's rising (positive) edge. The output Q holds this value until the next rising edge. This makes it the standard memory element in synchronous digital systems.

---

**Q16.** A 4-bit binary ripple counter can count from:

(A) 0 to 8
(B) 0 to 15
(C) 0 to 16
(D) 0 to 31

**>> Correct Answer: (B) 0 to 15**
**Explanation:** An n-bit counter counts 2^n states: 0 to 2^n-1. 4-bit: 0 to 2^4-1 = 0 to 15. After 15 it wraps to 0. It divides the clock frequency by 16.

---

**Q17.** What is the modulus of a 5-stage Johnson counter?

(A) 5
(B) 8
(C) 10
(D) 16

**>> Correct Answer: (C) 10**
**Explanation:** Johnson counter (twisted ring) modulus = 2n where n = number of stages. For 5 stages: modulus = 2×5 = 10. Compare: a 5-stage ring counter has modulus = 5.

---

## Section E: CPU Architecture & Instruction Set

**Q18.** In a pipelined processor with 5 stages, executing 100 instructions takes approximately:

(A) 500 clock cycles
(B) 104 clock cycles
(C) 100 clock cycles
(D) 50 clock cycles

**>> Correct Answer: (B) 104 clock cycles**
**Explanation:** First instruction takes 5 cycles. Each subsequent instruction completes in 1 cycle (pipeline full). Total = 5 + (100-1)×1 = 5 + 99 = 104 cycles. Without pipeline: 100×5=500 cycles. Speedup ≈ 5×.

---

**Q19.** A data hazard in pipelining occurs when:

(A) Two instructions access the same memory address
(B) An instruction depends on the result of a previous instruction not yet completed
(C) A branch instruction changes the program counter
(D) The cache and main memory contain different values

**>> Correct Answer: (B) Instruction depends on result of incomplete previous instruction**
**Explanation:** RAW (Read After Write) is the most common data hazard — instruction i reads a register that instruction i-1 hasn't written yet. Solutions: forwarding/bypassing, pipeline stalls (NOPs), and out-of-order execution.

---

**Q20.** In RISC architecture, which of the following is a key characteristic?

(A) Complex instruction set with variable length instructions
(B) Large number of addressing modes
(C) Load/store architecture — only load and store access memory
(D) Instructions execute in multiple clock cycles

**>> Correct Answer: (C) Load/store architecture**
**Explanation:** RISC principles: fixed-length instructions, few addressing modes, operations only on registers (load/store for memory access), single-cycle execution. Examples: ARM, MIPS, RISC-V. CISC (x86) has complex variable-length instructions.

---

## Section F: Memory Systems

**Q21.** Which level of the memory hierarchy has the fastest access time but smallest capacity?

(A) Main memory (RAM)
(B) Cache memory (L1)
(C) CPU registers
(D) Secondary storage (SSD)

**>> Correct Answer: (C) CPU registers**
**Explanation:** Memory hierarchy (fastest to slowest): Registers → L1 Cache → L2 Cache → L3 Cache → RAM → SSD/HDD → Optical/Tape. Registers (tens of bytes) are on-chip, sub-nanosecond access. RAM takes 50-100ns; SSD milliseconds.

---

**Q22.** The principle exploited by cache memory is:

(A) Pipelining
(B) Locality of reference
(C) Virtual memory
(D) DMA transfer

**>> Correct Answer: (B) Locality of reference**
**Explanation:** Two types: Temporal locality (recently used data will be used again soon) and Spatial locality (data near recently accessed data will be accessed soon). Caches exploit both — keeping recently and nearby accessed data in fast memory.

---

**Q23.** In direct-mapped cache, what is the problem that does not exist in fully-associative cache?

(A) Cold miss
(B) Conflict miss
(C) Capacity miss
(D) Write miss

**>> Correct Answer: (B) Conflict miss**
**Explanation:** In direct-mapped cache, each memory block maps to exactly one cache line. Multiple popular blocks mapping to the same line cause conflict misses (thrashing). Fully-associative cache allows a block to go anywhere — eliminating conflict misses.

---

**Q24.** Virtual memory allows programs to use more memory than physically available by:

(A) Compressing data in RAM
(B) Using hard disk/SSD as an extension of RAM (paging/swapping)
(C) Sharing RAM between multiple CPU cores
(D) Allocating dynamic memory on the heap

**>> Correct Answer: (B) Using disk as extension of RAM**
**Explanation:** Virtual memory maps each process's virtual address space to physical frames. Pages not in RAM are stored on disk (swap space). On access, a page fault occurs and the OS loads the required page (possibly evicting another).

---

## Section G: I/O Organisation & RAID

**Q25.** DMA (Direct Memory Access) improves system performance by:

(A) Increasing CPU clock speed
(B) Allowing I/O transfers without continuous CPU involvement
(C) Compressing data before storing to disk
(D) Increasing the size of the data bus

**>> Correct Answer: (B) I/O transfers without continuous CPU involvement**
**Explanation:** Without DMA, the CPU must handle every byte transferred (programmed I/O). DMA controller takes over the bus, transfers entire blocks between I/O device and memory, and interrupts the CPU only when the transfer is complete — freeing CPU for other tasks.

---

**Q26.** RAID 5 distributes parity across all disks. What is the minimum number of disks required for RAID 5?

(A) 2
(B) 3
(C) 4
(D) 5

**>> Correct Answer: (B) 3**
**Explanation:** RAID 5 requires at minimum 3 disks: data is striped across all disks, and parity (XOR of corresponding data blocks) is distributed across all disks (rotating parity). It can tolerate failure of exactly 1 disk.

---

**Q27.** The bus that carries memory addresses from the CPU to RAM is called the:

(A) Data bus
(B) Control bus
(C) Address bus
(D) System bus

**>> Correct Answer: (C) Address bus**
**Explanation:** A system bus has three components: Address bus (CPU → memory/I/O, unidirectional, carries address), Data bus (bidirectional, carries data), Control bus (read/write signals, interrupts, DMA). A 32-bit address bus can address 2^32 = 4 GB.

---

**Q28.** Amdahl's Law for speedup with parallelism states that if fraction f of a program is parallelizable, the maximum speedup is:

(A) n × f (where n = processors)
(B) 1 / (1 - f)
(C) n / (1 - f + f/n)
(D) f × n²

**>> Correct Answer: (B) 1 / (1 - f) [theoretical maximum with infinite processors]**
**Explanation:** Amdahl's Law: Speedup = 1 / [(1-f) + f/n]. As n→∞, Speedup → 1/(1-f). If 90% is parallelizable (f=0.9), max speedup = 1/0.1 = 10×, regardless of processors. The serial fraction (1-f) is the bottleneck.

---

**Q29.** Which addressing mode uses the instruction's operand field as the effective memory address?

(A) Immediate addressing
(B) Register addressing
(C) Direct addressing
(D) Indirect addressing

**>> Correct Answer: (C) Direct addressing**
**Explanation:** Direct (Absolute) addressing: EA = address field of instruction. The operand field contains the actual memory address. Immediate: operand IS the data. Register: operand is in a register. Indirect: operand field contains address of address.

---

**Q30.** In the context of cache memory, "write-back" policy means:

(A) Data is written to both cache and RAM simultaneously
(B) Data is written to cache only; RAM is updated when the cache line is evicted
(C) Data is always written to RAM first, then cache
(D) Writes bypass the cache entirely

**>> Correct Answer: (B) Cache only; RAM updated on eviction**
**Explanation:** Write-back (copy-back): writes go to cache only (fast). RAM is updated only when the dirty cache line is replaced. Pros: fewer slow writes to RAM. Cons: complexity, data inconsistency risk. Write-through writes to both simultaneously — simpler but slower.

---

## Quick Reference Table

| Topic | Key Point |
|---|---|
| 2's complement -n | Flip all bits of +n, add 1 |
| Full adder Cout | AB + ACin + BCin |
| n-stage Johnson counter | Modulus = 2n |
| n-stage ring counter | Modulus = n |
| Pipeline: N instructions, k stages | k + (N-1) cycles |
| RAID 0 | Striping only, no redundancy |
| RAID 1 | Mirroring, 1-disk fault tolerance |
| RAID 5 | Striping + distributed parity, min 3 disks |
| 2^k >= n+k+1 | Hamming parity bits condition |
| Amdahl's max speedup | 1/(1-f) |
