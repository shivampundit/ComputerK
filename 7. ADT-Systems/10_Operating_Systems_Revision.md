# [Back to Index](README.md)

# 💻 OPERATING SYSTEMS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. OS Fundamentals & Types
2. Process Management & Scheduling
3. Process Synchronization
4. Deadlocks
5. Memory Management
6. Virtual Memory & Paging
7. File Systems
8. I/O Management & Storage

---

# 🏛️ MODULE 1: OS FUNDAMENTALS & TYPES

## 1.1 Operating System Functions
- **Resource Manager:** CPU, Memory, I/O, Storage.
- **Interface:** Between hardware and user/applications.
- **Services:** Process management, memory management, file systems, I/O, security.

## 1.2 OS Types

| Type | Feature | Examples |
|------|---------|---------|
| **Batch** | Jobs in batches; no interaction | IBM OS/360 |
| **Multiprogramming** | Multiple jobs in memory; switch on I/O | Early Unix |
| **Time-Sharing** | CPU switches rapidly; illusion of concurrency | Unix, Windows |
| **Real-Time (RTOS)** | Hard/soft timing deadlines | VxWorks, FreeRTOS |
| **Distributed** | Multiple nodes as one system | Google's Borg, Amoeba |
| **Embedded** | Resource-constrained devices | Android (kernel), iOS |
| **Mobile** | Touch-based, power-efficient | Android, iOS |

## 1.3 Kernel Types

| Type | Services In | Performance | Stability | Example |
|------|------------|-------------|-----------|---------|
| **Monolithic** | Kernel space | Fast (no context switch) | Less stable | Linux, Unix |
| **Microkernel** | User space (IPC, scheduling, memory in kernel) | Slower (message passing) | Very stable | Minix, QNX, L4 |
| **Hybrid** | Mix | Balanced | Balanced | Windows NT, macOS XNU |
| **Exokernel** | Minimal; expose hardware | Maximum | Complex | Research only |

---

### MCQs — Section 1

## Q1. In a microkernel architecture, most OS services run in:
A. Kernel space  
B. User space  
C. Hardware directly  
D. Disk

> **Correct Option: B**
> **Explanation:** Microkernel keeps minimal functionality in kernel (IPC, basic scheduling); other services (file system, drivers) run as user-space processes.

---

# ⚙️ MODULE 2: PROCESS MANAGEMENT & SCHEDULING

## 2.1 Process vs Thread

| Aspect | Process | Thread |
|--------|---------|--------|
| Definition | Program in execution | Lightweight process; unit of execution |
| Memory | Own address space | Shares process address space |
| Context switch | Expensive | Cheap |
| Communication | IPC needed | Shared memory (direct) |
| Creation time | Slow | Fast |
| Isolation | High | Low |

## 2.2 Process States (5-State Model)
```
      New
       ↓ (admitted)
     Ready ←──────── (I/O complete / event done)
       ↓↑ (scheduled / preempted)
    Running ──────→ Waiting/Blocked (I/O request)
       ↓ (exit)
  Terminated
```

## 2.3 CPU Scheduling Algorithms

| Algorithm | Type | Key Feature | Problem |
|-----------|------|-------------|---------|
| **FCFS** | Non-preemptive | First arrived, first served | Convoy effect |
| **SJF** | Non-preemptive | Shortest burst first; optimal avg WT | Starvation; need future knowledge |
| **SRTF** | Preemptive | Shortest remaining time first | Context switch overhead |
| **Round Robin (RR)** | Preemptive | Time quantum q; fair | Large q → FCFS; small q → overhead |
| **Priority** | Both | By priority number | Starvation (solved by Aging) |
| **Multilevel Queue** | Multiple queues | Each queue has own algorithm | Rigid |
| **Multilevel Feedback Queue** | Adaptive | Processes move between queues | Complex |

## 2.4 Scheduling Formulas

| Metric | Formula |
|--------|---------|
| **Turnaround Time (TAT)** | Completion Time (CT) − Arrival Time (AT) |
| **Waiting Time (WT)** | TAT − Burst Time (BT) |
| **Response Time** | Time of first CPU allocation − AT |
| **Throughput** | Number of processes / Total time |

---

### MCQs — Section 2

## Q2. Which scheduling algorithm has minimum average waiting time for a set of processes?
A. FCFS  
B. Round Robin  
C. SJF (Non-preemptive)  
D. Priority Scheduling

> **Correct Option: C**
> **Explanation:** SJF minimizes average waiting time — it is optimal for minimizing average waiting time for a given set of processes.

## Q3. The "Convoy Effect" in FCFS scheduling refers to:
A. Too many context switches  
B. Short processes waiting for a long process to finish  
C. CPU starvation of high priority processes  
D. Memory fragmentation

> **Correct Option: B**
> **Explanation:** In FCFS, a CPU-bound process with long burst time causes all shorter processes behind it to wait — the convoy effect.

---

# 🔄 MODULE 3: PROCESS SYNCHRONIZATION

## 3.1 Critical Section Problem
- **Critical Section:** Code segment accessing shared resource.
- **Requirements for solution:**
  1. **Mutual Exclusion:** Only one process in CS at a time.
  2. **Progress:** Decision to enter CS shouldn't be postponed indefinitely.
  3. **Bounded Waiting:** Limit on times others can enter before waiting process gets in.

## 3.2 Synchronization Primitives

| Primitive | Type | Operations |
|-----------|------|------------|
| **Mutex (Lock)** | Binary | lock() / unlock() |
| **Binary Semaphore** | 0 or 1 | wait(P) / signal(V) |
| **Counting Semaphore** | 0 to N | wait(P) / signal(V) |
| **Monitor** | High-level | synchronized methods; condition variables |
| **Spinlock** | Busy-wait | Spin until lock acquired |

## 3.3 Classic Synchronization Problems

| Problem | Shared Resources | Solution |
|---------|-----------------|---------|
| **Producer-Consumer** | Bounded buffer | Semaphore: empty, full, mutex |
| **Readers-Writers** | Shared database | Semaphore: reader count, write lock |
| **Dining Philosophers** | Forks (5 for 5 philosophers) | Semaphore / Monitor |

## 3.4 Semaphore Operations
- **wait(S) / P(S):** if S > 0 then S-- else block.
- **signal(S) / V(S):** S++; wake up blocked process if any.
- **wait = P = acquire; signal = V = release**

---

### MCQs — Section 3

## Q4. Which synchronization problem involves N processes sharing N resources in circular manner?
A. Producer-Consumer  
B. Readers-Writers  
C. Dining Philosophers  
D. Sleeping Barber

> **Correct Option: C**
> **Explanation:** Dining Philosophers: 5 philosophers, 5 forks (shared resources) between them — classic deadlock/starvation problem.

## Q5. A binary semaphore can be used as:
A. Resource counter  
B. A mutex lock  
C. Condition variable  
D. Interrupt handler

> **Correct Option: B**
> **Explanation:** Binary semaphore (values 0 or 1) behaves like a mutual exclusion lock — used to protect critical sections.

---

# 💀 MODULE 4: DEADLOCKS

## 4.1 Coffman Conditions (All 4 must hold for deadlock)
1. **Mutual Exclusion:** Resource held in non-shareable mode.
2. **Hold and Wait:** Process holds resource while waiting for another.
3. **No Preemption:** Resources cannot be forcibly taken away.
4. **Circular Wait:** Circular chain P1→R1→P2→R2→P1.

## 4.2 Deadlock Handling Strategies

| Strategy | Approach | How |
|----------|---------|-----|
| **Prevention** | Ensure at least one Coffman condition can't hold | Resource ordering, request all at once |
| **Avoidance** | Ensure system never enters unsafe state | Banker's Algorithm |
| **Detection** | Allow deadlock, then detect and recover | Resource Allocation Graph (RAG) |
| **Ignorance** | Do nothing | Ostrich algorithm (Windows, Unix) |

## 4.3 Banker's Algorithm
- **For avoidance:** Checks if granting a resource request keeps system in **safe state**.
- **Safe State:** There exists a sequence where all processes can finish.
- **Data structures:** Available, Max, Allocation, Need (= Max − Allocation).
- **Algorithm:** Try to find a process whose Need ≤ Available; simulate completion; repeat.

## 4.4 Resource Allocation Graph (RAG)
- **Request Edge:** Process → Resource (process requests).
- **Assignment Edge:** Resource → Process (resource allocated).
- **Cycle with single-instance resources → Deadlock.**
- **Cycle with multi-instance resources → Possible deadlock (not guaranteed).**

---

### MCQs — Section 4

## Q6. Banker's Algorithm is used for:
A. Deadlock detection  
B. Deadlock prevention  
C. Deadlock avoidance  
D. Deadlock recovery

> **Correct Option: C**
> **Explanation:** Banker's Algorithm avoids deadlock by checking if a resource request leads to an unsafe state before granting it.

## Q7. Which Coffman condition can be broken by making resources preemptible?
A. Mutual Exclusion  
B. Hold and Wait  
C. No Preemption  
D. Circular Wait

> **Correct Option: C**
> **Explanation:** Breaking "No Preemption" means resources can be forcibly taken from processes — prevents deadlock but may cause starvation.

---

# 💾 MODULE 5: MEMORY MANAGEMENT

## 5.1 Memory Allocation Strategies

| Strategy | Description | Fragmentation |
|----------|-------------|---------------|
| **First Fit** | Allocate first hole large enough | External |
| **Best Fit** | Allocate smallest sufficient hole | External (many small holes) |
| **Worst Fit** | Allocate largest hole | External |
| **Next Fit** | Like first fit, start from last allocated position | External |

## 5.2 Fragmentation Types
- **External Fragmentation:** Total memory enough but not contiguous. Solved by **compaction**.
- **Internal Fragmentation:** Allocated block larger than requested. Common in fixed partitioning.

## 5.3 Memory Allocation Techniques

| Technique | Description | Fragmentation | Notes |
|-----------|-------------|---------------|-------|
| **Fixed Partitioning** | Memory divided into fixed blocks | Internal | Simple, outdated |
| **Dynamic Partitioning** | Allocate exactly what's needed | External | Requires compaction |
| **Paging** | Fixed-size frames; no external frag | Internal (last page) | Used today |
| **Segmentation** | Variable-size segments (code, data, stack) | External | Logical view |
| **Segmented Paging** | Combines both | Minimal | Used in x86 |

## 5.4 Address Translation in Paging
- **Logical Address** = Page Number (p) + Page Offset (d)
- **Physical Address** = Frame Number (f) + Offset (d)
- **Page Table:** Maps p → f.
- **Page Size = Frame Size** (power of 2, typically 4KB).
- **Page Table Entry:** Frame number + valid bit + protection bits + dirty bit + reference bit.

---

### MCQs — Section 5

## Q8. Internal fragmentation occurs in:
A. Dynamic partitioning  
B. Best-fit allocation  
C. Fixed-size partitioning and paging  
D. Segmentation

> **Correct Option: C**
> **Explanation:** Internal fragmentation occurs when allocated space is slightly larger than requested (unused space inside allocated block) — common in fixed partitioning and paging.

---

# 📑 MODULE 6: VIRTUAL MEMORY & PAGING

## 6.1 Virtual Memory Concepts
- **Virtual Memory:** Allows programs larger than physical RAM; gives each process illusion of large, private address space.
- **Demand Paging:** Pages loaded into RAM only when needed.
- **Page Fault:** Accessing page not in RAM → OS loads from disk (swap space).

## 6.2 Page Replacement Algorithms

| Algorithm | How | Optimal? | Notes |
|-----------|-----|----------|-------|
| **FIFO** | Replace oldest page in memory | ❌ | Simple; Belady's anomaly (more frames → more faults) |
| **OPT (Optimal)** | Replace page not used for longest time in future | ✅ Best | Not implementable (future unknown); benchmark |
| **LRU** | Replace page unused for longest time in past | Close to OPT | Hard to implement exactly; counter or stack |
| **LFU** | Replace least frequently used | Moderate | May replace recently-needed page |
| **Clock (Second Chance)** | FIFO + reference bit | Good practical | Approximates LRU |
| **MRU** | Replace most recently used | ❌ | Specific workloads |

## 6.3 Thrashing
- **Definition:** Process spends more time paging than executing.
- **Cause:** Too many processes → too little frames per process → constant page faults.
- **Solution:** Working Set Model; load control; reduce degree of multiprogramming.

## 6.4 TLB & Multi-level Page Tables
- **TLB (Translation Lookaside Buffer):** Cache for page table; avoids memory access for translation.
- **TLB Hit:** Physical address found in TLB → fast.
- **TLB Miss:** Must access page table in memory → slow.
- **Multi-level Page Table:** Hierarchy to reduce page table size for large address spaces.
- **Inverted Page Table:** One entry per physical frame; reduces memory for page table.

---

### MCQs — Section 6

## Q9. Belady's anomaly states that:
A. More frames always reduce page faults  
B. FIFO may cause more page faults with more memory frames  
C. LRU always causes fewer faults than OPT  
D. Thrashing is reduced by adding more frames

> **Correct Option: B**
> **Explanation:** Belady's anomaly: FIFO can experience MORE page faults when given MORE memory frames — counterintuitive. Does not affect LRU or OPT.

## Q10. Working Set Model in virtual memory prevents:
A. External fragmentation  
B. Internal fragmentation  
C. Thrashing  
D. Page table growth

> **Correct Option: C**
> **Explanation:** Working Set Model tracks pages a process uses in a time window; ensures a process has its working set in memory, preventing thrashing.

---

# 📁 MODULE 7: FILE SYSTEMS

## 7.1 File System Concepts
- **File:** Named collection of data stored on disk.
- **File Attributes:** Name, Type, Size, Location, Access Control, Timestamps.
- **Directory:** Container for files/subdirectories.

## 7.2 File Allocation Methods

| Method | Description | Pros | Cons |
|--------|-------------|------|------|
| **Contiguous** | File occupies consecutive blocks | Fast access (sequential + random) | External fragmentation |
| **Linked (Chained)** | Each block has pointer to next | No external fragmentation | Slow random access |
| **Indexed** | Index block with all block pointers | Random access; no fragmentation | Index block overhead |
| **Inode (Unix)** | Direct + indirect + double indirect pointers | Flexible, scalable | Complex |

## 7.3 Disk Scheduling Algorithms

| Algorithm | Strategy | Seek optimization |
|-----------|----------|-------------------|
| **FCFS** | Service in arrival order | None |
| **SSTF** | Shortest Seek Time First | Good but starvation |
| **SCAN (Elevator)** | Move in one direction, then reverse | Good |
| **C-SCAN** | Move one direction; jump to start; repeat | More uniform wait |
| **LOOK** | Like SCAN but reverses at last request | Better than SCAN |
| **C-LOOK** | Like C-SCAN but stops at last request | Best practical |

## 7.4 File System Types

| File System | OS | Key Feature |
|-------------|-----|-------------|
| **FAT32** | Windows (legacy) | Simple; max 4GB file |
| **NTFS** | Windows | Journaling; ACLs; large files |
| **ext4** | Linux | Journaling; large volumes |
| **APFS** | macOS | Copy-on-write; encryption |
| **ZFS** | Solaris/Linux | Pooled storage; integrity checking |
| **Btrfs** | Linux | Copy-on-write; snapshots |

---

### MCQs — Section 7

## Q11. Which disk scheduling algorithm is fairest (no starvation)?
A. SSTF  
B. FCFS  
C. SCAN  
D. LOOK

> **Correct Option: B**
> **Explanation:** FCFS serves requests in order; no starvation. SSTF may starve far requests; SCAN gives bounded wait.

---

# 🔌 MODULE 8: I/O MANAGEMENT & STORAGE

## 8.1 I/O Subsystem Goals
- **Device Independence:** Programs work regardless of device type.
- **Error Handling:** Handle device errors gracefully.
- **Buffering:** Smooth speed differences between devices and CPU.

## 8.2 RAID Levels

| RAID Level | Name | Min Drives | Redundancy | Performance |
|-----------|------|-----------|-----------|-------------|
| **RAID 0** | Striping | 2 | None | Best read/write |
| **RAID 1** | Mirroring | 2 | Full copy | Good read; write = single |
| **RAID 5** | Striping + distributed parity | 3 | 1 drive failure | Good read; write penalty |
| **RAID 6** | Striping + 2 parity | 4 | 2 drive failures | Better than RAID 5 |
| **RAID 10** | Mirror + Stripe | 4 | 1 per mirror pair | Best of RAID 1+0 |

## 8.3 Storage Types

| Type | Technology | Speed | Persistence |
|------|-----------|-------|-------------|
| **Register** | SRAM flip-flop | Fastest | Volatile |
| **Cache (L1-L3)** | SRAM | Very fast | Volatile |
| **RAM (DRAM)** | Capacitor cells | Fast | Volatile |
| **SSD** | NAND Flash | Fast | Non-volatile |
| **HDD** | Magnetic disk | Slow | Non-volatile |
| **Optical (CD/DVD/Blu-ray)** | Laser | Slow | Non-volatile |
| **Tape** | Magnetic tape | Very slow | Non-volatile; archival |

---

### MCQs — Section 8

## Q12. RAID 0 provides:
A. Fault tolerance through mirroring  
B. High performance through striping, but no redundancy  
C. Protection against two drive failures  
D. Distributed parity across drives

> **Correct Option: B**
> **Explanation:** RAID 0 stripes data across multiple drives for performance but provides NO redundancy — any single drive failure loses all data.

## Q13. Which RAID level can survive the failure of 2 drives simultaneously?
A. RAID 1  
B. RAID 5  
C. RAID 6  
D. RAID 0

> **Correct Option: C**
> **Explanation:** RAID 6 uses two independent parity blocks, allowing it to tolerate the loss of any two drives simultaneously.

---

*End of Topic 10 — Operating Systems*  
*[← Back to Index](README.md)*
