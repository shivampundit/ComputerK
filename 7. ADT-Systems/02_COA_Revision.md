# [Back to Index](README.md)

# 🖥️ COMPUTER ORGANIZATION & ARCHITECTURE — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Digital Logic Fundamentals
2. Number Systems & Codes
3. CPU Organization & Registers
4. Instruction Set Architecture (ISA)
5. Memory Hierarchy
6. Pipelining
7. I/O Organization
8. RISC vs CISC
9. Parallel Architecture

---

# ⚡ MODULE 1: DIGITAL LOGIC FUNDAMENTALS

## 1.1 Logic Gates

| Gate | Symbol | Boolean | Truth |
|------|--------|---------|-------|
| AND | · | A·B | 1 only if both = 1 |
| OR | + | A+B | 1 if any = 1 |
| NOT | ¬ / ' | A' | Inverts |
| NAND | ↑ | (A·B)' | Universal gate |
| NOR | ↓ | (A+B)' | Universal gate |
| XOR | ⊕ | A⊕B | 1 if inputs differ |
| XNOR | ⊙ | (A⊕B)' | 1 if inputs same |

- **Universal Gates:** NAND and NOR — any logic can be built from these alone.

## 1.2 Boolean Algebra Laws

| Law | AND form | OR form |
|-----|----------|---------|
| Identity | A·1 = A | A+0 = A |
| Null | A·0 = 0 | A+1 = 1 |
| Idempotent | A·A = A | A+A = A |
| Complement | A·A' = 0 | A+A' = 1 |
| De Morgan's | (A·B)' = A'+B' | (A+B)' = A'·B' |
| Absorption | A·(A+B) = A | A+(A·B) = A |

## 1.3 Combinational Circuits

| Circuit | Function |
|---------|----------|
| **Half Adder** | Adds 2 bits; outputs Sum (XOR) and Carry (AND) |
| **Full Adder** | Adds 3 bits (A, B, Cin); outputs Sum and Cout |
| **Multiplexer (MUX)** | Selects 1 of N inputs using select lines |
| **Demultiplexer (DEMUX)** | Routes 1 input to 1 of N outputs |
| **Encoder** | n inputs → log₂n output bits |
| **Decoder** | n inputs → 2ⁿ outputs |
| **Comparator** | Compares two binary numbers |

## 1.4 Sequential Circuits (Flip-Flops)

| Flip-Flop | Characteristic | Application |
|-----------|---------------|-------------|
| **SR FF** | Set-Reset; Q = S (set), Q = 0 (reset), invalid if S=R=1 | Basic memory |
| **D FF** | Data FF; Q follows D on clock edge | Registers, shift registers |
| **JK FF** | Like SR but J=K=1 toggles; no invalid state | Counters |
| **T FF** | Toggle FF; Q flips when T=1 | Counters |

---

### MCQs — Section 1

## Q1. NAND gate is called a universal gate because:
A. It is the fastest gate  
B. Any Boolean function can be implemented using only NAND gates  
C. It requires minimum transistors  
D. It has the highest noise immunity

> **Correct Option: B**
> **Explanation:** Any logic circuit (AND, OR, NOT, XOR, etc.) can be constructed using only NAND gates.

## Q2. De Morgan's theorem states that (A+B)' equals:
A. A'+B'  
B. A'·B'  
C. A·B  
D. A'+B

> **Correct Option: B**
> **Explanation:** (A+B)' = A'·B' — complement of OR is AND of complements.

---

# 🔢 MODULE 2: NUMBER SYSTEMS & CODES

## 2.1 Number System Conversions

| System | Base | Digits |
|--------|------|--------|
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

**Decimal → Binary:** Repeated division by 2, read remainders bottom-up.  
**Binary → Hexadecimal:** Group 4 bits from right.  
**Binary → Octal:** Group 3 bits from right.

## 2.2 Complements (Critical for Exam)

| Representation | Positive | Negative of N | Range (n bits) |
|----------------|----------|---------------|----------------|
| **Sign-Magnitude** | MSB=0, rest = magnitude | MSB=1, rest = magnitude | −(2ⁿ⁻¹−1) to +(2ⁿ⁻¹−1) |
| **1's Complement** | Normal binary | Invert all bits | −(2ⁿ⁻¹−1) to +(2ⁿ⁻¹−1) |
| **2's Complement** | Normal binary | Invert all + add 1 | −2ⁿ⁻¹ to +(2ⁿ⁻¹−1) |

- **2's Complement** is universally used in modern computers.
- For 8-bit: Range = −128 to +127.

## 2.3 Codes

| Code | Description | Key Feature |
|------|-------------|-------------|
| **BCD (8421)** | 4-bit binary for each decimal digit | Easy decimal display |
| **Gray Code** | Only 1 bit changes between consecutive values | Reduces errors in mechanical encoders |
| **ASCII** | 7-bit (128 chars), 8-bit extended | Text encoding |
| **Unicode (UTF-8)** | Variable-width (1–4 bytes) | International text |
| **Excess-3** | BCD + 3 | Self-complementing |

## 2.4 IEEE 754 Floating Point
- **Single Precision (32-bit):** 1 sign + 8 exponent + 23 mantissa bits.
- **Double Precision (64-bit):** 1 sign + 11 exponent + 52 mantissa bits.
- **Bias:** Single = 127, Double = 1023.
- **Value = (−1)^S × 1.Mantissa × 2^(Exponent−Bias)**

---

### MCQs — Section 2

## Q3. 2's complement of 00110100 is:
A. 11001011  
B. 11001100  
C. 11001101  
D. 10110100

> **Correct Option: B**
> **Explanation:** 1's complement = 11001011; add 1 → 11001100.

## Q4. Gray code differs from binary code in that:
A. It is faster to process  
B. Only one bit changes between consecutive values  
C. It supports negative numbers  
D. It is base 8

> **Correct Option: B**
> **Explanation:** Gray code minimizes switching errors; only 1 bit changes at a time (useful in encoders, ADC).

---

# 🧠 MODULE 3: CPU ORGANIZATION & REGISTERS

## 3.1 CPU Components
```
┌─────────────────────────────────────────┐
│                    CPU                  │
│  ┌──────────┐   ┌──────────────────┐    │
│  │   ALU    │   │  Control Unit    │    │
│  │(Arithmetic│   │ (CU — decodes   │    │
│  │ & Logic) │   │  instructions)   │    │
│  └──────────┘   └──────────────────┘    │
│  ┌──────────────────────────────────┐   │
│  │         Register File            │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
        ↕ Data Bus   ↕ Address Bus
              Memory (RAM)
```

## 3.2 Important Registers

| Register | Name | Function |
|----------|------|----------|
| **PC** | Program Counter | Address of next instruction |
| **IR** | Instruction Register | Currently executing instruction |
| **MAR** | Memory Address Register | Address to read/write in memory |
| **MDR/MBR** | Memory Data Register | Data read from / to write to memory |
| **ACC** | Accumulator | Stores ALU results |
| **SP** | Stack Pointer | Points to top of stack |
| **PSW/FLAGS** | Program Status Word | Status flags (Z, N, C, V) |
| **IX** | Index Register | Base address for indexed addressing |

## 3.3 Instruction Cycle (Fetch-Decode-Execute)
1. **Fetch:** PC → MAR; Memory[MAR] → MDR → IR; PC++
2. **Decode:** CU decodes opcode in IR
3. **Fetch Operands:** Based on addressing mode
4. **Execute:** ALU performs operation
5. **Write Back:** Store result to register/memory

## 3.4 Addressing Modes

| Mode | Description | Effective Address | Example |
|------|-------------|-------------------|---------|
| **Immediate** | Operand IS the data | Data itself | MOV R1, #5 |
| **Direct** | Operand is memory address | Addr field | MOV R1, 2000 |
| **Indirect** | Operand is address of address | Memory[Addr] | MOV R1, @2000 |
| **Register** | Operand is in a register | Register value | MOV R1, R2 |
| **Register Indirect** | Register holds memory address | Memory[Reg] | MOV R1, (R2) |
| **Indexed** | EA = Base + Index | Base + Index Reg | MOV R1, 100(R2) |
| **Relative** | EA = PC + offset | PC + offset | Branch +5 |
| **Auto-increment** | EA = Reg; Reg++ | Current Reg, then increment | |

---

### MCQs — Section 3

## Q5. The Program Counter (PC) contains:
A. The currently executing instruction  
B. The address of the next instruction to fetch  
C. The result of the last ALU operation  
D. The stack memory address

> **Correct Option: B**
> **Explanation:** PC always points to the next instruction. After fetch, PC is incremented.

## Q6. In indexed addressing mode, the effective address is:
A. Value stored in the register  
B. Base address + contents of index register  
C. Address stored in memory at given location  
D. Instruction address + offset

> **Correct Option: B**
> **Explanation:** EA = Base + Index Register content — used for array access.

---

# 💾 MODULE 4: MEMORY HIERARCHY

## 4.1 Memory Hierarchy (Fast → Slow, Small → Large)
```
     ┌──────────┐  ← Registers (few bytes, <1ns)
     │ L1 Cache │  ← (KB range, ~1–4ns)
     │ L2 Cache │  ← (MB range, ~4–12ns)
     │ L3 Cache │  ← (MB range, ~30–40ns)
     │   RAM    │  ← Main Memory (GB range, ~60–100ns)
     │   SSD    │  ← Secondary (TB range, ~0.1ms)
     │   HDD    │  ← (TB range, ~5–10ms)
     └──────────┘
```

## 4.2 Cache Memory

- **Principle of Locality:**
  - **Temporal Locality:** Recently used items likely to be reused soon.
  - **Spatial Locality:** Items near recently used items likely to be accessed.

- **Cache Mapping Techniques:**

| Mapping | Description | Pros | Cons |
|---------|-------------|------|------|
| **Direct Mapping** | Each block → exactly one cache line | Simple, fast | Conflict misses |
| **Fully Associative** | Block → any cache line | Least conflict | Complex, slow lookup |
| **Set Associative** | Block → one of k lines in a set | Balance | Moderate complexity |

- **Replacement Policies:** LRU (Least Recently Used), FIFO, LFU, Random.
- **Write Policies:** Write-Through (update both cache & memory) vs Write-Back (update memory only on eviction).

## 4.3 Virtual Memory
- **Purpose:** Run programs larger than physical RAM; process isolation.
- **Paging:** Fixed-size pages (process) ↔ frames (physical memory).
- **Segmentation:** Variable-size logical segments.
- **TLB (Translation Lookaside Buffer):** Hardware cache for page table entries.
- **Page Fault:** Requested page not in RAM; OS loads from disk.
- **Thrashing:** Excessive paging; OS spends more time swapping than executing.

## 4.4 RAM Types

| Type | Full Name | Key Feature |
|------|-----------|-------------|
| **SRAM** | Static RAM | Flip-flops; fast; expensive; used in cache |
| **DRAM** | Dynamic RAM | Capacitors; needs refresh; cheap; used in main memory |
| **SDRAM** | Synchronous DRAM | Synchronized with CPU clock |
| **DDR SDRAM** | Double Data Rate | Transfers on both clock edges |
| **ROM** | Read Only Memory | Non-volatile; BIOS/firmware |
| **EPROM** | Erasable Programmable ROM | UV light erasable |
| **EEPROM/Flash** | Electrically Erasable ROM | Block-wise erasable |

---

### MCQs — Section 4

## Q7. TLB (Translation Lookaside Buffer) is used to:
A. Translate logical addresses to virtual addresses  
B. Cache recently used page table entries  
C. Store operating system instructions  
D. Buffer disk I/O requests

> **Correct Option: B**
> **Explanation:** TLB is a small, fast cache that stores recently used virtual-to-physical page table mappings.

## Q8. Which cache replacement policy replaces the page that has not been used for the longest time?
A. FIFO  
B. LFU  
C. LRU  
D. Random

> **Correct Option: C**
> **Explanation:** LRU (Least Recently Used) replaces the item accessed furthest back in time.

---

# ⚙️ MODULE 5: PIPELINING

## 5.1 Concept
- **Pipeline:** Overlapping execution of multiple instructions.
- **Stages (Classic 5-stage RISC):** IF → ID → EX → MEM → WB
  - IF = Instruction Fetch
  - ID = Instruction Decode / Register Read
  - EX = Execute / ALU
  - MEM = Memory Access
  - WB = Write Back

## 5.2 Speedup
- **Ideal Speedup** = Number of stages (k) for a single instruction.
- **With n instructions:** Time = (k + n − 1) clock cycles (pipelined) vs n×k (non-pipelined).

## 5.3 Hazards (Pipeline Problems)

| Hazard | Cause | Solution |
|--------|-------|----------|
| **Structural** | Two instructions need same hardware unit | Stall (bubble) or duplicate hardware |
| **Data (RAW)** | Instruction needs result of previous instruction | Forwarding/Bypassing; Stalls |
| **Data (WAR)** | Write After Read — anti-dependency | Re-ordering, register renaming |
| **Data (WAW)** | Write After Write — output dependency | Register renaming |
| **Control (Branch)** | Next instruction unknown until branch resolved | Branch prediction; flushing; delayed branching |

- **RAW (Read After Write)** = most common hazard = "true dependency".
- **Branch Prediction:** Static (predict not taken) or Dynamic (BTB — Branch Target Buffer).

---

### MCQs — Section 5

## Q9. In a 5-stage pipeline, executing 100 instructions takes (assuming no hazards):
A. 500 cycles  
B. 104 cycles  
C. 100 cycles  
D. 495 cycles

> **Correct Option: B**
> **Explanation:** Pipeline time = (k + n − 1) = (5 + 100 − 1) = 104 cycles.

## Q10. Data forwarding (bypassing) in a pipeline resolves:
A. Structural hazards  
B. Control hazards  
C. RAW data hazards  
D. All hazards

> **Correct Option: C**
> **Explanation:** Forwarding routes ALU output directly to the next instruction without waiting for write-back.

---

# 🔌 MODULE 6: I/O ORGANIZATION

## 6.1 I/O Techniques

| Technique | CPU Involvement | Key Feature |
|-----------|-----------------|-------------|
| **Programmed I/O (Polling)** | Continuous | CPU polls device in loop; wastes CPU |
| **Interrupt-Driven I/O** | On interrupt | Device interrupts CPU when ready; better |
| **DMA (Direct Memory Access)** | Minimal | DMA controller transfers data directly to memory; CPU free |
| **Channel I/O** | Minimal | Separate I/O processor (IOP) manages transfers |

- **Interrupt:** Signal from device to CPU; CPU saves state, runs ISR (Interrupt Service Routine), resumes.
- **Vectored Interrupt:** Interrupt number indicates ISR address.
- **Interrupt Priority:** Higher priority interrupts preempt lower priority ones.

## 6.2 Buses
- **System Bus = Data Bus + Address Bus + Control Bus**

| Bus | Width | Purpose |
|-----|-------|---------|
| **Data Bus** | 8/16/32/64 bits | Transfers actual data |
| **Address Bus** | 16/32/64 bits | Specifies memory/I/O address |
| **Control Bus** | Variable | Read/Write, Interrupt, Clock signals |

- **Address bus width = n bits → 2ⁿ addressable locations**

---

### MCQs — Section 6

## Q11. DMA (Direct Memory Access) is used to:
A. Execute CPU instructions faster  
B. Allow devices to transfer data to memory without CPU intervention  
C. Cache frequently accessed data  
D. Manage virtual memory

> **Correct Option: B**
> **Explanation:** DMA controller handles bulk data transfer between I/O devices and memory, freeing the CPU.

## Q12. A system with a 32-bit address bus can address:
A. 32 MB  
B. 2 GB  
C. 4 GB  
D. 64 GB

> **Correct Option: C**
> **Explanation:** 2³² bytes = 4,294,967,296 bytes = 4 GB.

---

# 🆚 MODULE 7: RISC vs CISC

## 7.1 Comparison

| Feature | RISC | CISC |
|---------|------|------|
| **Instruction size** | Fixed (32-bit) | Variable |
| **Instructions** | Few, simple | Many, complex |
| **Addressing modes** | Few | Many |
| **Execution** | 1 clock cycle (mostly) | Multiple clock cycles |
| **Registers** | Many (32+) | Fewer |
| **Pipeline** | Efficient | Difficult |
| **Memory access** | Only LOAD/STORE | Any instruction |
| **Examples** | ARM, MIPS, SPARC, RISC-V | x86, x86-64, VAX |
| **Micro-code** | No | Yes (often) |
| **Power** | Lower | Higher |

- **Modern x86 (Intel/AMD):** Uses CISC ISA but internally translates to RISC-like micro-ops.

---

### MCQs — Section 7

## Q13. Which of the following is a RISC architecture?
A. Intel x86  
B. AMD x86-64  
C. ARM Cortex  
D. VAX

> **Correct Option: C**
> **Explanation:** ARM is a classic RISC architecture — fixed instruction size, load/store model.

## Q14. In RISC architecture, memory access is allowed only through:
A. All arithmetic instructions  
B. Only LOAD and STORE instructions  
C. Branch instructions only  
D. All instructions

> **Correct Option: B**
> **Explanation:** RISC uses load/store architecture — ALU operations only between registers, not memory.

---

# 🔀 MODULE 8: PARALLEL ARCHITECTURE (OVERVIEW)

## 8.1 Flynn's Taxonomy

| Class | Instruction | Data | Description | Example |
|-------|-------------|------|-------------|---------|
| **SISD** | Single | Single | Traditional uniprocessor | Classic CPU |
| **SIMD** | Single | Multiple | Same instruction on multiple data | GPU, Vector processor, SSE |
| **MISD** | Multiple | Single | Fault-tolerant systems | Space shuttle computers |
| **MIMD** | Multiple | Multiple | Multiple processors, independent | Multicore CPUs, clusters |

## 8.2 Memory Organizations
- **UMA (Uniform Memory Access):** All CPUs access shared memory equally — symmetric multiprocessors (SMP).
- **NUMA (Non-Uniform Memory Access):** Memory access time varies by processor-memory location.
- **Distributed Memory:** Each processor has local memory; message passing needed.

---

### MCQs — Section 8

## Q15. GPU (Graphics Processing Unit) follows which Flynn's taxonomy class?
A. SISD  
B. MIMD  
C. SIMD  
D. MISD

> **Correct Option: C**
> **Explanation:** GPU executes the same instruction on thousands of data elements simultaneously — classic SIMD.

## Q16. NUMA stands for:
A. Non-Uniform Memory Allocation  
B. Non-Uniform Memory Access  
C. Networked Unified Memory Architecture  
D. Null Unified Memory Assignment

> **Correct Option: B**
> **Explanation:** In NUMA systems, memory access latency depends on the memory location relative to the processor.

---

*End of Topic 02 — Computer Organization & Architecture*  
*[← Back to Index](README.md)*
