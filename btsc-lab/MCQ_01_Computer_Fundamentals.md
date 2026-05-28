# 🖥️ MCQ Practice — Subject 1: Computer Fundamentals
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** Which component of the CPU performs arithmetic and logical operations?

- A) Control Unit (CU)
- B) Memory Unit
- C) Arithmetic Logic Unit (ALU)
- D) Register

**Answer: C**
**Explanation:** The ALU (Arithmetic Logic Unit) is the part of the CPU that performs all arithmetic operations (addition, subtraction, multiplication, division) and logical operations (AND, OR, NOT, XOR). The Control Unit manages instruction execution and data flow.

---

**Q2.** What is the correct order of operations in the Fetch-Decode-Execute cycle?

- A) Decode → Fetch → Execute
- B) Execute → Decode → Fetch
- C) Fetch → Decode → Execute
- D) Fetch → Execute → Decode

**Answer: C**
**Explanation:** The Fetch-Decode-Execute cycle is the fundamental operational cycle of a CPU. First, the CPU **Fetches** the instruction from memory (pointed to by PC). Then it **Decodes** the instruction to understand what operation to perform. Finally, it **Executes** the operation.

---

**Q3.** What does the Program Counter (PC) register hold?

- A) The current data being processed
- B) The result of the last arithmetic operation
- C) The address of the next instruction to be fetched
- D) The total number of instructions executed

**Answer: C**
**Explanation:** The Program Counter (PC), also called the Instruction Pointer, holds the memory address of the next instruction to be fetched and executed. It automatically increments after each fetch.

---

**Q4.** Which type of RAM loses its data when power is removed?

- A) SRAM
- B) DRAM
- C) Both SRAM and DRAM
- D) Neither SRAM nor DRAM

**Answer: C**
**Explanation:** Both SRAM (Static RAM) and DRAM (Dynamic RAM) are volatile memory — they lose stored data when power is cut off. The difference is DRAM needs periodic refreshing while SRAM does not, making SRAM faster but more expensive.

---

**Q5.** Which memory is located closest to the CPU and has the fastest access time?

- A) RAM
- B) Hard Disk
- C) Cache Memory
- D) Virtual Memory

**Answer: C**
**Explanation:** Cache memory is placed between the CPU and RAM, and has the fastest access time of any memory storage. The memory hierarchy from fastest to slowest: Registers → Cache (L1/L2/L3) → RAM → SSD/HDD.

---

**Q6.** What does ROM stand for?

- A) Read-Only Memory
- B) Random Order Memory
- C) Rewritable Output Memory
- D) Rapid Operation Memory

**Answer: A**
**Explanation:** ROM stands for Read-Only Memory. It is non-volatile (retains data without power) and is used to store firmware/BIOS. The data is permanently written and cannot normally be modified.

---

**Q7.** BIOS is stored in which type of memory?

- A) RAM
- B) ROM (specifically EEPROM/Flash)
- C) Cache
- D) Virtual Memory

**Answer: B**
**Explanation:** BIOS (Basic Input Output System) is stored in ROM — specifically in EEPROM (Electrically Erasable Programmable ROM) or Flash memory on the motherboard. This allows the BIOS to retain its data without power and be updated if necessary.

---

**Q8.** Convert the binary number 1011 to decimal.

- A) 9
- B) 11
- C) 13
- D) 7

**Answer: B**
**Explanation:** 1011 in binary = (1×2³) + (0×2²) + (1×2¹) + (1×2⁰) = 8 + 0 + 2 + 1 = **11** in decimal.

---

**Q9.** What is the hexadecimal equivalent of decimal 255?

- A) FE
- B) FF
- C) EF
- D) 100

**Answer: B**
**Explanation:** 255 ÷ 16 = 15 remainder 15. So 255 = 15×16 + 15 = FF in hex (F = 15). Also: 255 = 11111111 in binary = FF in hex.

---

**Q10.** What is the 1's complement of binary 10110?

- A) 01001
- B) 01010
- C) 10110
- D) 11001

**Answer: A**
**Explanation:** 1's complement is obtained by flipping every bit (0→1, 1→0). 10110 → flip each bit → 01001.

---

**Q11.** What is the 2's complement of binary 0110?

- A) 1001
- B) 1010
- C) 1100
- D) 0110

**Answer: B**
**Explanation:** Step 1 — 1's complement of 0110 = 1001. Step 2 — Add 1: 1001 + 0001 = 1010. So the 2's complement is 1010.

---

**Q12.** In decimal number system, the base (radix) is:

- A) 2
- B) 8
- C) 10
- D) 16

**Answer: C**
**Explanation:** The decimal number system uses base 10, with digits 0–9. Binary is base 2, Octal is base 8, and Hexadecimal is base 16.

---

**Q13.** Which gate outputs 1 only when all inputs are 1?

- A) OR gate
- B) AND gate
- C) NAND gate
- D) XOR gate

**Answer: B**
**Explanation:** AND gate: output is 1 only when ALL inputs are 1. OR: output is 1 when ANY input is 1. NAND: inverse of AND. XOR: output is 1 when inputs are different.

---

**Q14.** Which logic gate is known as the "Universal Gate"?

- A) AND
- B) OR
- C) NAND
- D) XOR

**Answer: C**
**Explanation:** NAND (and NOR) gates are called universal gates because any other logic gate (AND, OR, NOT, XOR, etc.) can be constructed using only NAND gates. This makes them practically very important in digital circuit design.

---

**Q15.** What is the output of an XOR gate when both inputs are 1?

- A) 0
- B) 1
- C) Undefined
- D) Depends on implementation

**Answer: A**
**Explanation:** XOR (Exclusive OR) outputs 1 when inputs are DIFFERENT, and 0 when they are the SAME. 1 XOR 1 = 0 (both same). 0 XOR 1 = 1 (different).

---

**Q16.** How many bits are in a byte?

- A) 4
- B) 8
- C) 16
- D) 32

**Answer: B**
**Explanation:** 1 Byte = 8 bits. 1 Nibble = 4 bits. 1 Word = 2 bytes (16 bits, though varies). These are fundamental units of digital information.

---

**Q17.** How many bytes are in 1 Kilobyte (KB)?

- A) 100
- B) 1000
- C) 1024
- D) 512

**Answer: C**
**Explanation:** In computing, 1 KB = 1024 bytes (2¹⁰). This is because computers use binary, so storage is measured in powers of 2. Note: In SI units (decimal), 1 KB = 1000 bytes, but in binary computing context, 1 KB = 1024 bytes.

---

**Q18.** Which storage device uses magnetic platters to store data?

- A) SSD (Solid State Drive)
- B) HDD (Hard Disk Drive)
- C) Optical Disc
- D) Flash Drive

**Answer: B**
**Explanation:** HDD uses rotating magnetic platters and a read/write head to store and retrieve data. SSDs use flash memory chips with no moving parts, making them faster and more durable.

---

**Q19.** Which of the following is an example of an input device?

- A) Monitor
- B) Printer
- C) Scanner
- D) Speaker

**Answer: C**
**Explanation:** A Scanner is an input device — it reads physical documents and converts them to digital data. Monitor, Printer, and Speaker are output devices. Input devices send data TO the computer; output devices receive data FROM the computer.

---

**Q20.** Which computer component manages data flow between the CPU, memory, and I/O devices?

- A) ALU
- B) Control Unit
- C) System Bus
- D) Program Counter

**Answer: C**
**Explanation:** The System Bus is a communication pathway that transfers data between the CPU, memory, and I/O devices. It consists of three buses: Data Bus (carries data), Address Bus (carries memory addresses), and Control Bus (carries control signals).

---

**Q21.** What does ASCII stand for?

- A) American Standard Code for Information Interchange
- B) American System Code for Information Interchange
- C) Automatic Standard Code for Internal Interchange
- D) Advanced Standard Code for Information Input

**Answer: A**
**Explanation:** ASCII stands for American Standard Code for Information Interchange. It uses 7 bits to represent 128 characters (0–127), including letters, digits, and special characters. Extended ASCII uses 8 bits for 256 characters.

---

**Q22.** What is the ASCII value of the character 'A'?

- A) 97
- B) 65
- C) 48
- D) 41

**Answer: B**
**Explanation:** The ASCII value of uppercase 'A' is 65. Lowercase 'a' is 97 (65 + 32). Digit '0' is 48. The difference between uppercase and lowercase ASCII values is always 32.

---

**Q23.** Which standard encodes characters for almost all languages in the world?

- A) ASCII
- B) EBCDIC
- C) Unicode
- D) BCD

**Answer: C**
**Explanation:** Unicode is a universal character encoding standard that covers nearly all written languages in the world (over 140,000 characters). ASCII only covers 128 characters (English only). Unicode includes UTF-8, UTF-16, and UTF-32 encoding formats.

---

**Q24.** Which of the following is a secondary storage device?

- A) Cache memory
- B) RAM
- C) Hard Disk Drive
- D) Registers

**Answer: C**
**Explanation:** Secondary storage (auxiliary storage) is permanent, non-volatile storage used for long-term data storage. Examples: HDD, SSD, optical discs, USB drives. Primary storage (RAM, cache, registers) is temporary and faster.

---

**Q25.** Which type of computer is the most powerful and is used for weather forecasting and scientific simulations?

- A) Microcomputer
- B) Minicomputer
- C) Mainframe
- D) Supercomputer

**Answer: D**
**Explanation:** Supercomputers are the most powerful computers, capable of trillions of calculations per second. Used for weather forecasting, nuclear simulations, climate research, and AI training. Mainframes handle large-scale transaction processing.

---

**Q26.** The control unit in the CPU does which of the following?

- A) Stores frequently used data
- B) Performs arithmetic calculations
- C) Directs the operation of the processor and coordinates data flow
- D) Provides power to the processor

**Answer: C**
**Explanation:** The Control Unit (CU) is the "manager" of the CPU. It fetches instructions from memory, decodes them, and controls the flow of data between ALU, registers, and memory. It does NOT perform calculations — the ALU does that.

---

**Q27.** What type of memory is used for the CPU cache?

- A) DRAM
- B) SRAM
- C) ROM
- D) Flash

**Answer: B**
**Explanation:** CPU cache uses SRAM (Static RAM) because SRAM is much faster than DRAM, though more expensive and power-hungry. DRAM is used for main RAM because it's cheaper and has higher density, despite needing periodic refresh.

---

**Q28.** Which register temporarily holds the instruction being decoded?

- A) Program Counter (PC)
- B) Memory Address Register (MAR)
- C) Instruction Register (IR)
- D) Accumulator

**Answer: C**
**Explanation:** The Instruction Register (IR) holds the instruction currently being decoded and executed. The Program Counter holds the address of the NEXT instruction. The MAR holds memory addresses for read/write operations.

---

**Q29.** Convert octal 17 to decimal.

- A) 15
- B) 17
- C) 8
- D) 23

**Answer: A**
**Explanation:** Octal 17 = (1 × 8¹) + (7 × 8⁰) = 8 + 7 = **15** in decimal.

---

**Q30.** What is the binary representation of hexadecimal A?

- A) 0111
- B) 1010
- C) 1001
- D) 1100

**Answer: B**
**Explanation:** Hex A = decimal 10 = binary 1010. Each hex digit maps directly to 4 binary bits: A(10)=1010, B(11)=1011, C(12)=1100, D(13)=1101, E(14)=1110, F(15)=1111.

---

**Q31.** Which type of ROM can be erased using ultraviolet light?

- A) PROM
- B) EPROM
- C) EEPROM
- D) Mask ROM

**Answer: B**
**Explanation:** EPROM (Erasable Programmable ROM) is erased by exposing it to ultraviolet (UV) light through a quartz window. EEPROM (Electrically Erasable PROM) is erased electrically. PROM can be programmed once only.

---

**Q32.** What is the purpose of virtual memory?

- A) To increase CPU speed
- B) To extend RAM using secondary storage space
- C) To store permanent data
- D) To cache frequently used data

**Answer: B**
**Explanation:** Virtual memory is a memory management technique that uses a portion of secondary storage (HDD/SSD) as an extension of RAM. It allows programs to use more memory than physically available by swapping data between RAM and disk.

---

**Q33.** Which bus carries the actual data being transferred between components?

- A) Address Bus
- B) Control Bus
- C) Data Bus
- D) Expansion Bus

**Answer: C**
**Explanation:** The System Bus has three parts: Data Bus (carries actual data), Address Bus (carries memory addresses for read/write), and Control Bus (carries control signals like read/write commands, interrupt signals).

---

**Q34.** Which of the following is NOT a pointing device?

- A) Mouse
- B) Trackball
- C) Light pen
- D) Joystick
- Note: added a trick — all ARE pointing devices

- A) All of the above are pointing devices
- B) Joystick is not a pointing device
- C) Light pen is not an input device
- D) Trackball is an output device

**Answer: A**
**Explanation:** Mouse, trackball, light pen, and joystick are all pointing/input devices. Mouse and trackball control cursor position. Light pen interacts directly with screen. Joystick controls direction in games and simulations.

---

**Q35.** Which generation of computers used transistors?

- A) First Generation
- B) Second Generation
- C) Third Generation
- D) Fourth Generation

**Answer: B**
**Explanation:** Computer generations: 1st = Vacuum tubes (1940s-50s), 2nd = Transistors (1956-1963), 3rd = Integrated Circuits/ICs (1964-1971), 4th = Microprocessors/VLSI (1971-present), 5th = AI/Parallel processing.

---

**Q36.** What is the full form of VLSI?

- A) Very Large Scale Integration
- B) Very Large System Interface
- C) Variable Level Signal Integration
- D) Virtual Logic System Interface

**Answer: A**
**Explanation:** VLSI stands for Very Large Scale Integration, which refers to the technology of integrating hundreds of thousands to millions of transistors onto a single chip. 4th generation computers used VLSI circuits (microprocessors).

---

**Q37.** Which of the following is the correct order of the memory hierarchy from fastest to slowest?

- A) RAM → Cache → Registers → HDD
- B) Registers → Cache → RAM → HDD
- C) Cache → Registers → RAM → HDD
- D) HDD → RAM → Cache → Registers

**Answer: B**
**Explanation:** Memory hierarchy (fastest → slowest, smallest → largest): Registers (on CPU, fastest) → Cache (L1/L2/L3) → RAM (main memory) → SSD → HDD (slowest, largest). Faster memory is more expensive and has smaller capacity.

---

**Q38.** How many bits does IPv4 use to represent an address?

- A) 16 bits
- B) 32 bits
- C) 64 bits
- D) 128 bits

**Answer: B**
**Explanation:** IPv4 addresses are 32 bits long, written as four 8-bit octets (e.g., 192.168.1.1). IPv6 uses 128 bits, allowing vastly more addresses. 32 bits supports approximately 4.3 billion unique addresses.

---

**Q39.** What does the acronym CPU stand for?

- A) Central Processing Unit
- B) Computer Processing Unit
- C) Central Program Unit
- D) Compressed Processing Unit

**Answer: A**
**Explanation:** CPU stands for Central Processing Unit — the primary component of a computer that executes program instructions. It contains the ALU, Control Unit, and registers. Often called the "brain" of the computer.

---

**Q40.** A byte consists of _____ nibbles.

- A) 1
- B) 2
- C) 4
- D) 8

**Answer: B**
**Explanation:** 1 Nibble = 4 bits. 1 Byte = 8 bits = 2 nibbles. A nibble can represent one hexadecimal digit (0–F), which is why hex is convenient for representing bytes: each byte = 2 hex digits.

---

**Q41.** What does BIOS do during system startup?

- A) Loads the operating system kernel
- B) Performs POST and initializes hardware
- C) Manages virtual memory
- D) Compresses system files

**Answer: B**
**Explanation:** BIOS performs the POST (Power-On Self-Test) to check if hardware (CPU, RAM, keyboard, storage) is functioning correctly, then hands control to the bootloader which loads the OS.

---

**Q42.** Which of the following best describes an output device?

- A) A device that accepts input from the user
- B) A device that stores data permanently
- C) A device that presents processed information to the user
- D) A device that processes instructions

**Answer: C**
**Explanation:** Output devices receive processed data from the computer and present it to the user. Examples: Monitor (visual), Printer (hard copy), Speaker (audio), Projector. Input devices accept data FROM the user.

---

**Q43.** What is the decimal value of binary 11111111?

- A) 127
- B) 255
- C) 256
- D) 128

**Answer: B**
**Explanation:** 11111111 = 128+64+32+16+8+4+2+1 = 255. Or: 2⁸ - 1 = 256 - 1 = 255. This value is significant: it's the maximum value of a single byte, and used extensively in networking (255.255.255.255, subnet masks).

---

**Q44.** De Morgan's theorem states that ¬(A AND B) equals:

- A) ¬A AND ¬B
- B) ¬A OR ¬B
- C) A OR B
- D) A AND B

**Answer: B**
**Explanation:** De Morgan's Laws: ¬(A AND B) = ¬A OR ¬B, and ¬(A OR B) = ¬A AND ¬B. These laws are fundamental in Boolean algebra and digital circuit design, allowing NAND/NOR-based circuit simplification.

---

**Q45.** The address bus is:

- A) Bidirectional
- B) Unidirectional (CPU → Memory)
- C) Used only during input operations
- D) Part of the ALU

**Answer: B**
**Explanation:** The Address Bus is unidirectional — it carries addresses FROM the CPU TO memory/I/O devices to specify where to read/write. The Data Bus is bidirectional (data flows both ways). The Control Bus is partially bidirectional.

---

**Q46.** Which type of storage is referred to as "non-volatile"?

- A) RAM
- B) Cache
- C) ROM
- D) Registers

**Answer: C**
**Explanation:** Non-volatile memory retains data even without power. Examples: ROM, Flash memory, HDD, SSD, optical discs. Volatile memory (RAM, cache, registers) loses data when power is removed.

---

**Q47.** Which of the following is a characteristic of SSD compared to HDD?

- A) SSD has more storage capacity
- B) SSD is cheaper per GB
- C) SSD has faster access speed and no moving parts
- D) SSD uses magnetic platters

**Answer: C**
**Explanation:** SSDs (Solid State Drives) use flash memory chips with no moving parts, making them significantly faster, more shock-resistant, and quieter than HDDs. However, SSDs are more expensive per GB. HDDs use spinning magnetic platters.

---

**Q48.** What is the octal representation of binary 110111?

- A) 57
- B) 67
- C) 75
- D) 37

**Answer: B**
**Explanation:** Group binary from right in sets of 3: 110 | 111. Binary 110 = 6, Binary 111 = 7. So octal = **67**. Always group from the rightmost digit when converting binary to octal.

---

**Q49.** In IEEE 754 single-precision floating point, how many bits are used?

- A) 16 bits
- B) 32 bits
- C) 64 bits
- D) 128 bits

**Answer: B**
**Explanation:** IEEE 754 single-precision uses 32 bits: 1 sign bit + 8 exponent bits + 23 mantissa bits. Double-precision uses 64 bits: 1 + 11 + 52. This standard is used to represent real numbers in computers.

---

**Q50.** A supercomputer's speed is measured in:

- A) MIPS (Million Instructions Per Second)
- B) GHz (Gigahertz)
- C) FLOPS (Floating Point Operations Per Second)
- D) Baud rate

**Answer: C**
**Explanation:** Supercomputer performance is measured in FLOPS (Floating Point Operations Per Second). Modern supercomputers operate in petaFLOPS (10¹⁵ FLOPS) or even exaFLOPS. MIPS measures general instruction throughput; GHz measures clock speed.

---

**Q51.** Which of the following represents the Von Neumann architecture concept?

- A) Separate memory for data and instructions
- B) A stored-program computer where data and instructions share same memory
- C) Memory is part of the CPU
- D) Processing is done in parallel by multiple ALUs

**Answer: B**
**Explanation:** Von Neumann architecture (1945) proposes a computer where both data AND instructions are stored in the same memory. This is the basis of modern computers. Harvard Architecture (alternative) uses separate memories for data and instructions.

---

**Q52.** What is a register?

- A) A type of secondary storage
- B) A small, fast storage location inside the CPU
- C) A device to manage input/output
- D) A software program for managing memory

**Answer: B**
**Explanation:** Registers are the smallest and fastest memory storage locations, located directly inside the CPU. They hold data currently being processed by the CPU. Types: accumulator, PC (Program Counter), IR (Instruction Register), MAR, MBR/MDR, general-purpose registers.

---

**Q53.** Which of the following is true about DRAM?

- A) It is faster than SRAM
- B) It does not need periodic refresh
- C) It uses capacitors to store data and needs periodic refresh
- D) It is used for CPU cache

**Answer: C**
**Explanation:** DRAM (Dynamic RAM) stores each bit as a charge in a capacitor. Capacitors leak charge, so DRAM must be refreshed thousands of times per second. It's slower than SRAM but denser and cheaper, making it suitable for main memory (RAM).

---

**Q54.** What is the primary function of the MAR (Memory Address Register)?

- A) Store the instruction being executed
- B) Hold the address in memory that is to be read from or written to
- C) Store the accumulator's result
- D) Count the number of memory accesses

**Answer: B**
**Explanation:** MAR (Memory Address Register) holds the memory address from which data will be fetched or to which data will be written. Before any memory access, the CPU loads the address into MAR. The MBR/MDR (Memory Buffer/Data Register) holds the actual data being transferred.

---

**Q55.** How many hexadecimal digits are needed to represent 1 byte?

- A) 1
- B) 2
- C) 4
- D) 8

**Answer: B**
**Explanation:** 1 byte = 8 bits = 2 hex digits (since each hex digit = 4 bits). For example, byte value 255 = binary 11111111 = hexadecimal FF. This is why memory addresses and color codes (#RRGGBB) use pairs of hex digits.

---

**Q56.** The speed of a printer is measured in:

- A) MIPS
- B) DPI (Dots Per Inch) and PPM (Pages Per Minute)
- C) MHz
- D) Baud rate

**Answer: B**
**Explanation:** Printer speed is measured in PPM (Pages Per Minute) for how fast it prints, and DPI (Dots Per Inch) for print quality/resolution. DPI measures the number of dots printed per inch — higher DPI = sharper output.

---

**Q57.** Which type of computer fits on a desk or can be portable (laptop)?

- A) Mainframe
- B) Supercomputer
- C) Microcomputer
- D) Minicomputer

**Answer: C**
**Explanation:** Microcomputers (personal computers) are designed for individual use — desktops, laptops, tablets, smartphones. Minicomputers are mid-range systems used by departments. Mainframes handle large-scale transactions. Supercomputers are the most powerful.

---

**Q58.** What is the binary addition of 1 + 1?

- A) 2
- B) 10 (binary)
- C) 11 (binary)
- D) 0

**Answer: B**
**Explanation:** In binary: 1 + 1 = 10 (write 0, carry 1). Binary addition rules: 0+0=0, 0+1=1, 1+0=1, 1+1=10 (decimal 2 = binary 10). The carry is propagated just like in decimal addition.

---

**Q59.** Which of the following is an example of optical storage?

- A) Hard Disk Drive
- B) USB Flash Drive
- C) DVD/Blu-ray disc
- D) RAM

**Answer: C**
**Explanation:** Optical storage uses laser light to read and write data. Examples: CD, DVD, Blu-ray. Magnetic storage: HDD. Flash/electronic storage: USB drives, SSDs. Optical discs are used for distributing software, movies, and backups.

---

**Q60.** What does the term "bit" stand for?

- A) Binary Digit
- B) Binary Interface Terminal
- C) Basic Information Token
- D) Byte Internal Terminal

**Answer: A**
**Explanation:** "Bit" stands for Binary Digit — the smallest unit of digital information. A bit can hold either 0 or 1. All digital data (numbers, text, images, audio, video) is represented as combinations of bits. 8 bits = 1 byte.

---
*End of MCQ Set — Computer Fundamentals | 60 Questions*
