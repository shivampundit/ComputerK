# [Back to Index](README.md)

# 🚀 HIGH PERFORMANCE COMPUTING — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Parallel Computing Fundamentals
2. Flynn's Taxonomy & Architecture
3. Interconnection Networks
4. Parallel Programming Models
5. Performance Metrics & Amdahl's Law
6. GPU Computing
7. Cluster & Grid Computing
8. Cloud Computing & HPC

---

# ⚡ MODULE 1: PARALLEL COMPUTING FUNDAMENTALS

## 1.1 Why Parallel Computing?
- **Single-core limits:** Processor clock speeds plateaued (~3–5 GHz) due to heat/power.
- **Solution:** Use multiple processors/cores in parallel.
- **Types of parallelism:**
  - **Bit-level:** 32-bit vs 64-bit processor (wider data path).
  - **Instruction-level (ILP):** Pipeline, superscalar (execute multiple instructions/cycle).
  - **Data parallelism (SIMD):** Same operation on multiple data elements.
  - **Task parallelism:** Different tasks on different processors.

## 1.2 Parallel Computing Terms

| Term | Definition |
|------|------------|
| **Multiprocessor** | Multiple processors sharing memory (UMA or NUMA) |
| **Multicomputer** | Multiple computers with separate memory (message passing) |
| **Cluster** | Network of workstations/servers acting as HPC system |
| **Supercomputer** | Purpose-built highest-performance system |
| **Speedup** | Sequential time / Parallel time |
| **Efficiency** | Speedup / Number of processors |
| **Scalability** | How well performance improves as resources added |
| **Granularity** | Ratio of computation to communication |

## 1.3 Decomposition Strategies

| Strategy | How | Example |
|----------|-----|---------|
| **Domain Decomposition** | Divide data; each process handles its portion | Weather simulation |
| **Functional Decomposition** | Divide by task/function | Assembly line pipeline |
| **Pipeline Decomposition** | Stages pass data through pipeline | Video encoding |

---

### MCQs — Section 1

## Q1. Instruction Level Parallelism (ILP) is achieved through:
A. Running separate programs on different CPUs  
B. Superscalar execution and pipelining within a single processor  
C. Distributing data across multiple computers  
D. Using GPU cores

> **Correct Option: B**
> **Explanation:** ILP executes multiple instructions simultaneously within a single processor using pipelines and superscalar design — not dependent on multiple CPUs.

---

# 🏗️ MODULE 2: FLYNN'S TAXONOMY & ARCHITECTURE

## 2.1 Flynn's Taxonomy

| Class | Instructions | Data Streams | Description | Examples |
|-------|-------------|-------------|-------------|---------|
| **SISD** | Single | Single | Classic uniprocessor | Traditional CPU |
| **SIMD** | Single | Multiple | Same instruction, many data elements | GPU, SSE/AVX |
| **MISD** | Multiple | Single | Fault tolerance; rarely used | Space shuttle redundancy |
| **MIMD** | Multiple | Multiple | Most common HPC model | Multicore CPUs, clusters |

## 2.2 Memory Organization in MIMD

| Model | Description | Latency | Scale | Examples |
|-------|-------------|---------|-------|---------|
| **UMA (SMP)** | Uniform Memory Access; shared memory | Equal for all | ~32 cores | Multi-socket x86 server |
| **NUMA** | Non-Uniform Memory Access; each processor has local memory | Varies | 100s cores | AMD EPYC, SGI |
| **COMA** | Cache Only Memory Access; all memory is cache | Complex | Research | |
| **MPP** | Massively Parallel Processing; completely separate memory | High (network) | 1000s nodes | IBM Blue Gene |
| **Distributed** | Networked computers; no shared memory | High | Unlimited | Beowulf clusters |

## 2.3 Symmetric Multiprocessing (SMP)
- Multiple processors on same bus, sharing single memory.
- **Bus contention** limits scalability beyond ~8–16 processors.
- **Cache coherence:** Ensure all processors see consistent memory view.
  - **MESI Protocol:** Modified, Exclusive, Shared, Invalid states per cache line.

---

### MCQs — Section 2

## Q2. NUMA (Non-Uniform Memory Access) addresses which limitation of UMA?
A. Limited CPU speed  
B. Bus contention bottleneck in large-scale SMP systems  
C. Lack of GPU support  
D. Network bandwidth limitations

> **Correct Option: B**
> **Explanation:** In UMA/SMP, all processors share a single bus — creates contention bottleneck with many processors. NUMA gives each processor local memory for local access, reducing bus contention.

---

# 🔌 MODULE 3: INTERCONNECTION NETWORKS

## 3.1 Importance
- Performance of parallel system heavily depends on how processors communicate.
- **Key metrics:** Bandwidth, latency, diameter, bisection width.

## 3.2 Network Topologies

| Topology | Diameter | Bisection Bandwidth | Cost | Scalability |
|----------|---------|---------------------|------|-------------|
| **Linear Array** | N−1 | 1 | Low | Poor |
| **Ring** | N/2 | 2 | Low | Moderate |
| **Mesh (2D)** | 2(√N−1) | √N | Moderate | Good |
| **Torus** | √N | 2√N | Moderate | Good |
| **Hypercube** | log N | N/2 | High | Excellent |
| **Fat Tree** | 2 log N | N/2 | High | Excellent |
| **Butterfly** | log N | N/2 | High | Excellent |
| **Crossbar** | 1 | N²/4 | Very High | Excellent but expensive |

## 3.3 Routing in Interconnects
- **Deterministic:** Fixed path (e.g., dimension-order routing in mesh).
- **Adaptive:** Choose path based on traffic conditions.
- **Store and forward:** Entire message stored at node, then forwarded.
- **Cut-through (wormhole):** First flit forwarded before full message arrives — lower latency.

## 3.4 High-Performance Interconnects

| Interconnect | Speed | Use |
|-------------|-------|-----|
| **InfiniBand** | Up to 600 Gbps | HPC clusters, supercomputers |
| **Cray Aries** | 8.6 Tbps | Cray supercomputers |
| **Intel Omni-Path** | 100 Gbps | HPC clusters |
| **Ethernet (100G/400G)** | 100–400 Gbps | Cloud HPC, cost-effective |
| **NVLink** | 600 GB/s | GPU-GPU communication (NVIDIA) |

---

### MCQs — Section 3

## Q3. Which network topology has the smallest diameter (maximum 1 hop between any two nodes)?
A. Hypercube  
B. Ring  
C. Crossbar (full mesh)  
D. Fat Tree

> **Correct Option: C**
> **Explanation:** Crossbar switch provides direct connection between every pair of nodes — diameter = 1. Most expensive but lowest latency.

---

# 🧑‍💻 MODULE 4: PARALLEL PROGRAMMING MODELS

## 4.1 Shared Memory Programming

| Model | Description | Tools |
|-------|-------------|-------|
| **OpenMP** | Multi-threading via compiler directives; shared memory | C/C++/Fortran with #pragma omp |
| **Pthreads** | POSIX threads; lower-level; explicit synchronization | C |
| **Intel TBB** | Task-based threading; C++ | C++ |
| **C++11 threads** | Standard library threads | C++11 |

**OpenMP Example:**
```c
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    a[i] = b[i] + c[i];   // Runs in parallel across threads
}
```

## 4.2 Distributed Memory Programming

| Model | Description | Tools |
|-------|-------------|-------|
| **MPI (Message Passing Interface)** | Standard for distributed memory; explicit message passing | MPICH, OpenMPI |
| **Spark / Hadoop** | Data-parallel; high-level abstraction | Java, Python |
| **PGAS (Partitioned Global Address Space)** | Global address space; local/remote distinction | UPC, Chapel |

**MPI Key Functions:**
- `MPI_Init`, `MPI_Finalize` — start/end
- `MPI_Comm_rank` — get process rank (ID)
- `MPI_Comm_size` — total number of processes
- `MPI_Send`, `MPI_Recv` — point-to-point communication
- `MPI_Bcast` — broadcast to all
- `MPI_Reduce` — combine data from all (sum, max, etc.)
- `MPI_Allreduce` — reduce + distribute result to all

## 4.3 Hybrid Programming
- **MPI + OpenMP:** MPI for inter-node; OpenMP within each node.
- Most common model in modern HPC clusters.

---

### MCQs — Section 4

## Q4. OpenMP is used for:
A. Distributed memory parallel programming  
B. GPU programming  
C. Shared memory multithreading using compiler directives  
D. Message passing between compute nodes

> **Correct Option: C**
> **Explanation:** OpenMP uses `#pragma omp` directives to parallelize loops and sections in C/C++/Fortran for shared-memory systems (multicore CPUs).

## Q5. MPI_Reduce combines data from all processes and:
A. Sends result to all processes  
B. Sends result only to root process  
C. Broadcasts to all  
D. Discards the result

> **Correct Option: B**
> **Explanation:** MPI_Reduce collects data from all processes, applies an operation (sum, max, etc.), and sends the result only to the root process. MPI_Allreduce sends to all.

---

# 📈 MODULE 5: PERFORMANCE METRICS & AMDAHL'S LAW

## 5.1 Key Performance Metrics

| Metric | Formula | Meaning |
|--------|---------|---------|
| **Speedup (S)** | T_serial / T_parallel | How much faster with parallelism |
| **Efficiency (E)** | S / P | Fraction of time processors are busy |
| **Throughput** | Tasks / Time | Rate of completing tasks |
| **FLOPS** | Floating point ops/sec | HPC performance measure |
| **Latency** | Time for single operation | Response time |

## 5.2 Amdahl's Law
- **Predicts maximum speedup** with p processors given serial fraction f.

$$S(p) = \frac{1}{f + \frac{1-f}{p}}$$

- **f** = fraction of program that is serial (cannot be parallelized).
- **As p → ∞:** S_max = 1/f

**Example:** If 20% of program is serial (f=0.2), max speedup = 1/0.2 = **5×** regardless of processors!

| Serial Fraction (f) | Max Speedup (unlimited CPUs) |
|--------------------|------------------------------|
| 50% | 2× |
| 20% | 5× |
| 10% | 10× |
| 1% | 100× |
| 0.1% | 1000× |

## 5.3 Gustafson's Law
- **Counter to Amdahl:** As problem size scales with processors, speedup can be higher.
- **Scaled speedup:** S(p) = p − f(p−1)
- Argument: With more processors, we solve bigger problems, not just the same problem faster.

## 5.4 FLOPS Scale

| Unit | FLOPS | Current Leaders |
|------|-------|----------------|
| Teraflops (TF) | 10¹² | High-end desktop GPU |
| Petaflops (PF) | 10¹⁵ | Top 10 supercomputers |
| Exaflops (EF) | 10¹⁸ | Frontier (1.1 EF, #1 as of 2023) |

**TOP500:** List of world's most powerful supercomputers, updated every 6 months.

---

### MCQs — Section 5

## Q6. According to Amdahl's Law, if 25% of an application is serial, the maximum speedup achievable is:
A. 4×  
B. 3×  
C. 8×  
D. Unlimited

> **Correct Option: A**
> **Explanation:** Amdahl's Law: Max speedup = 1/f = 1/0.25 = 4×. No matter how many processors, the serial portion limits speedup to 4×.

## Q7. The unit "Petaflop" represents:
A. 10⁹ floating point operations per second  
B. 10¹² floating point operations per second  
C. 10¹⁵ floating point operations per second  
D. 10¹⁸ floating point operations per second

> **Correct Option: C**
> **Explanation:** 1 Petaflop = 10¹⁵ FLOPS. Peta = 10¹⁵. (Tera=10¹², Peta=10¹⁵, Exa=10¹⁸).

---

# 🎮 MODULE 6: GPU COMPUTING

## 6.1 GPU Architecture
- **GPU (Graphics Processing Unit):** Originally for graphics; now general-purpose computation (GPGPU).
- **Thousands of small cores** (vs CPUs with few powerful cores).
- **NVIDIA A100:** 6912 CUDA cores, 80 GB HBM2e memory.

## 6.2 CPU vs GPU

| Feature | CPU | GPU |
|---------|-----|-----|
| Cores | 4–128 | 1000s |
| Core design | Complex, high-frequency | Simple, low-frequency |
| Thread handling | Few, heavy threads | Millions of light threads |
| Memory | Cache-focused | High-bandwidth HBM |
| Best for | Sequential, complex logic | Parallel, uniform computation |
| Programming | OpenMP, pthreads | CUDA (NVIDIA), OpenCL |

## 6.3 CUDA Programming Model (NVIDIA)
- **Kernel:** Function that runs on GPU.
- **Thread:** Basic execution unit.
- **Block:** Group of threads (share shared memory).
- **Grid:** Collection of blocks.
- **Memory types:** Global, shared, constant, register, local.

```c
// Launch 256 blocks × 256 threads/block
myKernel<<<256, 256>>>(d_data);
```

## 6.4 GPU Applications in HPC

| Application | Domain |
|-------------|--------|
| Deep Learning training | AI/ML |
| Molecular dynamics | Bioinformatics |
| Weather/climate simulation | Science |
| Financial modeling | Finance |
| Seismic analysis | Oil & Gas |
| Image/signal processing | Engineering |
| Cryptocurrency mining | Finance |

---

### MCQs — Section 6

## Q8. CUDA is a parallel computing platform developed by:
A. AMD  
B. Intel  
C. NVIDIA  
D. ARM

> **Correct Option: C**
> **Explanation:** CUDA (Compute Unified Device Architecture) is NVIDIA's proprietary parallel computing platform and programming model for GPU-accelerated computing.

## Q9. Compared to CPUs, GPUs have:
A. Fewer but more powerful cores  
B. Thousands of simpler cores optimized for parallel tasks  
C. Higher single-thread performance  
D. Lower memory bandwidth

> **Correct Option: B**
> **Explanation:** GPUs contain thousands of small SIMT (Single Instruction Multiple Thread) cores for data-parallel computation, vs CPUs' few complex cores for serial/complex logic.

---

# 🖥️ MODULE 7: CLUSTER & GRID COMPUTING

## 7.1 Cluster Computing

| Component | Description |
|-----------|-------------|
| **Nodes** | Individual computers (commodity hardware often) |
| **Interconnect** | High-speed network (InfiniBand, 100G Ethernet) |
| **Head Node** | Job scheduler, management, login |
| **Compute Nodes** | Actual computation |
| **Storage Nodes** | Parallel file system (Lustre, GPFS, Ceph) |
| **Job Scheduler** | SLURM, PBS, LSF |

## 7.2 Cluster Types

| Type | Description |
|------|-------------|
| **HPC Cluster** | Tightly coupled; MPI; scientific computing |
| **HA Cluster** | High Availability; failover; Pacemaker/Corosync |
| **Load Balancing Cluster** | Distribute web/app load; nginx, HAProxy |
| **Beowulf Cluster** | Commodity PC cluster running Linux; cost-effective HPC |

## 7.3 Grid Computing
- **Grid:** Geographically distributed heterogeneous resources managed as single system.
- **Middleware:** Globus, UNICORE.
- **Use cases:** LHC (CERN) data analysis, SETI@home, protein folding.
- **Differences from Cluster:**

| | Cluster | Grid |
|-|---------|------|
| Location | Single site | Geographically distributed |
| Hardware | Homogeneous | Heterogeneous |
| Admin | Single | Multiple orgs |
| Coupling | Tight | Loose |

---

### MCQs — Section 7

## Q10. SLURM in an HPC cluster is used for:
A. File system management  
B. Network configuration  
C. Job scheduling and resource management  
D. Security and authentication

> **Correct Option: C**
> **Explanation:** SLURM (Simple Linux Utility for Resource Management) is a widely used open-source job scheduler for HPC clusters — allocates resources and queues/runs jobs.

---

# ☁️ MODULE 8: CLOUD COMPUTING & HPC

## 8.1 Cloud Computing Models

| Model | Description | User Controls | Examples |
|-------|-------------|---------------|---------|
| **IaaS** | Infrastructure as a Service | OS, middleware, apps | AWS EC2, Azure VM, GCP CE |
| **PaaS** | Platform as a Service | Applications only | AWS Elastic Beanstalk, Heroku |
| **SaaS** | Software as a Service | Nothing (just use) | Gmail, Salesforce, Office 365 |
| **FaaS/Serverless** | Function as a Service | Code only | AWS Lambda, Azure Functions |

## 8.2 Cloud Deployment Models

| Model | Access | Examples |
|-------|--------|---------|
| **Public Cloud** | Internet; multi-tenant | AWS, Azure, GCP |
| **Private Cloud** | Organization only | OpenStack, VMware |
| **Hybrid Cloud** | Mix of public + private | AWS Outposts, Azure Arc |
| **Community Cloud** | Shared by organizations with common goal | Government cloud, HIPAA cloud |
| **Multi-Cloud** | Multiple cloud providers | AWS + Azure + GCP |

## 8.3 HPC on Cloud

| Service | Provider | Description |
|---------|---------|-------------|
| **AWS Parallel Cluster** | Amazon | Automated HPC cluster provisioning |
| **Azure HPC** | Microsoft | HPC VMs + InfiniBand |
| **Google Cloud HPC** | Google | HPC toolkit; A100 instances |
| **Spot/Preemptible Instances** | All | Low-cost interruptible compute for HPC |

## 8.4 Virtualization in HPC

| Technology | Description |
|-----------|-------------|
| **Type 1 Hypervisor (Bare Metal)** | VMware ESXi, Hyper-V, KVM — directly on hardware |
| **Type 2 Hypervisor (Hosted)** | VirtualBox, VMware Workstation — on OS |
| **Containers (Docker)** | OS-level virtualization; lighter than VMs |
| **Kubernetes** | Container orchestration; autoscaling |
| **SR-IOV** | Single Root I/O Virtualization — direct hardware access for VMs |

## 8.5 Key Cloud Computing Characteristics (NIST)

| Characteristic | Description |
|----------------|-------------|
| **On-demand self-service** | Provision resources without human interaction |
| **Broad network access** | Available over network via standard mechanisms |
| **Resource pooling** | Multi-tenant model; dynamic allocation |
| **Rapid elasticity** | Scale up/down quickly |
| **Measured service** | Pay for what you use |

---

### MCQs — Section 8

## Q11. Which cloud service model gives the user the most control over the infrastructure?
A. SaaS  
B. PaaS  
C. IaaS  
D. FaaS

> **Correct Option: C**
> **Explanation:** IaaS provides raw computing infrastructure (VMs, storage, networking); user manages OS, middleware, runtime, and applications — most control.

## Q12. According to NIST, "rapid elasticity" in cloud computing means:
A. Secure data transfer  
B. Data geographically replicated  
C. Resources can be quickly provisioned and released to scale  
D. Multiple tenants share the same hardware

> **Correct Option: C**
> **Explanation:** Rapid elasticity: cloud resources can be elastically provisioned/released, automatically scaling with demand — appearing as unlimited capacity to users.

## Q13. A Type 1 hypervisor differs from Type 2 in that:
A. Type 1 is slower  
B. Type 1 runs directly on hardware without a host OS  
C. Type 2 offers better performance  
D. Type 1 only supports Linux

> **Correct Option: B**
> **Explanation:** Type 1 (bare-metal) hypervisors run directly on hardware (VMware ESXi, KVM, Hyper-V) — better performance. Type 2 runs on top of a host OS (VirtualBox).

---

## ⚡ Quick Reference: HPC Vocabulary

| Term | Meaning |
|------|---------|
| **Latency** | Time for a single operation (ms, ns) |
| **Throughput** | Operations per second |
| **Bandwidth** | Data transfer rate (GB/s) |
| **Strong Scaling** | Solve same problem faster with more processors |
| **Weak Scaling** | Solve larger problem in same time with more processors |
| **Load Balancing** | Distribute work evenly across processors |
| **Overhead** | Extra cost of parallelism (communication, synchronization) |
| **Grain Size** | Amount of work per parallel task |
| **Race Condition** | Non-deterministic output due to unsynchronized parallel access |
| **Deadlock** | Circular wait in parallel programs |

---

*End of Topic 15 — High Performance Computing*  
*[← Back to Index](README.md)*
