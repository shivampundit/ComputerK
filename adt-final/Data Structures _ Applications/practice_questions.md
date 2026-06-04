# Data Structures & Applications — Practice Questions

> 30 questions covering arrays, linked lists, stacks, queues, trees, graphs, sorting, searching, and hashing.

---

## Section A: Arrays & Strings

**Q1.** In a row-major order 2D array A[1..5][1..4], the address of element A[3][2] is given by (base address = 1000, element size = 4 bytes):

(A) 1032
(B) 1040
(C) 1036
(D) 1028

**>> Correct Answer: (C) 1036**
**Explanation:** Row-major: Address = Base + [(i-1)×n + (j-1)] × size where n = number of columns = 4. A[3][2]: [(3-1)×4 + (2-1)] × 4 = [8+1]×4 = 36. Address = 1000+36 = 1036. ✓

---

**Q2.** Which operation on an array has O(1) time complexity?

(A) Insert at beginning
(B) Delete from middle
(C) Access element by index
(D) Search unsorted element

**>> Correct Answer: (C) Access element by index**
**Explanation:** Array index access = Base + index × size — one arithmetic operation = O(1). Insert at beginning requires shifting n elements O(n). Delete from middle requires shifting O(n). Search in unsorted array requires linear scan O(n).

---

## Section B: Linked Lists

**Q3.** A doubly linked list over a singly linked list provides the advantage of:

(A) Faster access to any element by index
(B) O(1) deletion of a node given its pointer (without traversal to find the previous node)
(C) Less memory usage
(D) Sorted insertion in O(1)

**>> Correct Answer: (B) O(1) deletion given the node's pointer**
**Explanation:** In a singly linked list, to delete a node you must find the previous node (O(n) traversal). In a doubly linked list, each node has a prev pointer — deletion is O(1) given the node. Trade-off: extra memory for prev pointer.

---

**Q4.** Floyd's cycle detection algorithm (tortoise and hare) detects a loop in a linked list using:

(A) A hash set to store visited nodes
(B) Two pointers — slow (1 step) and fast (2 steps) — meeting at a cycle node
(C) Reversing the list and comparing
(D) Counting nodes and comparing with a counter

**>> Correct Answer: (B) Two pointers — slow and fast meeting at cycle node**
**Explanation:** Floyd's algorithm: slow pointer advances 1 step, fast pointer advances 2 steps per iteration. If a cycle exists, they must eventually meet within the cycle. Time O(n), Space O(1) — better than hash-set approach (O(n) space).

---

## Section C: Stacks

**Q5.** What is the output when you push 1, 2, 3, 4, 5 onto a stack and then pop three elements?

(A) 1, 2, 3
(B) 3, 4, 5
(C) 5, 4, 3
(D) 1, 5, 4

**>> Correct Answer: (C) 5, 4, 3**
**Explanation:** Stack is LIFO. After pushing 1,2,3,4,5 the top is 5. Three pops: pop→5, pop→4, pop→3. Output order: 5, 4, 3.

---

**Q6.** The postfix expression "2 3 4 * + 5 -" evaluates to:

(A) 9
(B) 11
(C) 7
(D) 13

**>> Correct Answer: (A) 9**
**Explanation:** Using a stack: push 2, push 3, push 4. '*' → pop 4,3, push 12. '+' → pop 12,2, push 14. push 5. '-' → pop 5,14, push 9. Result = 9. Verify: 2 + 3×4 - 5 = 2+12-5 = 9. ✓

---

**Q7.** Which application uses a stack for its primary data storage?

(A) Print queue in an OS
(B) Function call management (call stack)
(C) CPU process scheduling
(D) Keyboard input buffering

**>> Correct Answer: (B) Function call management**
**Explanation:** The call stack stores: return address, local variables, and function parameters for each active function call. When a function is called, a frame is pushed; when it returns, the frame is popped. Stack overflow occurs when too many nested calls exceed stack size.

---

## Section D: Queues

**Q8.** In a circular queue of size 5, after performing: Enqueue(10), Enqueue(20), Dequeue, Enqueue(30), Enqueue(40), Enqueue(50), Enqueue(60), the status is:

(A) Queue is full with elements 30, 40, 50, 60 and overflow occurs
(B) Queue contains 20, 30, 40, 50, 60
(C) Queue contains 30, 40, 50, 60 — overflow on Enqueue(60)
(D) Queue contains 30, 40, 50, 60 with one empty slot

**>> Correct Answer: (D) Queue contains 30, 40, 50, 60 with one empty slot**
**Explanation:** After enqueue 10, 20 (front=0, rear=1). Dequeue removes 10 (front=1). Enqueue 30,40,50 → rear wraps, queue has [20,30,40,50] (4 items, size 5). Enqueue 60 → 5th item. Circular queue full condition: (rear+1)%size == front. Here 5 items in size-5 queue. Typically one slot is left empty to distinguish full from empty, so only 4 items fit usably, making Q60 overflow. Implementation-dependent; 4 items in 5-slot circular queue.

---

**Q9.** A priority queue can be most efficiently implemented using:

(A) Sorted linked list
(B) Unsorted array
(C) Binary heap (min-heap or max-heap)
(D) Doubly linked list

**>> Correct Answer: (C) Binary heap**
**Explanation:** Binary heap gives: Insert O(log n), Extract-min/max O(log n), Peek O(1). Sorted array: insert O(n), extract O(1). Unsorted array: insert O(1), extract O(n). Heap is the optimal structure for priority queues in O(n log n) algorithms like Dijkstra and Prim.

---

## Section E: Trees

**Q10.** In a binary tree, a node with no children is called a ___. The number of leaf nodes in a full binary tree with n internal nodes is:

(A) Root; n+1
(B) Leaf; n-1
(C) Leaf; n+1
(D) Null; 2n

**>> Correct Answer: (C) Leaf; n+1**
**Explanation:** A full binary tree (every node has 0 or 2 children) with n internal nodes has exactly n+1 leaf nodes. Proof by induction: 1 internal node → 2 leaves = 1+1. Add 1 internal node → adds 1 leaf net. Total leaves = n+1.

---

**Q11.** The inorder traversal of a Binary Search Tree gives:

(A) Elements in reverse sorted order
(B) Elements in sorted (ascending) order
(C) Elements in level-order
(D) Elements in insertion order

**>> Correct Answer: (B) Elements in sorted (ascending) order**
**Explanation:** BST property: left < root < right. Inorder traversal (Left → Root → Right) visits all left subtree nodes (smaller) before root, then right (larger). This produces elements in non-decreasing order — a classic use of BST for sorting (treesort).

---

**Q12.** An AVL tree with height h has a minimum number of nodes given by:

(A) 2^h
(B) h + 1
(C) N(h) = N(h-1) + N(h-2) + 1
(D) h²

**>> Correct Answer: (C) N(h) = N(h-1) + N(h-2) + 1**
**Explanation:** AVL minimum nodes: N(0)=1, N(1)=2, N(h) = N(h-1) + N(h-2) + 1 (root + minimum left and right subtrees of heights h-1 and h-2). This gives Fibonacci-like growth: N(h) ≈ 1.44 log₂(n), confirming AVL height is O(log n).

---

**Q13.** Which traversal of a binary tree is used to create a copy of the tree?

(A) Inorder
(B) Preorder
(C) Postorder
(D) Level-order

**>> Correct Answer: (B) Preorder**
**Explanation:** Preorder (Root → Left → Right) visits root before children — perfect for copying/serializing a tree. When rebuilding: create root node, then recursively create left and right subtrees. Postorder (Left → Right → Root) is used for deletion (children before parent).

---

**Q14.** A B-tree of order m has which property regarding the number of keys per node?

(A) Every node has exactly m keys
(B) Every non-root node has between ⌈m/2⌉-1 and m-1 keys
(C) Every node has exactly m/2 keys
(D) The root has m keys; others have m-1 keys

**>> Correct Answer: (B) Every non-root node has between ⌈m/2⌉-1 and m-1 keys**
**Explanation:** B-tree of order m: every non-root internal node has ⌈m/2⌉ to m children (⌈m/2⌉-1 to m-1 keys). Root has 1 to m-1 keys. All leaves at same depth. Used in databases and file systems (B+ trees). Self-balancing; minimizes disk I/O.

---

**Q15.** In a complete binary tree with n nodes, the height is:

(A) n-1
(B) ⌊log₂(n)⌋
(C) ⌈log₂(n+1)⌉ - 1
(D) n/2

**>> Correct Answer: (B) ⌊log₂(n)⌋**
**Explanation:** A complete binary tree packs nodes from top-left. Maximum nodes at height h: 2^(h+1)-1. Given n nodes, h = ⌊log₂(n)⌋. Example: n=15 → h=3 (since ⌊log₂(15)⌋=3). This confirms heap operations (heapify) are O(log n).

---

## Section F: Graphs

**Q16.** BFS on a graph uses which data structure to keep track of visited nodes in the frontier?

(A) Stack
(B) Priority queue
(C) Queue
(D) Heap

**>> Correct Answer: (C) Queue**
**Explanation:** BFS explores neighbors level by level using a FIFO queue: enqueue start, then repeatedly dequeue a node, process it, enqueue all unvisited neighbors. DFS uses a stack (or recursion). Dijkstra uses a priority queue.

---

**Q17.** Which graph algorithm is used to detect the presence of a negative weight cycle?

(A) Dijkstra's algorithm
(B) Bellman-Ford algorithm
(C) Floyd-Warshall algorithm
(D) Both (B) and (C)

**>> Correct Answer: (D) Both (B) and (C)**
**Explanation:** Bellman-Ford: after V-1 relaxations, if any edge can still be relaxed, a negative cycle exists. Floyd-Warshall: if any diagonal element (dist[i][i]) becomes negative, there's a negative cycle. Dijkstra cannot handle negative weights at all.

---

**Q18.** A topological sort of a Directed Acyclic Graph (DAG) can be obtained using:

(A) BFS only
(B) DFS with post-order recording (reverse finish times)
(C) Prim's algorithm
(D) Kruskal's algorithm

**>> Correct Answer: (B) DFS with post-order recording**
**Explanation:** Topological sort using DFS (Tarjan's method): run DFS, when a node's DFS completes (all descendants visited), push it onto a stack. Reverse of post-order = topological order. Also achievable using Kahn's algorithm (BFS-based, uses in-degree 0 nodes queue).

---

**Q19.** Prim's algorithm for Minimum Spanning Tree (MST) starts from:

(A) The vertex with maximum degree
(B) An arbitrary vertex and greedily adds the minimum weight edge crossing the cut
(C) The edge with minimum weight globally
(D) A topological ordering of vertices

**>> Correct Answer: (B) Arbitrary vertex; greedily adds minimum edge crossing the cut**
**Explanation:** Prim's (Jarník's): starts with any vertex in the MST set. Repeatedly adds the minimum weight edge with one endpoint in MST and other outside. Uses a priority queue; O(E log V) with binary heap. Kruskal's sorts all edges globally and uses Union-Find.

---

**Q20.** The time complexity of DFS on a graph with V vertices and E edges (adjacency list) is:

(A) O(V²)
(B) O(V + E)
(C) O(E log V)
(D) O(V log V)

**>> Correct Answer: (B) O(V + E)**
**Explanation:** DFS (and BFS) with adjacency list: each vertex is visited once O(V), each edge is processed twice (once for each endpoint in undirected) O(E). Total: O(V+E). With adjacency matrix: O(V²) because scanning each row for neighbors takes O(V).

---

## Section G: Sorting Algorithms

**Q21.** Merge sort's key advantage over quicksort is:

(A) In-place sorting
(B) Guaranteed O(n log n) worst case
(C) Faster average case
(D) Less memory usage

**>> Correct Answer: (B) Guaranteed O(n log n) worst case**
**Explanation:** Quicksort worst case is O(n²) (sorted/reverse-sorted input with bad pivot choice). Merge sort always splits into equal halves → recurrence T(n) = 2T(n/2) + O(n) → O(n log n) always. Merge sort requires O(n) extra space; quicksort is in-place (but O(log n) call stack).

---

**Q22.** Which sorting algorithm is stable (preserves relative order of equal elements) and uses O(1) extra space?

(A) Merge sort
(B) Heap sort
(C) Insertion sort
(D) Quick sort

**>> Correct Answer: (C) Insertion sort**
**Explanation:** Insertion sort: stable ✓, O(1) extra space ✓, O(n) best case (nearly sorted), O(n²) worst case. Merge sort: stable ✓ but O(n) space. Heap sort: O(1) space ✓ but NOT stable. Quicksort: typically NOT stable.

---

**Q23.** Counting sort runs in O(n + k) where k is:

(A) Number of comparisons
(B) Range of input values (max-min)
(C) Number of distinct values
(D) Logarithm of input size

**>> Correct Answer: (B) Range of input values**
**Explanation:** Counting sort: creates a count array of size k (range of input), counts occurrences, then reconstructs sorted output. Efficient when k = O(n). Not comparison-based → beats O(n log n) lower bound. Used in radix sort as a subroutine.

---

## Section H: Searching & Hashing

**Q24.** Binary search requires the array to be:

(A) Indexed using hash tables
(B) Sorted
(C) Linked
(D) Of size power of 2

**>> Correct Answer: (B) Sorted**
**Explanation:** Binary search compares the target with the middle element, then eliminates half the remaining search space. This only works if the array is sorted. O(log n) time. Linear search O(n) works on unsorted arrays.

---

**Q25.** A hash function h(key) = key mod 10. If keys 12, 22, 32 are inserted, they all hash to slot 2 — this is called:

(A) Rehashing
(B) Secondary clustering
(C) Primary clustering / Collision
(D) Load balancing

**>> Correct Answer: (C) Primary clustering / Collision**
**Explanation:** Multiple keys mapping to the same slot is a collision. Keys 12, 22, 32 all give 12 mod 10 = 2, 22 mod 10 = 2, 32 mod 10 = 2. With linear probing, these form a cluster (primary clustering). Separate chaining handles collisions with linked lists at each slot.

---

**Q26.** In open addressing with linear probing, the issue of "primary clustering" means:

(A) The hash table is full
(B) Long chains of occupied slots form, degrading performance
(C) Two different hash functions collide
(D) The load factor exceeds 1.0

**>> Correct Answer: (B) Long chains of occupied slots degrade performance**
**Explanation:** Linear probing: on collision, probe the next slot (h(k)+1, h(k)+2...). Once a cluster forms, any key hashing into the cluster must probe through the entire cluster to find an empty slot, causing further growth of the cluster. Quadratic probing and double hashing reduce clustering.

---

## Section I: Advanced Data Structures

**Q27.** A trie (prefix tree) is most efficient for:

(A) Sorting integers
(B) Searching strings/words with common prefixes
(C) Storing graph adjacency
(D) Priority queue operations

**>> Correct Answer: (B) Searching strings with common prefixes**
**Explanation:** Trie stores strings where each path from root to leaf represents a word. Lookup is O(L) where L = string length — independent of number of stored strings. Excellent for autocomplete, spell-checking, IP routing (radix trie), and dictionary applications.

---

**Q28.** A disjoint set (Union-Find) data structure with path compression and union by rank performs operations in:

(A) O(n) amortized
(B) O(log n) amortized
(C) O(α(n)) amortized (near constant)
(D) O(1) always

**>> Correct Answer: (C) O(α(n)) amortized**
**Explanation:** α(n) is the inverse Ackermann function — practically constant (≤4 for any realistic n). Union-Find with both path compression and union by rank achieves O(α(n)) amortized per operation. Used in Kruskal's MST, cycle detection, and connected components.

---

**Q29.** A segment tree built on an array of n elements allows range query and update in:

(A) O(1) query, O(n) update
(B) O(n) query, O(1) update
(C) O(log n) both
(D) O(n log n) both

**>> Correct Answer: (C) O(log n) both**
**Explanation:** Segment tree: O(n) to build, O(log n) for range queries (sum/min/max over a range), O(log n) for point updates. Fenwick (Binary Indexed) tree also offers O(log n) but is simpler for prefix sums only. Segment trees support more complex range operations (lazy propagation for range updates).

---

**Q30.** The time complexity of building a binary heap from n elements using the "heapify from bottom" approach is:

(A) O(n log n)
(B) O(n²)
(C) O(n)
(D) O(log n)

**>> Correct Answer: (C) O(n)**
**Explanation:** Naive approach (inserting n elements one-by-one): O(n log n). Bottom-up heapify (Floyd's method): start from the last internal node (n/2), sift down each node. Most nodes are near leaves and require few swaps. Total work = O(n) — tighter analysis shows sum of heights = O(n). Used in heap sort's first phase.

---

## Quick Reference Table

| Operation | Array | Singly LL | BST (balanced) | Hash Table |
|---|---|---|---|---|
| Access | O(1) | O(n) | O(log n) | O(1) avg |
| Search | O(n) | O(n) | O(log n) | O(1) avg |
| Insert | O(n) | O(1) head | O(log n) | O(1) avg |
| Delete | O(n) | O(n) | O(log n) | O(1) avg |
