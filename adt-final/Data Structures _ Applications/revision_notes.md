# Data Structures & Applications — Revision Notes

## 1. Arrays & Matrices
- **Sparse matrix**: mostly zero elements — store only non-zeros (COO, CSR format).
- Array representation of trees: node at index i → children at 2i, 2i+1.
- **Worst case array size** for n-node tree: completely right-skewed → node at 2^n-1.

## 2. Linked Lists
- **Singly linked**: O(n) search, O(1) insert at head.
- **Doubly linked**: O(n) search, O(1) insert/delete given pointer.
- **Circular**: last node points back to head; used for round-robin scheduling.

## 3. Stacks
- LIFO; operations: push, pop, peek — all O(1).
- Applications: function call stack, expression evaluation, undo/redo, DFS.
- **Infix → Postfix** (Shunting-yard algorithm): use operator stack.

## 4. Queues
- FIFO; operations: enqueue, dequeue — O(1).
- **OS task maintenance**: ready queue, I/O wait queue use FIFO/priority queues.
- **Priority queue** (min-heap): extract-min in O(log n) — used for Dijkstra, Huffman.

## 5. Expression Conversion (Postfix)
Algorithm (infix to postfix using stack):
1. Scan left to right.
2. Operand → output immediately.
3. Operator → pop operators of ≥ precedence first, then push.
4. '(' → push; ')' → pop until '('.
Example: (((((A+B)*C)+D)+(E*F))-G) → **AB+C*D+EF*+G-**

## 6. Trees
### Binary Search Tree (BST)
- Left < Root < Right (all nodes).
- Search/Insert/Delete: O(h) — h=height.
- **TREE-SUCCESSOR**: O(h) — either go right subtree minimum or traverse up.
- Balanced BST: h = O(log n).

### AVL Tree (Height-balanced BST)
- |height(left) - height(right)| ≤ 1 at every node.
- Rotations to maintain balance.

### Complete Binary Tree
- All levels full except last; last level filled left to right.
- A complete binary tree IS height-balanced.

### Perfect Binary Tree
- All internal nodes have exactly 2 children; all leaves same level.
- n nodes → height = log₂(n+1) - 1.
- Maximum nodes at height h = 2^(h+1) - 1.

## 7. Huffman Encoding
- Greedy algorithm; builds optimal prefix-free code.
- Uses **min-heap (priority queue)**: always merge two smallest frequency nodes.
- Time complexity: O(n log n).
- Applications: data compression (ZIP, PNG, JPEG).

## 8. Hashing
- **Load factor α** = n (elements) / m (slots).
- **Chaining**: average search = Θ(1 + α).
- **Open addressing**: works best when α < 0.7.
- Example: 20 elements, 5 slots → α = 20/5 = **4** (heavily loaded, use chaining).

## 9. Graph Algorithms
| Algorithm | Data Structure | Time (Adj List) | Purpose |
|---|---|---|---|
| BFS | Queue | O(V+E) | Shortest path (unweighted), level-order |
| DFS | Stack / Recursion | O(V+E) | Topological sort, cycle detection, SCC |
| Dijkstra | Min-heap | O((V+E) log V) | Shortest path (non-negative weights) |
| Bellman-Ford | — | O(VE) | Shortest path (negative weights + cycle detection) |
| Prim's | Min-heap | O(E log V) | MST (dense graphs) |
| Kruskal's | Union-Find | O(E log E) | MST (sparse graphs) |

- **Topological Sort**: DFS post-order (reverse finish time) OR Kahn's BFS (in-degree 0 queue).
- **SCC**: Kosaraju's (2 DFS passes) or Tarjan's (1 DFS with stack).
- **Negative cycle detection**: run Bellman-Ford V-1 times; if still relaxable → negative cycle.

## 10. Advanced Data Structures
### Union-Find (Disjoint Set)
- Operations: `find(x)` (with path compression) and `union(x, y)` (by rank).
- Amortized O(α(n)) ≈ O(1) per operation. Used in: Kruskal's MST, cycle detection.

### Segment Tree
- Build: O(n). Query/Update: O(log n). Space: O(n).
- Supports range queries (sum/min/max) and point updates.
- **Lazy propagation**: enables range updates in O(log n).

### Trie (Prefix Tree)
- Search/Insert string of length L: O(L) — independent of number of stored strings.
- Use cases: autocomplete, spell check, IP routing (radix tree), dictionary.

### Binary Heap
- **Build heap (Floyd's bottom-up)**: O(n) — NOT O(n log n).
- Insert: O(log n); Extract-min/max: O(log n); Peek: O(1).
- **Heap storage**: complete binary tree stored in array; root at index 1, parent(i)=i/2, children at 2i and 2i+1.

## 11. Sorting — Stability & Space Summary
| Algorithm | Time (Avg) | Time (Worst) | Space | Stable | Notes |
|---|---|---|---|---|---|
| Bubble | O(n²) | O(n²) | O(1) | ✅ | O(n) best with early exit |
| Selection | O(n²) | O(n²) | O(1) | ❌ | Always n²; in-place |
| Insertion | O(n²) | O(n²) | O(1) | ✅ | O(n) best; great for small/nearly sorted |
| Merge | O(n log n) | O(n log n) | O(n) | ✅ | Guaranteed; not in-place |
| Quick | O(n log n) | O(n²) | O(log n) | ❌ | Best average; in-place |
| Heap | O(n log n) | O(n log n) | O(1) | ❌ | In-place; not stable |
| Counting | O(n+k) | O(n+k) | O(k) | ✅ | Only for integers; k = range |
| Radix | O(d(n+k)) | O(d(n+k)) | O(n+k) | ✅ | Non-comparison; d=digits |

## 12. Floyd's Cycle Detection (Linked List)
- **Tortoise (slow)**: moves 1 step; **Hare (fast)**: moves 2 steps.
- They meet inside the cycle if one exists.
- **Phase 2**: reset slow to head; advance both 1 step → meet at cycle start.
- Time O(n); Space O(1) — better than hash-set O(n) space.

## Exam Tips (Enhanced)
- Sparse matrix ≠ triangular matrix (sparse has zeros anywhere, not just above/below diagonal).
- Huffman → priority queue (min-heap), NOT regular queue.
- TREE-SUCCESSOR = O(h), not O(n).
- Infix (((((A+B)*C)+D)+(E*F))-G) → Postfix: AB+C*D+EF*+G-
- Load factor = elements/slots (not slots/elements).
- **Build heap = O(n)** (bottom-up); inserting n elements one-by-one = O(n log n).
- **Merge sort**: stable, O(n log n) always, NOT in-place (needs O(n) space).
- **Heap sort**: in-place, O(n log n) always, NOT stable — common exam trap.
- **Quick sort worst case**: sorted input with first/last pivot → O(n²).
- Floyd's cycle detection: O(n) time, **O(1) space** (no extra data structures).
- Union-Find with path compression + union by rank: O(α(n)) ≈ constant amortized.
- Trie lookup: O(L) where L = string length — independent of number of strings stored.
- **BST inorder = sorted output** — use for in-place sorting check.
- AVL tree: max height ≈ 1.44 log₂(n); rotation triggers on balance factor > 1.