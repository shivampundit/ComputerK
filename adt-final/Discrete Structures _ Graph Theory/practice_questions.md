# Discrete Structures & Graph Theory — Practice Questions

> 30 questions covering logic, sets, relations, functions, combinatorics, graph theory, and recurrence relations.

---

## Section A: Propositional Logic

**Q1.** The proposition "If it rains, then the ground is wet" — its contrapositive is:

(A) If the ground is not wet, then it does not rain
(B) If it does not rain, then the ground is not wet
(C) If the ground is wet, then it rains
(D) It does not rain or the ground is wet

**>> Correct Answer: (A) If ground is not wet, then it does not rain**
**Explanation:** Implication P→Q: Contrapositive = ¬Q→¬P (logically equivalent). Converse = Q→P (NOT equivalent). Inverse = ¬P→¬Q (NOT equivalent). Only contrapositive is equivalent to original. Here: ¬Q = "ground not wet", ¬P = "does not rain".

---

**Q2.** The logical expression ¬(P ∧ Q) is equivalent to:

(A) ¬P ∧ ¬Q
(B) ¬P ∨ ¬Q
(C) P ∨ Q
(D) ¬P → Q

**>> Correct Answer: (B) ¬P ∨ ¬Q**
**Explanation:** De Morgan's Law: ¬(P ∧ Q) ≡ ¬P ∨ ¬Q; ¬(P ∨ Q) ≡ ¬P ∧ ¬Q. These are fundamental identities. Application: designing NAND-based logic circuits (NAND = ¬(A∧B)), simplifying boolean expressions.

---

**Q3.** Which of the following is a tautology?

(A) P ∧ ¬P
(B) P ∨ ¬P
(C) P → P ∧ Q
(D) P ∧ Q → P ∨ R

**>> Correct Answer: (B) P ∨ ¬P**
**Explanation:** P ∨ ¬P is the Law of Excluded Middle — always TRUE regardless of P's value. P ∧ ¬P is a contradiction (always FALSE). Tautology: formula true for all truth assignments. Contradiction: false for all. Contingency: true for some, false for others.

---

**Q4.** Predicate logic formula ∀x∃y P(x,y) vs ∃y∀x P(x,y): which is stronger?

(A) ∀x∃y P(x,y) is stronger (implies the other)
(B) ∃y∀x P(x,y) is stronger (implies the other)
(C) They are equivalent
(D) Neither implies the other

**>> Correct Answer: (B) ∃y∀x P(x,y) is stronger**
**Explanation:** ∃y∀x P(x,y): "There exists ONE y such that P(x,y) holds for ALL x" — very strong (one y works for everyone). ∀x∃y P(x,y): "For each x, there exists SOME y (possibly different for each x)". The stronger statement ∃y∀x implies ∀x∃y, but not vice versa.

---

## Section B: Sets & Relations

**Q5.** The power set of {a, b, c} has how many elements?

(A) 3
(B) 6
(C) 8
(D) 9

**>> Correct Answer: (C) 8**
**Explanation:** Power set P(S) = set of ALL subsets including ∅ and S itself. |P(S)| = 2^|S| = 2^3 = 8. Elements: ∅, {a}, {b}, {c}, {a,b}, {a,c}, {b,c}, {a,b,c}. For |S|=n, |P(S)|=2^n.

---

**Q6.** A relation R on a set A is an equivalence relation if it satisfies:

(A) Reflexivity, Symmetry, Transitivity
(B) Reflexivity, Antisymmetry, Transitivity
(C) Irreflexivity, Symmetry, Transitivity
(D) Reflexivity, Symmetry, Antisymmetry

**>> Correct Answer: (A) Reflexivity, Symmetry, Transitivity**
**Explanation:** Equivalence relation (RST): Reflexive (aRa), Symmetric (aRb → bRa), Transitive (aRb ∧ bRc → aRc). Creates equivalence classes that partition the set. Examples: "same remainder when divided by n" (congruence modulo n), "same birthday". Partial order: reflexive, ANTIsymmetric, transitive.

---

**Q7.** The composition of functions f: A→B and g: B→C gives g∘f: A→C defined as:

(A) g(x) applied first, then f
(B) f(x) applied first, then g
(C) f and g applied simultaneously
(D) Both f and g applied to A

**>> Correct Answer: (B) f applied first, then g**
**Explanation:** g∘f (g composed with f): (g∘f)(x) = g(f(x)). Apply f first, then g. The notation is right-to-left. g∘f is valid when the codomain of f = domain of g. If both are bijections, g∘f is also a bijection.

---

**Q8.** A function f: A→B is a bijection (one-to-one correspondence) if:

(A) Every element in A maps to a unique element in B (injective only)
(B) Every element in B has at least one preimage in A (surjective only)
(C) It is both injective and surjective
(D) A and B have the same number of elements

**>> Correct Answer: (C) Both injective (one-to-one) and surjective (onto)**
**Explanation:** Injective: f(a)=f(b) → a=b (no two elements of A map to same element in B). Surjective: for all b∈B, ∃a∈A: f(a)=b. Bijection: both. Bijection ↔ inverse function exists ↔ |A|=|B| for finite sets. Bijections between infinite sets define "same cardinality".

---

## Section C: Combinatorics

**Q9.** In how many ways can 5 books be arranged on a shelf?

(A) 5
(B) 25
(C) 120
(D) 3125

**>> Correct Answer: (C) 120**
**Explanation:** Number of permutations of n distinct objects = n! = 5! = 5×4×3×2×1 = 120. Permutation = arrangement where ORDER matters. Combination = selection where order does NOT matter: C(n,r) = n!/(r!(n-r)!).

---

**Q10.** The number of ways to choose 3 students from a group of 10 (order doesn't matter) is:

(A) 720
(B) 30
(C) 120
(D) 210

**>> Correct Answer: (C) 120**
**Explanation:** C(10,3) = 10!/(3!×7!) = (10×9×8)/(3×2×1) = 720/6 = 120. Note: P(10,3) = 10×9×8 = 720 (ordered selection). C(10,3) = P(10,3)/3! = 720/6 = 120.

---

**Q11.** The Pigeonhole Principle states:

(A) If n items are put in k bins, at least one bin has ≤ n/k items
(B) If n+1 items are put in n bins, at least one bin has ≥ 2 items
(C) If n items are put in n bins, each bin has exactly 1 item
(D) If k > n, then each bin has at most 1 item

**>> Correct Answer: (B) n+1 items in n bins → at least one bin has ≥ 2 items**
**Explanation:** Pigeonhole Principle: if n+1 pigeons occupy n holes, at least one hole has ≥ 2 pigeons. Generalized: ⌈n/k⌉ items in at least one bin. Applications: in any group of 13 people, at least 2 share a birth month; among 367 people, 2 share a birthday.

---

**Q12.** The number of ways to distribute n identical items into k distinct bins is:

(A) k^n
(B) C(n+k-1, k-1)
(C) n!/(k!)
(D) C(n, k)

**>> Correct Answer: (B) C(n+k-1, k-1)**
**Explanation:** Stars and bars formula: distributing n identical items into k distinct bins (0 or more each) = C(n+k-1, k-1). If each bin must have ≥1 item: C(n-1, k-1). Example: 5 identical balls into 3 bins = C(5+3-1, 3-1) = C(7,2) = 21 ways.

---

## Section D: Graph Theory — Fundamentals

**Q13.** A simple graph with n vertices can have at most _____ edges:

(A) n
(B) n(n-1)
(C) n(n-1)/2
(D) n²

**>> Correct Answer: (C) n(n-1)/2**
**Explanation:** Simple graph: no self-loops, no parallel edges. Maximum edges = edges in complete graph K_n = C(n,2) = n(n-1)/2. Every pair of vertices is connected by exactly one edge. K_5 has 10 edges, K_4 has 6 edges.

---

**Q14.** The handshaking lemma states that in any graph:

(A) The number of edges equals the number of vertices
(B) The sum of all vertex degrees equals twice the number of edges
(C) Every vertex has the same degree
(D) The maximum degree equals 2 × minimum degree

**>> Correct Answer: (B) Sum of degrees = 2|E|**
**Explanation:** Handshaking lemma: Σ deg(v) = 2|E|. Each edge contributes +1 to each of its two endpoints' degrees. Consequence: number of odd-degree vertices is always even. Used to verify graph properties and solve combinatorial problems.

---

**Q15.** A connected graph has an Eulerian circuit (visiting every EDGE exactly once) if and only if:

(A) Every vertex has even degree
(B) Exactly two vertices have odd degree
(C) The graph is bipartite
(D) The graph has no cycles

**>> Correct Answer: (A) Every vertex has even degree**
**Explanation:** Euler's theorem: Eulerian circuit exists ↔ graph is connected ∧ every vertex has even degree. Eulerian PATH (not circuit) exists ↔ connected ∧ exactly 2 odd-degree vertices (start and end). Hamiltonian cycle (visiting every VERTEX once) is NP-complete — no such simple characterization.

---

**Q16.** A bipartite graph:

(A) Has an odd cycle
(B) Can be 2-colored (vertices partitioned into two independent sets)
(C) Is always a complete graph
(D) Has exactly n-1 edges where n = number of vertices

**>> Correct Answer: (B) Can be 2-colored; vertices in two independent sets**
**Explanation:** Bipartite: vertices split into sets U and V where all edges go between U and V (no edges within U or V). Equivalent condition: NO odd-length cycles. 2-colorable. Examples: trees (always bipartite), K_{m,n} (complete bipartite). Testing: BFS/DFS 2-coloring in O(V+E).

---

**Q17.** The chromatic number χ(G) of a complete graph K_n is:

(A) 1
(B) n-1
(C) n
(D) 2

**>> Correct Answer: (C) n**
**Explanation:** K_n: every pair of vertices is adjacent — no two adjacent vertices can share a color, so ALL n vertices need distinct colors. χ(K_n) = n. χ(tree) = 2 (bipartite, trees have no odd cycles). χ(bipartite graph) = 2 (if connected non-trivial). Graph coloring is NP-complete in general.

---

**Q18.** Kuratowski's theorem states a graph is planar (can be drawn without edge crossings) if and only if:

(A) It has fewer than 5 vertices
(B) It does not contain a subdivision of K_5 or K_{3,3} as a subgraph
(C) It has an Eulerian path
(D) Its chromatic number ≤ 4

**>> Correct Answer: (B) No subdivision of K_5 or K_{3,3} as subgraph**
**Explanation:** Kuratowski's theorem: G is planar ↔ it has no subdivision of K_5 (5-clique) or K_{3,3} (complete bipartite with 3+3 vertices) as a subgraph. Four-color theorem: every planar graph is 4-colorable. Euler's formula for planar graphs: V - E + F = 2 (V=vertices, E=edges, F=faces).

---

## Section E: Trees

**Q19.** A spanning tree of a connected graph with n vertices has:

(A) n edges
(B) n-1 edges
(C) n+1 edges
(D) 2n edges

**>> Correct Answer: (B) n-1 edges**
**Explanation:** A spanning tree includes ALL n vertices with the minimum edges needed to keep connectivity = n-1 edges (a tree on n nodes always has n-1 edges). Adding any edge creates a cycle. Removing any edge disconnects the graph.

---

**Q20.** The number of spanning trees of a complete graph K_n is given by:

(A) n^n
(B) n^(n-1)
(C) n^(n-2)
(D) 2^n

**>> Correct Answer: (C) n^(n-2)**
**Explanation:** Cayley's formula: the number of labeled spanning trees of K_n is n^(n-2). K_1: 1, K_2: 1, K_3: 3, K_4: 16. Proven using Prüfer sequences — each labeled spanning tree corresponds to a unique (n-2)-length sequence over {1,...,n}.

---

## Section F: Recurrence Relations

**Q21.** The solution to the recurrence a_n = a_{n-1} + 2^n with a_0 = 1 is:

(A) 2^n
(B) 2^(n+1) - 1
(C) n × 2^n
(D) 2^n + n

**>> Correct Answer: (B) 2^(n+1) - 1**
**Explanation:** Telescoping: a_n = a_0 + Σ(k=1 to n) 2^k = 1 + (2^1 + 2^2 + ... + 2^n) = 1 + 2(2^n - 1)/(2-1) = 1 + 2^(n+1) - 2 = 2^(n+1) - 1.

---

**Q22.** The Fibonacci sequence is defined by F(n) = F(n-1) + F(n-2), F(0)=0, F(1)=1. The closed form (Binet's formula) is:

(A) F(n) = n(n+1)/2
(B) F(n) = (φ^n - ψ^n)/√5 where φ=(1+√5)/2, ψ=(1-√5)/2
(C) F(n) = 2^(n-1)
(D) F(n) = n²

**>> Correct Answer: (B) Binet's formula with golden ratio φ**
**Explanation:** Binet's formula: F(n) = (φ^n - ψ^n)/√5 where φ = (1+√5)/2 ≈ 1.618 (golden ratio). Since |ψ| < 1, ψ^n → 0: F(n) = round(φ^n/√5). Growth rate: Fibonacci grows exponentially at φ^n, which is why naive recursion is O(φ^n) without memoization.

---

## Section G: Number Theory & Logic

**Q23.** Modular arithmetic: 17 mod 5 = ?

(A) 2
(B) 3
(C) 1
(D) 4

**>> Correct Answer: (A) 2**
**Explanation:** 17 = 3×5 + 2, so 17 mod 5 = 2. Modular arithmetic: a ≡ b (mod m) if m divides (a-b). Used in cryptography (RSA, Diffie-Hellman), hashing, and cyclic structures.

---

**Q24.** Euler's totient function φ(n) counts:

(A) The number of prime numbers ≤ n
(B) The number of integers from 1 to n that are coprime with n
(C) The number of divisors of n
(D) The sum of all divisors of n

**>> Correct Answer: (B) Integers from 1 to n coprime with n**
**Explanation:** φ(n) = count of k ∈ {1,...,n} such that gcd(k,n)=1. φ(prime p) = p-1. φ(p^k) = p^k - p^(k-1). φ(mn) = φ(m)φ(n) if gcd(m,n)=1. Euler's theorem: a^φ(n) ≡ 1 (mod n) for gcd(a,n)=1. Foundation of RSA encryption.

---

**Q25.** Fermat's Little Theorem states: for prime p and integer a with gcd(a,p)=1:

(A) a^p ≡ 1 (mod p)
(B) a^(p-1) ≡ 1 (mod p)
(C) a^p ≡ a (mod p-1)
(D) a² ≡ a (mod p)

**>> Correct Answer: (B) a^(p-1) ≡ 1 (mod p)**
**Explanation:** Fermat's Little Theorem: a^(p-1) ≡ 1 (mod p) for prime p, gcd(a,p)=1. Equivalently: a^p ≡ a (mod p) for all a. Used in: RSA decryption (computing modular inverse), primality testing (Fermat primality test), and modular exponentiation.

---

## Section H: Boolean Algebra

**Q26.** In Boolean algebra, the identity A + A'B equals:

(A) A'B
(B) AB
(C) A + B
(D) A'B'

**>> Correct Answer: (C) A + B**
**Explanation:** A + A'B = A·1 + A'B = A(B+B') + A'B = AB + AB' + A'B = AB + AB' + A'B + AB - AB (absorption) = B(A+A') + AB' = B + AB' = (B+A)(B+B') = A+B. (By absorption/distribution). Verify with truth table — both give same values.

---

**Q27.** The minimum number of NAND gates needed to implement a 2-input AND gate is:

(A) 1
(B) 2
(C) 3
(D) 4

**>> Correct Answer: (B) 2**
**Explanation:** AND(A,B) = NOT(NAND(A,B)) = NAND(NAND(A,B), NAND(A,B)). Implementation: 1st NAND gate: Y = NAND(A,B) = (AB)'. 2nd NAND gate: AND(A,B) = NAND(Y,Y) = (Y·Y)' = Y' = AB. So 2 NAND gates implement AND.

---

## Section I: Graph Algorithms

**Q28.** Dijkstra's algorithm requires edge weights to be:

(A) Integers only
(B) Non-negative
(C) Positive integers only
(D) Less than 100

**>> Correct Answer: (B) Non-negative**
**Explanation:** Dijkstra's greedy assumption: shortest path distance can only increase. Negative edges violate this — a cheaper path might be found after "finalizing" a vertex. Non-negative zero-weight edges are allowed. For negative weights, use Bellman-Ford (O(VE)).

---

**Q29.** A graph is said to be "acyclic" if:

(A) It has no edges
(B) It contains no cycles (closed paths)
(C) It is bipartite
(D) It is complete

**>> Correct Answer: (B) It contains no cycles**
**Explanation:** Acyclic graph = no cycles. Directed Acyclic Graph (DAG) is widely used for: topological sort, dependency resolution, workflow systems, and dynamic programming state graphs. An undirected acyclic connected graph is a tree (has exactly n-1 edges for n vertices).

---

**Q30.** The principle of mathematical induction consists of:

(A) Base case only
(B) Base case (P(1) is true) and inductive step (P(k) → P(k+1))
(C) Direct proof without assumptions
(D) Proof by contradiction only

**>> Correct Answer: (B) Base case + inductive step**
**Explanation:** Principle of Mathematical Induction (PMI): 1) Base case: prove P(n₀) is true. 2) Inductive hypothesis: assume P(k) is true. 3) Inductive step: prove P(k+1) is true using P(k). Strong induction: assume P(1),...,P(k) are all true to prove P(k+1). Used to prove formulas, algorithm correctness.

---

## Quick Reference

| Concept | Formula |
|---|---|
| Permutations (n, r) | P(n,r) = n!/(n-r)! |
| Combinations (n, r) | C(n,r) = n!/(r!(n-r)!) |
| Power set size | 2^n |
| K_n max edges | n(n-1)/2 |
| Spanning trees of K_n | n^(n-2) (Cayley) |
| Euler formula (planar) | V - E + F = 2 |
| φ(prime p) | p - 1 |
| Handshaking lemma | Σdeg(v) = 2|E| |
