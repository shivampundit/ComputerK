# ⚙️ MCQ Practice — Subject 2: Operating Systems
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** Which of the following is NOT a function of an operating system?

- A) Memory management
- B) Process scheduling
- C) Compiling source code
- D) File system management

**Answer: C**
**Explanation:** Compiling source code is the function of a compiler, not the OS. OS functions include: process management, memory management, file system management, I/O management, security, and user interface. The OS provides services that compilers use, but does not compile code itself.

---

**Q2.** Which part of the OS directly interacts with hardware?

- A) Shell
- B) Kernel
- C) Device Driver
- D) System Call Interface

**Answer: B**
**Explanation:** The Kernel is the core of the OS that directly manages hardware resources. It handles CPU scheduling, memory management, and I/O. The Shell is the user interface. Device drivers are kernel modules that interface with specific hardware devices.

---

**Q3.** What is a Process Control Block (PCB)?

- A) A hardware component that controls process execution
- B) A data structure in the OS that stores information about a process
- C) A block of physical memory allocated to a process
- D) A register in the CPU for process management

**Answer: B**
**Explanation:** A PCB (Process Control Block) is a data structure maintained by the OS for each process. It stores: process ID (PID), process state, program counter, CPU registers, memory limits, open file list, and scheduling information. It's the "identity card" of a process.

---

**Q4.** Which process state does a process enter when it is waiting for an I/O operation to complete?

- A) Ready
- B) Running
- C) Blocked/Waiting
- D) Terminated

**Answer: C**
**Explanation:** Process states: New → Ready → Running → (Waiting/Blocked) → Ready → Terminated. A process moves to Blocked/Waiting state when it needs I/O that is not immediately available. Once I/O completes, it moves back to Ready state to compete for CPU.

---

**Q5.** In CPU scheduling, FCFS stands for:

- A) First Come First Served
- B) Fast CPU Fetch Scheduling
- C) First CPU First Schedule
- D) Fastest Completion First Schedule

**Answer: A**
**Explanation:** FCFS (First Come First Served) is the simplest scheduling algorithm — processes get CPU in the order they arrive. It is non-preemptive. Main drawback: Convoy effect, where short processes wait behind long processes.

---

**Q6.** Consider three processes with burst times P1=24ms, P2=3ms, P3=3ms (arriving in this order). What is the average waiting time using FCFS?

- A) 10 ms
- B) 17 ms
- C) 30 ms
- D) 0 ms

**Answer: B**
**Explanation:** FCFS: P1 runs 0-24, P2 runs 24-27, P3 runs 27-30. Waiting times: P1=0, P2=24, P3=27. Average = (0+24+27)/3 = 51/3 = **17 ms**.

---

**Q7.** Which scheduling algorithm selects the process with the shortest CPU burst time next?

- A) FCFS
- B) SJF (Shortest Job First)
- C) Round Robin
- D) Priority Scheduling

**Answer: B**
**Explanation:** SJF (Shortest Job First) picks the process with the minimum burst time next, minimizing average waiting time. It is optimal in terms of average waiting time. Non-preemptive version: runs until completion. Preemptive version: called SRTF (Shortest Remaining Time First).

---

**Q8.** Round Robin scheduling is most suitable for which type of system?

- A) Batch processing systems
- B) Real-time systems
- C) Time-sharing/interactive systems
- D) Single-user systems

**Answer: C**
**Explanation:** Round Robin gives each process a fixed time quantum (time slice) in rotation, ensuring fair CPU sharing. It provides good response time for interactive/time-sharing systems. The key parameter is the time quantum — too small increases overhead, too large degrades to FCFS.

---

**Q9.** What happens if a time quantum in Round Robin is very large?

- A) Starvation occurs
- B) Round Robin degrades to FCFS
- C) Context switch overhead increases
- D) Priority inversion occurs

**Answer: B**
**Explanation:** If the time quantum is very large (larger than any process burst time), each process completes within its single quantum, effectively making it FCFS. If quantum is very small (approaching 0), overhead from context switching dominates — called "processor sharing."

---

**Q10.** In SJF scheduling, what problem can occur with long processes?

- A) Priority inversion
- B) Deadlock
- C) Starvation
- D) Thrashing

**Answer: C**
**Explanation:** In SJF, if short processes keep arriving, long processes may never get CPU — this is called **starvation**. The solution is **aging**: gradually increase the priority of waiting processes over time so they eventually get scheduled.

---

**Q11.** What is context switching?

- A) Switching between user mode and kernel mode
- B) Saving the state of a process and restoring the state of another
- C) Switching between different scheduling algorithms
- D) Moving data between RAM and virtual memory

**Answer: B**
**Explanation:** Context switching is the process of saving the complete state (context: registers, PC, memory maps) of the currently running process into its PCB, and loading the saved state of the next process to be run. It has overhead — CPU time is wasted during the switch.

---

**Q12.** What are the four necessary conditions for deadlock? (Coffman's conditions)

- A) Mutual exclusion, hold and wait, no preemption, circular wait
- B) Starvation, blocking, waiting, circular hold
- C) Preemption, mutual exclusion, no wait, cycle
- D) Hold and wait, circular wait, preemption, resource sharing

**Answer: A**
**Explanation:** Coffman's four conditions (ALL must hold for deadlock): 1) **Mutual Exclusion**: Resource can only be held by one process. 2) **Hold and Wait**: Process holds resources while waiting for others. 3) **No Preemption**: Resources can't be forcibly taken. 4) **Circular Wait**: P1 waits for P2 waits for ... waits for P1.

---

**Q13.** Banker's Algorithm is used for:

- A) Deadlock detection
- B) Deadlock prevention
- C) Deadlock avoidance
- D) Deadlock recovery

**Answer: C**
**Explanation:** Banker's Algorithm (Dijkstra) is a deadlock **avoidance** algorithm. It checks if granting a resource request would leave the system in a "safe state" (a state from which all processes can complete). If unsafe, the request is deferred. It simulates a bank lending money safely.

---

**Q14.** A system is in a "safe state" when:

- A) No process is in the blocked state
- B) There exists at least one safe sequence in which all processes can complete
- C) All resources are available
- D) No circular wait exists

**Answer: B**
**Explanation:** A safe state means there exists at least one safe sequence of process execution where every process can obtain all required resources, execute, and release them. If no such sequence exists, the system is in an unsafe state (may lead to deadlock).

---

**Q15.** Which of the following is NOT a method to handle deadlock?

- A) Prevention
- B) Avoidance
- C) Detection and recovery
- D) Load balancing

**Answer: D**
**Explanation:** Deadlock handling methods: 1) Prevention (eliminate one Coffman condition), 2) Avoidance (Banker's algorithm), 3) Detection and Recovery (allow deadlock, detect via RAG/cycle detection, recover by killing processes or preempting resources). Load balancing is a performance optimization, not deadlock handling.

---

**Q16.** In paging, the page table is used to:

- A) Store physical pages of memory
- B) Map logical page numbers to physical frame numbers
- C) Cache frequently accessed pages
- D) Manage secondary storage allocation

**Answer: B**
**Explanation:** In paging, logical address space is divided into pages; physical memory into frames. The page table maps each page number to the corresponding frame in physical memory. Logical address = Page Number + Offset → Physical Address = Frame Number + Offset.

---

**Q17.** TLB stands for:

- A) Translation Lookaside Buffer
- B) Transaction Lock Buffer
- C) Transfer Level Bus
- D) Temporary Logical Buffer

**Answer: A**
**Explanation:** TLB (Translation Lookaside Buffer) is a special high-speed cache (hardware) that stores recent page-to-frame translations. On a TLB hit, the physical address is obtained quickly. On a TLB miss, the page table in RAM is consulted (slower). TLB significantly speeds up memory access.

---

**Q18.** What is a page fault?

- A) An error in a page's content
- B) Accessing a page that is not currently in physical memory
- C) A page that has been corrupted
- D) Overflow of the page table

**Answer: B**
**Explanation:** A page fault occurs when a process accesses a page that is mapped in its virtual address space but NOT currently in physical RAM. The OS then loads the required page from secondary storage into RAM (called demand paging). Frequent page faults cause thrashing.

---

**Q19.** Which page replacement algorithm is optimal (lowest page fault rate) but not implementable in practice?

- A) FIFO
- B) LRU (Least Recently Used)
- C) Optimal (OPT)
- D) Clock/Second Chance

**Answer: C**
**Explanation:** The Optimal (OPT/MIN) algorithm replaces the page that will NOT be used for the longest time in the future. It yields the minimum number of page faults. However, it requires knowing the future reference string, which is impossible in practice. It's used as a benchmark.

---

**Q20.** What is thrashing?

- A) Excessive context switching between processes
- B) CPU spending more time swapping pages than executing processes
- C) Memory fragmentation causing system slowdown
- D) Excessive use of the TLB

**Answer: B**
**Explanation:** Thrashing occurs when a process doesn't have enough frames; it constantly page faults, spends more time paging (moving pages in/out) than executing. System throughput drops dramatically. Solution: reduce degree of multiprogramming, working set model, page fault frequency algorithm.

---

**Q21.** What is the difference between a process and a thread?

- A) Threads are heavier than processes
- B) Processes share memory space; threads have separate memory
- C) Threads share process resources (memory, files); processes are independent
- D) There is no difference

**Answer: C**
**Explanation:** A process is an independent program in execution with its own memory space. Threads are lighter-weight units of execution within a process — they share the process's code, data, and file descriptors, but have their own stack, registers, and PC. Threads communicate faster (shared memory) than processes (IPC required).

---

**Q22.** Which of the following is a semaphore operation?

- A) lock() and unlock()
- B) wait() (P) and signal() (V)
- C) acquire() and release()
- D) open() and close()

**Answer: B**
**Explanation:** Semaphore operations: **wait(S)/P(S)**: Decrements semaphore; if result < 0, process blocks. **signal(S)/V(S)**: Increments semaphore; if processes are blocked, one is woken. Binary semaphore (0 or 1) is like a mutex. Counting semaphore manages multiple instances of a resource.

---

**Q23.** The critical section problem requires all of the following EXCEPT:

- A) Mutual Exclusion
- B) Progress
- C) Bounded Waiting
- D) Deadlock

**Answer: D**
**Explanation:** The three requirements for a correct critical section solution: 1) **Mutual Exclusion**: Only one process in critical section at a time. 2) **Progress**: If no process is in CS, others can enter without indefinite delay. 3) **Bounded Waiting**: Limits on how long a process waits. Deadlock is something to be AVOIDED, not a requirement.

---

**Q24.** In the Producer-Consumer problem, what prevents the producer from adding to a full buffer?

- A) A mutex lock
- B) The "full" semaphore (or empty slots counter)
- C) A monitor
- D) A condition variable called "not_full"

**Answer: B**
**Explanation:** The Producer-Consumer solution uses semaphores: `empty` (initialized to buffer size) = empty slots, `full` (initialized to 0) = filled slots, `mutex` = mutual exclusion. Producer: waits on `empty`, signals `full`. Consumer: waits on `full`, signals `empty`. This prevents overflow and underflow.

---

**Q25.** In a multiprogramming OS, the main goal is:

- A) To run one program at a time
- B) To maximize CPU utilization by keeping multiple jobs in memory
- C) To provide real-time responses to user inputs
- D) To support only a single user

**Answer: B**
**Explanation:** Multiprogramming keeps multiple programs in memory simultaneously. When one process waits for I/O, the CPU switches to another process. Goal: maximize CPU utilization (keep CPU busy). Different from multitasking (user-centric, rapid context switching for interactivity).

---

**Q26.** What is the difference between preemptive and non-preemptive scheduling?

- A) Preemptive: CPU cannot be taken away; Non-preemptive: Can be taken
- B) Preemptive: OS can forcibly remove CPU from running process; Non-preemptive: Process runs until completion or voluntary release
- C) Preemptive is used only in batch systems
- D) Non-preemptive is faster than preemptive

**Answer: B**
**Explanation:** Non-preemptive: Process runs until it finishes, blocks, or yields. Examples: FCFS, SJF. Preemptive: OS can interrupt a running process and allocate CPU to another. Examples: SRTF, Round Robin, Preemptive Priority. Most modern OS schedulers are preemptive.

---

**Q27.** Which scheduling algorithm can lead to the "convoy effect"?

- A) Round Robin
- B) FCFS
- C) SRTF
- D) Multilevel Queue

**Answer: B**
**Explanation:** Convoy Effect in FCFS: a long-running process holds the CPU while many shorter processes queue up behind it, all waiting. Like a slow truck holding up cars on a single-lane road. This results in high average waiting time. Round Robin avoids this with time slicing.

---

**Q28.** What type of kernel has all OS services running in kernel space?

- A) Micro Kernel
- B) Monolithic Kernel
- C) Hybrid Kernel
- D) Nano Kernel

**Answer: B**
**Explanation:** Monolithic Kernel: All OS services (file system, device drivers, memory management, networking) run in kernel space. Faster (no context switches for service calls) but complex and crash-prone. Examples: Linux. Micro Kernel: only essential services in kernel; rest in user space. Examples: Mach, QNX.

---

**Q29.** What is the purpose of the OS scheduler?

- A) To manage disk I/O operations
- B) To determine the order in which processes access the CPU
- C) To load programs from disk into memory
- D) To manage network connections

**Answer: B**
**Explanation:** The CPU Scheduler (short-term scheduler) selects which ready process should get the CPU next, based on a scheduling algorithm (FCFS, SJF, RR, etc.). The long-term (job) scheduler controls how many processes are in the ready queue. The medium-term scheduler handles swapping.

---

**Q30.** Which of the following is true about a monolithic kernel vs microkernel?

- A) Microkernel is faster than monolithic
- B) Monolithic kernel has better performance; microkernel has better reliability/security
- C) Microkernel includes device drivers in kernel space
- D) Monolithic kernels cannot support multiple processes

**Answer: B**
**Explanation:** Monolithic kernels have better performance (all OS services in kernel space = no mode switches for service calls). Microkernels offer better reliability (crash of a user-space driver doesn't crash the entire OS) and security (smaller kernel = smaller attack surface), but slower due to inter-process communication overhead.

---

**Q31.** What is "aging" in the context of CPU scheduling?

- A) Gradually increasing the priority of long-waiting processes to prevent starvation
- B) Removing old processes from the system
- C) Decreasing the time quantum over time
- D) Moving processes to a lower priority queue

**Answer: A**
**Explanation:** Aging is a technique to prevent starvation in priority scheduling. It gradually increases the priority of processes that have been waiting a long time. Eventually, even a low-priority process will have high enough priority to get CPU. Starvation = indefinite postponement.

---

**Q32.** In memory management, what is internal fragmentation?

- A) Wasted memory between allocated segments
- B) Wasted memory within an allocated block (allocated > needed)
- C) Memory lost due to paging overhead
- D) Memory occupied by the OS kernel

**Answer: B**
**Explanation:** Internal fragmentation: Allocated memory block is larger than what the process needs. The unused part inside the allocated block is wasted. Occurs in fixed-size allocation. External fragmentation: Sufficient total free memory, but not contiguous — gaps between allocated blocks.

---

**Q33.** What is the purpose of a device driver?

- A) To power the hardware device
- B) To provide a software interface between the OS and hardware devices
- C) To back up device data
- D) To manage network device settings

**Answer: B**
**Explanation:** Device drivers are software components (usually kernel modules) that act as translators between the OS and hardware devices. They expose a standard interface to the OS while handling device-specific communication protocols. Without drivers, the OS cannot communicate with hardware.

---

**Q34.** What does DMA (Direct Memory Access) do?

- A) Allows CPU to directly read from cache
- B) Allows I/O devices to transfer data to/from memory without CPU involvement
- C) Multiplies the number of memory buses
- D) Manages virtual memory directly

**Answer: B**
**Explanation:** DMA (Direct Memory Access) is a feature that allows peripherals (hard disk, network card, audio) to transfer data directly to/from RAM without requiring CPU intervention for each byte. The DMA controller manages the transfer; the CPU is only interrupted when the transfer is complete, freeing CPU for other work.

---

**Q35.** SRTF (Shortest Remaining Time First) is the preemptive version of:

- A) FCFS
- B) Round Robin
- C) SJF
- D) Priority Scheduling

**Answer: C**
**Explanation:** SRTF (Shortest Remaining Time First) is the preemptive version of SJF. At each time unit, the process with the smallest remaining burst time runs. If a new process arrives with shorter remaining time than current, it preempts the current process. Provides optimal average waiting time among preemptive algorithms.

---

**Q36.** What is the difference between logical (virtual) address and physical address?

- A) Logical address is generated by the CPU; physical address is the actual RAM location
- B) Logical address is used by hardware; physical address by software
- C) They are the same address seen from different perspectives
- D) Physical addresses are always larger than logical addresses

**Answer: A**
**Explanation:** Logical (virtual) address: Generated by the CPU during program execution. This is what the program sees. Physical address: Actual location in RAM. The MMU (Memory Management Unit) translates logical addresses to physical addresses using the page table.

---

**Q37.** Which of the following algorithms suffers most from the Belady's anomaly?

- A) OPT
- B) LRU
- C) FIFO
- D) Clock

**Answer: C**
**Explanation:** Belady's Anomaly: In FIFO page replacement, increasing the number of page frames can sometimes INCREASE the number of page faults (counterintuitive). OPT and LRU are stack algorithms and do NOT suffer from Belady's anomaly — more frames always means fewer or equal page faults.

---

**Q38.** What is the role of the long-term (job) scheduler in an OS?

- A) Select which ready process gets the CPU
- B) Select which processes are loaded from disk into the ready queue
- C) Handle page fault interrupts
- D) Manage process synchronization

**Answer: B**
**Explanation:** The long-term scheduler (admission scheduler) selects which jobs/processes from the job pool (on disk) are loaded into main memory and placed in the ready queue. It controls the degree of multiprogramming. Short-term scheduler selects which ready process gets CPU. Medium-term handles swapping.

---

**Q39.** Which synchronization mechanism prevents multiple threads from simultaneously executing critical section code?

- A) Semaphore only
- B) Mutex (Mutual Exclusion Lock)
- C) Spinlock only
- D) Both A and B but not C

**Answer: B**
**Explanation:** A Mutex (Mutual Exclusion lock) is a locking mechanism that ensures only ONE thread executes the critical section at a time. Unlike semaphores (which can count), mutexes are strictly binary (locked/unlocked) and ownership-based — only the thread that locked it can unlock it.

---

**Q40.** What is the purpose of the swap space in an OS?

- A) Store temporary files
- B) Act as extended virtual memory on disk
- C) Cache disk reads
- D) Store device drivers

**Answer: B**
**Explanation:** Swap space (or paging file in Windows) is a dedicated area on disk used as an extension of RAM. When physical RAM is full, the OS swaps less-used memory pages to swap space (page-out) and loads needed pages from swap to RAM (page-in). Excessive swapping leads to thrashing.

---

**Q41.** What type of OS is used in aircraft control systems and medical devices?

- A) Batch OS
- B) Time-sharing OS
- C) Real-Time OS (RTOS)
- D) Distributed OS

**Answer: C**
**Explanation:** Real-Time Operating Systems (RTOS) provide deterministic response times and are used in time-critical applications: aircraft control, medical devices, industrial robots, anti-lock brakes. Types: Hard RTOS (missing deadline = catastrophic failure) and Soft RTOS (missing deadline reduces quality).

---

**Q42.** In page replacement, LRU stands for:

- A) Latest Referenced Unit
- B) Least Recently Used
- C) Longest Running Unit
- D) Last Refreshed Utility

**Answer: B**
**Explanation:** LRU (Least Recently Used) replaces the page that has NOT been used for the longest time. It approximates OPT (optimal) using past behavior as a predictor of future use. LRU has good performance but requires tracking the time of last use for each page (hardware support or software overhead).

---

**Q43.** What is the purpose of an interrupt?

- A) To stop a process permanently
- B) To signal the CPU that a hardware or software event needs immediate attention
- C) To prevent deadlocks
- D) To speed up process scheduling

**Answer: B**
**Explanation:** Interrupts are signals to the CPU that an event needs attention (I/O completion, timer tick, hardware error, divide-by-zero). The CPU saves its current state, executes the Interrupt Service Routine (ISR), then resumes the interrupted process. Interrupts enable asynchronous I/O and multitasking.

---

**Q44.** FIFO page replacement algorithm replaces the page that:

- A) Has not been used for the longest time
- B) Has been in memory the longest
- C) Will not be used for the longest time in future
- D) Has the lowest frequency of access

**Answer: B**
**Explanation:** FIFO (First In, First Out) page replacement evicts the page that has been in memory the longest. Simple to implement (uses a queue). However, it can exhibit Belady's anomaly (adding more frames may increase faults) and has poor performance compared to LRU or OPT.

---

**Q45.** What does segmentation provide that paging does not?

- A) Virtual memory support
- B) Protection from page faults
- C) Logical division of programs into meaningful segments (code, data, stack)
- D) Faster memory access

**Answer: C**
**Explanation:** Segmentation divides memory into variable-sized, logically meaningful segments (code segment, data segment, stack segment). This matches the programmer's view of memory. Paging uses fixed-size pages that don't correspond to program structure. Segmentation supports protection based on segment type (code = read-only, data = read-write).

---

**Q46.** What is the "working set" model in virtual memory?

- A) Set of processes currently running
- B) Set of pages actively used by a process in a recent time window
- C) Set of all pages allocated to a process
- D) Set of free frames in physical memory

**Answer: B**
**Explanation:** The Working Set model defines a "working set" W(t, Δ) = set of pages referenced in the last Δ time units. Allocating enough frames to hold a process's working set prevents thrashing. If total working set size > total frames, reduce multiprogramming degree.

---

**Q47.** Which of the following is a user-level thread (ULT) characteristic?

- A) Managed by the OS kernel
- B) Context switch requires OS intervention
- C) Managed by user-space thread library; kernel sees only one process
- D) Can run on multiple CPUs simultaneously

**Answer: C**
**Explanation:** User-Level Threads (ULT) are managed by a user-space library (not kernel). Advantages: fast context switch (no kernel mode transition), portable. Disadvantages: If one ULT blocks (I/O), entire process blocks since kernel only sees one thread. Kernel-Level Threads (KLT) are managed by OS and can run truly in parallel.

---

**Q48.** The Reader-Writer problem in OS synchronization is concerned with:

- A) Allowing multiple readers OR one writer at a time (not both)
- B) Preventing deadlock between input and output devices
- C) Managing multiple processes writing to cache
- D) Coordinating CPU reads and memory writes

**Answer: A**
**Explanation:** Reader-Writer problem: Multiple readers can read shared data simultaneously (no conflict). But a writer needs exclusive access — no other reader or writer can access while writing. Two versions: Reader-priority (readers never wait if a reader is already reading) and Writer-priority (writers get preference).

---

**Q49.** What is a zombie process?

- A) A process that never terminates
- B) A process that has terminated but its entry remains in the process table
- C) A malicious process that replicates itself
- D) A process with the highest priority

**Answer: B**
**Explanation:** A zombie process has finished executing but still has an entry in the process table because its parent hasn't yet called wait() to read its exit status. Once the parent calls wait(), the zombie is removed. If the parent never calls wait(), zombie accumulates. If the parent dies first, init/systemd adopts orphan processes.

---

**Q50.** What is the primary advantage of multilevel queue scheduling?

- A) It eliminates starvation
- B) Processes are permanently assigned to queues based on their type/priority
- C) It provides the optimal average waiting time
- D) It requires no parameters to configure

**Answer: B**
**Explanation:** Multilevel Queue Scheduling divides the ready queue into multiple queues (e.g., foreground, background), each with its own scheduling algorithm. Processes are permanently assigned to a queue based on type (interactive, batch, system). Foreground queue gets CPU priority over background queues.

---

**Q51.** What is a race condition?

- A) Two CPUs competing for the same process
- B) Outcome depends on the relative timing/ordering of events (non-deterministic)
- C) A scheduling algorithm where fastest process wins
- D) CPU running at maximum speed

**Answer: B**
**Explanation:** A race condition occurs when multiple processes/threads access shared data concurrently and the outcome depends on their execution order. If the order changes, results change — this is a bug. Example: Two threads both reading-then-writing a counter may lose updates. Prevented by critical section / synchronization mechanisms.

---

**Q52.** Which algorithm is used to detect deadlock in a system with multiple instances of each resource?

- A) Resource Allocation Graph (RAG) cycle detection
- B) Banker's Algorithm generalized for detection
- C) FCFS scheduling
- D) Page replacement algorithm

**Answer: B**
**Explanation:** For single instance of each resource type: cycle in RAG = deadlock. For multiple instances: use a detection algorithm similar to Banker's that checks for a safe sequence. It maintains allocation/request matrices and available vector to find if all processes can complete.

---

**Q53.** What is spooling in operating systems?

- A) Temporary storage of I/O data in memory/disk for later processing
- B) Spinning of disk for faster access
- C) A memory allocation technique
- D) A type of process synchronization

**Answer: A**
**Explanation:** SPOOL stands for Simultaneous Peripheral Operations OnLine. It buffers I/O operations (especially for slow devices like printers) on disk. Example: Print spooler — print jobs are sent to a spool buffer; the printer processes them sequentially. This allows the CPU to continue without waiting for slow I/O.

---

**Q54.** The Dining Philosophers problem demonstrates:

- A) CPU scheduling challenges
- B) Memory allocation problems
- C) Deadlock and synchronization issues with shared resources
- D) File system access problems

**Answer: C**
**Explanation:** Dining Philosophers: 5 philosophers sit around a table with 5 forks. Each needs two forks to eat. If all grab their left fork simultaneously, deadlock occurs (circular wait). Solutions: allow only 4 philosophers to sit at once, use asymmetric solution (odd/even hand choice), or use a waiter semaphore.

---

**Q55.** What is an orphan process?

- A) A process without a name
- B) A child process whose parent has terminated
- C) A process waiting indefinitely for resources
- D) A process that has no child processes

**Answer: B**
**Explanation:** An orphan process is a child process whose parent process has terminated (died) before the child. In Unix/Linux, orphan processes are adopted by the init process (PID 1), which will call wait() when the orphan terminates. This prevents zombie accumulation.

---

**Q56.** Which of the following is NOT a type of operating system?

- A) Distributed OS
- B) Multiprocessor OS
- C) Compiler OS
- D) Real-Time OS

**Answer: C**
**Explanation:** A "Compiler OS" is not a type of OS. Types of OS: Batch, Time-sharing/Multitasking, Multiprocessor/Parallel, Real-Time (RTOS), Distributed, Embedded, Network, Mobile. A compiler is a software tool, not an OS type.

---

**Q57.** What is the purpose of the fork() system call in Unix/Linux?

- A) Create a new thread in the current process
- B) Create an exact copy (child process) of the calling process
- C) Load a new program into memory
- D) Terminate the calling process

**Answer: B**
**Explanation:** fork() creates a new process (child) as an almost exact copy of the calling process (parent). After fork(), both parent and child continue execution from the same point but have separate memory spaces. fork() returns: child PID to parent, 0 to child. Used with exec() to run new programs.

---

**Q58.** Internal fragmentation in memory management can be reduced by:

- A) Using smaller fixed partition sizes
- B) Using variable partition sizes (segmentation)
- C) Increasing the number of page frames
- D) Using FIFO page replacement

**Answer: B**
**Explanation:** Internal fragmentation occurs in fixed-size allocation (paging/fixed partitions) because allocated block > needed space. Variable partition sizes (segmentation) allocate exactly what's needed, reducing internal fragmentation. However, segmentation causes external fragmentation (small gaps between segments).

---

**Q59.** What is "demand paging"?

- A) Loading all pages of a process into memory before it runs
- B) Loading only required pages into memory when they are first accessed
- C) Loading pages based on user demand/requests
- D) Paging that requires specialized hardware

**Answer: B**
**Explanation:** Demand paging loads pages only when they are needed (demanded). Process starts with no pages in memory; pages are loaded on first access (causing page fault). Advantages: less memory needed, faster process startup, allows programs larger than physical RAM. Most modern OS use demand paging.

---

**Q60.** Which scheduling criterion aims to minimize the amount of time a process spends in the ready queue?

- A) CPU utilization
- B) Throughput
- C) Waiting time
- D) Response time

**Answer: C**
**Explanation:** Scheduling criteria: CPU Utilization (maximize % CPU in use), Throughput (maximize processes completed per unit time), Turnaround Time (minimize total time from arrival to completion), Waiting Time (minimize time in ready queue), Response Time (minimize time from request to first response — important for interactive systems).

---
*End of MCQ Set — Operating Systems | 60 Questions*
