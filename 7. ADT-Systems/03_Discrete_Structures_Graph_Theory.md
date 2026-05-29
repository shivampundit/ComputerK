# [Back to Index](README.md)

# 🔣 DISCRETE STRUCTURES & GRAPH THEORY — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Set Theory
2. Propositional Logic & Predicate Logic
3. Relations & Functions
4. Combinatorics
5. Graph Theory
6. Trees
7. Boolean Algebra
8. Proof Techniques

---

# 🔵 MODULE 1: SET THEORY

## 1.1 Basic Definitions
- **Set:** Unordered collection of distinct elements. `A = {1, 2, 3}`
- **Empty Set:** ∅ or {} — contains no elements.
- **Universal Set (U):** Contains all elements under consideration.
- **Subset:** A ⊆ B if every element of A is in B.
- **Proper Subset:** A ⊂ B if A ⊆ B and A ≠ B.
- **Power Set P(A):** Set of all subsets. If |A| = n, |P(A)| = 2ⁿ.
- **Cardinality |A|:** Number of elements in set A.

## 1.2 Set Operations

| Operation | Notation | Definition |
|-----------|----------|------------|
| Union | A ∪ B | Elements in A or B or both |
| Intersection | A ∩ B | Elements in both A and B |
| Difference | A − B | Elements in A but not B |
| Complement | A' or Ā | Elements in U but not A |
| Symmetric Difference | A ⊕ B | (A∪B) − (A∩B) |
| Cartesian Product | A × B | All ordered pairs (a,b) where a∈A, b∈B |

## 1.3 Inclusion-Exclusion Principle
- **|A ∪ B| = |A| + |B| − |A ∩ B|**
- **|A ∪ B ∪ C| = |A|+|B|+|C| − |A∩B| − |B∩C| − |A∩C| + |A∩B∩C|**

## 1.4 Venn Diagrams
```
   U
 ┌──────────────────┐
 │    ┌────┬────┐   │
 │    │ A  │  B │   │
 │    │    │    │   │
 │    └────┴────┘   │
 └──────────────────┘
 A−B = A only | A∩B = middle | B−A = B only
```

---

### MCQs — Section 1

## Q1. If |A| = 4, |B| = 5, and |A ∩ B| = 2, then |A ∪ B| =
A. 5  
B. 7  
C. 9  
D. 11

> **Correct Option: B**
> **Explanation:** |A ∪ B| = |A| + |B| − |A ∩ B| = 4 + 5 − 2 = 7.

## Q2. Power set of {a, b, c} has how many elements?
A. 3  
B. 6  
C. 8  
D. 9

> **Correct Option: C**
> **Explanation:** |P(A)| = 2ⁿ = 2³ = 8.

---

# 🧩 MODULE 2: PROPOSITIONAL & PREDICATE LOGIC

## 2.1 Propositional Logic

| Connective | Symbol | Truth |
|------------|--------|-------|
| Negation | ¬p | True if p is False |
| Conjunction | p ∧ q | True only if both true |
| Disjunction | p ∨ q | True if at least one true |
| Implication | p → q | False only if p true, q false |
| Biconditional | p ↔ q | True if p and q have same value |

## 2.2 Logical Equivalences

| Law | Formula |
|-----|---------|
| De Morgan's | ¬(p∧q) ≡ ¬p∨¬q ; ¬(p∨q) ≡ ¬p∧¬q |
| Contrapositive | p→q ≡ ¬q→¬p |
| Double Negation | ¬(¬p) ≡ p |
| Implication Elimination | p→q ≡ ¬p∨q |
| Absorption | p∨(p∧q) ≡ p |
| Distribution | p∧(q∨r) ≡ (p∧q)∨(p∧r) |

## 2.3 Tautology, Contradiction, Contingency
- **Tautology:** Always true (e.g., p ∨ ¬p)
- **Contradiction:** Always false (e.g., p ∧ ¬p)
- **Contingency:** Neither tautology nor contradiction

## 2.4 Inference Rules

| Rule | Form | Name |
|------|------|------|
| p, p→q ⊢ q | Modus Ponens |
| ¬q, p→q ⊢ ¬p | Modus Tollens |
| p→q, q→r ⊢ p→r | Hypothetical Syllogism |
| p∨q, ¬p ⊢ q | Disjunctive Syllogism |

## 2.5 Predicate Logic
- **Predicate:** P(x) — statement about variable x.
- **Universal Quantifier (∀):** "For all x"
- **Existential Quantifier (∃):** "There exists x"
- **Negation rules:**
  - ¬(∀x P(x)) ≡ ∃x ¬P(x)
  - ¬(∃x P(x)) ≡ ∀x ¬P(x)

---

### MCQs — Section 2

## Q3. The contrapositive of "If it rains, the ground is wet" is:
A. If it does not rain, the ground is not wet  
B. If the ground is not wet, it did not rain  
C. If the ground is wet, it rained  
D. The ground is wet only if it rains

> **Correct Option: B**
> **Explanation:** Contrapositive of p→q is ¬q→¬p. Original: Rain→Wet; Contrapositive: ¬Wet→¬Rain.

## Q4. Which formula is a tautology?
A. p ∧ ¬p  
B. p ∨ ¬p  
C. p → q  
D. p ∧ q

> **Correct Option: B**
> **Explanation:** p ∨ ¬p is always true (Law of Excluded Middle) — a tautology.

---

# 🔄 MODULE 3: RELATIONS & FUNCTIONS

## 3.1 Relations
- **Relation R on A:** Subset of A × A.
- **Properties:**

| Property | Definition | Example |
|----------|------------|---------|
| **Reflexive** | ∀a: (a,a) ∈ R | a=a |
| **Irreflexive** | ∀a: (a,a) ∉ R | a < a (never) |
| **Symmetric** | (a,b)∈R → (b,a)∈R | Friendship |
| **Antisymmetric** | (a,b)∈R ∧ (b,a)∈R → a=b | ≤ |
| **Transitive** | (a,b)∈R ∧ (b,c)∈R → (a,c)∈R | < |

## 3.2 Types of Relations

| Type | Properties Required |
|------|---------------------|
| **Equivalence Relation** | Reflexive + Symmetric + Transitive |
| **Partial Order (POSET)** | Reflexive + Antisymmetric + Transitive |
| **Total Order** | Partial order + every pair comparable |

- **Equivalence class:** Set of elements related to each other by an equivalence relation.

## 3.3 Functions
- **Function f: A → B** — each element in A maps to exactly one element in B.

| Type | Definition | Example |
|------|------------|---------|
| **Injective (One-to-One)** | Different inputs → different outputs | f(x)=2x |
| **Surjective (Onto)** | Every element in B is mapped to | f(x)=x² on Z+ |
| **Bijective** | Both injective and surjective | f(x)=x+1 |
| **Inverse** | Exists only if bijective | |

---

### MCQs — Section 3

## Q5. Which of the following is an equivalence relation on integers?
A. Less than (<)  
B. Greater than (>)  
C. Congruence modulo n (a ≡ b mod n)  
D. Divisibility (a | b)

> **Correct Option: C**
> **Explanation:** Congruence mod n is reflexive (a≡a), symmetric (a≡b → b≡a), and transitive (a≡b, b≡c → a≡c).

## Q6. A function is bijective if and only if:
A. It is injective only  
B. It is surjective only  
C. It is both injective and surjective  
D. It is neither injective nor surjective

> **Correct Option: C**
> **Explanation:** Bijection = one-to-one correspondence between domain and codomain.

---

# 🎲 MODULE 4: COMBINATORICS

## 4.1 Counting Principles
- **Rule of Sum:** If event A can occur in m ways and event B in n ways (mutually exclusive), total = m + n.
- **Rule of Product:** If event A can occur in m ways AND event B in n ways, total = m × n.

## 4.2 Permutations & Combinations

| Formula | Meaning |
|---------|---------|
| **P(n,r) = n!/(n−r)!** | Ordered arrangements of r from n |
| **C(n,r) = n!/(r!(n−r)!)** | Unordered selections of r from n |
| **n! / (n₁! n₂! ... nₖ!)** | Multinomial (permutations with repetition) |

## 4.3 Pigeonhole Principle
- If n+1 items into n boxes, at least one box has ≥ 2 items.
- **Generalized:** If kn+1 items into n boxes, at least one box has ≥ k+1 items.

## 4.4 Binomial Theorem
- **(x+y)ⁿ = Σ C(n,k) xⁿ⁻ᵏ yᵏ** for k = 0 to n

## 4.5 Recurrence Relations
- **Fibonacci:** F(n) = F(n−1) + F(n−2), F(0)=0, F(1)=1
- **Solve by:** Characteristic equation method.

---

### MCQs — Section 4

## Q7. Number of ways to arrange letters in "MISSISSIPPI":
A. 11!  
B. 11!/(4!4!2!)  
C. 11!/4!  
D. 11!/(2!4!)

> **Correct Option: B**
> **Explanation:** MISSISSIPPI: 1M, 4I, 4S, 2P = 11 letters. Arrangements = 11!/(1!4!4!2!) = 11!/(4!4!2!).

## Q8. Minimum number of students needed to guarantee 3 share same birth month:
A. 13  
B. 24  
C. 25  
D. 36

> **Correct Option: C**
> **Explanation:** Pigeonhole (generalized): n boxes, want k+1 per box → kn+1 items. k=2, n=12 → 2×12+1 = 25.

---

# 🌐 MODULE 5: GRAPH THEORY

## 5.1 Graph Types

| Type | Description |
|------|-------------|
| **Simple Graph** | No loops, no multiple edges |
| **Multigraph** | Multiple edges between same vertices |
| **Complete Graph Kₙ** | Every vertex connected to every other; n(n−1)/2 edges |
| **Bipartite Graph** | Vertices divided into 2 sets; edges only between sets |
| **Complete Bipartite Kₘ,ₙ** | Every vertex in one set connected to all in other |
| **Planar Graph** | Can be drawn without edge crossings |
| **Regular Graph** | Every vertex has same degree |

## 5.2 Graph Properties

- **Handshaking Theorem:** Sum of all vertex degrees = 2|E|.
- **Euler Circuit:** Traverses every edge exactly once; **exists iff every vertex has even degree**.
- **Euler Path (Trail):** Traverses every edge once; **exists iff exactly 0 or 2 vertices have odd degree**.
- **Hamiltonian Circuit:** Visits every vertex exactly once — NP-complete to determine.

## 5.3 Graph Coloring
- **Chromatic Number χ(G):** Minimum colors to color vertices so no two adjacent vertices share a color.
- **Bipartite graph:** χ(G) = 2 (if non-empty).
- **Four Color Theorem:** Any planar map needs at most 4 colors.

## 5.4 Planarity — Euler's Formula
- For connected planar graph: **V − E + F = 2** (V = vertices, E = edges, F = faces including outer face).
- **Kuratowski's Theorem:** G is planar iff it contains no subdivision of K₅ or K₃,₃.

## 5.5 Connectivity
- **Cut Vertex (Articulation Point):** Removing it disconnects the graph.
- **Bridge:** Edge whose removal disconnects the graph.
- **Strongly Connected (Directed):** Path from every vertex to every other.
- **Weakly Connected (Directed):** Connected when treating edges as undirected.

---

### MCQs — Section 5

## Q9. An Euler circuit exists in a graph if and only if:
A. The graph is connected and has exactly 2 odd-degree vertices  
B. The graph is connected and all vertices have even degree  
C. The graph has a Hamiltonian path  
D. The graph is a complete graph

> **Correct Option: B**
> **Explanation:** Euler circuit: every edge visited once, starting and ending at same vertex — requires all even degrees.

## Q10. For a connected planar graph with V=6, E=10, F=?
A. 4  
B. 6  
C. 16  
D. 8

> **Correct Option: B**
> **Explanation:** Euler's formula: V − E + F = 2 → 6 − 10 + F = 2 → F = 6.

## Q11. Complete graph Kₙ has how many edges?
A. n  
B. n²  
C. n(n−1)  
D. n(n−1)/2

> **Correct Option: D**
> **Explanation:** Each of n vertices connects to n−1 others; divide by 2 (each edge counted twice).

---

# 🌲 MODULE 6: TREES (GRAPH THEORY PERSPECTIVE)

## 6.1 Tree Properties
- **Tree:** Connected, acyclic undirected graph.
- A tree with n vertices has exactly **n−1 edges**.
- **Spanning Tree:** Subgraph that includes all vertices and is a tree.
- **Minimum Spanning Tree (MST):** Spanning tree with minimum total edge weight.

## 6.2 Rooted Trees
- **Level:** Distance from root.
- **Height:** Maximum level in tree.
- **m-ary Tree:** Each internal node has at most m children.
- **Full m-ary Tree:** Each internal node has exactly m children.
- **Balanced Tree:** All leaves at same or adjacent levels.

---

### MCQs — Section 6

## Q12. A tree with 10 vertices has how many edges?
A. 10  
B. 9  
C. 11  
D. 45

> **Correct Option: B**
> **Explanation:** Tree property: edges = vertices − 1 = 10 − 1 = 9.

---

# ⚙️ MODULE 7: BOOLEAN ALGEBRA

## 7.1 Axioms & Theorems
- Identical to digital logic laws (see COA notes) but formal algebraic treatment.
- **Duality Principle:** Interchange AND↔OR and 0↔1 to get dual of any theorem.

## 7.2 Canonical Forms
- **SOP (Sum of Products):** OR of minterms (1-cells in K-map).
- **POS (Product of Sums):** AND of maxterms (0-cells in K-map).
- **Minterm (mᵢ):** Product term where all variables appear; evaluates to 1 only for one input combination.
- **Maxterm (Mᵢ):** Sum term where all variables appear; evaluates to 0 only for one input combination.

## 7.3 Karnaugh Map (K-Map)
- Visual minimization of Boolean expressions.
- Group 1s in powers of 2 (1,2,4,8 cells).
- Adjacent cells differ by exactly 1 variable.
- Largest groups → most variables eliminated.
- **Don't Care (X):** Can treat as 0 or 1 for minimization.

---

### MCQs — Section 7

## Q13. The SOP form of F(A,B,C) = Σ(1,3,5,7) simplifies to:
A. A'  
B. C  
C. A  
D. B

> **Correct Option: B**
> **Explanation:** Minterms 1,3,5,7 → last bit = 1 → F = C (regardless of A,B).

## Q14. In K-map, grouping 4 adjacent cells eliminates how many variables?
A. 1  
B. 2  
C. 3  
D. 4

> **Correct Option: B**
> **Explanation:** A group of 2ⁿ cells eliminates n variables. Group of 4 = 2² eliminates 2 variables.

---

# 📐 MODULE 8: PROOF TECHNIQUES

## 8.1 Methods of Proof

| Method | Approach | When to Use |
|--------|----------|-------------|
| **Direct Proof** | Assume p, prove q | p → q is straightforward |
| **Proof by Contradiction** | Assume ¬q, derive contradiction | Easier to show impossibility |
| **Proof by Contrapositive** | Prove ¬q → ¬p | Easier than direct |
| **Proof by Induction** | Base case + inductive step | Statements about integers |
| **Proof by Cases** | Consider all cases | Finite cases |
| **Existence Proof** | Construct or show existence | ∃x P(x) |

## 8.2 Mathematical Induction
1. **Base Case:** Prove P(1) (or P(0)) is true.
2. **Inductive Step:** Assume P(k) true (inductive hypothesis), prove P(k+1) true.

**Example:** Prove 1+2+...+n = n(n+1)/2.
- Base: n=1: 1 = 1(2)/2 = 1 ✓
- Step: Assume true for k. For k+1: k(k+1)/2 + (k+1) = (k+1)(k+2)/2 ✓

---

### MCQs — Section 8

## Q15. Mathematical induction is based on which principle?
A. Pigeonhole principle  
B. Well-ordering principle of natural numbers  
C. Cantor's diagonalization  
D. Inclusion-exclusion principle

> **Correct Option: B**
> **Explanation:** Induction relies on the well-ordering property — every non-empty set of natural numbers has a least element.

## Q16. Proof by contradiction assumes:
A. The conclusion is true  
B. The hypothesis is false  
C. The negation of the conclusion  
D. Both hypothesis and conclusion are false

> **Correct Option: C**
> **Explanation:** Proof by contradiction: assume conclusion is false (¬q), then derive a logical contradiction.

---

*End of Topic 03 — Discrete Structures & Graph Theory*  
*[← Back to Index](README.md)*
