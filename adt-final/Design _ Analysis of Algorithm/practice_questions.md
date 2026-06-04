# Design & Analysis of Algorithm — Practice Questions

> 30 questions covering asymptotic analysis, sorting, divide & conquer, greedy, dynamic programming, graph algorithms, and NP-completeness.

---

## Section A: Asymptotic Notation

**Q1.** What is the time complexity of the recurrence T(n) = 2T(n/2) + n using the Master Theorem?

(A) O(n)
(B) O(n log n)
(C) O(n²)
(D) O(log n)

**>> Correct Answer: (B) O(n log n)**
**Explanation:** Master Theorem: T(n) = aT(n/b) + f(n). Here a=2, b=2, f(n)=n. Compute n^(log_b(a)) = n^(log₂2) = n^1 = n. Since f(n) = Θ(n^log_b(a)) = Θ(n), we are in Case 2: T(n) = Θ(n log n). This is merge sort's complexity.

---

**Q2.** T(n) = T(n-1) + n solves to:

(A) O(n)
(B) O(n log n)
(C) O(n²)
(D) O(2^n)

**>> Correct Answer: (C) O(n²)**
**Explanation:** Unrolling: T(n) = n + (n-1) + (n-2) + ... + 1 = n(n+1)/2 = O(n²). This is the complexity of selection sort and insertion sort's worst case — summing an arithmetic series.

---

**Q3.** T(n) = 2T(n-1) + 1 solves to:

(A) O(n)
(B) O(n²)
(C) O(n log n)
(D) O(2^n)

**>> Correct Answer: (D) O(2^n)**
**Explanation:** Unrolling: T(n) = 1 + 2 + 4 + ... + 2^n = 2^(n+1) - 1 = O(2^n). Each level doubles the subproblems. Example: naive recursive Fibonacci without memoization. Exponential growth — must optimize with DP/memoization.

---

**Q4.** Which of the following is NOT true about Big-O notation?

(A) f(n) = O(g(n)) implies f(n) ≤ c·g(n) for large n
(B) O notation gives the asymptotic upper bound
(C) If f(n) = O(n²), then f(n) = O(n³) is also valid
(D) If f(n) = O(n²), then f(n) = O(n) is also valid

**>> Correct Answer: (D) f(n) = O(n²) implies f(n) = O(n)**
**Explanation:** O is an upper bound. A tighter class (O(n)) is a subset of O(n²), not superset. If f(n) = O(n²), it might NOT be O(n). Statement (C) is valid because O(n²) ⊆ O(n³). Statement (D) would only hold if f(n) = O(n) in reality, which isn't guaranteed.

---

## Section B: Sorting Algorithms

**Q5.** Quicksort with a good pivot has expected time complexity O(n log n). What is the worst case and when does it occur?

(A) O(n log n) always; no worst case
(B) O(n²) when the pivot is always the smallest or largest element
(C) O(n²) only when all elements are equal
(D) O(n log²n) when the array is partially sorted

**>> Correct Answer: (B) O(n²) when pivot is always min or max**
**Explanation:** Quicksort worst case: every partition produces one sub-array of size n-1 and one of size 0 (e.g., sorted array with first/last element as pivot). Recurrence: T(n) = T(n-1) + O(n) → O(n²). Avoided by: random pivot, median-of-3, or randomized quicksort.

---

**Q6.** Radix sort on n numbers with d digits and k possible digit values runs in:

(A) O(n log n)
(B) O(d × (n + k))
(C) O(n × k)
(D) O(d × n log n)

**>> Correct Answer: (B) O(d × (n + k))**
**Explanation:** Radix sort: sort by each digit (d passes) using counting sort (O(n+k) per pass). Total: O(d(n+k)). When d and k are constants: O(n). Faster than comparison-based O(n log n) for fixed-width integers. LSD (Least Significant Digit) radix sort processes digits right to left.

---

**Q7.** What is the best case time complexity of Bubble Sort?

(A) O(n²)
(B) O(n log n)
(C) O(n) with early termination optimization
(D) O(1)

**>> Correct Answer: (C) O(n) with early termination**
**Explanation:** Optimized bubble sort: if no swaps occur in a pass, the array is sorted → terminate. On an already-sorted array: one pass, zero swaps, O(n). Without optimization: always O(n²). Insertion sort similarly achieves O(n) best case and is generally preferred.

---

## Section C: Divide & Conquer

**Q8.** Strassen's matrix multiplication algorithm multiplies two n×n matrices in:

(A) O(n³)
(B) O(n^2.81) approximately
(C) O(n²)
(D) O(n² log n)

**>> Correct Answer: (B) O(n^2.81)**
**Explanation:** Standard matrix multiplication: O(n³). Strassen reduces 8 multiplications to 7 per recursion: T(n) = 7T(n/2) + O(n²). By Master theorem: log₂7 ≈ 2.807. T(n) = O(n^log₂7) ≈ O(n^2.807). Theoretical improvement; practical use limited due to large constants.

---

**Q9.** Binary search on a sorted array of n elements uses the divide & conquer strategy. Its recurrence is:

(A) T(n) = 2T(n/2) + O(1) → O(n)
(B) T(n) = T(n/2) + O(1) → O(log n)
(C) T(n) = T(n-1) + O(1) → O(n)
(D) T(n) = 2T(n/2) + O(n) → O(n log n)

**>> Correct Answer: (B) T(n) = T(n/2) + O(1) → O(log n)**
**Explanation:** Binary search: compare target with middle element, recurse on ONE half (not both). One subproblem of size n/2, constant work at each level. T(n) = T(n/2) + c → telescoping: O(log n). This is Case 2 of Master theorem with a=1, b=2, f(n)=1.

---

## Section D: Greedy Algorithms

**Q10.** In the activity selection problem, the greedy strategy of always selecting the activity that finishes earliest gives:

(A) An approximate solution — not always optimal
(B) The optimal maximum number of non-overlapping activities
(C) The optimal maximum weight of activities
(D) A solution in O(n²) time

**>> Correct Answer: (B) Optimal maximum number of non-overlapping activities**
**Explanation:** Greedy proof (exchange argument): selecting the earliest-finishing activity never prevents more activities than any other choice. Sort by finish time O(n log n), scan linearly O(n). Total O(n log n). Note: for weighted activity selection, greedy fails — need DP.

---

**Q11.** Dijkstra's algorithm fails on graphs with negative edge weights because:

(A) It uses a min-heap which cannot store negative values
(B) Once a vertex is marked "done" (finalized), a later negative edge could reduce its distance
(C) The relaxation step doesn't work with negative numbers
(D) Negative weights create infinite loops

**>> Correct Answer: (B) Finalizing a vertex could be wrong if negative edges exist**
**Explanation:** Dijkstra's greedy assumption: the shortest path to a finalized vertex won't decrease. Negative edges violate this — a path through a not-yet-visited vertex with a negative edge could improve a "finalized" distance. Use Bellman-Ford (O(VE)) for negative weights.

---

**Q12.** Kruskal's algorithm for MST uses which data structure for efficient implementation?

(A) Min-heap only
(B) Union-Find (Disjoint Set Union) with path compression and union by rank
(C) Adjacency matrix
(D) Priority queue (max-heap)

**>> Correct Answer: (B) Union-Find with path compression and union by rank**
**Explanation:** Kruskal's: sort all edges by weight O(E log E), process edges in order — add to MST if it doesn't form a cycle. Cycle detection: Union-Find. With path compression + union by rank: each Union/Find ≈ O(α(V)). Total: O(E log E + E·α(V)) ≈ O(E log E).

---

**Q13.** The fractional knapsack problem is solvable optimally by greedy because:

(A) Items can be divided, so the greedy (highest value/weight ratio first) always gives optimal
(B) All items have equal weights
(C) The capacity is always larger than all items combined
(D) DP is slower for fractional problems

**>> Correct Answer: (A) Items can be divided; greedy on value/weight ratio is optimal**
**Explanation:** Fractional knapsack: sort by value/weight ratio descending, take as much of each item as possible. Greedy is optimal because taking fractions removes the discrete constraint that makes 0/1 knapsack NP-hard. 0/1 knapsack (no fractions) requires DP.

---

## Section E: Dynamic Programming

**Q14.** The longest common subsequence (LCS) of "ABCBDAB" and "BDCAB" has length:

(A) 3
(B) 4
(C) 5
(D) 2

**>> Correct Answer: (B) 4**
**Explanation:** LCS("ABCBDAB","BDCAB") = "BCAB" or "BDAB" — length 4. DP approach: L[i][j] = L[i-1][j-1]+1 if chars match, else max(L[i-1][j], L[i][j-1]). Time: O(mn), Space: O(mn) — reducible to O(min(m,n)).

---

**Q15.** In the 0/1 Knapsack problem with n items and capacity W, the DP solution has time complexity:

(A) O(n log W)
(B) O(nW)
(C) O(2^n)
(D) O(n²)

**>> Correct Answer: (B) O(nW)**
**Explanation:** DP table: dp[i][w] = max value using first i items with capacity w. Two nested loops: i from 1 to n, w from 0 to W. Total: O(nW). This is pseudo-polynomial (polynomial in n and W but W can be exponential in the input size in bits). Hence 0/1 knapsack is NP-hard (weakly NP-hard).

---

**Q16.** Floyd-Warshall algorithm computes shortest paths between:

(A) A single source and all destinations
(B) All pairs of vertices
(C) Source and closest destination only
(D) Minimum spanning tree paths

**>> Correct Answer: (B) All pairs of vertices**
**Explanation:** Floyd-Warshall: dp[i][j][k] = shortest path from i to j using vertices {1,...,k} as intermediates. Three nested loops → O(V³). Handles negative edges (but not negative cycles). Space O(V²). For sparse graphs, running Dijkstra from each vertex is faster: O(VE log V).

---

**Q17.** Matrix Chain Multiplication using DP avoids redundant computation. For n matrices, the DP solution runs in:

(A) O(n)
(B) O(n²)
(C) O(n³)
(D) O(2^n)

**>> Correct Answer: (C) O(n³)**
**Explanation:** MCM: dp[i][j] = min cost to multiply matrices i through j. Fill table for chains of length 2, 3, ..., n. Three nested loops (chain length, i, k split point) → O(n³). Space O(n²). Naive exhaustive: exponential (Catalan number of parenthesizations).

---

## Section F: Graph Algorithms

**Q18.** Bellman-Ford algorithm runs in O(VE). What advantage does it have over Dijkstra?

(A) It's faster on dense graphs
(B) It handles negative edge weights and detects negative cycles
(C) It uses less memory
(D) It requires a sorted edge list

**>> Correct Answer: (B) Handles negative weights and detects negative cycles**
**Explanation:** Bellman-Ford: relax all edges V-1 times. After V-1 relaxations, if any edge can still be relaxed, a negative cycle exists. Works for negative edges (unlike Dijkstra). Slower: O(VE) vs Dijkstra's O(E log V). Used in distance-vector routing protocols (RIP).

---

**Q19.** The Strongly Connected Components (SCC) of a directed graph can be found using:

(A) Prim's algorithm
(B) Kosaraju's algorithm (two DFS passes)
(C) Floyd-Warshall algorithm
(D) Binary search on the adjacency list

**>> Correct Answer: (B) Kosaraju's algorithm (two DFS passes)**
**Explanation:** Kosaraju's SCC: 1) DFS on original graph, record finish times. 2) Transpose the graph (reverse all edges). 3) DFS in decreasing finish time order on transposed graph — each DFS tree is an SCC. Tarjan's algorithm also finds SCCs in one DFS pass using a stack.

---

## Section G: NP-Completeness

**Q20.** A problem is NP-hard if:

(A) It is in NP and every NP problem can be reduced to it in polynomial time
(B) It can be solved in polynomial time
(C) It has no known solution
(D) It is the same as NP-complete

**>> Correct Answer: (A) Every NP problem can be poly-time reduced to it**
**Explanation:** NP-hard: at least as hard as the hardest NP problems (every NP problem ≤_p it). NP-hard problems need NOT be in NP themselves (e.g., Halting Problem is NP-hard but not NP). NP-complete = NP ∩ NP-hard (in NP AND NP-hard). P ≠ NP is assumed but not proven.

---

**Q21.** To prove a new problem Q is NP-complete, you must:

(A) Show Q ∈ P and reduce SAT to Q
(B) Show Q ∈ NP and reduce a known NP-complete problem to Q in polynomial time
(C) Show Q ∈ NP and show Q can be solved by brute force
(D) Show Q ∈ NP and reduce Q to a known NP-complete problem

**>> Correct Answer: (B) Q ∈ NP and known NP-complete ≤_p Q**
**Explanation:** To prove Q is NP-complete: 1) Show Q ∈ NP (solution verifiable in poly time). 2) Reduce a known NP-complete problem (e.g., 3-SAT) TO Q in polynomial time (not FROM Q). This shows Q is at least as hard as the known NP-complete problem. Note direction: known ≤_p Q (not Q ≤_p known).

---

**Q22.** Which of these problems is NOT NP-complete?

(A) 3-SAT
(B) Hamiltonian Cycle
(C) Minimum Spanning Tree
(D) Vertex Cover

**>> Correct Answer: (C) Minimum Spanning Tree**
**Explanation:** MST is in P — solvable in polynomial time by Prim's or Kruskal's O(E log V). 3-SAT, Hamiltonian Cycle, and Vertex Cover are all NP-complete. Euler Circuit (not Hamiltonian) is also in P (O(E) via Hierholzer's algorithm).

---

## Section H: Amortized Analysis

**Q23.** In the aggregate amortized analysis of binary counter increments (n increments on k-bit counter), the amortized cost per increment is:

(A) O(k)
(B) O(n)
(C) O(1)
(D) O(log n)

**>> Correct Answer: (C) O(1)**
**Explanation:** Total number of bit flips for n increments on a k-bit counter: bit 0 flips n times, bit 1 flips n/2, bit 2 flips n/4, ..., total = n + n/2 + n/4 + ... < 2n = O(n). Average cost per increment = O(n)/n = O(1). Counter reset (carry chain) is expensive but rare — amortized across many cheap increments.

---

**Q24.** The "accounting method" of amortized analysis assigns each operation an "amortized cost" where excess charge (credit) is:

(A) Discarded to simplify calculation
(B) Stored to pay for future expensive operations
(C) Added to the actual cost to compute average
(D) Used to reduce the problem size

**>> Correct Answer: (B) Stored to pay for future expensive operations**
**Explanation:** Accounting method: assign amortized costs to operations. If amortized cost > actual cost, store the excess as "credit" on data structure objects. Future expensive operations can use stored credits. Constraint: credit never goes negative (total amortized cost ≥ total actual cost).

---

## Section I: Space Complexity & Miscellaneous

**Q25.** An in-place algorithm for sorting uses O(___) extra space:

(A) O(n)
(B) O(n log n)
(C) O(log n) at most (for recursion stack)
(D) O(1) strictly

**>> Correct Answer: (C) O(log n) at most**
**Explanation:** In-place algorithms use O(1) auxiliary data space, but may use O(log n) call stack for recursion (which is technically acceptable). Heapsort: O(1) extra space (strictly in-place). Quicksort: O(log n) average stack, O(n) worst case. Merge sort: O(n) auxiliary space (NOT in-place by standard definition).

---

**Q26.** Which algorithm finds the k-th smallest element in an unsorted array in O(n) worst case?

(A) Quickselect with random pivot
(B) Sorting + access (O(n log n))
(C) Median of Medians algorithm
(D) Binary search

**>> Correct Answer: (C) Median of Medians**
**Explanation:** Median of Medians (BFPRT): guarantees O(n) worst case for selection. Divide array into groups of 5, find medians, recursively find median of medians, use as pivot. Guarantees partition removes at least 30% of elements. Quickselect is O(n) average but O(n²) worst case.

---

**Q27.** The longest increasing subsequence (LIS) of [3, 1, 4, 1, 5, 9, 2, 6] is:

(A) 3
(B) 4
(C) 5
(D) 6

**>> Correct Answer: (B) 4**
**Explanation:** LIS: [1, 4, 5, 9] or [1, 4, 5, 6] or [1, 2, 6] (length 3) — actually [1, 4, 5, 9] = length 4. DP approach: O(n²). Patience sorting approach (using binary search): O(n log n). LIS length = 4 for this array.

---

**Q28.** The subset sum problem asks if a subset of numbers sums to a target W. It is:

(A) Solvable in O(n log n) by sorting
(B) NP-complete (weakly), but solvable by DP in O(nW) pseudo-polynomial
(C) Solvable greedily in O(n)
(D) O(2^n) with no better known algorithm

**>> Correct Answer: (B) NP-complete; DP O(nW) pseudo-polynomial**
**Explanation:** Subset sum is NP-complete. DP solution: dp[i][w] = true if subset of first i elements sums to w. Time O(nW) — pseudo-polynomial (W is not polynomial in input size). Reduces to 0/1 Knapsack. For small W, DP is practical.

---

**Q29.** Huffman coding is an example of:

(A) Dynamic programming
(B) Greedy algorithm
(C) Divide and conquer
(D) Backtracking

**>> Correct Answer: (B) Greedy algorithm**
**Explanation:** Huffman coding: build an optimal prefix-free code using a greedy approach — always merge the two lowest-frequency nodes. Uses a min-heap (priority queue). Proven optimal via an exchange argument. Results in variable-length codes where frequent symbols get shorter codes.

---

**Q30.** The traveling salesman problem (TSP) is NP-hard. The best known exact algorithm runs in:

(A) O(n!)
(B) O(2^n × n²) using Held-Karp DP
(C) O(n³) using DP
(D) O(n log n) using greedy

**>> Correct Answer: (B) O(2^n × n²) Held-Karp DP**
**Explanation:** Held-Karp (Bellman-Held-Karp): bitmask DP where dp[S][i] = min cost path visiting exactly set S and ending at city i. States: 2^n subsets × n endpoints × O(n) transitions = O(2^n × n²), space O(2^n × n). Huge improvement over O(n!) brute force, but still exponential.

---

## Quick Reference: Common Complexities

| Algorithm | Best | Average | Worst |
|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) |
| Dijkstra (heap) | — | O(E log V) | O(E log V) |
| Bellman-Ford | — | O(VE) | O(VE) |
| Floyd-Warshall | — | O(V³) | O(V³) |
| LCS / 0-1 Knapsack | — | O(mn) / O(nW) | — |
