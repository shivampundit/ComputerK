# Design & Analysis of Algorithm — Revision Notes

## 1. Asymptotic Notations
| Notation | Meaning | Strict? |
|---|---|---|
| O(g) | Upper bound: f(n) ≤ c·g(n) | No (includes equality) |
| **o(g)** | **Strict upper bound: f(n)/g(n) → 0** | **Yes** |
| Ω(g) | Lower bound: f(n) ≥ c·g(n) | No |
| ω(g) | Strict lower bound | Yes |
| Θ(g) | Tight bound: both O and Ω | — |

> **Small-o** is the strict upper bound. f = o(g) means g grows strictly faster than f.

## 2. Recurrence Relations & Master Theorem
T(n) = aT(n/b) + f(n):
- **Case 1**: f(n) = O(n^(log_b(a)-ε)) → T(n) = Θ(n^log_b(a))
- **Case 2**: f(n) = Θ(n^log_b(a)) → T(n) = Θ(n^log_b(a) · log n)
- **Case 3**: f(n) = Ω(n^(log_b(a)+ε)) → T(n) = Θ(f(n))

## 3. Sorting Algorithms
| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ |

## 4. Graph Algorithms
| Algorithm | Time | Purpose |
|---|---|---|
| BFS | O(V+E) | Shortest path (unweighted) |
| DFS | O(V+E) | Topological sort, SCC |
| Dijkstra | O((V+E) log V) | Shortest path (non-negative weights) |
| Bellman-Ford | O(VE) | Shortest path (negative weights) |
| Floyd-Warshall | O(V³) | All-pairs shortest path |
| Prim/Kruskal | O(E log E) | Minimum Spanning Tree |

## 5. Dynamic Programming vs Greedy
| Aspect | Greedy | Dynamic Programming |
|---|---|---|
| Choice | Locally optimal | Considers all subproblems |
| Subproblem | Solved once | Solved and stored (memoization) |
| Optimality | Not always | Guarantees optimal |
| Examples | Huffman, Dijkstra, Activity Selection | LCS, Knapsack, Matrix Chain |

## 6. Nested Loop Complexity Analysis
```cpp
for (i = 0; i < n; i++)          // O(n) iterations
    for (j = 1; j < n; j *= 2)   // j doubles → O(log n) iterations
        printf("hello");
```
Total = O(n) × O(log n) = **O(n log n)**

Key patterns:
- `j++` → O(n); `j+=2` → O(n/2)=O(n); `j*=2` → **O(log n)**; `j*=j` → O(log log n)

## 7. P, NP, NP-Complete
- **P**: Problems solvable in polynomial time.
- **NP**: Solutions verifiable in polynomial time.
- **NP-Complete**: Hardest problems in NP; all NP problems reduce to them.
- **NP-Hard**: At least as hard as NP-Complete (may not be in NP).
- Examples: SAT, Hamiltonian Cycle, Travelling Salesman (decision), 0/1 Knapsack.

## 8. Algorithm Design Techniques
1. **Divide & Conquer**: Split into subproblems, solve recursively, combine.
2. **Dynamic Programming**: Optimal substructure + overlapping subproblems.
3. **Greedy**: Make locally optimal choice at each step.
4. **Backtracking**: Explore all possibilities, prune dead ends.
5. **Branch & Bound**: Backtracking with cost bounding (for optimization).

## 9. Important DP Problems
### Longest Common Subsequence (LCS)
- dp[i][j] = dp[i-1][j-1]+1 if match, else max(dp[i-1][j], dp[i][j-1]).
- Time O(mn), Space O(mn) reducible to O(min(m,n)).

### Longest Increasing Subsequence (LIS)
- O(n²) DP: dp[i] = max(dp[j]+1) for j < i where a[j] < a[i].
- O(n log n) using patience sorting + binary search.

### 0/1 Knapsack
- dp[i][w] = max value using first i items with capacity w.
- Time O(nW) — **pseudo-polynomial** (NP-hard despite polynomial-time DP).

### Matrix Chain Multiplication
- dp[i][j] = min cost to multiply matrices i through j.
- Time O(n³); space O(n²).

## 10. Amortized Analysis
| Method | Approach |
|---|---|
| Aggregate | Total cost / number of operations |
| Accounting | Each operation assigned "amortized cost"; excess stored as credit |
| Potential | Potential function measures stored work; amortized = actual + ΔΦ |

- **Binary counter**: amortized O(1) per increment (bit 0 flips n times, bit 1 n/2 times, ...).
- **Stack with Multipop**: push O(1), pop O(1), multipop O(k). Amortized O(1) per operation.
- **Dynamic array doubling**: amortized O(1) per append (O(n) copy happens rarely).

## 11. Greedy Algorithms — Proof Technique
- **Exchange argument**: assume any optimal solution, show swapping greedy's choice improves or maintains optimality.
- Activity Selection: greedy picks earliest finish time → provably optimal.
- Huffman: greedy merges two smallest frequencies → optimal prefix-free code.
- Dijkstra: greedy picks minimum distance vertex → correct for non-negative weights.

## 12. String Algorithms
- **Naive string matching**: O(nm) in worst case.
- **KMP (Knuth-Morris-Pratt)**: O(n+m) using failure function (partial match table).
- **Rabin-Karp**: O(n+m) average using rolling hash (O(nm) worst case with hash collisions).
- **Z-algorithm**: O(n+m); Z[i] = length of longest substring starting at i matching prefix.

## 13. Divide & Conquer — Additional Examples
- **Closest pair of points**: O(n log n) divide & conquer vs O(n²) brute force.
- **Quick Select**: O(n) average for k-th smallest (O(n²) worst without median-of-medians).
- **Median of Medians**: O(n) worst case for selection (divide into groups of 5, find median of medians as pivot).
- **Strassen's matrix multiply**: O(n^2.807) vs O(n³) naive.

## Exam Tips (Enhanced)
- Small-o = **strict** upper bound (Big-O includes equality).
- j*=2 in inner loop → O(log n) → nested with O(n) outer = **O(n log n)**.
- Bidirectional search O(b^(d/2)) vs BFS O(b^d) — huge difference when d is large.
- Master theorem Case 2 adds a log factor; Case 1 and 3 match the dominant term.
- **Quicksort worst case**: already sorted array + first/last element as pivot → O(n²).
- **Merge sort**: always O(n log n); uses O(n) extra space (not in-place).
- **Heap sort**: in-place, O(n log n) worst case, NOT stable.
- **Floyd-Warshall**: all-pairs shortest paths in O(V³); handles negative edges; detects negative cycles via diagonal.
- **Greedy fails** for 0/1 Knapsack (need DP); works for Fractional Knapsack.
- Amortized analysis: binary counter O(1) amortized — total flips < 2n for n increments.
- NP-complete proof: show problem ∈ NP + reduce **known NPC → new problem** (not reverse!).
- **MST is in P** (Prim/Kruskal O(E log V)); Hamiltonian Cycle is NP-complete.
- Watch out: T(n)=2T(n-1) → **O(2^n)** (exponential); T(n)=2T(n/2) → O(n log n) (polynomial).