# 💻 Subject 1: Basics of Computer Science
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Concepts, definitions, comparisons, values

---

## 📑 Table of Contents
1. [What is a Computer?](#1-what-is-a-computer)
2. [CPU — Central Processing Unit](#2-cpu--central-processing-unit)
3. [Memory — RAM & ROM](#3-memory--ram--rom)
4. [Storage Devices](#4-storage-devices)
5. [Input & Output Devices](#5-input--output-devices)
6. [Computer Classification](#6-computer-classification)
7. [Number Systems](#7-number-systems)
8. [Number System Conversions](#8-number-system-conversions)
9. [Arithmetic in Other Number Systems](#9-arithmetic-in-other-number-systems)
10. [Boolean Logic & Gates](#10-boolean-logic--gates)
11. [Data Representation](#11-data-representation)
12. [Computer Bus Architecture](#12-computer-bus-architecture)

---

## 1. What is a Computer?

A **computer** is an electronic device that:
- **Accepts data** (Input)
- **Processes data** (Processing)
- **Stores results** (Storage)
- **Produces output** (Output)

### IPO Cycle (Input → Process → Output)

```
┌─────────┐     ┌─────────────┐     ┌──────────┐
│  INPUT  │────▶│  PROCESSING │────▶│  OUTPUT  │
│ Devices │     │    (CPU)    │     │ Devices  │
└─────────┘     └──────┬──────┘     └──────────┘
                       │
                ┌──────▼──────┐
                │   STORAGE   │
                │  (Memory)   │
                └─────────────┘
```

### Characteristics of a Computer

| Characteristic | Description |
|---|---|
| **Speed** | Processes millions of instructions per second (MIPS) |
| **Accuracy** | Near-perfect accuracy (errors due to incorrect input, not processing) |
| **Diligence** | Never gets tired; performs same task with same efficiency |
| **Versatility** | Can perform different types of tasks |
| **Storage** | Can store large amounts of data |
| **Automation** | Executes programs automatically once started |

---

## 2. CPU — Central Processing Unit

The CPU is the **brain of the computer** — it performs all processing tasks.

### CPU Components

```
┌─────────────────────────────────────────────┐
│                    CPU                       │
│  ┌──────────────┐    ┌────────────────────┐  │
│  │    ALU        │    │   Control Unit (CU)│  │
│  │(Arithmetic &  │    │  - Fetches instr.  │  │
│  │ Logic Unit)   │    │  - Decodes instr.  │  │
│  │ - Add/Sub/Mul │    │  - Controls flow   │  │
│  │ - AND/OR/NOT  │    └────────────────────┘  │
│  └──────────────┘                             │
│  ┌──────────────────────────────────────────┐ │
│  │         REGISTERS (Fastest storage)       │ │
│  │  PC | IR | ACC | MAR | MDR | SP | FLAG   │ │
│  └──────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

### CPU Sub-Components

| Component | Full Form | Function |
|---|---|---|
| **ALU** | Arithmetic Logic Unit | Performs arithmetic (+,−,×,÷) and logical (AND,OR,NOT,XOR) operations |
| **CU** | Control Unit | Fetches, decodes, and executes instructions; directs all CPU activities |
| **Registers** | — | Ultra-fast temporary storage inside CPU |
| **Cache** | — | High-speed memory between CPU and RAM (L1, L2, L3) |

### Important Registers

| Register | Full Form | Purpose |
|---|---|---|
| **PC** | Program Counter | Holds address of NEXT instruction to execute |
| **IR** | Instruction Register | Holds the CURRENT instruction being decoded |
| **ACC** | Accumulator | Holds intermediate arithmetic/logic results |
| **MAR** | Memory Address Register | Holds the address in memory being accessed |
| **MDR** | Memory Data Register | Holds data being read from / written to memory |
| **SP** | Stack Pointer | Points to top of the stack in memory |

### CPU Performance Metrics

| Metric | Unit | Description |
|---|---|---|
| **Clock Speed** | GHz (Gigahertz) | Number of cycles per second; higher = faster |
| **MIPS** | Million Instructions Per Second | Processing speed |
| **Word Size** | Bits (32-bit, 64-bit) | Amount of data processed per cycle |
| **Cache Size** | MB | Larger cache = fewer main memory accesses |

### Fetch-Decode-Execute Cycle

```
1. FETCH   → PC reads next instruction address; IR loads instruction; PC incremented
2. DECODE  → CU decodes instruction to understand operation
3. EXECUTE → ALU/CU carries out the operation
4. STORE   → Result stored in register/memory
```

### CPU Cache Hierarchy

```
Speed:  L1 > L2 > L3 > RAM > SSD > HDD
Size:   L1 < L2 < L3 < RAM < SSD < HDD

L1 Cache: Smallest (~32-256 KB), fastest, inside each core
L2 Cache: Larger (~256 KB–4 MB), slightly slower, per core or shared
L3 Cache: Largest (~4–64 MB), slowest cache, shared across all cores
```

---

## 3. Memory — RAM & ROM

### Memory Hierarchy

```
┌──────────────────────────────────────────────────────┐
│  REGISTERS  │ Fastest │ Smallest │ Inside CPU        │
├──────────────────────────────────────────────────────┤
│  CACHE      │ Very Fast│ Small    │ L1, L2, L3        │
├──────────────────────────────────────────────────────┤
│  RAM        │ Fast     │ Medium   │ Primary Memory    │
├──────────────────────────────────────────────────────┤
│  SSD/HDD    │ Slow     │ Large    │ Secondary Storage │
├──────────────────────────────────────────────────────┤
│  TAPE/CD    │ Slowest  │ Largest  │ Tertiary Storage  │
└──────────────────────────────────────────────────────┘
        ↑ Speed decreases, Size/Cost per bit increases ↓
```

### RAM vs ROM

| Feature | RAM | ROM |
|---|---|---|
| **Full Form** | Random Access Memory | Read Only Memory |
| **Volatile?** | Yes (data lost on power off) | No (data retained on power off) |
| **Read/Write** | Both read and write | Primarily read only |
| **Used for** | Running OS, applications, temp data | BIOS, firmware, boot instructions |
| **Speed** | Fast | Slower than RAM |
| **Modifiable** | Yes | Generally no (or limited) |

### Types of RAM

| Type | Description |
|---|---|
| **DRAM** (Dynamic RAM) | Needs periodic refreshing; used as main memory |
| **SRAM** (Static RAM) | No refreshing needed; faster; used in cache |
| **SDRAM** | Synchronous DRAM — synced with CPU clock |
| **DDR** | Double Data Rate — transfers data on both clock edges (DDR4, DDR5) |

### Types of ROM

| Type | Full Form | Description |
|---|---|---|
| **ROM** | Read Only Memory | Permanently programmed at manufacturing |
| **PROM** | Programmable ROM | Can be programmed once by user |
| **EPROM** | Erasable Programmable ROM | Erased by UV light; reprogrammable |
| **EEPROM** | Electrically Erasable Programmable ROM | Erased electrically; used in flash memory |
| **Flash Memory** | — | Type of EEPROM; used in USB drives, SSDs |

### Primary vs Secondary Memory

| Feature | Primary (Main) Memory | Secondary (Storage) Memory |
|---|---|---|
| Examples | RAM, ROM, Cache | HDD, SSD, CD, USB |
| Speed | Fast | Slow |
| Capacity | Small (GBs) | Large (TBs) |
| Cost | Expensive per GB | Cheap per GB |
| Volatility | RAM=volatile; ROM=non-volatile | Non-volatile |
| CPU Direct Access | Yes | No (through OS) |

---

## 4. Storage Devices

### Hard Disk Drive (HDD)

```
┌─────────────────────────────────────┐
│  HDD Structure                       │
│  ┌─────────────────────────────┐    │
│  │  PLATTER (spinning magnetic  │    │
│  │  disk)                       │    │
│  │    ┌──────────────────┐      │    │
│  │    │  Tracks (rings)  │      │    │
│  │    │  Sectors (arcs)  │      │    │
│  │    │  Cylinders       │      │    │
│  │    │  (same track,    │      │    │
│  │    │   all platters)  │      │    │
│  │    └──────────────────┘      │    │
│  └─────────────────────────────┘    │
│  READ/WRITE HEAD moves on arm       │
└─────────────────────────────────────┘
```

### HDD vs SSD

| Feature | HDD | SSD |
|---|---|---|
| **Technology** | Magnetic spinning platters | Flash memory (NAND) |
| **Speed** | 80–160 MB/s | 500 MB/s – 7000 MB/s |
| **Moving Parts** | Yes (mechanical) | No |
| **Noise** | Yes | No |
| **Shock Resistance** | Low | High |
| **Power Consumption** | Higher | Lower |
| **Cost per GB** | Cheaper | More expensive |
| **Lifespan** | 3–5 years | 5–10 years |
| **Access Time** | ~10 ms | ~0.1 ms |

### Other Storage Devices

| Device | Type | Capacity | Notes |
|---|---|---|---|
| **USB Flash Drive** | Removable, non-volatile | 2 GB – 2 TB | Portable; EEPROM based |
| **CD (Compact Disc)** | Optical | 700 MB | Read by laser |
| **DVD** | Optical | 4.7 GB (single layer), 8.5 GB (dual) | Higher density than CD |
| **Blu-ray** | Optical | 25 GB – 128 GB | Blue-violet laser |
| **Memory Card (SD)** | Flash | 2 GB – 1 TB | Used in cameras, phones |
| **Magnetic Tape** | Magnetic | TBs | Sequential access; backup |
| **NVMe SSD** | PCIe interface | Up to 8 TB | Fastest consumer storage |

### Storage Capacity Units

| Unit | Abbreviation | Value |
|---|---|---|
| Bit | b | 0 or 1 |
| Nibble | — | 4 bits |
| Byte | B | 8 bits |
| Kilobyte | KB | 1,024 bytes = 2¹⁰ bytes |
| Megabyte | MB | 1,024 KB = 2²⁰ bytes |
| Gigabyte | GB | 1,024 MB = 2³⁰ bytes |
| Terabyte | TB | 1,024 GB = 2⁴⁰ bytes |
| Petabyte | PB | 1,024 TB = 2⁵⁰ bytes |

> **MCQ Note:** 1 KB = 1024 bytes (binary) but sometimes treated as 1000 bytes (SI standard). In computing, 1024 is standard.

---

## 5. Input & Output Devices

### Input Devices

| Device | Type | Function |
|---|---|---|
| **Keyboard** | Alphanumeric input | Enter text, commands |
| **Mouse** | Pointing device | Click, select, navigate GUI |
| **Scanner** | Optical | Convert physical documents to digital |
| **Microphone** | Audio | Input sound/voice |
| **Webcam** | Video | Capture video/images |
| **Touchscreen** | Touch input | Both input and output |
| **Joystick** | Analog input | Gaming, aircraft simulators |
| **Barcode Reader** | Optical | Read barcodes (retail, inventory) |
| **OMR** | Optical Mark Recognition | Read marks (MCQ sheets) |
| **OCR** | Optical Character Recognition | Read printed text |
| **MICR** | Magnetic Ink Character Recognition | Read magnetic ink on cheques |
| **Light Pen** | Pointing | Draw directly on screen |
| **Trackball** | Pointing | Like upside-down mouse |
| **Biometric Scanner** | Fingerprint/Retina | Security authentication |

### Output Devices

| Device | Type | Function |
|---|---|---|
| **Monitor/Display** | Visual output | Display text and graphics |
| **Printer** | Hard copy output | Print documents |
| **Speaker** | Audio output | Sound output |
| **Projector** | Visual output | Project display on large screen |
| **Plotter** | Vector graphics | Print large engineering drawings |

### Monitor Types

| Type | Full Form | Feature |
|---|---|---|
| **CRT** | Cathode Ray Tube | Old, bulky, uses electron beam |
| **LCD** | Liquid Crystal Display | Thin, uses backlight |
| **LED** | Light Emitting Diode | LCD with LED backlight; brighter |
| **OLED** | Organic LED | Self-illuminating pixels; best contrast |
| **TFT** | Thin Film Transistor | Type of active-matrix LCD |

### Printer Types

| Type | Technology | Speed | Quality | Use |
|---|---|---|---|---|
| **Inkjet** | Sprays liquid ink | Medium | High | Home/office |
| **Laser** | Laser + toner | Fast | Very High | Office |
| **Dot Matrix** | Impact printing | Slow | Low | Multi-copy forms |
| **Thermal** | Heat on special paper | Fast | Medium | Receipts, labels |
| **3D Printer** | Layer-by-layer material | Slow | — | Manufacturing |

### Both Input & Output (I/O) Devices

| Device | I/O Use |
|---|---|
| **Touchscreen** | Input: touch; Output: display |
| **Modem** | Input: receive signal; Output: transmit signal |
| **Network Card (NIC)** | Both send and receive data |
| **Hard Disk / USB** | Both read (input) and write (output) |
| **CD-RW / DVD-RW** | Read and write optical discs |

---

## 6. Computer Classification

### By Size & Processing Power

| Type | Examples | Features |
|---|---|---|
| **Supercomputer** | PARAM Shakti, Summit, Frontier | Fastest; used in weather forecasting, nuclear simulations; thousands of CPUs |
| **Mainframe** | IBM Z15 | Large, fast; used in banking, census; support thousands of users |
| **Minicomputer** | PDP-11 | Mid-range; departmental servers |
| **Microcomputer** | Desktop PC, Laptop | Personal use; single user |
| **Embedded Computer** | Microcontroller in washing machine | Single purpose; built into devices |

### By Purpose

| Type | Description |
|---|---|
| **General Purpose** | Can run different applications (PC, laptop) |
| **Special Purpose** | Designed for specific tasks (ATM machine, calculator) |

### Generations of Computers

| Generation | Period | Technology | Key Feature |
|---|---|---|---|
| **1st** | 1940–1956 | Vacuum tubes | ENIAC; large, slow, high power |
| **2nd** | 1956–1963 | Transistors | Smaller, faster, more reliable |
| **3rd** | 1964–1971 | Integrated Circuits (ICs) | Multiple transistors on one chip |
| **4th** | 1971–present | Microprocessors (VLSI) | Intel 4004; modern PCs |
| **5th** | Present+ | AI, ULSI, Quantum | Parallel processing, neural networks |

---

## 7. Number Systems

### Overview

| System | Base | Digits Used | Prefix/Suffix |
|---|---|---|---|
| **Binary** | 2 | 0, 1 | (₂) or prefix 0b |
| **Octal** | 8 | 0–7 | (₈) or prefix 0o |
| **Decimal** | 10 | 0–9 | (₁₀) — default |
| **Hexadecimal** | 16 | 0–9, A–F | (₁₆) or prefix 0x |

### Hexadecimal Digit Values

| Hex | Decimal | Binary |
|---|---|---|
| 0 | 0 | 0000 |
| 1 | 1 | 0001 |
| 2 | 2 | 0010 |
| 3 | 3 | 0011 |
| 4 | 4 | 0100 |
| 5 | 5 | 0101 |
| 6 | 6 | 0110 |
| 7 | 7 | 0111 |
| 8 | 8 | 1000 |
| 9 | 9 | 1001 |
| A | 10 | 1010 |
| B | 11 | 1011 |
| C | 12 | 1100 |
| D | 13 | 1101 |
| E | 14 | 1110 |
| F | 15 | 1111 |

### Positional Value (Place Value)

For a number with digits d_n d_{n-1} ... d_1 d_0 in base b:

$$\text{Value} = d_n \times b^n + d_{n-1} \times b^{n-1} + \ldots + d_1 \times b^1 + d_0 \times b^0$$

**Example:** Binary 1011₂  
= 1×2³ + 0×2² + 1×2¹ + 1×2⁰  
= 8 + 0 + 2 + 1 = **11₁₀**

---

## 8. Number System Conversions

### Decimal → Binary (Repeated Division by 2)

```
Convert 43₁₀ to Binary:
43 ÷ 2 = 21 remainder 1  ↑ (LSB)
21 ÷ 2 = 10 remainder 1  ↑
10 ÷ 2 =  5 remainder 0  ↑
 5 ÷ 2 =  2 remainder 1  ↑
 2 ÷ 2 =  1 remainder 0  ↑
 1 ÷ 2 =  0 remainder 1  ↑ (MSB)

Read remainders BOTTOM to TOP: 101011₂
```

### Decimal → Octal (Repeated Division by 8)

```
Convert 255₁₀ to Octal:
255 ÷ 8 = 31 remainder 7
 31 ÷ 8 =  3 remainder 7
  3 ÷ 8 =  0 remainder 3

Read BOTTOM to TOP: 377₈
```

### Decimal → Hexadecimal (Repeated Division by 16)

```
Convert 255₁₀ to Hex:
255 ÷ 16 = 15 remainder 15 (F)
 15 ÷ 16 =  0 remainder 15 (F)

Read BOTTOM to TOP: FF₁₆
```

### Binary → Decimal (Positional Values)

```
1101₂ = 1×8 + 1×4 + 0×2 + 1×1 = 8+4+0+1 = 13₁₀
```

### Binary ↔ Octal (Groups of 3)

```
Binary → Octal: Group binary digits in 3s from RIGHT
  110 101 011₂ → 6 5 3₈ = 653₈

Octal → Binary: Each octal digit = 3 binary digits
  7 = 111, 5 = 101, 3 = 011 → 111101011₂
```

### Binary ↔ Hexadecimal (Groups of 4)

```
Binary → Hex: Group binary digits in 4s from RIGHT
  1010 1111₂ → A F₁₆ = AF₁₆

Hex → Binary: Each hex digit = 4 binary digits
  3D₁₆ → 0011 1101₂
```

### Octal ↔ Hexadecimal (Convert via Decimal or Binary)

```
Octal → Binary → Hex  (or via decimal)
Example: 77₈ → 111 111₂ → 0011 1111₂ → 3F₁₆
```

### Quick Reference Conversion Table

| Decimal | Binary | Octal | Hex |
|---|---|---|---|
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 4 | 0100 | 4 | 4 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 10 | 1010 | 12 | A |
| 15 | 1111 | 17 | F |
| 16 | 10000 | 20 | 10 |
| 255 | 11111111 | 377 | FF |
| 256 | 100000000 | 400 | 100 |

---

## 9. Arithmetic in Other Number Systems

### Binary Addition

| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

```
Example: 1011 + 1101
   1011
 + 1101
 ------
  11000   (= 11+13 = 24₁₀ ✓)
```

### Binary Subtraction

| A | B | Diff | Borrow |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

### 1's Complement & 2's Complement

```
1's Complement: Flip all bits
  Example: 1011 → 0100 (1's complement)

2's Complement: 1's complement + 1
  Example: 1011 → 0100 + 1 = 0101 (2's complement)

2's Complement is used for signed binary representation and subtraction:
  A - B = A + (2's complement of B)
```

### Signed Number Representation (n-bit)

| Representation | Range | Zero |
|---|---|---|
| **Unsigned** | 0 to 2ⁿ - 1 | One zero |
| **Sign-Magnitude** | -(2ⁿ⁻¹-1) to +(2ⁿ⁻¹-1) | Two zeros (+0, -0) |
| **1's Complement** | -(2ⁿ⁻¹-1) to +(2ⁿ⁻¹-1) | Two zeros |
| **2's Complement** | -2ⁿ⁻¹ to +(2ⁿ⁻¹-1) | One zero (preferred) |

> **For 8-bit 2's complement:** Range is **-128 to +127**

### Hexadecimal Arithmetic

```
A + B in Hex:
  F + 1 = 10 (hex) → 15+1=16 → write 0, carry 1

Examples:
  FF + 01 = 100₁₆
  1A + 2B = 45₁₆  (1A=26, 2B=43, sum=69=45₁₆)
```

---

## 10. Boolean Logic & Gates

### Basic Logic Gates

| Gate | Symbol | Operation | Truth Table |
|---|---|---|---|
| **AND** | · or ∧ | Output 1 only if ALL inputs are 1 | 0·0=0, 0·1=0, 1·0=0, 1·1=1 |
| **OR** | + or ∨ | Output 1 if ANY input is 1 | 0+0=0, 0+1=1, 1+0=1, 1+1=1 |
| **NOT** | ¬ or ' | Inverts input | NOT 0=1, NOT 1=0 |
| **NAND** | NOT AND | AND then invert | Complement of AND |
| **NOR** | NOT OR | OR then invert | Complement of OR |
| **XOR** | ⊕ | Output 1 if inputs are DIFFERENT | 0⊕0=0, 0⊕1=1, 1⊕0=1, 1⊕1=0 |
| **XNOR** | — | Output 1 if inputs are SAME | Complement of XOR |

> **Universal Gates:** NAND and NOR are called **Universal Gates** — any other gate can be built using only NAND (or only NOR).

### Boolean Laws (for MCQs)

| Law | Expression |
|---|---|
| Identity | A + 0 = A; A · 1 = A |
| Null | A + 1 = 1; A · 0 = 0 |
| Idempotent | A + A = A; A · A = A |
| Complement | A + A' = 1; A · A' = 0 |
| Double Negation | (A')' = A |
| De Morgan's (1) | (A + B)' = A' · B' |
| De Morgan's (2) | (A · B)' = A' + B' |
| Absorption | A + AB = A; A(A+B) = A |

---

## 11. Data Representation

### ASCII (American Standard Code for Information Interchange)

| Character | ASCII Decimal | ASCII Hex |
|---|---|---|
| '0' | 48 | 30 |
| '9' | 57 | 39 |
| 'A' | 65 | 41 |
| 'Z' | 90 | 5A |
| 'a' | 97 | 61 |
| 'z' | 122 | 7A |
| Space | 32 | 20 |

> **ASCII uses 7 bits** (128 characters). Extended ASCII = 8 bits (256 characters).

### Unicode

| Version | Bits | Characters |
|---|---|---|
| **ASCII** | 7 | 128 |
| **Extended ASCII** | 8 | 256 |
| **Unicode (UTF-8)** | Variable (8-32) | 1,114,112 |
| **Unicode (UTF-16)** | 16/32 | All Unicode |
| **Unicode (UTF-32)** | 32 | All Unicode |

> **Unicode** supports all world languages, symbols, and emoji.

### Floating Point Representation (IEEE 754)

| Format | Total Bits | Sign | Exponent | Mantissa |
|---|---|---|---|---|
| **Single Precision** | 32 | 1 | 8 | 23 |
| **Double Precision** | 64 | 1 | 11 | 52 |

---

## 12. Computer Bus Architecture

### Types of Buses

```
┌────────────────────────────────────────────────────────┐
│                    COMPUTER BUS SYSTEM                   │
│                                                          │
│  CPU ─────── Data Bus (bidirectional) ─────── Memory    │
│      ─────── Address Bus (CPU → Memory) ─────           │
│      ─────── Control Bus (bidirectional) ─────          │
│                          │                              │
│                    I/O Devices                          │
└────────────────────────────────────────────────────────┘
```

| Bus Type | Direction | Purpose |
|---|---|---|
| **Data Bus** | Bidirectional | Carries actual data between CPU, memory, I/O |
| **Address Bus** | Unidirectional (CPU→Memory) | Carries memory addresses; determines addressable memory |
| **Control Bus** | Bidirectional | Carries control signals (read, write, interrupt, clock) |

### Address Bus and Memory

> If address bus has **n lines** → CPU can address **2ⁿ** memory locations.  
> 16-bit address bus → 2¹⁶ = 65,536 (64 KB) addressable locations  
> 32-bit address bus → 2³² = 4 GB addressable memory  
> 64-bit address bus → 2⁶⁴ = 16 exabytes

### Common Bus Interfaces

| Interface | Type | Usage |
|---|---|---|
| **USB** | Serial | Universal peripheral connection |
| **SATA** | Serial | Internal hard drives, SSDs |
| **PCIe** | Parallel/Serial | GPU, NVMe SSDs |
| **HDMI** | Serial | Audio+Video output |
| **VGA** | Analog | Older monitor connection |
| **PS/2** | Serial | Keyboard and mouse (older) |
| **Thunderbolt** | Serial | High-speed data + video |

---

## 📌 Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | CPU = ALU + CU + Registers |
| 2 | Fastest memory: Registers > Cache > RAM > HDD |
| 3 | RAM = volatile; ROM = non-volatile |
| 4 | 1 KB = 1024 bytes = 2¹⁰ bytes |
| 5 | Decimal 255 = FF₁₆ = 377₈ = 11111111₂ |
| 6 | NAND and NOR are Universal Gates |
| 7 | ASCII uses 7 bits (128 characters) |
| 8 | 2's complement range for 8 bits: -128 to +127 |
| 9 | HDD: magnetic; SSD: flash; CD: optical |
| 10 | OMR reads marks; OCR reads printed text; MICR reads magnetic ink |
| 11 | Binary → Octal: group 3 bits; Binary → Hex: group 4 bits |
| 12 | Address bus determines addressable memory; n-bit → 2ⁿ locations |
| 13 | PC (Program Counter) stores address of NEXT instruction |
| 14 | ENIAC was the first general-purpose electronic computer (1st gen) |
| 15 | 2's complement = 1's complement + 1 |
| 16 | XOR: same inputs → 0; different inputs → 1 |
| 17 | De Morgan's: (A+B)' = A'·B' and (AB)' = A'+B' |
| 18 | DDR = Double Data Rate RAM — transfers on both rising & falling clock edges |
| 19 | Blu-ray uses blue-violet laser; CD/DVD use red laser |
| 20 | Supercomputers ranked by FLOPS (Floating Point Operations Per Second) |

---

*Subject 1 Complete | Next: Operating Systems*
