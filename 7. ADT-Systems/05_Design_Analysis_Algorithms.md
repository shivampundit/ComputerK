# [Back to Index](README.md)

# ⚙️ DESIGN & ANALYSIS OF ALGORITHMS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Algorithm Analysis & Asymptotic Notation
2. Recurrence Relations
3. Divide and Conquer
4. Greedy Algorithms
5. Dynamic Programming
6. Backtracking & Branch-and-Bound
7. Graph Algorithms
8. NP-Completeness & Complexity Classes

---

# 📊 MODULE 1: ALGORITHM ANALYSIS & ASYMPTOTIC NOTATION

## 1.1 What is an Algorithm?
- **Finite** set of well-defined steps to solve a problem.
- **Properties:** Input, Output, Definiteness, Finiteness, Effectiveness.

## 1.2 Asymptotic Notations

| Notation | Name | Meaning | Formal Definition |
|----------|------|---------|-------------------|
| **O (Big-O)** | Upper bound | Growth rate ≤ f(n) | ∃c,n₀: T(n) ≤ c·f(n) for all n ≥ n₀ |
| **Ω (Omega)** | Lower bound | Growth rate ≥ f(n) | ∃c,n₀: T(n) ≥ c·f(n) for all n ≥ n₀ |
| **Θ (Theta)** | Tight bound | Growth rate = f(n) | Both O and Ω |
| **o (little-o)** | Strict upper bound | Growth rate < f(n) | Not tight upper bound |
| **ω (little-omega)** | Strict lower bound | Growth rate > f(n) | Not tight lower bound |

## 1.3 Common Growth Rates (Slow → Fast)

| Complexity | Name | Example Algorithm |
|-----------|------|-------------------|
| O(1) | Constant | Array access, Hash lookup |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort, Heap sort |
| O(n²) | Quadratic | Bubble sort, Insertion sort |
| O(n³) | Cubic | Matrix multiplication (naive) |
| O(2ⁿ) | Exponential | Subset enumeration |
| O(n!) | Factorial | Permutation generation |

## 1.4 Best, Average, Worst Case
- **Worst Case:** Maximum time over all inputs of size n. (Most commonly analyzed)
- **Best Case:** Minimum time. (Often trivial)
- **Average Case:** Expected time over random inputs. (Requires probability model)

---

### MCQs — Section 1

## Q1. O(n log n) is classified as:
A. Polynomial  
B. Exponential  
C. Logarithmic  
D. Constant

> **Correct Option: A**
> **Explanation:** O(n log n) is a polynomial-time complexity (grows as polynomial function of n, specifically between linear and quadratic).

## Q2. For an algorithm with T(n) = 3n² + 2n + 5, the Big-O complexity is:
A. O(n)  
B. O(n²)  
C. O(n³)  
D. O(3n²)

> **Correct Option: B**
> **Explanation:** Drop constants and lower-order terms. Dominant term = n² → O(n²).

---

# 🔁 MODULE 2: RECURRENCE RELATIONS

## 2.1 Master Theorem
For recurrence: **T(n) = aT(n/b) + f(n)**, where a ≥ 1, b > 1:

| Case | Condition | Solution |
|------|-----------|----------|
| Case 1 | f(n) = O(n^(log_b a − ε)) | T(n) = Θ(n^log_b a) |
| Case 2 | f(n) = Θ(n^log_b a) | T(n) = Θ(n^log_b a · log n) |
| Case 3 | f(n) = Ω(n^(log_b a + ε)) | T(n) = Θ(f(n)) |

## 2.2 Master Theorem Examples

| Recurrence | a | b | log_b a | f(n) | Case | Solution |
|-----------|---|---|---------|------|------|----------|
| T(n) = 2T(n/2) + n | 2 | 2 | 1 | n¹ | Case 2 | Θ(n log n) |
| T(n) = 2T(n/2) + 1 | 2 | 2 | 1 | n⁰ | Case 1 | Θ(n) |
| T(n) = 4T(n/2) + n | 4 | 2 | 2 | n¹ | Case 1 | Θ(n²) |
| T(n) = 4T(n/2) + n² | 4 | 2 | 2 | n² | Case 2 | Θ(n² log n) |

## 2.3 Other Methods
- **Substitution Method:** Guess form, prove by induction.
- **Recursion Tree Method:** Draw tree, sum costs at each level.

---

### MCQs — Section 2

## Q3. For merge sort, T(n) = 2T(n/2) + n. Using Master Theorem, T(n) =
A. Θ(n)  
B. Θ(n log n)  
C. Θ(n²)  
D. Θ(log n)

> **Correct Option: B**
> **Explanation:** a=2, b=2, log₂2=1. f(n)=n=n¹. Case 2 applies → Θ(n log n).

## Q4. Recurrence T(n) = T(n-1) + 1 solves to:
A. O(log n)  
B. O(n)  
C. O(n log n)  
D. O(n²)

> **Correct Option: B**
> **Explanation:** T(n) = T(n-1)+1 → T(n-1) = T(n-2)+1 → ... T(n) = n·O(1) = O(n).

---

# ✂️ MODULE 3: DIVIDE AND CONQUER

## 3.1 Strategy
1. **Divide:** Break problem into smaller subproblems of same type.
2. **Conquer:** Recursively solve subproblems.
3. **Combine:** Merge solutions.

## 3.2 Key D&C Algorithms

| Algorithm | Recurrence | Complexity | Notes |
|-----------|-----------|------------|-------|
| **Merge Sort** | T(n) = 2T(n/2) + n | O(n log n) | Stable, not in-place |
| **Quick Sort** | T(n) = 2T(n/2) + n avg | O(n log n) avg | In-place, unstable |
| **Binary Search** | T(n) = T(n/2) + 1 | O(log n) | Requires sorted array |
| **Strassen's Matrix Mult.** | T(n) = 7T(n/2) + n² | O(n^2.81) | Beats naive O(n³) |
| **Closest Pair of Points** | T(n) = 2T(n/2) + n | O(n log n) | Geometric algorithm |
| **Karatsuba Multiplication** | T(n) = 3T(n/2) + n | O(n^1.585) | Beats O(n²) grade-school mult. |

## 3.3 Quick Sort Partitioning
- **Lomuto:** Simple, uses last element as pivot.
- **Hoare:** More efficient, uses two pointers from both ends.
- **Worst Case:** Already sorted array with bad pivot selection → O(n²).
- **Randomized Quick Sort:** Random pivot selection → O(n log n) expected.

---

### MCQs — Section 3

## Q5. Strassen's algorithm for n×n matrix multiplication has time complexity:
A. O(n²)  
B. O(n³)  
C. O(n^2.81)  
D. O(n² log n)

> **Correct Option: C**
> **Explanation:** Strassen uses 7 recursive multiplications instead of 8 → T(n)=7T(n/2)+O(n²) → O(n^log₂7) ≈ O(n^2.807).

## Q6. Which of the following is NOT a divide and conquer algorithm?
A. Merge Sort  
B. Binary Search  
C. Dijkstra's Shortest Path  
D. Quick Sort

> **Correct Option: C**
> **Explanation:** Dijkstra's is a greedy algorithm. Merge Sort, Binary Search, Quick Sort all use divide and conquer.

---

# 💰 MODULE 4: GREEDY ALGORITHMS

## 4.1 Greedy Strategy
- Make locally optimal choice at each step.
- Hope local optimum leads to global optimum.
- **Greedy works when:** Greedy choice property + Optimal substructure hold.

## 4.2 Key Greedy Algorithms

| Algorithm | Problem | Time | Greedy Choice |
|-----------|---------|------|---------------|
| **Activity Selection** | Max non-overlapping activities | O(n log n) | Select activity finishing earliest |
| **Huffman Coding** | Optimal prefix-free encoding | O(n log n) | Merge two lowest-frequency nodes |
| **Kruskal's MST** | Minimum spanning tree | O(E log E) | Add smallest edge not forming cycle |
| **Prim's MST** | Minimum spanning tree | O(E log V) | Add smallest edge from cut |
| **Dijkstra's SSSP** | Shortest path (non-negative weights) | O((V+E) log V) | Always process shortest known vertex |
| **Fractional Knapsack** | Maximize value with weight limit | O(n log n) | Take item with highest value/weight ratio |

## 4.3 Greedy vs Dynamic Programming

| Aspect | Greedy | Dynamic Programming |
|--------|--------|---------------------|
| Choice | Single greedy choice | All choices considered |
| Subproblems | One subproblem | Many overlapping subproblems |
| Feasibility | Must prove greedy works | Always correct (if designed right) |
| Speed | Faster | Slower |
| **0/1 Knapsack** | ❌ Doesn't work | ✅ Works |
| **Fractional Knapsack** | ✅ Works | Overkill |

---

### MCQs — Section 4

## Q7. Huffman coding is based on which algorithm design technique?
A. Dynamic Programming  
B. Backtracking  
C. Greedy  
D. Divide and Conquer

> **Correct Option: C**
> **Explanation:** Huffman coding greedily merges the two lowest-frequency symbols at each step — a classic greedy algorithm.

## Q8. Dijkstra's algorithm fails when:
A. Graph is connected  
B. Graph has negative weight edges  
C. Graph is directed  
D. Graph has cycles

> **Correct Option: B**
> **Explanation:** Dijkstra's greedy choice assumes: once a vertex is processed, its shortest distance is final. Negative edges violate this.

---

# 📦 MODULE 5: DYNAMIC PROGRAMMING

## 5.1 DP Strategy
- **Optimal Substructure:** Optimal solution contains optimal solutions to subproblems.
- **Overlapping Subproblems:** Same subproblems solved multiple times.
- **Memoization (Top-Down):** Recursion + cache.
- **Tabulation (Bottom-Up):** Fill table iteratively.

## 5.2 Key DP Problems

| Problem | Recurrence | Complexity | Key Idea |
|---------|-----------|------------|----------|
| **Fibonacci** | F(n) = F(n-1)+F(n-2) | O(n) | Cache intermediate results |
| **0/1 Knapsack** | dp[i][w] = max(dp[i-1][w], val[i]+dp[i-1][w-wt[i]]) | O(nW) | Include or exclude item |
| **LCS** | dp[i][j] = dp[i-1][j-1]+1 if match, else max(dp[i-1][j], dp[i][j-1]) | O(mn) | Longest Common Subsequence |
| **LIS** | dp[i] = max(dp[j]+1) for j < i where a[j] < a[i] | O(n²) or O(n log n) | Longest Increasing Subsequence |
| **Edit Distance** | dp[i][j] = min(insert, delete, replace) | O(mn) | Levenshtein distance |
| **Matrix Chain Mult.** | dp[i][j] = min(dp[i][k]+dp[k+1][j]+p[i-1]p[k]p[j]) | O(n³) | Optimal parenthesization |
| **Coin Change** | dp[i] = min(dp[i-coin]+1) | O(amount×n) | Min coins to make amount |
| **Floyd-Warshall** | dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j]) | O(V³) | All-pairs shortest path |

## 5.3 DP vs Greedy

| Property | DP | Greedy |
|---------- |----|--------|
| Subproblem type | Overlapping | Non-overlapping |
| Solution method | Consider all choices | One greedy choice |
| 0/1 Knapsack | ✅ | ❌ |
| Coin Change | ✅ | ✅ (canonical) |

---

### MCQs — Section 5

## Q9. Dynamic programming applies when a problem has:
A. Non-overlapping subproblems  
B. Overlapping subproblems and optimal substructure  
C. Only greedy choice property  
D. Only optimal substructure

> **Correct Option: B**
> **Explanation:** DP requires both: overlapping subproblems (to benefit from caching) and optimal substructure.

## Q10. LCS (Longest Common Subsequence) of "ABCBDAB" and "BDCABA" has length:
A. 3  
B. 4  
C. 5  
D. 6

> **Correct Option: B**
> **Explanation:** LCS = "BCBA" or "BDAB" — length 4. (Classic DP example.)

---

# 🔄 MODULE 6: BACKTRACKING & BRANCH AND BOUND

## 6.1 Backtracking
- **Strategy:** Try candidate solution; abandon it when it can't lead to valid solution (prune); backtrack and try next.
- **Applications:**

| Problem | Approach |
|---------|----------|
| N-Queens | Place queens row by row; backtrack if conflict |
| Sudoku | Fill cell; backtrack if invalid |
| Graph Coloring | Color vertex; backtrack if constraint violated |
| Hamiltonian Path | Build path; backtrack if dead end |
| Subset Sum | Include/exclude element; backtrack when sum exceeds target |

## 6.2 Branch and Bound
- Like backtracking, but uses **bounding function** to prune branches.
- Calculates upper/lower bound of partial solution — prune if can't beat current best.
- **Used for optimization problems:** TSP (Traveling Salesman), 0/1 Knapsack.

| | Backtracking | Branch & Bound |
|-|-------------|----------------|
| Type | Decision/feasibility | Optimization |
| Pruning | Based on constraints | Based on bounds |
| Example | N-Queens | TSP, 0/1 Knapsack |

---

### MCQs — Section 6

## Q11. N-Queens problem is solved using:
A. Dynamic Programming  
B. Greedy Algorithm  
C. Backtracking  
D. Divide and Conquer

> **Correct Option: C**
> **Explanation:** N-Queens explores placements and backtracks when a queen attacks another — classic backtracking.

---

# 🌐 MODULE 7: IMPORTANT GRAPH ALGORITHMS SUMMARY

## 7.1 Algorithm Selection Guide

| Problem | Algorithm | Complexity |
|---------|-----------|------------|
| SSSP — unweighted | BFS | O(V+E) |
| SSSP — non-negative weights | Dijkstra's | O((V+E) log V) |
| SSSP — with negative weights | Bellman-Ford | O(VE) |
| All-pairs shortest path | Floyd-Warshall | O(V³) |
| MST | Kruskal's or Prim's | O(E log E) or O(E log V) |
| Topological Sort | DFS-based or Kahn's | O(V+E) |
| Strongly Connected Components | Kosaraju's or Tarjan's | O(V+E) |
| Cycle detection — undirected | DFS / Union-Find | O(V+E) |
| Cycle detection — directed | DFS (back edge detection) | O(V+E) |
| Bipartite checking | BFS/DFS (2-coloring) | O(V+E) |

---

# 🔴 MODULE 8: NP-COMPLETENESS & COMPLEXITY CLASSES

## 8.1 Complexity Classes

| Class | Definition | Problems |
|-------|------------|----------|
| **P** | Solvable in polynomial time | Sorting, Shortest Path, MST |
| **NP** | Verifiable in polynomial time | SAT, Clique, Hamiltonian Path |
| **NP-Hard** | At least as hard as NP; not necessarily in NP | TSP optimization, Halting problem |
| **NP-Complete** | Both NP and NP-Hard | SAT, 3-SAT, Clique, Vertex Cover, TSP decision |
| **co-NP** | Complement problems of NP | Non-SAT |

## 8.2 Key Relationships
```
P ⊆ NP
NP-Complete ⊆ NP ∩ NP-Hard
P = NP? — OPEN QUESTION (Millennium Prize Problem)
```

## 8.3 NP-Complete Problems (Must Know)
- **SAT (Boolean Satisfiability):** First NP-Complete problem (Cook's theorem, 1971).
- **3-SAT:** Special case of SAT with 3 literals per clause; still NP-Complete.
- **Clique:** Does graph contain a clique of size k?
- **Vertex Cover:** Can k vertices cover all edges?
- **Hamiltonian Cycle:** Does graph have a cycle visiting every vertex once?
- **TSP (Travelling Salesman Problem — Decision):** Is there a tour of cost ≤ k?
- **0/1 Knapsack:** NP-Complete (pseudo-polynomial DP solution exists).
- **Subset Sum:** Given set, does any subset sum to target?

## 8.4 Reduction
- To prove problem B is NP-Complete: show NP-Complete problem A ≤_p B (polynomial reduction).
- If you can solve B efficiently, you can solve A efficiently.

---

### MCQs — Section 8

## Q12. Which was the first problem proved to be NP-Complete?
A. TSP  
B. Graph Coloring  
C. SAT (Boolean Satisfiability)  
D. Hamiltonian Cycle

> **Correct Option: C**
> **Explanation:** Stephen Cook (1971) proved SAT is NP-Complete — the foundation of NP-completeness theory.

## Q13. A problem is in class P if:
A. It can be solved in non-deterministic polynomial time  
B. It can be verified in polynomial time  
C. It can be solved in deterministic polynomial time  
D. It is NP-Hard

> **Correct Option: C**
> **Explanation:** P = problems solvable by a deterministic algorithm in polynomial time O(nᵏ).

## Q14. TSP (Travelling Salesman Problem) as an optimization problem is:
A. In P  
B. NP-Complete  
C. NP-Hard  
D. co-NP

> **Correct Option: C**
> **Explanation:** TSP as an optimization problem (find minimum cost tour) is NP-Hard (harder than NP-Complete, not known to be in NP).

## Q15. Which of the following problems is NOT NP-Complete?
A. 3-SAT  
B. Vertex Cover  
C. Sorting an array  
D. Subset Sum

> **Correct Option: C**
> **Explanation:** Sorting is in P (O(n log n)). 3-SAT, Vertex Cover, Subset Sum are all NP-Complete.

---

*End of Topic 05 — Design & Analysis of Algorithms*  
*[← Back to Index](README.md)*
