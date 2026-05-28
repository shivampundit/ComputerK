# 🖥️ Subject 2: Operating Systems
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Concepts, algorithms, state diagrams, comparisons

---

## 📑 Table of Contents
1. [Introduction to Operating Systems](#1-introduction-to-operating-systems)
2. [Types of Operating Systems](#2-types-of-operating-systems)
3. [Process Management](#3-process-management)
4. [Process Scheduling Algorithms](#4-process-scheduling-algorithms)
5. [Threads](#5-threads)
6. [Process Synchronization](#6-process-synchronization)
7. [Deadlocks](#7-deadlocks)
8. [Memory Management](#8-memory-management)
9. [Virtual Memory](#9-virtual-memory)
10. [File System](#10-file-system)
11. [I/O Management](#11-io-management)
12. [Quick-Fire MCQ Facts](#12-quick-fire-mcq-facts)

---

## 1. Introduction to Operating Systems

An **Operating System (OS)** is system software that:
- Acts as an **interface** between the user and hardware
- Manages all hardware and software **resources**
- Provides services to application programs

### OS Functions

| Function | Description |
|---|---|
| **Process Management** | Creates, schedules, and terminates processes |
| **Memory Management** | Allocates and deallocates memory to processes |
| **File Management** | Organizes files into directories; handles read/write |
| **I/O Management** | Controls all I/O devices via drivers |
| **Security** | Protects system resources from unauthorized access |
| **Error Detection** | Monitors hardware for errors |
| **Networking** | Manages network connections and communication |

### OS as Resource Manager

```
┌─────────────────────────────────────────────────┐
│                   APPLICATIONS                   │
├─────────────────────────────────────────────────┤
│              OPERATING SYSTEM                    │
│  ┌────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │Process │  │  Memory  │  │  File System      │ │
│  │Manager │  │ Manager  │  │  Manager          │ │
│  └────────┘  └──────────┘  └──────────────────┘ │
├─────────────────────────────────────────────────┤
│         HARDWARE (CPU, RAM, Disk, I/O)           │
└─────────────────────────────────────────────────┘
```

### Kernel vs Shell

| Component | Role |
|---|---|
| **Kernel** | Core of OS; directly manages hardware; runs in privileged (kernel) mode |
| **Shell** | Interface between user and kernel; takes commands (CLI or GUI) |

### Kernel Types

| Type | Description | Example |
|---|---|---|
| **Monolithic Kernel** | All OS services in one large block in kernel space | Linux, Unix |
| **Microkernel** | Minimal kernel; most services in user space | Minix, QNX |
| **Hybrid Kernel** | Mix of monolithic and microkernel | Windows NT, macOS XNU |
| **Exokernel** | Minimal abstractions; maximum application control | Research OS |

---

## 2. Types of Operating Systems

### Classification Table

| Type | Description | Example | Key Feature |
|---|---|---|---|
| **Batch OS** | Groups similar jobs; processes without user interaction | IBM OS/360 | No direct CPU-user interaction; jobs spooled |
| **Multiprogramming OS** | Multiple programs in memory; CPU switches on I/O wait | OS/360 MFT | Maximizes CPU utilization |
| **Multitasking (Time-Sharing) OS** | Multiple users/tasks share CPU via time slices | Unix, Linux | Response time focus; interactive |
| **Multiprocessing OS** | Multiple CPUs; parallel execution | Windows Server, Linux | Throughput; reliability |
| **Real-Time OS (RTOS)** | Guaranteed response within strict time limits | VxWorks, FreeRTOS | Deterministic timing |
| **Distributed OS** | Multiple networked machines appear as one | Amoeba, Plan 9 | Resource sharing across network |
| **Embedded OS** | Runs on embedded hardware; limited resources | Android, iOS, RTOS | Minimal footprint |
| **Network OS** | Provides networking services | Novell NetWare | File sharing, printer sharing |
| **Mobile OS** | Designed for mobile devices | Android, iOS | Battery, touch, sensors |

### Batch vs Time-Sharing

| Feature | Batch OS | Time-Sharing OS |
|---|---|---|
| User Interaction | None during execution | Interactive |
| Response Time | High (hours/days) | Low (milliseconds–seconds) |
| CPU Use | Efficient | Shared among users |
| Job Priority | FCFS order | Priority-based |
| Example | Payroll processing | Unix, Linux terminals |

### Real-Time OS Types

| Type | Description | Use Case |
|---|---|---|
| **Hard RTOS** | Missing a deadline = system failure | Aircraft control, pacemakers |
| **Soft RTOS** | Missing a deadline = degraded performance (acceptable) | Video streaming, gaming |

---

## 3. Process Management

### What is a Process?

A **process** is a **program in execution**. It includes:
- Program code (text section)
- Current activity (program counter, registers)
- Stack (function calls, local variables)
- Heap (dynamic memory allocation)
- Data section (global variables)

### Process vs Program

| Feature | Program | Process |
|---|---|---|
| Nature | Passive (stored on disk) | Active (in execution) |
| Exists | On disk (file) | In memory |
| Multiple instances | One copy on disk | Multiple processes from same program |
| Resources | None | Has CPU, memory, I/O allocated |

### Process States

```
                    ┌─────────────────┐
                    │      NEW        │
                    │  (Process being │
                    │   created)      │
                    └────────┬────────┘
                             │ Admitted
                             ▼
┌──────────┐   Scheduled  ┌──────────┐   I/O request  ┌──────────┐
│  READY   │─────────────▶│ RUNNING  │───────────────▶│ WAITING  │
│ (Waiting │◀─────────────│ (On CPU) │                │(Blocked) │
│ for CPU) │  Preempted   └──────────┘◀───────────────└──────────┘
└──────────┘                   │          I/O complete
                               │ Exit
                               ▼
                        ┌──────────┐
                        │TERMINATED│
                        │(Zombie)  │
                        └──────────┘
```

### Process States Explained

| State | Description |
|---|---|
| **New** | Process being created |
| **Ready** | Process in memory, waiting for CPU |
| **Running** | Process currently being executed by CPU |
| **Waiting/Blocked** | Process waiting for I/O or an event |
| **Terminated** | Process has finished execution |
| **Zombie** | Process finished but entry still in process table |

### Process Control Block (PCB)

The OS maintains a **PCB** for each process:

| PCB Field | Content |
|---|---|
| Process ID (PID) | Unique identifier |
| Process State | New/Ready/Running/Waiting/Terminated |
| Program Counter | Address of next instruction |
| CPU Registers | Values of all registers |
| Memory Limits | Base and bound registers |
| I/O Status | Open files, I/O devices |
| Priority | Scheduling priority |
| Accounting Info | CPU time used, time limits |

### Context Switch

When CPU switches from one process to another:
1. Save state of current process into its PCB
2. Load state of new process from its PCB
3. Resume new process

> **Context switch is pure overhead** — no useful work is done during switching.

---

## 4. Process Scheduling Algorithms

### Scheduling Criteria

| Criterion | Goal | Optimize |
|---|---|---|
| **CPU Utilization** | Keep CPU as busy as possible | Maximize |
| **Throughput** | Number of processes completed per unit time | Maximize |
| **Turnaround Time** | Total time from submission to completion | Minimize |
| **Waiting Time** | Time spent in ready queue | Minimize |
| **Response Time** | Time from request to first response | Minimize |

### Key Formulas

```
Turnaround Time (TAT) = Completion Time − Arrival Time
Waiting Time (WT)     = Turnaround Time − Burst Time
Response Time         = First CPU time − Arrival Time
```

### 1. FCFS — First Come First Served

- **Non-preemptive**: Process runs until completion
- Simplest scheduling algorithm
- **Convoy Effect**: Long process delays all shorter ones

```
Example: Processes arrive: P1(BT=24), P2(BT=3), P3(BT=3) at time 0
Gantt: |─── P1 ───|─P2─|─P3─|
       0          24   27   30

WT: P1=0, P2=24, P3=27 → Avg WT = 17 ms
```

### 2. SJF — Shortest Job First

- **Non-preemptive**: Selects process with smallest burst time
- Optimal for minimum average waiting time (if all arrive simultaneously)
- Problem: Cannot know burst time in advance (must estimate)

```
Example: P1(BT=6), P2(BT=2), P3(BT=8), P4(BT=3) all arrive at 0
SJF Order: P2(2) → P4(3) → P1(6) → P3(8)
WT: P2=0, P4=2, P1=5, P3=11 → Avg WT = 4.5 ms
Compare FCFS Avg WT = 10.25 ms
```

### 3. SRTF — Shortest Remaining Time First (Preemptive SJF)

- **Preemptive** version of SJF
- When a new process arrives with shorter remaining burst time, current process is preempted

```
Example:
P1 arrives at 0 (BT=8), P2 arrives at 1 (BT=4), P3 arrives at 2 (BT=9)
Time 0: P1 runs (remaining=8)
Time 1: P2 arrives (BT=4 < P1 remaining=7) → P2 preempts P1
Time 5: P2 finishes, P1 resumes (remaining=7)
...
```

### 4. Round Robin (RR)

- **Preemptive**: Each process gets a fixed time quantum (q)
- After quantum expires → process goes back to ready queue
- Best for time-sharing systems

```
Time Quantum = 4ms
Processes: P1(BT=24), P2(BT=3), P3(BT=3)

Gantt: |P1|P2|P3|P1|P1|P1|P1|P1|
       0  4  7  10 14 18 22 26 30

WT: P1=6, P2=4, P3=7 → Avg WT = 5.67 ms
```

> **Smaller quantum → more context switches (overhead)**  
> **Larger quantum → approaches FCFS**

### 5. Priority Scheduling

- Each process assigned a priority number
- CPU allocated to highest priority process
- **Starvation problem**: Low-priority processes may never execute
- **Solution: Aging** — gradually increase priority of waiting processes

| Type | Description |
|---|---|
| **Preemptive** | New higher-priority process preempts current |
| **Non-preemptive** | Current process runs to completion |
| **Lower number = Higher priority** (convention in most OS) | |

### Scheduling Algorithm Comparison

| Algorithm | Preemptive | Starvation | Optimal? | Key Issue |
|---|---|---|---|---|
| **FCFS** | No | No | No | Convoy effect |
| **SJF** | No | Yes (long jobs) | Yes (avg WT, all arrive together) | Burst time unknown |
| **SRTF** | Yes | Yes | Yes (avg WT) | High overhead |
| **Round Robin** | Yes | No | No (more context switches) | Quantum size choice |
| **Priority** | Both | Yes (low priority) | No | Starvation |
| **MLQS** | Both | Yes | No | Complex |

### Multilevel Queue Scheduling (MLQS)

```
SYSTEM PROCESSES     → Queue 1 (Highest Priority, RR q=8)
INTERACTIVE PROCESSES→ Queue 2 (RR q=16)
BATCH PROCESSES      → Queue 3 (FCFS, Lowest Priority)
```

---

## 5. Threads

### Process vs Thread

| Feature | Process | Thread |
|---|---|---|
| Definition | Program in execution | Lightweight unit of process execution |
| Memory | Separate address space | Shares process address space |
| Resources | Own resources | Shares code, data, files of process |
| Creation | Heavy (expensive) | Light (less overhead) |
| Communication | IPC (slow) | Direct shared memory (fast) |
| Context Switch | Expensive | Cheap |

### Thread Structure

```
┌─────────────────────────────────────────────────┐
│                   PROCESS                        │
│  ┌────────────────────────────────────────────┐ │
│  │ Code | Data | Files | Heap (SHARED)         │ │
│  └────────────────────────────────────────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Thread 1 │  │ Thread 2 │  │ Thread 3 │      │
│  │ Stack    │  │ Stack    │  │ Stack    │      │
│  │ Registers│  │ Registers│  │ Registers│      │
│  │ PC       │  │ PC       │  │ PC       │      │
│  └──────────┘  └──────────┘  └──────────┘      │
└─────────────────────────────────────────────────┘
```

### Types of Threads

| Type | Description | Managed by |
|---|---|---|
| **User-Level Threads (ULT)** | Managed by user-level thread library; kernel unaware | User thread library |
| **Kernel-Level Threads (KLT)** | Managed by OS kernel | Operating System |

### Multithreading Models

| Model | Mapping | Pros | Cons |
|---|---|---|---|
| **Many-to-One** | Many ULTs → 1 KLT | Simple | One ULT blocks → all block |
| **One-to-One** | Each ULT → 1 KLT | True parallelism | Overhead; limited threads |
| **Many-to-Many** | Many ULTs → Many KLTs | Best of both | Complex |

### Benefits of Threads

- **Responsiveness**: UI thread stays responsive while worker threads process
- **Resource Sharing**: Threads share memory; easier communication
- **Economy**: Thread creation faster than process creation
- **Scalability**: Multiple threads can run on multiple CPUs

---

## 6. Process Synchronization

### The Critical Section Problem

When multiple processes access **shared resources**, race conditions can occur.

```
Critical Section: The code segment that accesses shared resources

Structure of a process:
do {
    ENTRY SECTION          // Request permission to enter CS
    CRITICAL SECTION       // Access shared resource
    EXIT SECTION           // Release permission
    REMAINDER SECTION      // Non-critical work
} while(true);
```

### Requirements for Critical Section Solution

| Requirement | Description |
|---|---|
| **Mutual Exclusion** | Only ONE process in CS at a time |
| **Progress** | If no process in CS, selection of next process cannot be postponed indefinitely |
| **Bounded Waiting** | A process must not wait indefinitely to enter CS |

### Synchronization Mechanisms

#### 1. Semaphores

```
Two types:
- Counting Semaphore: Integer value; can be any non-negative integer
- Binary Semaphore (Mutex): Value is 0 or 1 only

Operations:
wait(S) / P(S):        signal(S) / V(S):
  while S ≤ 0: busy    S = S + 1
  S = S - 1

S=1 (free): process can enter   S=0 (busy): process must wait
```

#### 2. Mutex (Mutual Exclusion Lock)

- Lock/Unlock mechanism
- Only the thread that acquired the lock can release it (unlike semaphore)

#### 3. Monitor

- High-level synchronization construct
- Only one process active in monitor at a time
- Condition variables: `wait()` and `signal()`

### Classic Synchronization Problems

| Problem | Description | Solution |
|---|---|---|
| **Producer-Consumer** | Producer produces, Consumer consumes shared buffer | Semaphores (empty, full, mutex) |
| **Readers-Writers** | Multiple readers can read simultaneously; only one writer | Semaphore with reader priority |
| **Dining Philosophers** | 5 philosophers, 5 forks; need 2 forks to eat | Various solutions (Chandy-Misra, etc.) |
| **Sleeping Barber** | Barber sleeps when no customers; waiting room of limited size | Semaphores |

### Deadlock vs Starvation vs Livelock

| Condition | Description |
|---|---|
| **Deadlock** | Processes waiting for each other; none can proceed |
| **Starvation** | A process waits indefinitely because others keep getting priority |
| **Livelock** | Processes keep changing state in response to each other but make no progress |

---

## 7. Deadlocks

### Conditions for Deadlock (Coffman's 4 Conditions)

All 4 must hold simultaneously:

| Condition | Description |
|---|---|
| **Mutual Exclusion** | At least one resource is non-shareable (held by one process at a time) |
| **Hold and Wait** | A process holds a resource while waiting to acquire more |
| **No Preemption** | Resources cannot be forcibly taken; only released voluntarily |
| **Circular Wait** | A circular chain of processes where each waits for a resource held by the next |

```
Circular Wait Diagram:
P1 → holds R1, waiting for R2
P2 → holds R2, waiting for R1
→ DEADLOCK!
```

### Resource Allocation Graph (RAG)

```
Symbols:
  □ = Resource  (with dots = instances)
  ○ = Process
  → = Request edge (Process → Resource): process wants resource
  → = Assignment edge (Resource → Process): resource given to process

DEADLOCK = Cycle in RAG (for single instance resources)
For multiple instances: cycle is necessary but NOT sufficient
```

### Deadlock Handling Methods

| Method | Description | When Used |
|---|---|---|
| **Prevention** | Eliminate one of the 4 Coffman conditions | Design time |
| **Avoidance** | Use algorithms (Banker's) to avoid unsafe states | Runtime |
| **Detection & Recovery** | Detect deadlock; then recover | Runtime |
| **Ignorance (Ostrich)** | Ignore deadlocks (restart if they occur) | Used in most OS (Windows, Linux) |

### Deadlock Prevention Strategies

| Condition to Eliminate | Strategy |
|---|---|
| Mutual Exclusion | Make resources shareable (not always possible) |
| Hold and Wait | Process must request all resources at once before starting |
| No Preemption | If process can't get resource, release what it holds and retry |
| Circular Wait | Impose total ordering on resources; acquire in order |

### Banker's Algorithm (Deadlock Avoidance)

Used when a new process requests resources — determines if granting will lead to safe state.

```
Key Concepts:
- Safe State: There exists a safe sequence of process execution
- Unsafe State: No guarantee of completing all processes

Data Structures:
- Available[m]: Available instances of each resource
- Max[n×m]: Max demand of each process
- Allocation[n×m]: Currently allocated resources
- Need[n×m]: Remaining need = Max - Allocation

Safety Algorithm:
1. Find an unfinished process Pi where Need[i] ≤ Available
2. If found: "finish" Pi, add its Allocation back to Available
3. Repeat until all finished (SAFE) or no such Pi found (UNSAFE)
```

### Deadlock Detection & Recovery

**Detection:** Use RAG or a detection algorithm (similar to safety algorithm)

**Recovery options:**
- **Process Termination**: Abort all deadlocked processes OR abort one at a time
- **Resource Preemption**: Take resources from one process and give to another

---

## 8. Memory Management

### Goals of Memory Management

- Allocate memory to processes
- Free memory when process terminates
- Protect processes from each other
- Allow sharing where needed

### Contiguous Memory Allocation

```
┌─────────────┐
│  OS         │
├─────────────┤
│  Process 1  │  ← Base register to Limit register
│  (Partition)│
├─────────────┤
│  Process 2  │
├─────────────┤
│     FREE    │  ← Hole / Fragment
└─────────────┘
```

### Memory Allocation Strategies (for holes)

| Strategy | How it Works | Pros | Cons |
|---|---|---|---|
| **First Fit** | Allocate first hole big enough | Fast | External fragmentation |
| **Best Fit** | Allocate smallest hole that fits | Less wasted space | Slow; many small holes |
| **Worst Fit** | Allocate largest hole | Large leftover hole | Waste of large holes |

> **First Fit and Best Fit** are better than Worst Fit in terms of utilization.

### Fragmentation

| Type | Description | Solution |
|---|---|---|
| **External Fragmentation** | Total free memory is enough but not contiguous | Compaction |
| **Internal Fragmentation** | Allocated memory slightly larger than needed; wasted inside partition | Smaller partitions / Paging |

### Paging

Paging eliminates external fragmentation by dividing:
- **Logical address space** into fixed-size blocks called **pages**
- **Physical memory** into fixed-size blocks called **frames** (same size as pages)

```
┌──────────────────────────────────────────────────────┐
│                    PAGING                             │
│                                                       │
│  Logical Address = [Page Number | Page Offset]        │
│                           ↓                           │
│                     Page Table                        │
│                    [Page → Frame]                     │
│                           ↓                           │
│  Physical Address = [Frame Number | Page Offset]      │
└──────────────────────────────────────────────────────┘
```

### Page Table

| Page Number | Frame Number |
|---|---|
| 0 | 3 |
| 1 | 7 |
| 2 | 2 |
| 3 | 5 |

> **Logical Address:** Page 2, Offset 100 → Physical: Frame 2 × (frame size) + 100

### Address Translation with Paging

```
If page size = 2^n bytes:
Logical Address (m bits) = [Page Number (m-n bits) | Offset (n bits)]

Example: 32-bit logical address, page size = 4 KB (2^12)
Page number = 32-12 = 20 bits → 2^20 = 1M pages
Offset = 12 bits → 4 KB per page
```

### TLB (Translation Lookaside Buffer)

- Hardware cache for page table entries
- Speeds up address translation

```
Access steps with TLB:
1. Check TLB for page number
2. If TLB HIT → get frame number directly (fast)
3. If TLB MISS → access page table in memory (slow); update TLB

Effective Access Time (EAT) = α(t_TLB + t_mem) + (1-α)(t_TLB + 2t_mem)
where α = TLB hit ratio
```

### Segmentation

- Divides memory by **logical segments** (code, stack, data, heap)
- Variable-size partitions (unlike paging's fixed size)
- **Segment Table**: maps segment number to base address and limit

### Paging vs Segmentation

| Feature | Paging | Segmentation |
|---|---|---|
| Division | Fixed-size pages | Variable-size segments |
| External Fragmentation | No | Yes |
| Internal Fragmentation | Yes (last page) | No |
| View | Physical view | Programmer's logical view |
| Sharing | Harder | Easier (share code segment) |

---

## 9. Virtual Memory

### What is Virtual Memory?

- Technique that allows execution of processes not **completely** in physical memory
- Each process has a **virtual address space** larger than physical RAM
- Uses disk as extension of RAM

```
Physical RAM: 4 GB
Virtual Memory: Each process can use up to 4 TB (64-bit OS)
Actual execution: Only needed pages loaded in RAM; rest on disk
```

### Demand Paging

- Pages loaded into memory **only when needed** (on demand)
- **Page Fault**: Process accesses a page not in physical memory → OS loads it from disk

```
Page Fault Handling:
1. Hardware trap → OS takes control
2. Check if reference is valid (not NULL/illegal)
3. Find free frame in physical memory
4. Load page from disk into frame
5. Update page table
6. Restart the instruction that caused the fault
```

### Page Replacement Algorithms

When no free frame is available, a page must be replaced (evicted to disk):

#### 1. FIFO (First In First Out)

```
Replace oldest page (first loaded)
Frames: 3   Reference String: 1,2,3,4,1,2,5,1,2,3,4,5
Frame State:
1: [1,-,-] [1,2,-] [1,2,3] [4,2,3] [4,1,3] [4,1,2] [5,1,2] ...
Page Faults: 9
```

> **Belady's Anomaly**: With FIFO, increasing frames can INCREASE page faults.

#### 2. Optimal (OPT)

```
Replace the page that will NOT be used for the longest time in future
Minimum possible page faults (theoretical; requires future knowledge)
Cannot be implemented in practice; used as benchmark
```

#### 3. LRU (Least Recently Used)

```
Replace the page not used for the longest time in the past
Good approximation of OPT; widely used

Implementation:
- Counter: Tag each page access with timestamp
- Stack: Keep stack of page numbers; most recent on top
```

### Page Replacement Algorithm Comparison

| Algorithm | Page Faults | Belady's Anomaly | Practical? |
|---|---|---|---|
| **FIFO** | Most faults | Yes | Yes |
| **Optimal** | Fewest faults | No | No (theoretical) |
| **LRU** | Near optimal | No | Yes (expensive) |
| **LRU-Approx (Clock)** | Close to LRU | No | Yes (commonly used) |

### Thrashing

```
Thrashing = Process spends more time paging than executing

Cause: Too many processes with too little memory
       → Each process has very few frames
       → Frequent page faults
       → CPU busy with page faults, not real work
       → OS increases multiprogramming (makes it worse)

Solution:
- Working Set Model: Give each process enough frames for its working set
- Page Fault Frequency: If too high, allocate more frames; if too low, reduce
```

---

## 10. File System

### File System Concepts

| Term | Description |
|---|---|
| **File** | Named collection of related data on disk |
| **Directory** | Container for files and other directories |
| **Path** | Location of file in directory tree |
| **Mount** | Attach a file system to a directory tree |
| **Inode** | Data structure storing file metadata (Unix) |

### File Attributes

| Attribute | Description |
|---|---|
| Name | Human-readable identifier |
| Type | .txt, .exe, .jpg etc. |
| Location | Disk address |
| Size | Current file size |
| Permissions | Read/Write/Execute for owner/group/others |
| Timestamps | Created, modified, accessed |

### Disk Scheduling Algorithms

Minimizes disk seek time (head movement):

| Algorithm | How it works | Seek Pattern |
|---|---|---|
| **FCFS** | Service requests in arrival order | No optimization |
| **SSTF** | Service closest request first | Less movement; starvation possible |
| **SCAN (Elevator)** | Move in one direction, service all requests, then reverse | Like elevator |
| **C-SCAN** | Move in one direction only; jump to other end | Uniform wait times |
| **C-LOOK** | SCAN but only goes as far as last request | More efficient than C-SCAN |

---

## 11. I/O Management

### I/O Techniques

| Technique | Description | CPU Involvement |
|---|---|---|
| **Programmed I/O (Polling)** | CPU constantly checks device status | High (busy waiting) |
| **Interrupt-Driven I/O** | Device interrupts CPU when ready | Moderate |
| **DMA (Direct Memory Access)** | DMA controller transfers data directly; CPU free | Low |

### Interrupt Handling

```
1. I/O device finishes → sends interrupt signal to CPU
2. CPU stops current task (saves state)
3. Executes ISR (Interrupt Service Routine)
4. Restores state; continues original task
```

---

## 12. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | OS is an interface between hardware and user; kernel is its core |
| 2 | FCFS has Convoy Effect; SJF is optimal for minimum avg waiting time |
| 3 | Round Robin is best for time-sharing systems |
| 4 | Context switch saves PCB of current process; loads PCB of next |
| 5 | 4 Coffman conditions: Mutual Exclusion, Hold-Wait, No Preemption, Circular Wait |
| 6 | Banker's Algorithm avoids deadlocks; checks for safe state before allocating |
| 7 | Paging eliminates external fragmentation but causes internal fragmentation |
| 8 | TLB is hardware cache for page table — speeds up address translation |
| 9 | Page fault = page not in RAM; OS loads from disk |
| 10 | Optimal (OPT) has minimum page faults but is not practical |
| 11 | Belady's Anomaly: FIFO can have MORE page faults with MORE frames |
| 12 | Thrashing = more time paging than executing; caused by insufficient RAM |
| 13 | Semaphore: wait() decrements, signal() increments |
| 14 | Deadlock detection uses Resource Allocation Graph (RAG) |
| 15 | LRU page replacement: replace least recently used page |
| 16 | SRTF is preemptive version of SJF |
| 17 | Process states: New→Ready→Running→Waiting→Terminated |
| 18 | Aging: gradually increase priority to prevent starvation |
| 19 | Hard RTOS: missing deadline = failure; Soft RTOS: degraded performance |
| 20 | Monolithic kernel: Linux/Unix; Microkernel: Minix; Hybrid: Windows, macOS |
| 21 | TAT = Completion Time − Arrival Time; WT = TAT − Burst Time |
| 22 | First Fit and Best Fit better than Worst Fit for memory allocation |
| 23 | Critical Section requires: Mutual Exclusion, Progress, Bounded Waiting |
| 24 | Zombie process: finished but still has entry in process table |
| 25 | DMA allows I/O without CPU involvement — most efficient I/O technique |

---

*Subject 2 Complete | Next: Data Structures & Algorithms*
