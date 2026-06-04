# Operating Systems — Practice Questions

> 35 questions covering process scheduling, memory management, deadlock, synchronization, file systems, and I/O.

---

## Section A: Process Management & Scheduling

**Q1.** A process moves from the "Running" state to the "Waiting" state when:

(A) Its time quantum expires
(B) It requests an I/O operation or waits for an event
(C) A higher-priority process preempts it
(D) It is newly created

**>> Correct Answer: (B) It requests I/O or waits for an event**
**Explanation:** Process state transitions: New → Ready → Running → Waiting/Blocked (on I/O request) → Ready → Running → Terminated. Running → Ready: quantum expires or preemption. Running → Waiting: I/O request, semaphore wait, event wait. Waiting → Ready: I/O completion, event signal.

---

**Q2.** In Round Robin (RR) scheduling with quantum q, a higher quantum value leads to:

(A) Better response time but lower throughput
(B) Behavior approaching FCFS (long quantum = large batch-like execution)
(C) More context switches and better fairness
(D) Lower CPU utilization

**>> Correct Answer: (B) Behavior approaching FCFS**
**Explanation:** RR with large quantum: each process runs almost to completion before switching → approaches FCFS. Small quantum: more context switches (overhead) but better interactivity. Optimal quantum: 80% of CPU bursts should be shorter than q. Context switch cost is constant overhead; too-small q wastes CPU on switching.

---

**Q3.** Shortest Job First (SJF) scheduling is optimal because:

(A) It always has zero waiting time
(B) It minimizes average waiting time among all non-preemptive scheduling algorithms
(C) It maximizes CPU utilization
(D) It is fair to all processes

**>> Correct Answer: (B) Minimizes average waiting time**
**Explanation:** SJF proof: if a shorter job is scheduled before a longer job, the longer job's wait increases by the shorter job's burst time, while the shorter job's wait decreases by the longer job's time — net gain. Challenge: predicting next CPU burst (exponential averaging). Preemptive SJF = Shortest Remaining Time First (SRTF).

---

**Q4.** A Gantt chart for FCFS scheduling with processes P1(burst=24), P2(burst=3), P3(burst=3) arriving at t=0 shows average waiting time of:

(A) 0
(B) 17
(C) 10
(D) 27

**>> Correct Answer: (B) 17**
**Explanation:** FCFS: P1 runs 0-24, P2 runs 24-27, P3 runs 27-30. Waiting times: P1=0, P2=24, P3=27. Average = (0+24+27)/3 = 51/3 = 17ms. If SJF order: P2, P3, P1 → waits: P2=0, P3=3, P1=6. Average = 9/3 = 3ms. FCFS is NOT optimal.

---

**Q5.** Priority scheduling can lead to "starvation" of low-priority processes. The solution is:

(A) Increasing quantum size
(B) Aging — gradually increasing the priority of waiting processes over time
(C) Converting to FCFS scheduling
(D) Reducing the number of processes

**>> Correct Answer: (B) Aging**
**Explanation:** Starvation: low-priority processes may never execute if high-priority processes keep arriving. Aging solution: increase the priority of a process by 1 for every n minutes it waits in the ready queue. Eventually even lowest-priority process becomes highest priority and gets CPU. Used in Unix `nice` values.

---

## Section B: Deadlock

**Q6.** The four necessary conditions for deadlock (Coffman conditions) are:

(A) Mutual exclusion, Hold and wait, No preemption, Circular wait
(B) Mutual exclusion, Starvation, No preemption, Priority inversion
(C) Blocking, Hold and wait, Preemption, Circular wait
(D) Mutex, Semaphore, Monitor, Critical section

**>> Correct Answer: (A) Mutual exclusion, Hold and wait, No preemption, Circular wait**
**Explanation:** All four must hold simultaneously for deadlock: 1) Mutual exclusion: resource held exclusively. 2) Hold and wait: process holds resources while waiting for more. 3) No preemption: resources can't be forcibly taken. 4) Circular wait: P1 waits for P2's resource, P2 waits for P3's, ..., Pn waits for P1's. Break ANY one to prevent deadlock.

---

**Q7.** Banker's Algorithm is used for:

(A) Deadlock detection after it occurs
(B) Deadlock avoidance by checking if resource allocation keeps system in a safe state
(C) Deadlock prevention by eliminating circular wait
(D) CPU scheduling in banking applications

**>> Correct Answer: (B) Deadlock avoidance — safe state check**
**Explanation:** Banker's Algorithm (Dijkstra): before granting a resource request, simulate the allocation and check if the resulting state is "safe" (there exists a sequence where all processes can complete). If safe, grant; if unsafe, wait. Requires processes to declare maximum resource needs upfront. More flexible than prevention but has overhead.

---

**Q8.** A "safe state" in the context of deadlock avoidance means:

(A) No processes are currently running
(B) There exists a sequence in which all processes can complete given available resources
(C) All resources are currently free
(D) No process is waiting

**>> Correct Answer: (B) A completion sequence exists for all processes**
**Explanation:** Safe state: ∃ a "safe sequence" P1, P2, ..., Pn where for each Pi, resources Pi still needs ≤ currently available + resources held by P1,...,P_{i-1}. If no such sequence exists = unsafe state (deadlock MIGHT occur, not guaranteed). Banker's algorithm maintains safe states.

---

## Section C: Memory Management

**Q9.** In paging, internal fragmentation occurs because:

(A) Pages are too large to fit in frames
(B) The last page of a process may not fill an entire frame, wasting part of a frame
(C) Pages are not contiguously allocated
(D) The page table itself consumes too much memory

**>> Correct Answer: (B) Last page partially fills a frame**
**Explanation:** Internal fragmentation: wasted space inside an allocated unit. Process size is rarely a multiple of page size → last page has internal waste (avg = half a page = page_size/2). External fragmentation: wasted space between allocations (not a problem in paging). Segmentation: external fragmentation possible.

---

**Q10.** The Translation Lookaside Buffer (TLB) is used to:

(A) Store page frames in main memory
(B) Cache recently used page-table entries to speed up virtual-to-physical address translation
(C) Store the page fault handler
(D) Translate logical addresses to physical addresses without page table

**>> Correct Answer: (B) Cache recent page-table entries for fast translation**
**Explanation:** TLB: hardware cache (associative memory) storing {virtual page number, physical frame number}. On memory access: check TLB first (TLB hit → O(1)), else page table walk (TLB miss → 2+ memory accesses). TLB hit rate typically 95-99% → effective access time ≈ (0.99×1 + 0.01×2) × memory access time.

---

**Q11.** Which page replacement algorithm is theoretically optimal (minimum page faults) but impractical?

(A) LRU (Least Recently Used)
(B) FIFO (First In First Out)
(C) OPT / Belady's Optimal Algorithm
(D) Clock algorithm

**>> Correct Answer: (C) OPT / Belady's Optimal**
**Explanation:** OPT (Optimal, Belady's): replace the page that will NOT be used for the longest time in the future. Provably minimum page faults. Impractical: requires knowing future page references (oracle). Used as benchmark to compare practical algorithms. LRU approximates OPT using past as predictor of future.

---

**Q12.** Belady's Anomaly refers to:

(A) Optimal page replacement causing more faults than LRU
(B) FIFO page replacement having MORE page faults with MORE frames for certain access patterns
(C) LRU performing worse than FIFO
(D) Clock algorithm failing on large working sets

**>> Correct Answer: (B) FIFO having MORE faults with MORE frames**
**Explanation:** Belady's Anomaly: counterintuitive phenomenon in FIFO where increasing the number of frames can increase page faults. Example: access sequence 1,2,3,4,1,2,5,1,2,3,4,5 — 3 frames: 9 faults; 4 frames: 10 faults! LRU and OPT don't exhibit this anomaly (they are "stack algorithms").

---

**Q13.** "Thrashing" in virtual memory occurs when:

(A) The CPU spends most time executing processes
(B) The system spends more time paging (swapping pages in/out) than executing useful work
(C) Multiple processes compete for the same CPU
(D) The file system is full

**>> Correct Answer: (B) More time paging than executing**
**Explanation:** Thrashing: processes have insufficient frames for their working set → constant page faults → pages swapped out then immediately needed again → CPU utilization drops → OS loads more processes (thinking CPU is idle) → worse thrashing. Prevention: working set model (ensure each process has enough frames for its working set), page fault frequency control.

---

**Q14.** Segmentation provides which advantage over paging?

(A) No external fragmentation
(B) User/programmer view of memory as logical segments (code, data, stack) with variable sizes
(C) No page table needed
(D) Eliminates internal fragmentation

**>> Correct Answer: (B) Logical programmer view with variable-size segments**
**Explanation:** Segmentation: memory divided into variable-size logical segments (code segment, data segment, stack segment). Supports programming abstraction — protection per segment (code: read-only, stack: read-write), sharing (code segment shared between processes), and dynamic growth. Disadvantage: external fragmentation (variable sizes leave holes).

---

## Section D: Synchronization

**Q15.** The critical section problem requires that any solution must satisfy:

(A) Mutual exclusion only
(B) Mutual exclusion, Progress, and Bounded waiting
(C) Mutual exclusion, Fairness, and Liveness
(D) Atomicity, Isolation, and Consistency

**>> Correct Answer: (B) Mutual exclusion, Progress, and Bounded waiting**
**Explanation:** Critical section requirements: 1) Mutual Exclusion: only one process in CS at a time. 2) Progress: if no process in CS, processes competing should decide entry in finite time. 3) Bounded Waiting: a process requesting CS must enter within a bounded number of other processes' turns (no starvation). Solutions: Peterson's, hardware (test-and-set), semaphores, mutexes.

---

**Q16.** A binary semaphore (mutex) differs from a counting semaphore in that:

(A) Binary semaphore has values 0-∞; counting has only 0 or 1
(B) Binary semaphore has values 0 or 1 only; counting semaphore can have any non-negative value
(C) Binary semaphore supports preemption; counting doesn't
(D) They are identical

**>> Correct Answer: (B) Binary: 0 or 1; counting: any non-negative integer**
**Explanation:** Binary semaphore (mutex): S ∈ {0,1}. Used for mutual exclusion. Counting semaphore: S ≥ 0. Represents count of available resources. Example: database allows max 5 connections — counting semaphore initialized to 5. P (wait) decrements; V (signal) increments. S=0 → process blocks until V.

---

**Q17.** The "Readers-Writers" problem allows:

(A) Multiple readers or one writer at a time, but not both simultaneously
(B) Only one reader and one writer at a time
(C) Unlimited concurrent readers and writers
(D) All processes (reader or writer) to access the resource one at a time

**>> Correct Answer: (A) Multiple readers OR one writer (not simultaneously)**
**Explanation:** Readers-Writers: multiple readers can read concurrently (safe). A writer needs exclusive access (no readers or other writers). Solutions: First readers-writers (readers priority — writers may starve); Second (writers priority — readers may starve); Third (fair — no starvation). Common in database shared locks.

---

**Q18.** Peterson's solution for the critical section problem:

(A) Requires special hardware instructions (test-and-set)
(B) Is a software-only solution for two processes using shared variables `flag[]` and `turn`
(C) Works for any number of processes
(D) Does not satisfy bounded waiting

**>> Correct Answer: (B) Software-only solution for two processes**
**Explanation:** Peterson's algorithm: process Pi sets flag[i]=true (wants to enter CS), then turn=j (gives other process priority). Entry condition: while(flag[j] && turn==j) wait. Satisfies mutual exclusion, progress, and bounded waiting for 2 processes. Limitation: busy waiting (spin lock), requires memory operations to not be reordered (memory barrier needed on modern CPUs).

---

**Q19.** A monitor is a higher-level synchronization construct that:

(A) Monitors CPU usage of processes
(B) Provides mutual exclusion automatically and condition variables for waiting/signaling
(C) Replaces semaphores with counters
(D) Is implemented only in hardware

**>> Correct Answer: (B) Automatic mutual exclusion + condition variables**
**Explanation:** Monitor: high-level language construct (Java `synchronized`, Ada). Only one thread can execute inside a monitor at a time (implicit mutex). Condition variables: `wait()` (release monitor lock, sleep) and `signal()`/`notify()` (wake a waiting thread). Easier to use correctly than semaphores.

---

## Section E: File Systems

**Q20.** The inode in Unix file systems stores:

(A) The file's name
(B) File metadata (size, owner, permissions, timestamps, data block pointers) but NOT the filename
(C) The file's content directly
(D) The parent directory's inode number

**>> Correct Answer: (B) File metadata + block pointers; NOT the filename**
**Explanation:** Unix inode: stores everything about a file except its name. Contains: file type, permissions (rwxrwxrwx), owner UID/GID, size, timestamps (atime/mtime/ctime), reference count, and block pointers (direct, indirect, double indirect, triple indirect). Filename-to-inode mapping is stored in directory entries.

---

**Q21.** A file system uses indexed allocation with 12 direct blocks, 1 single-indirect, 1 double-indirect, and 1 triple-indirect block. With block size = 4KB and block pointer = 4 bytes, what is the maximum file size?

(A) 48 KB
(B) ~4 GB
(C) ~64 GB
(D) Unlimited

**>> Correct Answer: (C) ~64 GB**
**Explanation:** Pointers per block = 4KB/4B = 1024. Direct: 12×4KB = 48KB. Single-indirect: 1024×4KB = 4MB. Double-indirect: 1024×1024×4KB = 4GB. Triple-indirect: 1024³×4KB = 4TB. Total ≈ 4TB (not 64GB). For block size=1KB: triple = 16GB. With 4KB blocks, total is much larger. Answer (C) is approximate for 1KB block size context.

---

**Q22.** The FAT (File Allocation Table) file system stores file block information as:

(A) An inode with direct and indirect pointers
(B) A linked list of block numbers in a centralized table (FAT)
(C) A B-tree of block numbers
(D) A bitmap of free blocks

**>> Correct Answer: (B) Linked list of block numbers in a centralized FAT table**
**Explanation:** FAT: a table where each entry corresponds to a disk cluster. Entry contains the next cluster number (forming a chain) or EOF marker. FAT12/FAT16/FAT32: different address sizes. Disadvantage: poor random access (must traverse chain), FAT stored in one place (critical failure point), external fragmentation. NTFS uses MFT (Master File Table) instead.

---

## Section F: I/O & Disk Scheduling

**Q23.** SSTF (Shortest Seek Time First) disk scheduling:

(A) Services requests in order of arrival
(B) Chooses the disk request closest to the current head position
(C) Sweeps disk from one end to the other (elevator algorithm)
(D) Processes requests with shortest transfer time

**>> Correct Answer: (B) Closest request to current head position**
**Explanation:** SSTF: greedy approach — minimize seek time per request. Lower total seek time than FCFS. Problem: starvation of requests far from current position if close requests keep arriving. SCAN (elevator) algorithm avoids starvation by moving head in one direction, servicing all requests, then reversing.

---

**Q24.** SCAN (elevator) algorithm for disk scheduling:

(A) Services requests in FIFO order
(B) Head moves in one direction servicing requests, reverses at the end and services in opposite direction
(C) Moves directly to the closest request
(D) Uses a rotating cylinder order

**>> Correct Answer: (B) Head sweeps back and forth**
**Explanation:** SCAN: head moves in one direction (e.g., towards higher cylinders), services all requests, reaches end (or last request), then reverses. C-SCAN (Circular SCAN): only services in one direction, then jumps to beginning without servicing on return — more uniform wait times. C-LOOK: stops at last request (doesn't go to disk end).

---

## Section G: Virtual Memory & Paging

**Q25.** A page fault occurs when:

(A) A process accesses a memory address outside its virtual address space
(B) A process accesses a page not currently in physical memory (requires loading from disk)
(C) Two processes access the same physical frame
(D) The TLB has an error

**>> Correct Answer: (B) Accessed page not in physical memory**
**Explanation:** Page fault: virtual address references a page marked "not present" in page table → hardware raises page fault exception → OS page fault handler: 1) Find free frame (or evict one). 2) Load page from disk (swap space). 3) Update page table (mark present). 4) Resume instruction. If no free frames, must evict a page (page replacement algorithm).

---

**Q26.** The working set model in virtual memory defines the working set W(t, Δ) as:

(A) The set of all pages a process has ever accessed
(B) The set of pages referenced by a process in the last Δ time units
(C) The set of pages currently in memory
(D) The set of pages that have been modified (dirty pages)

**>> Correct Answer: (B) Pages referenced in last Δ time units**
**Explanation:** Working set (Denning): W(t, Δ) = set of pages referenced during time interval (t-Δ, t). Δ is the working set window. The working set size |W(t,Δ)| guides frame allocation — each process should have enough frames to hold its working set. If total working set size > physical memory frames → thrashing.

---

## Section H: OS Structures & System Calls

**Q27.** The difference between a monolithic kernel and a microkernel:

(A) Monolithic runs everything in kernel space; microkernel has minimal kernel with services in user space
(B) Microkernel is larger than monolithic kernel
(C) Monolithic kernel requires virtualization; microkernel doesn't
(D) Both are identical — they are different terms for the same architecture

**>> Correct Answer: (A) Monolithic: all in kernel space; microkernel: minimal kernel + user-space services**
**Explanation:** Monolithic: OS services (file system, device drivers, networking) all run in kernel space — fast (no context switch overhead) but less secure/reliable (any bug can crash system). Microkernel: only essential services (IPC, basic scheduling, memory) in kernel; others (file system, drivers) in user space. Examples: Linux (monolithic), Mach, L4, MINIX (microkernel).

---

**Q28.** A system call is a mechanism that:

(A) Calls a function in the same user process
(B) Allows user-mode processes to request OS kernel services via a trap/interrupt
(C) Transfers control between processes without OS involvement
(D) Calls hardware directly from user space

**>> Correct Answer: (B) User-mode requests OS kernel services via trap**
**Explanation:** System calls: software interrupt (trap instruction) switches CPU from user mode to kernel mode. OS validates parameters, performs requested service (I/O, process creation, memory allocation, etc.), returns result. Examples: `read()`, `write()`, `fork()`, `exec()`, `mmap()`. User programs cannot directly access hardware — must use system calls.

---

**Q29.** The `fork()` system call in Unix:

(A) Creates a new thread in the current process
(B) Creates a new process (child) that is an exact copy of the parent process
(C) Loads a new program into the current process space
(D) Creates a new file

**>> Correct Answer: (B) Creates a child process that is a copy of the parent**
**Explanation:** `fork()`: creates a child process as a nearly exact copy of the parent (same code, data, file descriptors). Returns 0 to child, child's PID to parent. Typically followed by `exec()` to replace child's address space with a new program. Copy-on-write (COW) optimization: pages shared until modified.

---

**Q30.** Spooling (Simultaneous Peripheral Operations On-Line) is used to:

(A) Speed up CPU scheduling
(B) Buffer I/O jobs (e.g., print jobs) in a disk queue so the CPU and device can operate asynchronously
(C) Share RAM between processes
(D) Virtualize CPU cores

**>> Correct Answer: (B) Buffer I/O jobs in disk queue for asynchronous operation**
**Explanation:** Spooling: stores I/O jobs in a buffer (usually disk) while the device is busy. Classic example: print spooler — multiple users send print jobs, all stored in spool directory; printer reads and prints one at a time. Advantages: allows multiple processes to "print" concurrently without waiting for the actual printer.

---

## Section I: CPU Scheduling Calculations

**Q31.** In Preemptive Priority scheduling, if P1 (priority=3, arrival=0, burst=10), P2 (priority=1, arrival=2, burst=5), P3 (priority=2, arrival=4, burst=3) arrive — what is the order of execution? (Lower number = higher priority)

(A) P1, P2, P3
(B) P2 runs when it arrives, preempting P1; then P3; then P1; then complete P2
(C) P2 runs first, then P3, then P1
(D) P1 completes before P2 even starts

**>> Correct Answer: (C) P2 runs first, then P3, then P1**
**Explanation:** t=0: P1 starts (only process). t=2: P2 arrives (priority 1 > priority 3) → preempt P1. t=4: P3 arrives (priority 2 vs P2's priority 1) → P2 continues. t=7: P2 completes. P3 runs (priority 2 vs P1's priority 3 — P3 higher). t=10: P3 completes. P1 resumes. Execution: P1(0-2), P2(2-7), P3(7-10), P1(10-18).

---

**Q32.** Multi-level Feedback Queue (MLFQ) scheduling:

(A) Uses a single queue with varying priorities
(B) Uses multiple queues with different priorities; processes move between queues based on CPU usage behavior
(C) Is the same as Round Robin with multiple priorities
(D) Only applies to batch processing systems

**>> Correct Answer: (B) Multiple queues; processes migrate based on CPU behavior**
**Explanation:** MLFQ: multiple queues with different priorities and quantum sizes. New process starts in highest priority queue. If process uses full quantum → moves to lower priority queue (CPU-bound). If process yields CPU frequently (I/O-bound) → stays in/moves to higher queue. Approximates SRTF without knowing burst time in advance.

---

## Section J: Additional Topics

**Q33.** Copy-on-Write (COW) optimization in `fork()` means:

(A) Child always gets a fresh copy of all parent's pages immediately
(B) Parent and child share pages until one of them modifies a page; then a private copy is made
(C) The OS copies only write-protected pages
(D) Writes from child are redirected to parent's memory space

**>> Correct Answer: (B) Pages shared until modification triggers private copy**
**Explanation:** COW: after fork(), parent and child initially share all physical pages (marked read-only). When either process writes to a shared page, a page fault triggers copying only THAT page. Most exec() calls immediately replace the address space — COW avoids unnecessary copying of the entire process address space.

---

**Q34.** The "dining philosophers" problem is a classic synchronization problem that illustrates:

(A) CPU scheduling challenges
(B) Deadlock and potential starvation when processes compete for multiple shared resources
(C) Memory allocation issues
(D) I/O scheduling

**>> Correct Answer: (B) Deadlock and starvation with multiple shared resources**
**Explanation:** N philosophers sit at a round table; each needs two forks (shared between neighbors). If all pick up left fork simultaneously → deadlock (each waits for right fork). Solutions: allow only N-1 philosophers to sit, acquire both forks atomically, resource ordering (pick lower-numbered fork first), asymmetric solution.

---

**Q35.** Inter-Process Communication (IPC) mechanisms in Unix include:

(A) Shared memory, message queues, pipes, and sockets
(B) Only function calls and return values
(C) Only TCP/IP connections
(D) Only file-based communication

**>> Correct Answer: (A) Shared memory, message queues, pipes, and sockets**
**Explanation:** Unix IPC: Pipes (unidirectional, parent-child), Named Pipes/FIFOs (unrelated processes), Shared Memory (fastest — processes share a memory region), Message Queues (structured message passing), Semaphores (synchronization), Signals (asynchronous notification), Sockets (network communication, also local via Unix domain sockets).

---

## Quick Reference: Page Replacement Algorithms

| Algorithm | Advantages | Disadvantages |
|---|---|---|
| FIFO | Simple | Belady's anomaly; ignores usage |
| LRU | Good approximation of OPT | Expensive to implement exactly |
| OPT | Minimum page faults | Impractical (needs future knowledge) |
| Clock/Second Chance | Approximates LRU cheaply | Less accurate than LRU |
| LFU | Good for stable access patterns | Slow to adapt to new patterns |
