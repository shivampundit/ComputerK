# Operating Systems — Revision Notes

## 1. Process Management
- **Process**: Program in execution; has code, data, stack, heap, PCB.
- **Thread**: Lightweight process; shares code, data, and heap with siblings.
- **PCB (Process Control Block)**: PID, state, PC, registers, memory info, I/O info.

### Process States
```
New → Ready → Running → Terminated
                 ↓ (I/O wait)
              Blocked/Waiting → Ready
```

## 2. CPU Scheduling Algorithms
| Algorithm | Type | Preemptive | Issue |
|---|---|---|---|
| FCFS | Non-preemptive | No | Convoy effect |
| SJF | Non-preemptive | No | Requires burst time prediction |
| SRTF | Preemptive SJF | Yes | Starvation of long jobs |
| Round Robin | Preemptive | Yes | Time quantum critical |
| Priority | Both | Both | Starvation (fix: aging) |
| MLFQ | Preemptive | Yes | Complex |

> **Optimal scheduling**: SRTF minimizes average waiting time.

## 3. Deadlock
Four **Coffman conditions** (ALL must hold simultaneously):
1. **Mutual Exclusion**: Resource held non-shareably.
2. **Hold and Wait**: Process holds resource while waiting for another.
3. **No Preemption**: Resources cannot be forcibly taken.
4. **Circular Wait**: Circular chain of processes waiting.

**Strategies**: Prevention (negate one condition), Avoidance (Banker's algorithm), Detection+Recovery.

## 4. Memory Management
### Virtual Memory
- Allows process to use more memory than physically available.
- **Page**: Fixed-size block of virtual memory.
- **Frame**: Fixed-size block of physical memory.
- **Page Table**: Maps virtual pages to physical frames.

### Page Replacement Algorithms
| Algorithm | Optimal? | Belady's Anomaly |
|---|---|---|
| OPT (Optimal) | Yes | No |
| FIFO | No | **Yes** |
| LRU | Near-optimal | No |
| Clock/Second Chance | No | No |

> **Belady's Anomaly**: More frames → more page faults (FIFO only).

## 5. File Systems
- **Inode**: Contains metadata (owner, permissions, timestamps, data block pointers).
- **Allocation methods**: Contiguous, Linked, Indexed (inode-based).
- **UNIX inode**: Direct (12) + Single Indirect + Double Indirect + Triple Indirect pointers.

## 6. Synchronization
- **Race condition**: Outcome depends on order of execution.
- **Critical section**: Code accessing shared resource.
- **Mutex**: Binary semaphore for mutual exclusion.
- **Semaphore**: Integer counter; P(wait) decrements, V(signal) increments.
- **Monitor**: High-level synchronization construct; conditions + mutex built-in.

### Peterson's Solution (2 processes)
- Uses `flag[]` + `turn` variable; software-only solution.

## 7. I/O Disk Scheduling
| Algorithm | Seek Strategy | Performance |
|---|---|---|
| FCFS | Order of arrival | Fair but slow |
| SSTF | Nearest first | Fast but starvation |
| SCAN (Elevator) | Sweep back-and-forth | Good, no starvation |
| C-SCAN | One direction only | More uniform |

## 8. System Calls Categories
- **Process**: fork(), exec(), exit(), wait()
- **File**: open(), read(), write(), close(), unlink()
- **Device**: ioctl(), read(), write()
- **Information**: getpid(), alarm(), sleep()
- **Communication**: pipe(), shmget(), socket()

## 9. Virtual Memory — Working Set & Thrashing
- **Working Set W(t,Δ)**: set of pages referenced in the last Δ time units (window).
- Working set size guides frame allocation — each process needs ≥ |W| frames.
- **Thrashing**: total working set sizes > available frames → constant page faults → CPU util drops → OS loads more processes → worse thrashing.
- Solution: **working set model** or **page fault frequency control** (add/remove frames based on fault rate).
- **Copy-on-Write (COW)**: after fork(), parent and child share pages (read-only). On first write, OS creates a private copy — avoids copying entire address space.

## 10. Memory Allocation Strategies
| Strategy | Description | Fragmentation |
|---|---|---|
| First Fit | Allocate first hole that fits | External |
| Best Fit | Allocate smallest hole that fits | External + many small holes |
| Worst Fit | Allocate largest hole | External + wastes large holes |
| Buddy System | Divide memory into powers of 2 | Internal + external |

- **Compaction**: move all processes to one end, consolidating free space. Expensive (requires relocation).
- **Segmentation with paging**: logical segmentation + physical paging = both user view + hardware efficiency.

## 11. Inter-Process Communication (IPC)
| Mechanism | Direction | Speed | Notes |
|---|---|---|---|
| Pipe | Unidirectional | Medium | Parent-child only |
| Named Pipe (FIFO) | Unidirectional | Medium | Any two processes |
| Shared Memory | Bidirectional | **Fastest** | Requires synchronisation |
| Message Queue | Bidirectional | Medium | Structured messages |
| Semaphore | — | Fast | Synchronisation only |
| Signal | Unidirectional | Fast | Asynchronous notification |
| Socket | Bidirectional | Varies | Network or local (Unix domain) |

## 12. Scheduling Calculations
### Average Waiting Time Example (FCFS)
- P1(burst=24), P2(burst=3), P3(burst=3) all arrive at t=0.
- FCFS order: P1(0-24), P2(24-27), P3(27-30). Waiting: P1=0, P2=24, P3=27. **Avg = 17ms**.
- SJF order: P2(0-3), P3(3-6), P1(6-30). Waiting: P2=0, P3=3, P1=6. **Avg = 3ms**.
- Demonstrates SJF > FCFS for minimising average waiting time.

### Round Robin Efficiency
- Context switch overhead: if quantum q is too small relative to context switch cost c, efficiency = q/(q+c) → poor.
- Rule of thumb: 80% of CPU bursts should be shorter than q (quantum).

## 13. Deadlock — Banker's Algorithm Example
- Available = [3,3,2] (3 resource types).
- **Safe sequence** found if: for each process Pi in sequence, Need_i ≤ Available + Σ Allocation_j (j before i).
- If no safe sequence exists → unsafe state (deadlock possible, not guaranteed).

## 14. Spooling & Buffering
- **Spooling** (Simultaneous Peripheral Operations On-Line): stores I/O jobs on disk while device is busy.
  - Classic example: print spooler — multiple users "print" simultaneously to spool; printer services one at a time.
  - Allows multitasking with I/O-bound peripherals.
- **Buffering**: temporary storage between I/O device and process (single/double/circular buffering).
- **Caching**: stores frequently accessed data in faster storage (different from buffering — cached data also exists in source).

## Exam Tips (Enhanced)
- Deadlock requires ALL 4 Coffman conditions simultaneously.
- FCFS suffers from **convoy effect** (one long process blocks all others).
- **SRTF** is optimal for average waiting time (preemptive SJF).
- LRU has **no Belady's anomaly**; FIFO does (more frames → more faults with FIFO).
- Semaphore P (wait) = **decrement** (acquire); V (signal) = **increment** (release).
- fork() returns **child PID to parent**, **0 to child** — very commonly tested.
- **Thrashing** = CPU spending more time paging than executing (solution: reduce multiprogramming).
- **Working set**: pages referenced in last Δ time — dynamically changes; represents locality.
- Copy-on-Write after fork(): pages shared until first write, then private copy created.
- **Spooling** = print queue concept — decouples process from slow device.
- IPC: **shared memory is fastest** (no kernel involvement after setup); sockets are most flexible.
- Page fault handling steps: trap → find free frame → load page from disk → update page table → resume.
- Banker's algorithm = **deadlock avoidance** (not detection); checks if state remains safe after allocation.
- Watch out: **Peterson's solution** is software-only for 2 processes; **semaphores** work for n processes.