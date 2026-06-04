# Discrete Structures & Graph Theory — Revision Notes

## 1. Sets, Relations & Functions
- **Set operations**: Union, Intersection, Complement, Cartesian Product.
- **Relation properties**: Reflexive, Symmetric, Antisymmetric, Transitive.
- **Equivalence relation**: Reflexive + Symmetric + Transitive.
- **Partial order (POSET)**: Reflexive + Antisymmetric + Transitive.
- **Function types**: Injective (one-one), Surjective (onto), Bijective (both).

## 2. Combinatorics
- **Permutations**: P(n,r) = n!/(n-r)! — ordered selection.
- **Combinations**: C(n,r) = n!/[r!(n-r)!] — unordered selection.
- **Pigeonhole principle**: n+1 items in n boxes → at least one box has ≥2.
- **Inclusion-exclusion**: |A∪B| = |A|+|B|-|A∩B|.

## 3. Graph Terminology
- **Simple graph**: no loops, no multiple edges.
- **Degree**: number of edges incident to a vertex.
- **Handshaking lemma**: Σdeg(v) = 2|E|.
- **Complete graph K_n**: every pair connected; edges = n(n-1)/2.
- **Bipartite graph**: vertices in 2 sets, edges only cross sets.

## 4. Graph Traversal
- **BFS**: level-by-level; finds shortest path in unweighted graph.
- **DFS**: explores as deep as possible; used for cycle detection, topological sort.

## 5. Special Graph Types
- **Tree**: connected, acyclic; n vertices → n-1 edges.
- **Spanning tree**: subgraph that is a tree including all vertices.
- **Euler circuit**: traverses every edge exactly once (all vertices even degree).
- **Hamiltonian circuit**: visits every vertex exactly once (NP-complete to find).

## 6. Propositional Logic
| Connective | Symbol | Truth Condition |
|---|---|---|
| AND | ∧ | Both true |
| OR | ∨ | At least one true |
| NOT | ¬ | Negation |
| Implication | → | False only when T→F |
| Biconditional | ↔ | Both same truth value |

- **Tautology**: always true; **Contradiction**: always false.
- **Modus Ponens**: p→q, p ⊢ q.
- **Modus Tollens**: p→q, ¬q ⊢ ¬p.

## 7. Graph Colouring, Planarity & Special Graphs
### Chromatic Number
- **χ(K_n) = n**: complete graph needs n colours.
- **χ(bipartite, non-trivial) = 2**: all bipartite graphs are 2-colourable.
- **χ(tree) = 2** (trees are bipartite — no odd cycles).
- **Four Colour Theorem**: every planar graph is 4-colourable.
- Graph colouring is NP-complete in general.

### Planarity
- **Kuratowski's Theorem**: G is planar ↔ G has no subdivision of K₅ or K₃,₃ as subgraph.
- **Euler's formula for planar graphs**: V − E + F = 2 (F = faces including outer face).
- For simple planar graph: E ≤ 3V − 6; for bipartite planar: E ≤ 2V − 4.

### Cayley's Formula
- Number of **labelled spanning trees** of K_n = **n^(n-2)**.
- K₃: 3 trees, K₄: 16 trees, K₅: 125 trees.

## 8. Number Theory
### Euler's Totient Function φ(n)
- φ(n) = count of integers 1..n coprime with n.
- φ(p) = p−1 for prime p; φ(p^k) = p^k − p^(k-1).
- φ(mn) = φ(m)·φ(n) if gcd(m,n)=1.
- **Euler's theorem**: a^φ(n) ≡ 1 (mod n) when gcd(a,n)=1. Foundation of RSA.

### Fermat's Little Theorem
- For prime p and gcd(a,p)=1: **a^(p-1) ≡ 1 (mod p)**.
- Equivalent: a^p ≡ a (mod p) for all integers a.
- Used in: modular inverse (a^(p-2) mod p), primality testing.

### Modular Arithmetic
- (a+b) mod m = ((a mod m) + (b mod m)) mod m.
- (a×b) mod m = ((a mod m) × (b mod m)) mod m.
- **Chinese Remainder Theorem (CRT)**: system of congruences has unique solution mod (m₁×m₂×...) when moduli pairwise coprime.

## 9. Boolean Algebra — Key Identities
| Identity | Expression |
|---|---|
| Identity | A+0=A; A·1=A |
| Null | A+1=1; A·0=0 |
| Idempotent | A+A=A; A·A=A |
| Complement | A+A'=1; A·A'=0 |
| Absorption | A+AB=A; A(A+B)=A |
| De Morgan | (A+B)'=A'B'; (AB)'=A'+B' |
| Consensus | AB+A'C+BC=AB+A'C (BC redundant) |
| Distributive | A+BC=(A+B)(A+C) |

## 10. Recurrence Relations — Solution Methods
1. **Substitution method**: guess form, verify by induction.
2. **Recursion tree method**: draw tree, sum levels.
3. **Master theorem**: for divide-and-conquer T(n)=aT(n/b)+f(n).
4. **Characteristic equation**: for linear homogeneous (Fibonacci: r²=r+1 → r=(1±√5)/2).

### Fibonacci Closed Form (Binet's Formula)
- F(n) = (φ^n − ψ^n)/√5, where φ=(1+√5)/2 ≈ 1.618 (golden ratio), ψ=(1-√5)/2.
- Growth rate: O(φ^n) ≈ O(1.618^n) — exponential.
- **Stars and Bars**: distributing n identical items into k bins = C(n+k-1, k-1).

## 11. Mathematical Induction
- **Weak induction**: P(1) true + [P(k)→P(k+1)] → P(n) true for all n≥1.
- **Strong induction**: P(1),...,P(k) all true → P(k+1) true.
- Used to prove algorithm correctness, formula derivations, graph properties.

## Exam Tips (Enhanced)
- Euler circuit needs ALL vertices to have **even degree** (Eulerian PATH: exactly 2 odd-degree vertices).
- Tree with n nodes always has exactly n−1 edges.
- Handshaking lemma: sum of degrees = 2 × number of edges (so odd-degree count always even).
- **Euler's formula**: V−E+F=2 for connected planar graphs.
- **Cayley's formula**: n^(n-2) spanning trees for K_n.
- φ(prime p) = p−1; φ(6)=2, φ(12)=4 — know basic values.
- **Fermat's Little Theorem**: a^(p-1) ≡ 1 (mod p) — used in RSA and modular inverse.
- Bipartite ↔ no odd-length cycles ↔ 2-colourable (all three are equivalent).
- K_{3,3} and K₅ are the two **non-planar** obstructions (Kuratowski).
- Pigeonhole: n+1 objects in n boxes → at least one box has ≥ 2 objects.
- C(n,r) = C(n,n-r) — choosing r to INCLUDE = choosing n-r to EXCLUDE.
- Implication P→Q: False **only** when T→F. Contrapositive (¬Q→¬P) is equivalent.