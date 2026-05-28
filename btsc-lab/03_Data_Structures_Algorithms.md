# 🌲 Subject 3: Data Structures & Algorithms
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: Concepts, operations, complexities, diagrams

---

## 📑 Table of Contents
1. [Introduction & Complexity](#1-introduction--complexity)
2. [Arrays](#2-arrays)
3. [Linked Lists](#3-linked-lists)
4. [Stacks](#4-stacks)
5. [Queues](#5-queues)
6. [Trees](#6-trees)
7. [Graphs](#7-graphs)
8. [Hash Tables](#8-hash-tables)
9. [Sorting Algorithms](#9-sorting-algorithms)
10. [Searching Algorithms](#10-searching-algorithms)
11. [Time & Space Complexity Summary](#11-time--space-complexity-summary)
12. [Quick-Fire MCQ Facts](#12-quick-fire-mcq-facts)

---

## 1. Introduction & Complexity

### What is a Data Structure?
A way of **organizing and storing data** in a computer so that it can be accessed and modified efficiently.

### Types of Data Structures

```
Data Structures
├── Primitive (int, float, char, bool)
└── Non-Primitive
    ├── Linear (Array, Linked List, Stack, Queue)
    └── Non-Linear (Tree, Graph)
        └── Hash Table (special category)
```

### Big O Notation — Time Complexity

| Notation | Name | Example |
|---|---|---|
| **O(1)** | Constant | Array access by index, hash lookup |
| **O(log n)** | Logarithmic | Binary search, balanced BST |
| **O(n)** | Linear | Linear search, traversal |
| **O(n log n)** | Linearithmic | Merge sort, heap sort |
| **O(n²)** | Quadratic | Bubble sort, insertion sort |
| **O(2ⁿ)** | Exponential | Recursive Fibonacci, subsets |
| **O(n!)** | Factorial | Permutations, Traveling Salesman |

### Complexity Order (Best to Worst)

$$O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n) < O(n!)$$

### Types of Time Complexity

| Type | Description |
|---|---|
| **Best Case (Ω)** | Minimum time; most favorable input |
| **Average Case (Θ)** | Expected time for typical input |
| **Worst Case (O)** | Maximum time; most unfavorable input |

> **MCQ Note:** Big O usually refers to **worst case**. Ω = best case. Θ = tight bound.

---

## 2. Arrays

### Characteristics

| Feature | Detail |
|---|---|
| Storage | Contiguous memory locations |
| Index | 0-based (in most languages) |
| Size | Fixed at declaration (static arrays) |
| Type | Homogeneous (all same data type) |
| Access | Random access via index O(1) |

### Array Operations Complexity

| Operation | Time Complexity | Notes |
|---|---|---|
| **Access** | O(1) | Direct index access |
| **Search (unsorted)** | O(n) | Must check every element |
| **Search (sorted)** | O(log n) | Binary search |
| **Insert (at end)** | O(1) amortized | Dynamic arrays |
| **Insert (at position i)** | O(n) | Shift elements |
| **Delete (at position i)** | O(n) | Shift elements |

### Types of Arrays

| Type | Description |
|---|---|
| **1D Array** | Linear list: int a[5] |
| **2D Array** | Matrix: int a[3][4] |
| **Multi-dimensional** | int a[2][3][4] etc. |
| **Dynamic Array** | Resizes automatically (ArrayList, Python list, C++ vector) |

### 2D Array Memory Layout

```
Row-Major Order (C, C++, Java):
  a[0][0], a[0][1], a[0][2], a[1][0], a[1][1], ...

Column-Major Order (Fortran, MATLAB):
  a[0][0], a[1][0], a[2][0], a[0][1], ...

Address formula (row-major): 
  Base + (i × num_cols + j) × element_size
```

---

## 3. Linked Lists

### What is a Linked List?
A linear data structure where elements (**nodes**) are connected via **pointers**. Memory is not contiguous.

```
Node structure:
┌──────────┬──────────┐
│   DATA   │  NEXT →  │──→ Next Node
└──────────┴──────────┘
```

### Types of Linked Lists

#### 1. Singly Linked List

```
HEAD → [10|→] → [20|→] → [30|→] → [40|NULL]
```

#### 2. Doubly Linked List

```
HEAD → [NULL|←|10|→] ↔ [←|20|→] ↔ [←|30|→] ↔ [←|40|NULL→]
```

#### 3. Circular Linked List

```
HEAD → [10|→] → [20|→] → [30|→] → [40|→] (points back to HEAD)
```

### Linked List vs Array

| Feature | Array | Linked List |
|---|---|---|
| Memory | Contiguous | Non-contiguous |
| Access | O(1) random access | O(n) sequential access |
| Insert/Delete (middle) | O(n) — must shift | O(1) if pointer known |
| Memory overhead | None | Extra pointer per node |
| Size | Fixed | Dynamic |
| Cache performance | Good (spatial locality) | Poor |

### Linked List Operations

| Operation | Singly | Doubly |
|---|---|---|
| Insert at head | O(1) | O(1) |
| Insert at tail | O(n) or O(1) with tail pointer | O(1) with tail pointer |
| Insert at position i | O(n) | O(n) |
| Delete at head | O(1) | O(1) |
| Delete at position i | O(n) | O(n) |
| Search | O(n) | O(n) |
| Traverse backward | Not possible | O(n) |

---

## 4. Stacks

### What is a Stack?
A **LIFO** (Last In First Out) linear data structure.

```
        │   │ ← TOP (most recent)
        │ C │
        │ B │
        │ A │ ← BOTTOM (first inserted)
        └───┘
```

### Stack Operations

| Operation | Description | Complexity |
|---|---|---|
| **push(x)** | Add element x to top | O(1) |
| **pop()** | Remove and return top element | O(1) |
| **peek() / top()** | View top element without removing | O(1) |
| **isEmpty()** | Check if stack is empty | O(1) |
| **isFull()** | Check if stack is full (array impl.) | O(1) |

### Stack Conditions

| Condition | Description |
|---|---|
| **Stack Overflow** | Pushing to a full stack |
| **Stack Underflow** | Popping from an empty stack |

### Stack Applications

| Application | How Stack is Used |
|---|---|
| **Function Call Management** | Call stack — tracks function calls and returns |
| **Expression Evaluation** | Infix → Postfix conversion; evaluation |
| **Undo/Redo** | Store operations; pop to undo |
| **Parenthesis Matching** | Validate balanced brackets |
| **Backtracking** | DFS, maze solving |
| **Browser History** | Back button |

### Expression Notations

| Notation | Example | Notes |
|---|---|---|
| **Infix** | A + B | Operator between operands; human-readable |
| **Prefix (Polish)** | +AB | Operator before operands |
| **Postfix (Reverse Polish)** | AB+ | Operator after operands; no parentheses needed |

```
Algorithm: Infix to Postfix (using Stack)
1. Scan left to right
2. Operand → output directly
3. Operator → if precedence > stack top, push; else pop stack to output, then push
4. '(' → push; ')' → pop till '('

Operator Precedence: ^ > * / > + -
```

---

## 5. Queues

### What is a Queue?
A **FIFO** (First In First Out) linear data structure.

```
REAR (enqueue here)          FRONT (dequeue from here)
     ↓                               ↓
┌───┬───┬───┬───┐
│ D │ C │ B │ A │→ A comes out first
└───┴───┴───┴───┘
```

### Queue Operations

| Operation | Description | Complexity |
|---|---|---|
| **enqueue(x)** | Add x at rear | O(1) |
| **dequeue()** | Remove from front | O(1) |
| **front() / peek()** | View front element | O(1) |
| **isEmpty()** | Check if empty | O(1) |
| **isFull()** | Check if full | O(1) |

### Types of Queues

| Type | Description | Use Case |
|---|---|---|
| **Simple Queue** | Basic FIFO | General use |
| **Circular Queue** | Rear wraps to front when full | Efficient array implementation |
| **Double-Ended Queue (Deque)** | Insert/delete from both ends | Sliding window algorithms |
| **Priority Queue** | Elements served by priority, not arrival | Dijkstra's algorithm, OS scheduling |

### Circular Queue

```
Solves the problem of wasted space in simple queue:
After dequeue, front moves right → left spaces wasted
Circular queue: rear = (rear + 1) % capacity

Full: (rear + 1) % capacity == front
Empty: front == -1  OR  front == rear (implementation-dependent)
```

### Queue Applications

| Application | Details |
|---|---|
| **Process Scheduling** | Ready queue in OS |
| **Printer Spooling** | Print jobs in order |
| **BFS Traversal** | Graph/tree level-order traversal |
| **Keyboard Buffer** | Keystrokes stored in queue |
| **Call Center** | Calls handled in FIFO order |

---

## 6. Trees

### Tree Terminology

```
            A          ← Root
           / \
          B   C        ← Internal nodes
         / \   \
        D   E   F      ← Leaf nodes (no children)
```

| Term | Definition |
|---|---|
| **Root** | Topmost node; no parent |
| **Leaf / External Node** | Node with no children |
| **Internal Node** | Node with at least one child |
| **Parent / Child** | Node above / below in hierarchy |
| **Siblings** | Nodes with the same parent |
| **Height of Tree** | Longest path from root to leaf |
| **Depth of Node** | Distance from root to that node |
| **Degree of Node** | Number of children of a node |
| **Edge** | Connection between two nodes |
| **Subtree** | Any node and all its descendants |
| **Level** | Root = level 0 (or 1); children = level 1 (or 2) |

### Types of Trees

#### Binary Tree
- Each node has **at most 2 children** (left and right)

```
Types of Binary Trees:
- Full BT: Every node has 0 or 2 children
- Complete BT: All levels filled except possibly last (filled left to right)
- Perfect BT: All internal nodes have 2 children; all leaves at same level
- Skewed BT: All nodes have only left (or only right) child
- Balanced BT: Height is O(log n)
```

#### Binary Tree Properties

| Property | Formula |
|---|---|
| Max nodes at level i | 2^i (root at level 0) |
| Max nodes in BT of height h | 2^(h+1) − 1 |
| Min height for n nodes | ⌊log₂ n⌋ |
| In a full BT: if L=leaves, I=internal | L = I + 1 |

### Binary Search Tree (BST)

A BST has the property:
- **Left subtree** has nodes with **keys < root**
- **Right subtree** has nodes with **keys > root**
- Each subtree is also a BST

```
Example BST:
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13

Inorder traversal: 1,3,4,6,7,8,10,13,14 → SORTED ORDER
```

### BST Operations

| Operation | Average | Worst (skewed) |
|---|---|---|
| **Search** | O(log n) | O(n) |
| **Insert** | O(log n) | O(n) |
| **Delete** | O(log n) | O(n) |
| **Inorder** | O(n) | O(n) |

### Tree Traversals

| Traversal | Order | Useful For |
|---|---|---|
| **Inorder** (LNR) | Left → Root → Right | BST gives sorted output |
| **Preorder** (NLR) | Root → Left → Right | Copy a tree; prefix expression |
| **Postorder** (LRN) | Left → Right → Root | Delete a tree; postfix expression |
| **Level-order (BFS)** | Level by level | Shortest path in unweighted tree |

```
For the tree:    1
                / \
               2   3
              / \
             4   5

Inorder:   4,2,5,1,3
Preorder:  1,2,4,5,3
Postorder: 4,5,2,3,1
Level:     1,2,3,4,5
```

### AVL Tree (Self-Balancing BST)

- BST where for every node: **|height(left) − height(right)| ≤ 1** (Balance Factor)
- After insert/delete, rotations maintain balance

| Rotation | When Used |
|---|---|
| **LL Rotation** (Right) | Left-Left imbalance |
| **RR Rotation** (Left) | Right-Right imbalance |
| **LR Rotation** (Left then Right) | Left-Right imbalance |
| **RL Rotation** (Right then Left) | Right-Left imbalance |

### Heap (Priority Queue)

A complete binary tree that satisfies heap property:

| Type | Property | Top Element |
|---|---|---|
| **Max Heap** | Parent ≥ children | Maximum element at root |
| **Min Heap** | Parent ≤ children | Minimum element at root |

```
Max Heap example:
        90
       /  \
      80   70
     / \   /
    50  60 65

Insert: Add at last position; bubble up (heapify up)
Delete max: Remove root; put last element at root; bubble down (heapify down)
Both operations: O(log n)
```

### Heap Sort using Heap:
1. Build max heap: O(n)
2. Extract max n times: O(n log n)
Total: **O(n log n)**

---

## 7. Graphs

### Graph Terminology

| Term | Definition |
|---|---|
| **Vertex (Node)** | Point/entity in graph |
| **Edge** | Connection between two vertices |
| **Directed Graph (Digraph)** | Edges have direction (A→B ≠ B→A) |
| **Undirected Graph** | Edges are bidirectional |
| **Weighted Graph** | Edges have weights/costs |
| **Degree** | Number of edges incident to a vertex |
| **In-degree** | Edges pointing INTO vertex (directed) |
| **Out-degree** | Edges pointing OUT of vertex (directed) |
| **Path** | Sequence of vertices connected by edges |
| **Cycle** | Path that starts and ends at same vertex |
| **Connected Graph** | Path exists between every pair of vertices |
| **DAG** | Directed Acyclic Graph — no cycles |

### Graph Representations

#### Adjacency Matrix

```
Graph: 1-2, 1-3, 2-4, 3-4

    1  2  3  4
1 [ 0  1  1  0 ]
2 [ 1  0  0  1 ]
3 [ 1  0  0  1 ]
4 [ 0  1  1  0 ]

Space: O(V²)  
Edge lookup: O(1)
Best for: Dense graphs
```

#### Adjacency List

```
1 → [2, 3]
2 → [1, 4]
3 → [1, 4]
4 → [2, 3]

Space: O(V + E)
Edge lookup: O(degree)
Best for: Sparse graphs
```

### Graph Traversals

#### BFS (Breadth-First Search) — uses Queue

```
Algorithm:
1. Start at source; mark visited; enqueue
2. While queue not empty:
   a. Dequeue vertex u
   b. Visit all unvisited neighbors; mark visited; enqueue

Applications: Shortest path (unweighted), level-order traversal
Time: O(V + E)  Space: O(V)
```

#### DFS (Depth-First Search) — uses Stack/Recursion

```
Algorithm:
1. Start at source; mark visited
2. Recursively visit each unvisited neighbor

Applications: Cycle detection, topological sort, maze solving
Time: O(V + E)  Space: O(V)
```

### BFS vs DFS

| Feature | BFS | DFS |
|---|---|---|
| Data Structure | Queue | Stack (or recursion) |
| Traversal | Level by level | Deep first, then backtrack |
| Memory | More (stores all level nodes) | Less (path only) |
| Shortest path | Yes (unweighted graphs) | No |
| Completeness | Complete (finite graphs) | Complete (no infinite paths) |
| Use Case | Shortest path, level order | Topological sort, cycle detection |

### Important Graph Algorithms

| Algorithm | Purpose | Complexity |
|---|---|---|
| **Dijkstra's** | Shortest path (non-negative weights) | O(V² ) or O((V+E)log V) |
| **Bellman-Ford** | Shortest path (handles negative weights) | O(VE) |
| **Floyd-Warshall** | All-pairs shortest path | O(V³) |
| **Kruskal's** | Minimum Spanning Tree (MST) | O(E log E) |
| **Prim's** | Minimum Spanning Tree (MST) | O(V²) or O(E log V) |
| **Topological Sort** | Order for DAG | O(V + E) |

---

## 8. Hash Tables

### What is Hashing?
Mapping keys to indices in an array using a **hash function**.

```
Key → [Hash Function] → Hash Index → Value
"Alice" → h("Alice") = 3 → table[3] = "Alice's data"
```

### Hash Function Properties
- **Deterministic**: Same input → same output always
- **Uniform distribution**: Keys spread evenly across table
- **Fast to compute**: O(1)
- **Minimize collisions**

### Collision Handling

**Collision** = Two different keys map to the same index.

#### Open Addressing

| Method | Description |
|---|---|
| **Linear Probing** | h(k,i) = (h(k) + i) mod m — check next slot |
| **Quadratic Probing** | h(k,i) = (h(k) + c₁i + c₂i²) mod m |
| **Double Hashing** | h(k,i) = (h₁(k) + i×h₂(k)) mod m |

#### Separate Chaining

```
Each slot contains a linked list of all keys that hash to that slot:
table[3] → [Alice → Bob → Charlie → NULL]
```

### Hash Table Performance

| Operation | Average Case | Worst Case |
|---|---|---|
| **Search** | O(1) | O(n) — all keys hash to same slot |
| **Insert** | O(1) | O(n) |
| **Delete** | O(1) | O(n) |

### Load Factor

$$\alpha = \frac{\text{Number of elements}}{\text{Table size}}$$

> When α > 0.7 (for open addressing), rehash to larger table.

### Applications of Hash Tables

| Application | Use |
|---|---|
| **Dictionaries** | Python dict, Java HashMap |
| **Database Indexing** | Hash-based indexes |
| **Caching** | Cache lookup (key → cached value) |
| **Symbol Tables** | Compiler variable storage |
| **Password Storage** | Store hash of password |
| **Set Implementation** | HashSet — O(1) membership test |

---

## 9. Sorting Algorithms

### 1. Bubble Sort

```
Algorithm: Repeatedly swap adjacent elements if in wrong order
Each pass: largest unsorted element "bubbles" to end

Example: [64, 34, 25, 12]
Pass 1: [34,25,12,64]  (64 bubbles to end)
Pass 2: [25,12,34,64]
Pass 3: [12,25,34,64] → SORTED
```

| Property | Value |
|---|---|
| Time (Best) | O(n) — already sorted |
| Time (Average/Worst) | O(n²) |
| Space | O(1) — in-place |
| Stable? | Yes |

### 2. Selection Sort

```
Algorithm: Find minimum in unsorted portion; swap with first unsorted element

[64,25,12,22,11] → find min (11) → swap with first
[11,25,12,22,64] → find min in rest (12) → swap
[11,12,25,22,64] → ...
```

| Property | Value |
|---|---|
| Time (All cases) | O(n²) |
| Space | O(1) — in-place |
| Stable? | No |
| Comparisons | n(n-1)/2 always |

### 3. Insertion Sort

```
Algorithm: Build sorted portion by inserting each element in correct position

[12,11,13,5,6]
[11,12,13,5,6]  ← 11 inserted
[11,12,13,5,6]  ← 13 stays
[5,11,12,13,6]  ← 5 inserted at front
[5,6,11,12,13]  ← 6 inserted
```

| Property | Value |
|---|---|
| Time (Best) | O(n) — nearly sorted |
| Time (Average/Worst) | O(n²) |
| Space | O(1) — in-place |
| Stable? | Yes |
| Best for | Small/nearly sorted arrays |

### 4. Merge Sort

```
Algorithm: Divide array in half recursively; merge sorted halves (Divide & Conquer)

[38,27,43,3,9,82,10]
       ↙         ↘
[38,27,43,3]  [9,82,10]
   ↙    ↘        ↙  ↘
[38,27] [43,3] [9,82] [10]
 ↙  ↘   ↙  ↘   ↙  ↘
[38][27][43][3][9][82][10]
 ↖  ↗   ↖  ↗   ↖  ↗   ↑
[27,38] [3,43] [9,82] [10]
    ↖       ↗      ↖    ↗
  [3,27,38,43]  [9,10,82]
         ↖           ↗
      [3,9,10,27,38,43,82]
```

| Property | Value |
|---|---|
| Time (All cases) | O(n log n) |
| Space | O(n) — extra array needed |
| Stable? | Yes |
| Best for | Linked lists; external sorting (large data) |

### 5. Quick Sort

```
Algorithm: Choose pivot; partition — elements < pivot go left, > pivot go right; recurse

[10,7,8,9,1,5] pivot=5
Partition: [1,5,8,9,7,10] (elements<5 left, elements>5 right of 5)
Actually: [1] [5] [10,7,8,9]
```

| Property | Value |
|---|---|
| Time (Best/Average) | O(n log n) |
| Time (Worst) | O(n²) — sorted array with first/last pivot |
| Space | O(log n) — recursion stack |
| Stable? | No |
| In-place? | Yes |
| Best for | General purpose (fastest in practice) |

> **Pivot selection** affects performance: Random pivot or Median-of-3 avoids worst case.

### 6. Heap Sort

```
Algorithm: Build max heap; extract max n times

1. Build max heap: O(n)
2. Swap root (max) with last; reduce heap size; heapify: O(log n) × n times
```

| Property | Value |
|---|---|
| Time (All cases) | O(n log n) |
| Space | O(1) — in-place |
| Stable? | No |

### Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

> **Stable Sort**: Preserves relative order of equal elements.  
> **In-place**: O(1) extra space.

---

## 10. Searching Algorithms

### 1. Linear Search

```
Algorithm: Check each element one by one from left to right

def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i
    return -1
```

| Property | Value |
|---|---|
| Time (Best) | O(1) — first element |
| Time (Average/Worst) | O(n) |
| Space | O(1) |
| Array requirement | None (works on unsorted) |

### 2. Binary Search

```
Algorithm: Works on SORTED array; compare target with middle element; eliminate half

def binary_search(arr, target):
    low, high = 0, len(arr)-1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target: return mid
        elif arr[mid] < target: low = mid + 1
        else: high = mid - 1
    return -1

Example: arr = [1,3,5,7,9,11,13], target=7
Step 1: mid=3 → arr[3]=7 → FOUND at index 3
```

| Property | Value |
|---|---|
| Time (Best) | O(1) — middle element |
| Time (Average/Worst) | O(log n) |
| Space | O(1) iterative; O(log n) recursive |
| **Prerequisite** | **Array must be SORTED** |

### Binary Search — Number of Steps

For n elements: Maximum steps = ⌊log₂ n⌋ + 1

| Array Size | Max Comparisons |
|---|---|
| 8 | 4 |
| 16 | 5 |
| 32 | 6 |
| 1024 | 11 |
| 1,000,000 | 20 |

### Linear vs Binary Search

| Feature | Linear | Binary |
|---|---|---|
| Time Complexity | O(n) | O(log n) |
| Array requirement | None | Must be sorted |
| Works on | Arrays, Linked Lists | Arrays only |
| Better for | Small/unsorted data | Large sorted data |

---

## 11. Time & Space Complexity Summary

### Common Data Structure Operations

| Data Structure | Access | Search | Insert | Delete | Space |
|---|---|---|---|---|---|
| **Array** | O(1) | O(n) | O(n) | O(n) | O(n) |
| **Sorted Array** | O(1) | O(log n) | O(n) | O(n) | O(n) |
| **Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Stack** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Queue** | O(n) | O(n) | O(1) | O(1) | O(n) |
| **Hash Table** | N/A | O(1) avg | O(1) avg | O(1) avg | O(n) |
| **BST (balanced)** | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **BST (skewed)** | O(n) | O(n) | O(n) | O(n) | O(n) |
| **Heap** | O(1) top | O(n) | O(log n) | O(log n) | O(n) |

*If pointer/node reference available

### Algorithm Complexity Cheat Sheet

| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| **Binary Search** | O(1) | O(log n) | O(log n) | O(1) |
| **Linear Search** | O(1) | O(n) | O(n) | O(1) |
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) |
| **BFS/DFS** | — | O(V+E) | O(V+E) | O(V) |
| **Dijkstra's** | — | O(E log V) | O(V²) | O(V) |

---

## 12. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | Stack = LIFO; Queue = FIFO; Priority Queue served by priority |
| 2 | Array access is O(1); Linked list access is O(n) |
| 3 | Binary search requires SORTED array and gives O(log n) |
| 4 | Merge sort is O(n log n) always; Quick sort worst case O(n²) |
| 5 | Bubble/Selection/Insertion sort are O(n²) average/worst |
| 6 | Inorder traversal of BST gives SORTED order |
| 7 | BFS uses Queue; DFS uses Stack (or recursion) |
| 8 | Hash table average: O(1) for search, insert, delete |
| 9 | Heap: max element at root (max heap); min at root (min heap) |
| 10 | AVL tree: Balance Factor = |height(L) - height(R)| ≤ 1 |
| 11 | In a full binary tree: Leaves = Internal Nodes + 1 |
| 12 | Circular queue solves wasted space of simple queue |
| 13 | Merge sort is stable and best for linked lists |
| 14 | Quick sort is fastest in practice (despite O(n²) worst case) |
| 15 | Graph: Adjacency matrix O(V²) space; Adjacency list O(V+E) space |
| 16 | Dijkstra's: cannot handle negative edge weights (use Bellman-Ford) |
| 17 | Stack overflow: push to full stack; Underflow: pop from empty |
| 18 | Postfix evaluation and Infix→Postfix conversion use Stack |
| 19 | Heap sort: O(n log n) time, O(1) space — not stable |
| 20 | Linear search works on any array; Binary only on sorted |
| 21 | O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!) |
| 22 | Deque allows insert/delete from BOTH ends |
| 23 | In BST: left < root < right; enables O(log n) operations |
| 24 | B-tree/B+tree used in database indexing (not binary trees) |
| 25 | Topological sort applicable only on DAG (Directed Acyclic Graph) |

---

*Subject 3 Complete | Next: DBMS*
