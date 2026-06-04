# Computer Organization & Architecture — Revision Notes

## 1. Number Systems & Boolean Algebra
- **Absorption**: A + AB = A; A(A+B) = A
- **De Morgan**: (AB)' = A'+B'; (A+B)' = A'B'
- **Consensus**: AB + A'C + BC = AB + A'C (BC is redundant)
- **Simplification trick**: B+BC = B(1+C) = B

## 2. Karnaugh Maps (K-Map)
- Groups must be powers of 2 (1,2,4,8,16...)
- Don't-care terms (d) can be included in any group to maximize simplification
- Wrap-around grouping is allowed
- Minimize SOP: group 1s; Minimize POS: group 0s

## 3. Counters
| Counter Type | Modulus | Description |
|---|---|---|
| Ring counter | N | Circulates single '1' through N flip-flops; N:1 divider |
| Johnson counter | 2N | Twisted ring; feedback inverted; modulus = 2 × stages |
| Ripple counter | 2^N | Asynchronous; carries ripple through flip-flops |
| Synchronous | 2^N | All FFs clocked simultaneously |

> **Johnson counter**: n stages → 2n states. **Ring counter**: N stages → N states.

## 4. Memory Hierarchy
- Register → Cache (L1/L2/L3) → RAM → SSD/HDD → Tape
- **Locality of reference**: temporal (recent data reused) + spatial (nearby data)
- **Cache miss types**: Cold (compulsory), Capacity, Conflict

## 5. RAID Levels
| Level | Technique | Fault Tolerance |
|---|---|---|
| RAID-0 | Striping | None |
| RAID-1 | **Mirroring** | 1 disk failure |
| RAID-5 | Striping + parity | 1 disk failure |
| RAID-6 | Striping + 2 parity | 2 disk failures |
| RAID-10 | Mirror + Stripe | Multiple |

## 6. Error Detection & Correction (Hamming Code)
- **Minimum Hamming distance** d_min:
  - Detect t errors: d_min ≥ t + 1
  - Correct t errors: d_min ≥ 2t + 1
  - Correct t + detect s more: **d_min ≥ 2t + s + 1**
- **Parity bits k**: satisfy **2^k ≥ n + k + 1** (n = data bits)
  - For n=4: k=3 (2^3=8 ≥ 4+3+1=8 ✓)
  - For n=7: k=4 (2^4=16 ≥ 7+4+1=12 ✓)

## 7. Instruction Pipeline
- Stages: IF → ID → EX → MEM → WB
- Hazards: Structural, Data (RAW/WAR/WAW), Control
- Speedup = N stages (theoretical max)

## 8. IEEE 754 Floating Point Representation
| Format | Total Bits | Sign | Exponent | Mantissa |
|---|---|---|---|---|
| Single precision | 32 | 1 | 8 | 23 |
| Double precision | 64 | 1 | 11 | 52 |

- **Bias**: single = 127; double = 1023. Stored exponent = actual exponent + bias.
- Value = (-1)^S × 1.M × 2^(E - bias)  (normalised form, implied leading 1).
- **Special values**: E=0 (denormalised/zero), E=all-1s (±Infinity or NaN).
- Example: 0.1 cannot be represented exactly in binary floating point → precision errors in code.

## 9. Cache Performance Calculations
- **Effective Memory Access Time (EMAT)** = h × T_cache + (1-h) × T_memory  
  (h = hit rate, T_cache = cache access time, T_memory = memory access time)
- **Cache miss penalty** = T_memory - T_cache (extra cycles on a miss).
- Example: h=0.95, T_cache=5ns, T_memory=50ns → EMAT = 0.95×5 + 0.05×50 = 4.75+2.5 = **7.25 ns**.

### Cache Mapping Techniques
| Type | How | Advantage | Disadvantage |
|---|---|---|---|
| Direct mapped | Each block maps to exactly 1 cache line | Simple, fast | High conflict misses |
| Fully associative | Block maps to any cache line | Lowest miss rate | Complex, expensive |
| n-way set associative | Block maps to one of n lines in a set | Balance of both | LRU replacement within set |

- Tag size = address bits − set-index bits − block-offset bits.

## 10. Pipeline — CPI & Hazards
- **Ideal CPI** = 1 for scalar pipeline (one instruction per cycle).
- **Actual CPI** = 1 + stall_cycles_per_instruction.
- **Data hazard (RAW)**: Read After Write — most common. Fixed by: forwarding/bypassing, stalls (NOPs).
- **Control hazard**: Branch — fix with: branch prediction, branch delay slot.
- **Structural hazard**: resource conflict — fix with: additional hardware.
- **Speedup** = (Without pipeline time) / (With pipeline time) = n × T_clock(pipeline) theoretically.
- **Branch prediction accuracy** matters: misprediction penalty = flush pipeline stages.

## 11. Addressing Modes
| Mode | Effective Address | Example |
|---|---|---|
| Immediate | Operand IS the data | MOV R1, #5 |
| Register | Operand in register | MOV R1, R2 |
| Direct (Absolute) | EA = address in instruction | MOV R1, [1000] |
| Indirect | EA = memory[address in instruction] | MOV R1, @1000 |
| Register Indirect | EA = memory[register] | MOV R1, [R2] |
| Indexed | EA = base + index register | MOV R1, [R2+R3] |
| Relative | EA = PC + offset | Branch instructions |

## 12. Signed Number Representation
| Representation | Range (8-bit) | Negation Method |
|---|---|---|
| Sign-Magnitude | -127 to +127 (two zeros) | Flip MSB |
| One's complement | -127 to +127 (two zeros) | Flip all bits |
| **Two's complement** | **-128 to +127** (one zero) | Flip all bits + 1 |

- Two's complement is universal in modern hardware (only one zero, arithmetic works naturally).
- To negate: flip all bits then add 1. Example: +5 = 0000 0101 → -5 = 1111 1010 + 1 = 1111 1011.

## Exam Tips (Enhanced)
- Johnson counter modulus = 2n (frequently tested alongside ring counter).
- RAID-1 (mirroring) for fault tolerance, RAID-0 for performance only (no redundancy).
- Hamming inequality: **2^k ≥ n+k+1** — memorize this.
- K-map: don't-care cells (×) can be used to enlarge groups.
- **IEEE 754 single precision**: 1-8-23 (sign-exponent-mantissa). Bias = 127.
- EMAT formula: h×T_cache + (1-h)×T_mem — very commonly computed in exams.
- **RAW hazard** = Read After Write = true data dependency — most important hazard.
- Two's complement range: -2^(n-1) to +2^(n-1)-1 for n bits. For 8 bits: -128 to +127.
- Cache miss types: **Cold** (first time), **Capacity** (working set > cache size), **Conflict** (same set mapped).
- Watch out: RAID-5 needs minimum **3 disks**; RAID-6 needs minimum **4 disks**.