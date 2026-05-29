# [Back to Index](README.md)

# 🗂️ DATA STRUCTURES & APPLICATIONS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Arrays & Strings
2. Linked Lists
3. Stacks & Queues
4. Trees (BST, AVL, B-Tree, Heap)
5. Graphs
6. Hashing
7. Sorting & Searching
8. Applications Summary

---

# 🏛️ MODULE 1: ARRAYS & STRINGS

## 1.1 Arrays
- **Definition:** Contiguous memory locations storing elements of the **same data type**.
- **Index:** 0-based (C/Java) or 1-based (Fortran/MATLAB).
- **Time Complexity:**

| Operation | Array | Dynamic Array |
|-----------|-------|---------------|
| Access | O(1) | O(1) |
| Search (unsorted) | O(n) | O(n) |
| Insert (end) | O(1) amortized | O(1) amortized |
| Insert (middle) | O(n) | O(n) |
| Delete (middle) | O(n) | O(n) |

- **2D Array (Row-Major):** `A[i][j]` address = `Base + (i × Columns + j) × Size`
- **2D Array (Column-Major):** `A[i][j]` address = `Base + (j × Rows + i) × Size`

## 1.2 Strings
- Sequence of characters terminated by `\0` (null) in C.
- **String Matching Algorithms:**

| Algorithm | Time | Space | Key Idea |
|-----------|------|-------|----------|
| Naïve | O(mn) | O(1) | Brute force |
| KMP | O(m+n) | O(m) | Failure function (prefix table) |
| Rabin-Karp | O(m+n) avg | O(1) | Rolling hash |
| Boyer-Moore | O(mn) worst, sublinear avg | O(m) | Bad character + good suffix |

---

### MCQs — Section 1

## Q1. In a 2D array A[4][5] stored in row-major order, the address of A[2][3] with base address 1000 and element size 2 bytes is:
A. 1046  
B. 1026  
C. 1036  
D. 1056

> **Correct Option: A**
> **Explanation:** Address = 1000 + (2×5 + 3)×2 = 1000 + 13×2 = 1000 + 26 = 1026. **(Recalculating: 1000 + (2×5+3)×2 = 1000+26 = 1026 → B)** Correct: B (1026).

## Q2. The KMP string matching algorithm preprocesses the:
A. Text string  
B. Pattern string  
C. Both text and pattern  
D. Neither

> **Correct Option: B**
> **Explanation:** KMP builds a failure function (partial match table) from the pattern, reducing redundant comparisons.

---

# 🔗 MODULE 2: LINKED LISTS

## 2.1 Types of Linked Lists

| Type | Structure | Head→Tail | Extra Pointer |
|------|-----------|-----------|---------------|
| **Singly Linked** | Node → Node → NULL | One direction | No |
| **Doubly Linked** | NULL ← Node ↔ Node → NULL | Both directions | Prev pointer |
| **Circular Singly** | Last node → Head | Circular | No |
| **Circular Doubly** | Last ↔ Head | Circular both ways | Both |

## 2.2 Operations & Complexity

| Operation | Singly LL | Doubly LL | Array |
|-----------|-----------|-----------|-------|
| Insert at beginning | O(1) | O(1) | O(n) |
| Insert at end (with tail) | O(1) | O(1) | O(1) |
| Delete by value | O(n) | O(n) | O(n) |
| Search | O(n) | O(n) | O(n) |
| Reverse | O(n) | O(n) | O(n) |

## 2.3 Important Techniques
- **Floyd's Cycle Detection (Hare & Tortoise):** Two pointers (slow/fast) to detect cycle in O(n) time, O(1) space.
- **Finding Middle:** Slow/fast pointer — when fast reaches end, slow is at middle.
- **Merge Sort on LL:** O(n log n) — preferred sorting for linked lists.

---

### MCQs — Section 2

## Q3. Floyd's cycle detection uses:
A. Stack and Queue  
B. Two pointers at different speeds  
C. Hashing  
D. Recursion only

> **Correct Option: B**
> **Explanation:** Slow pointer moves 1 step, fast pointer moves 2 steps. If they meet, a cycle exists.

## Q4. Which linked list allows traversal in both directions?
A. Singly Linked List  
B. Circular Singly Linked List  
C. Doubly Linked List  
D. XOR Linked List only

> **Correct Option: C**
> **Explanation:** Doubly linked list has both `next` and `prev` pointers.

---

# 📚 MODULE 3: STACKS & QUEUES

## 3.1 Stack (LIFO — Last In First Out)
- **Operations:** push(), pop(), peek(), isEmpty()
- **Applications:**

| Application | How Stack is Used |
|-------------|-------------------|
| Expression evaluation | Postfix/Prefix evaluation |
| Expression conversion | Infix → Postfix/Prefix |
| Function call management | Call stack (activation records) |
| Undo mechanism | Store previous states |
| Balanced parentheses | Check matching brackets |
| DFS (graph traversal) | Maintain vertex stack |
| Backtracking | Maze solving, N-Queens |

## 3.2 Expression Conversion
- **Infix:** `A + B * C`
- **Postfix (Reverse Polish):** `A B C * +`
- **Prefix (Polish):** `+ A * B C`
- **Precedence (High → Low):** `^` > `*,/` > `+,-` > `()`

## 3.3 Queue (FIFO — First In First Out)
- **Operations:** enqueue(), dequeue(), front(), isEmpty()
- **Types:**

| Type | Key Feature | Application |
|------|-------------|-------------|
| **Simple Queue** | FIFO | Basic scheduling |
| **Circular Queue** | Reuses empty slots | CPU scheduling |
| **Deque (Double-ended)** | Insert/delete both ends | Sliding window max |
| **Priority Queue** | Element with highest priority out first | Dijkstra's, Huffman |

---

### MCQs — Section 3

## Q5. Which data structure is used for evaluating postfix expressions?
A. Queue  
B. Stack  
C. Tree  
D. Graph

> **Correct Option: B**
> **Explanation:** Scan left to right: push operands, pop two operands when operator encountered, push result.

## Q6. Circular queue with n slots can hold maximum:
A. n elements  
B. n−1 elements  
C. n+1 elements  
D. 2n elements

> **Correct Option: B**
> **Explanation:** One slot is wasted to distinguish full from empty condition (unless a counter is used).

---

# 🌳 MODULE 4: TREES

## 4.1 Basic Tree Terminology
- **Root:** Topmost node (no parent).
- **Leaf/External Node:** Node with no children.
- **Height of tree:** Longest path from root to leaf.
- **Depth of node:** Distance from root.
- **Degree:** Number of children.
- **Binary Tree:** Each node has at most 2 children.

## 4.2 Binary Tree Properties
- Max nodes at level `i` = 2^i
- Max nodes in a binary tree of height h = 2^(h+1) − 1
- Min height for n nodes = ⌊log₂ n⌋

## 4.3 Tree Traversals
```
         1
        / \
       2   3
      / \   \
     4   5   6
```
| Traversal | Order | Result |
|-----------|-------|--------|
| **Inorder** | Left → Root → Right | 4 2 5 1 3 6 |
| **Preorder** | Root → Left → Right | 1 2 4 5 3 6 |
| **Postorder** | Left → Right → Root | 4 5 2 6 3 1 |
| **Level-order (BFS)** | Level by level | 1 2 3 4 5 6 |

## 4.4 Binary Search Tree (BST)
- **Property:** Left subtree < Root < Right subtree (for all nodes).
- **Operations:** Search, Insert, Delete — all O(h) where h = height.
- **Balanced BST:** h = O(log n) → O(log n) operations.

## 4.5 AVL Tree (Self-Balancing BST)
- **Balance Factor (BF)** = Height(Left) − Height(Right); must be −1, 0, or +1.
- **Rotations to rebalance:**

| Imbalance Case | Rotation Needed |
|----------------|-----------------|
| Left-Left (BF = +2, left child BF = +1) | Single Right Rotation |
| Right-Right (BF = −2, right child BF = −1) | Single Left Rotation |
| Left-Right (BF = +2, left child BF = −1) | Left then Right |
| Right-Left (BF = −2, right child BF = +1) | Right then Left |

## 4.6 B-Tree (Used in Databases/File Systems)
- **Order m B-Tree:** Each node has at most m children, ⌈m/2⌉ minimum children.
- All leaves at the **same level**.
- Used in: **MySQL InnoDB, file system directories**.
- **B+ Tree (Variant):** All data at leaf level; leaves linked (better for range queries).

## 4.7 Heap
- **Max Heap:** Parent ≥ Children (root = maximum).
- **Min Heap:** Parent ≤ Children (root = minimum).
- **Array Representation:** For node at index `i`: Left child = `2i+1`, Right child = `2i+2`, Parent = `(i-1)/2`.
- **Heapify:** O(log n); Build heap: O(n).
- **Heap Sort:** O(n log n) — not stable.
- **Priority Queue** implemented using heap.

---

### MCQs — Section 4

## Q7. An AVL tree with n nodes has height:
A. O(n)  
B. O(n²)  
C. O(log n)  
D. O(√n)

> **Correct Option: C**
> **Explanation:** AVL tree maintains balance factor ∈ {−1, 0, +1}, ensuring height O(log n).

## Q8. In a Max Heap, which operation takes O(n) time?
A. Insert  
B. Delete max  
C. Build heap from unsorted array  
D. Search

> **Correct Option: C**
> **Explanation:** Building a heap using repeated heapify is O(n) (not O(n log n) as commonly misthought).

## Q9. Inorder traversal of a BST gives elements in:
A. Descending order  
B. Ascending order  
C. Level order  
D. Random order

> **Correct Option: B**
> **Explanation:** BST property ensures left < root < right; inorder (L→Root→R) yields sorted ascending sequence.

---

# 🕸️ MODULE 5: GRAPHS

## 5.1 Terminology
- **Vertex (V):** Node. **Edge (E):** Connection between nodes.
- **Directed (Digraph):** Edges have direction. **Undirected:** No direction.
- **Weighted Graph:** Edges have weights/costs.
- **Degree:** Number of edges incident to a vertex.
  - In-degree (directed): edges coming in.
  - Out-degree (directed): edges going out.
- **Path:** Sequence of vertices. **Simple Path:** No repeated vertices.
- **Cycle:** Path that starts and ends at same vertex.
- **Connected Graph:** Path exists between every pair of vertices.
- **DAG:** Directed Acyclic Graph — used in scheduling, compilers.

## 5.2 Graph Representations

| Representation | Space | Edge Check | Add Edge | Best For |
|----------------|-------|------------|----------|----------|
| **Adjacency Matrix** | O(V²) | O(1) | O(1) | Dense graphs |
| **Adjacency List** | O(V+E) | O(degree) | O(1) | Sparse graphs |
| **Edge List** | O(E) | O(E) | O(1) | Kruskal's MST |

## 5.3 Graph Traversals

| Algorithm | Data Structure | Order | Time | Use |
|-----------|----------------|-------|------|-----|
| **BFS** | Queue | Level by level | O(V+E) | Shortest path (unweighted) |
| **DFS** | Stack / Recursion | Depth-first | O(V+E) | Topological sort, cycle detection |

## 5.4 Shortest Path Algorithms

| Algorithm | Graph Type | Time | Handles Negative Weights |
|-----------|-----------|------|--------------------------|
| **Dijkstra's** | Weighted, non-negative | O((V+E) log V) | ❌ No |
| **Bellman-Ford** | Weighted, any | O(VE) | ✅ Yes |
| **Floyd-Warshall** | All-pairs | O(V³) | ✅ Yes (no negative cycles) |
| **BFS** | Unweighted | O(V+E) | N/A |

## 5.5 Minimum Spanning Tree (MST)

| Algorithm | Approach | Time | Data Structure |
|-----------|---------|------|----------------|
| **Kruskal's** | Greedy — sort edges, add if no cycle | O(E log E) | Union-Find |
| **Prim's** | Greedy — grow from source | O(E log V) | Priority Queue |

## 5.6 Topological Sort
- Only for **DAGs** (Directed Acyclic Graphs).
- **Kahn's Algorithm (BFS-based):** Use in-degree. Start with in-degree 0 nodes.
- **DFS-based:** Push to stack after finishing all neighbors.
- Application: Task scheduling, build systems, dependency resolution.

---

### MCQs — Section 5

## Q10. Which algorithm finds the shortest path in an unweighted graph?
A. Dijkstra's  
B. Bellman-Ford  
C. BFS  
D. DFS

> **Correct Option: C**
> **Explanation:** BFS explores level by level, ensuring minimum number of edges (unweighted shortest path).

## Q11. Topological sort is applicable only to:
A. Undirected graphs  
B. Weighted graphs  
C. Directed Acyclic Graphs (DAGs)  
D. Complete graphs

> **Correct Option: C**
> **Explanation:** Topological ordering requires no cycles (DAG condition).

## Q12. Kruskal's algorithm uses which data structure to detect cycles?
A. Stack  
B. Queue  
C. Priority Queue  
D. Disjoint Set (Union-Find)

> **Correct Option: D**
> **Explanation:** Union-Find efficiently determines if adding an edge creates a cycle in O(α(n)) per operation.

---

# #️⃣ MODULE 6: HASHING

## 6.1 Concept
- Maps keys to positions in a **hash table** using a **hash function**.
- **Ideal:** O(1) average for insert, delete, search.

## 6.2 Hash Functions
- **Division Method:** h(k) = k mod m (m should be prime)
- **Multiplication Method:** h(k) = ⌊m × (k × A mod 1)⌋, where A ≈ 0.618
- **Universal Hashing:** Random hash function from a family

## 6.3 Collision Resolution

| Method | Technique | Pros | Cons |
|--------|-----------|------|------|
| **Chaining** | Each slot → linked list | Simple, handles load > 1 | Extra memory, cache miss |
| **Open Addressing — Linear Probing** | h(k, i) = (h(k)+i) mod m | Cache friendly | Clustering |
| **Open Addressing — Quadratic Probing** | h(k, i) = (h(k)+i²) mod m | Reduces primary clustering | Secondary clustering |
| **Double Hashing** | h(k, i) = (h₁(k)+i×h₂(k)) mod m | Best probe sequence | Complex |

## 6.4 Load Factor (α)
- α = n / m (n = elements, m = table size)
- **Chaining:** Average search = O(1 + α)
- **Open Addressing:** Works well when α < 0.7

---

### MCQs — Section 6

## Q13. Which collision resolution method is most cache-friendly?
A. Chaining  
B. Linear Probing  
C. Quadratic Probing  
D. Double Hashing

> **Correct Option: B**
> **Explanation:** Linear probing accesses contiguous memory locations, maximizing CPU cache utilization.

## Q14. In open addressing with load factor α = 1:
A. Table is empty  
B. Table is half full  
C. Table is completely full  
D. Table overflows

> **Correct Option: C**
> **Explanation:** α = n/m = 1 means n = m — every slot is occupied.

---

# 🔃 MODULE 7: SORTING & SEARCHING

## 7.1 Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable | Method |
|-----------|------|---------|-------|-------|--------|--------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Comparison |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Comparison |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Comparison |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Divide & Conquer |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | Divide & Conquer |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | Selection |
| **Counting Sort** | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | Non-comparison |
| **Radix Sort** | O(nk) | O(nk) | O(nk) | O(n+k) | ✅ | Non-comparison |

- **Lower bound for comparison-based sorting:** Ω(n log n)
- **Best practical:** Quick Sort (cache friendly, low constants)

## 7.2 Binary Search
- **Pre-condition:** Array must be **sorted**.
- **Time:** O(log n) | **Space:** O(1) iterative, O(log n) recursive.
- **Algorithm:** Compare mid; if target < mid → search left half; else right half.

---

### MCQs — Section 7

## Q15. Which sorting algorithm is stable and has O(n log n) worst-case complexity?
A. Quick Sort  
B. Heap Sort  
C. Merge Sort  
D. Selection Sort

> **Correct Option: C**
> **Explanation:** Merge sort is stable and always O(n log n). Quick sort is O(n²) worst case; Heap sort is not stable.

## Q16. Quick Sort's worst case occurs when:
A. Array is sorted in ascending order  
B. Array has all identical elements  
C. Pivot is always the largest or smallest element  
D. All of the above

> **Correct Option: D**
> **Explanation:** All three cases cause partition imbalance → O(n²). Solved by random pivot or median-of-three.

---

# 📌 MODULE 8: DATA STRUCTURE APPLICATIONS SUMMARY

| Application Domain | Data Structure Used |
|--------------------|---------------------|
| Function call management | Stack (Call Stack) |
| Browser back/forward | Stack + Stack |
| OS Job Scheduling (FCFS) | Queue |
| CPU Scheduling (Priority) | Priority Queue (Heap) |
| File System Directory | B+ Tree |
| Database Indexing | B+ Tree |
| Autocomplete / Spell Check | Trie |
| Network Routing Tables | Graph + Shortest Path |
| Compiler Symbol Table | Hash Table |
| Memory Allocation | Free list (Linked List) |
| Huffman Encoding | Min Heap + Binary Tree |
| Social Networks | Graph |
| DNS Resolution Cache | Hash Table |
| Undo in Text Editor | Stack |
| Printer Job Queue | Queue |

---

### MCQs — Section 8

## Q17. Which data structure is best suited for implementing a dictionary/spell-checker with prefix search?
A. Hash Table  
B. BST  
C. Trie  
D. B-Tree

> **Correct Option: C**
> **Explanation:** Trie stores characters at each node, supporting O(L) prefix search where L = word length.

## Q18. Huffman encoding uses which combination of data structures?
A. Stack and Queue  
B. Min Heap and Binary Tree  
C. Hash Table and Array  
D. Doubly Linked List and Stack

> **Correct Option: B**
> **Explanation:** Min heap extracts minimum-frequency characters; results combined into a binary tree structure.

---

*End of Topic 01 — Data Structures & Applications*  
*[← Back to Index](README.md)*
