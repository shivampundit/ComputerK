# 🔢 MCQ Practice — Subject 3: Data Structures & Algorithms
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What is the time complexity of accessing an element in an array by index?

- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n²)

**Answer: C**
**Explanation:** Array element access by index is O(1) — constant time — because arrays are stored in contiguous memory. Given the base address and index, the address = base + index × element_size is computed instantly, regardless of array size.

---

**Q2.** Which data structure follows the LIFO (Last In, First Out) principle?

- A) Queue
- B) Stack
- C) Linked List
- D) Tree

**Answer: B**
**Explanation:** Stack follows LIFO — the last element inserted is the first to be removed. Think of a stack of plates. Operations: push (insert), pop (remove), peek/top (view top). FIFO is followed by Queue. Applications of stack: function call stack, undo operations, expression evaluation.

---

**Q3.** What is the output of evaluating the postfix expression: 5 3 2 * + ?

- A) 11
- B) 16
- C) 25
- D) 21

**Answer: A**
**Explanation:** Postfix evaluation using stack: Push 5, Push 3, Push 2, see * → pop 2 and 3, compute 3×2=6, push 6. See + → pop 6 and 5, compute 5+6=11, push 11. Result = **11**.

---

**Q4.** In which order does Inorder traversal of a Binary Search Tree (BST) visit nodes?

- A) Root → Left → Right
- B) Left → Root → Right (sorted ascending order)
- C) Left → Right → Root
- D) Right → Root → Left

**Answer: B**
**Explanation:** Inorder traversal (Left → Root → Right) of a BST visits nodes in **sorted ascending order**. This property is unique to BSTs. Preorder (Root → Left → Right) is used to copy/create trees. Postorder (Left → Right → Root) is used to delete trees.

---

**Q5.** What is the worst-case time complexity of Binary Search?

- A) O(n)
- B) O(n²)
- C) O(log n)
- D) O(1)

**Answer: C**
**Explanation:** Binary Search divides the search space in half at each step, giving O(log n) worst-case complexity. Requirement: array must be **sorted**. Each comparison eliminates half the remaining elements. For n=1,000,000 elements, only ~20 comparisons needed. Linear search is O(n).

---

**Q6.** Which sorting algorithm has O(n log n) average case but O(n²) worst case?

- A) Merge Sort
- B) Heap Sort
- C) Quick Sort
- D) Bubble Sort

**Answer: C**
**Explanation:** Quick Sort: Average case O(n log n), Worst case O(n²) when pivot is always smallest/largest element (sorted/reverse sorted array). Best case O(n log n). Merge Sort: always O(n log n). Heap Sort: always O(n log n). Quick Sort is faster in practice due to better cache performance.

---

**Q7.** Which sorting algorithm is stable and has O(n log n) time complexity in ALL cases?

- A) Quick Sort
- B) Merge Sort
- C) Heap Sort
- D) Shell Sort

**Answer: B**
**Explanation:** Merge Sort has O(n log n) in best, average, and worst cases. It is **stable** (preserves relative order of equal elements). However, it requires O(n) additional space. Heap Sort is O(n log n) all cases but not stable. Quick Sort is O(n²) worst case. Best sorting choice for linked lists.

---

**Q8.** What is the time complexity of inserting an element at the beginning of a singly linked list?

- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n²)

**Answer: C**
**Explanation:** Inserting at the beginning of a linked list is O(1) — create new node, point it to the current head, update head pointer. No traversal needed. Inserting at the END requires O(n) traversal (unless you maintain a tail pointer). Inserting in the MIDDLE requires O(n) traversal to find position.

---

**Q9.** What is the main advantage of a doubly linked list over a singly linked list?

- A) Uses less memory
- B) Faster insertion
- C) Traversal in both directions
- D) Simpler implementation

**Answer: C**
**Explanation:** Doubly linked list has both `next` and `prev` pointers, enabling traversal in both directions (forward and backward). Each node uses more memory (extra pointer), but deletion of a given node and backward traversal are O(1) instead of O(n) (singly linked list requires traversal to find previous node).

---

**Q10.** Which data structure is used to implement recursion internally?

- A) Queue
- B) Stack
- C) Heap
- D) Tree

**Answer: B**
**Explanation:** When a function calls itself (recursion), the OS uses the call stack to store each function's local variables, parameters, and return address. Each recursive call pushes a stack frame; each return pops it. Stack overflow occurs if recursion goes too deep.

---

**Q11.** What is the maximum number of nodes in a binary tree of height h?

- A) 2h
- B) 2h - 1
- C) 2^(h+1) - 1
- D) h × 2

**Answer: C**
**Explanation:** A perfect binary tree of height h (root at height 0) has 2^(h+1) - 1 nodes. Level 0: 1 node, Level 1: 2, Level 2: 4, ..., Level h: 2^h. Total = 1+2+4+...+2^h = 2^(h+1) - 1.

---

**Q12.** In a Max-Heap, which element is at the root?

- A) Smallest element
- B) Largest element
- C) Median element
- D) Most recently inserted element

**Answer: B**
**Explanation:** In a Max-Heap, every parent node is greater than or equal to its children, so the **maximum element** is always at the root. In a Min-Heap, the minimum is at root. Heaps are complete binary trees stored as arrays. Used for priority queues and Heap Sort.

---

**Q13.** What is the time complexity of the Heapify operation?

- A) O(1)
- B) O(n)
- C) O(log n)
- D) O(n log n)

**Answer: C**
**Explanation:** Heapify (sifting an element up/down to its correct position in a heap) is O(log n) because the height of a heap with n nodes is log n. Building a heap from scratch (heapify-all) is O(n) using bottom-up heapify. Heap Sort uses O(n) build + n×O(log n) extract = O(n log n).

---

**Q14.** What is the height of an AVL tree with n nodes?

- A) O(n)
- B) O(log n)
- C) O(n log n)
- D) O(√n)

**Answer: B**
**Explanation:** AVL trees are self-balancing BSTs that maintain height O(log n). They guarantee the balance factor (|left height - right height| ≤ 1) at every node. This ensures O(log n) search, insert, delete operations. Regular BSTs can degrade to O(n) (linked list) in worst case.

---

**Q15.** In graph terminology, what is the degree of a vertex?

- A) The depth of the vertex in the graph
- B) Number of edges connected to the vertex
- C) The number of paths from that vertex to others
- D) The weight of edges at that vertex

**Answer: B**
**Explanation:** The degree of a vertex is the number of edges incident to it (connected to it). In a directed graph: in-degree (edges coming in) and out-degree (edges going out). Sum of all degrees = 2 × number of edges (Handshaking Lemma).

---

**Q16.** Which graph traversal algorithm uses a queue?

- A) DFS (Depth-First Search)
- B) BFS (Breadth-First Search)
- C) Both DFS and BFS
- D) Neither; they use stacks

**Answer: B**
**Explanation:** BFS (Breadth-First Search) uses a **Queue** (FIFO) to process nodes level by level, exploring all neighbors before going deeper. DFS (Depth-First Search) uses a **Stack** (or recursion) to go as deep as possible before backtracking. BFS finds shortest path in unweighted graphs.

---

**Q17.** Dijkstra's algorithm finds:

- A) Minimum spanning tree
- B) Shortest path from a single source to all vertices
- C) Maximum flow in a network
- D) All pairs shortest paths

**Answer: B**
**Explanation:** Dijkstra's algorithm finds shortest path from a single source vertex to all other vertices in a weighted graph with non-negative edge weights. Time complexity: O((V+E) log V) with priority queue. Does NOT work with negative weight edges (use Bellman-Ford for that).

---

**Q18.** Kruskal's algorithm builds:

- A) Shortest path tree
- B) Minimum Spanning Tree by adding edges in increasing order of weight
- C) Maximum spanning tree
- D) Balanced binary tree

**Answer: B**
**Explanation:** Kruskal's algorithm finds the Minimum Spanning Tree (MST): Sort all edges by weight (ascending), then greedily add edges that don't form a cycle, until (V-1) edges are added. Uses Union-Find (Disjoint Set) to detect cycles. Time: O(E log E).

---

**Q19.** What is the difference between Kruskal's and Prim's algorithms?

- A) Kruskal's finds MST; Prim's finds shortest path
- B) Kruskal's adds edges globally by weight; Prim's grows MST from a starting vertex
- C) Prim's works on undirected graphs; Kruskal's on directed
- D) There is no difference

**Answer: B**
**Explanation:** Both find MST. Kruskal's: edge-based — sort all edges, add cheapest non-cycle edges globally. Prim's: vertex-based — start from one vertex, always add the cheapest edge connecting the current MST to a new vertex. Prim's is better for dense graphs; Kruskal's for sparse graphs.

---

**Q20.** What is the space complexity of a recursive DFS on a graph with V vertices?

- A) O(1)
- B) O(V)
- C) O(V²)
- D) O(E)

**Answer: B**
**Explanation:** Recursive DFS uses the call stack proportional to the depth of recursion. In worst case (a path graph), depth = V, so space = O(V). This is also the space for the visited array. BFS uses O(V) space for its queue as well.

---

**Q21.** What is a Hash Collision?

- A) Two keys mapping to the same hash table index
- B) Hash table running out of memory
- C) A hash function that is non-deterministic
- D) Accessing an empty slot in a hash table

**Answer: A**
**Explanation:** A hash collision occurs when two different keys produce the same hash value (index). Since hash functions map a large key space to a smaller table, collisions are inevitable (Birthday Paradox). Resolution methods: Chaining (each slot holds a linked list), Open Addressing (probe for next empty slot: linear/quadratic/double hashing).

---

**Q22.** What is the load factor of a hash table?

- A) n / m (number of entries / number of slots)
- B) m / n (slots / entries)
- C) Number of collisions / total insertions
- D) The hash function's output range

**Answer: A**
**Explanation:** Load factor λ = n/m, where n = number of stored elements, m = number of slots/buckets. A load factor near 1 means the table is nearly full → more collisions. Rehashing is triggered when load factor exceeds a threshold (typically 0.7–0.75). Low load factor → less collision, more memory waste.

---

**Q23.** What is Big O notation used for?

- A) Measuring exact execution time of an algorithm
- B) Expressing the upper bound of an algorithm's growth rate (worst case)
- C) Counting the exact number of operations
- D) Measuring memory in bytes

**Answer: B**
**Explanation:** Big O notation describes the upper bound (worst-case) growth rate of an algorithm as input size n increases. O(1) = constant, O(log n) = logarithmic, O(n) = linear, O(n log n) = linearithmic, O(n²) = quadratic, O(2^n) = exponential. It ignores constants and lower-order terms.

---

**Q24.** Bubble Sort's best-case time complexity is:

- A) O(n²)
- B) O(n log n)
- C) O(n)
- D) O(log n)

**Answer: C**
**Explanation:** With the optimized version of Bubble Sort (using a flag to detect no swaps), the best case is O(n) when the array is already sorted (one pass, no swaps needed). Worst and average case: O(n²). Bubble Sort is generally inefficient for large inputs but simple to implement.

---

**Q25.** Which sorting algorithm divides the array into two halves, sorts them, and then merges?

- A) Quick Sort
- B) Merge Sort
- C) Heap Sort
- D) Insertion Sort

**Answer: B**
**Explanation:** Merge Sort uses Divide and Conquer: divide array into two halves, recursively sort each half, then merge the sorted halves. Time: O(n log n) in all cases. Space: O(n) extra. Preferred for sorting linked lists or when stable sort is needed.

---

**Q26.** In a queue, elements are added at:

- A) Front
- B) Rear (Back)
- C) Either end
- D) Middle

**Answer: B**
**Explanation:** Queue follows FIFO (First In, First Out). Enqueue (insert) at the Rear/Back. Dequeue (remove) from the Front. Think of a waiting line: new people join at the back, served from the front. Operations: enqueue, dequeue, front, rear, isEmpty.

---

**Q27.** What is a circular queue's main advantage over a linear queue?

- A) It can hold more elements
- B) It uses memory efficiently by reusing empty slots at the front
- C) It is faster for all operations
- D) It supports priority-based dequeue

**Answer: B**
**Explanation:** In a linear queue implemented with an array, even when front has moved forward (slots freed by dequeue), new elements can't use those slots — only rear position is used for insertion. A circular queue treats the array as circular (rear wraps around to front), reusing freed slots efficiently.

---

**Q28.** What is the time complexity of finding an element in a BST in the average case?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)

**Answer: B**
**Explanation:** In a balanced BST, search is O(log n) because at each node, we eliminate half the remaining subtree. Worst case is O(n) for a completely unbalanced BST (degenerated to a linked list, e.g., inserting sorted data). AVL trees and Red-Black trees maintain O(log n) height.

---

**Q29.** Which of the following uses a graph to represent the internet's web pages and hyperlinks?

- A) Tree
- B) Directed Graph
- C) Undirected Graph
- D) Binary Search Tree

**Answer: B**
**Explanation:** The World Wide Web is modeled as a **directed graph**: each web page is a vertex, each hyperlink is a directed edge (page A links to page B, but B may not link back to A). Google's PageRank algorithm analyzes this directed graph to rank web pages.

---

**Q30.** What does a topological sort of a directed acyclic graph (DAG) provide?

- A) Shortest path between vertices
- B) A linear ordering of vertices such that for every edge u→v, u appears before v
- C) A minimum spanning tree
- D) A depth-first ordering

**Answer: B**
**Explanation:** Topological sort gives a linear ordering of vertices in a DAG such that every directed edge goes from earlier to later in the ordering. Used for: task scheduling (with dependencies), build systems, course prerequisites. Only valid for DAGs (no cycles). Implemented via DFS or Kahn's algorithm (BFS-based).

---

**Q31.** The worst-case time complexity of Insertion Sort is:

- A) O(n)
- B) O(n log n)
- C) O(n²)
- D) O(log n)

**Answer: C**
**Explanation:** Insertion Sort: For each element, scan left to find insertion position. Worst case: reverse sorted array → O(n²). Best case: already sorted → O(n). Good for small arrays or nearly-sorted data. Adaptive and stable. Used in Timsort (hybrid sort used in Python/Java) for small subarrays.

---

**Q32.** What is a "complete binary tree"?

- A) All internal nodes have two children
- B) All levels are completely filled except possibly the last, which is filled from left
- C) All nodes have zero or two children
- D) Every path from root to leaf has the same length

**Answer: B**
**Explanation:** Complete binary tree: All levels fully filled except possibly the last level, which has nodes as far left as possible. Arrays can represent complete binary trees efficiently (no wasted space). Heaps are complete binary trees. "Full binary tree" = every node has 0 or 2 children. "Perfect binary tree" = all levels full.

---

**Q33.** Which of the following is NOT a property of a Binary Search Tree (BST)?

- A) All nodes in left subtree < root
- B) All nodes in right subtree > root
- C) The tree must be balanced
- D) Inorder traversal gives sorted sequence

**Answer: C**
**Explanation:** A BST does NOT have to be balanced. Unbalanced BSTs can degenerate to O(n) operations. Only self-balancing BSTs (AVL, Red-Black trees) maintain balance automatically. The defining properties of BST: left subtree < root < right subtree (for all nodes, recursively).

---

**Q34.** What is the time complexity of building a Max-Heap from an array of n elements?

- A) O(n log n)
- B) O(n²)
- C) O(n)
- D) O(log n)

**Answer: C**
**Explanation:** Building a heap using the bottom-up "heapify-down" approach (starting from last internal node, heapify each node down) takes O(n) time. This is counterintuitive — despite each heapify being O(log n), most nodes are at lower levels (smaller heights), making the total O(n). Heap sort uses O(n) build + O(n log n) extraction = O(n log n).

---

**Q35.** Radix Sort's time complexity is:

- A) O(n log n)
- B) O(n²)
- C) O(d × (n + k)) where d = digits, k = digit range
- D) O(n)

**Answer: C**
**Explanation:** Radix Sort: O(d × (n + k)) where d = number of digits/passes, n = number of elements, k = base (e.g., 10 for decimal, 256 for bytes). It is a non-comparison sort. For integers with bounded length, effective time is O(n). Better than O(n log n) comparison sorts for large sets with bounded keys.

---

**Q36.** What is the purpose of a sentinel node in a linked list?

- A) To mark the last node
- B) To serve as a dummy head/tail node to simplify boundary conditions
- C) To store the list's length
- D) To prevent memory overflow

**Answer: B**
**Explanation:** A sentinel (dummy) node is a node that doesn't store meaningful data but simplifies code by eliminating special cases for empty list, head, and tail operations. With a sentinel head, insertion/deletion code doesn't need to check if the list is empty. Reduces bugs.

---

**Q37.** In Hashing with chaining, average-case time complexity of search is:

- A) O(1)
- B) O(n)
- C) O(1 + λ) where λ is the load factor
- D) O(log n)

**Answer: C**
**Explanation:** With chaining, average search time = O(1 + λ) where λ = load factor (n/m). With uniform hashing, each chain has average length λ. For λ = O(1) (kept constant by resizing), average search is O(1). Worst case (all in one chain): O(n).

---

**Q38.** Which traversal visits nodes in the order: Left → Right → Root?

- A) Inorder
- B) Preorder
- C) Postorder
- D) Level-order

**Answer: C**
**Explanation:** Tree traversals: Inorder = Left, Root, Right. Preorder = Root, Left, Right. **Postorder = Left, Right, Root.** Level-order = BFS (level by level). Postorder is used to delete a tree (delete children before parent) and evaluate expression trees.

---

**Q39.** An adjacency matrix representation of a graph with V vertices uses:

- A) O(V) space
- B) O(V + E) space
- C) O(V²) space
- D) O(E²) space

**Answer: C**
**Explanation:** Adjacency matrix uses a V × V matrix = O(V²) space regardless of edges. Edge check is O(1). Adjacency list uses O(V + E) space — better for sparse graphs (fewer edges). Adjacency matrix is better for dense graphs (many edges) and when edge queries are frequent.

---

**Q40.** What is the time complexity of Selection Sort?

- A) O(n)
- B) O(n log n)
- C) O(n²)
- D) O(log n)

**Answer: C**
**Explanation:** Selection Sort: Find the minimum (or maximum) in the unsorted portion and swap it to the sorted portion, n-1 times. Always O(n²) regardless of input order (no early termination). Not stable (swapping may change relative order of equal elements). Makes fewer swaps than Bubble Sort.

---

**Q41.** What is a spanning tree of a graph?

- A) A tree containing all vertices with maximum edges
- B) A subgraph that is a tree (connected, no cycles) containing all vertices of the original graph
- C) Any tree derived from a graph
- D) A tree containing only leaf nodes of the graph

**Answer: B**
**Explanation:** A spanning tree of a connected graph G with V vertices is a subgraph that: includes all V vertices, has exactly V-1 edges, is connected, and contains no cycles. A graph can have multiple spanning trees. MST (Minimum Spanning Tree) has minimum total edge weight.

---

**Q42.** In a stack, what does the "overflow" condition occur?

- A) Stack is empty and pop is attempted
- B) Stack is full and push is attempted
- C) Stack has only one element
- D) Multiple pops are done sequentially

**Answer: B**
**Explanation:** Stack overflow occurs when you try to push an element onto a full stack (in array implementation, when top = max size). Stack underflow occurs when you pop from an empty stack. In recursion, stack overflow is caused by infinite/excessive recursion (system call stack exhausted).

---

**Q43.** Which algorithm is used to find strongly connected components in a directed graph?

- A) Dijkstra's algorithm
- B) Kruskal's algorithm
- C) Kosaraju's or Tarjan's algorithm
- D) Prim's algorithm

**Answer: C**
**Explanation:** Strongly Connected Components (SCCs) in a directed graph are maximal sets of vertices where each vertex is reachable from every other. Algorithms: Kosaraju's (two-pass DFS, O(V+E)) and Tarjan's (single-pass DFS with stack, O(V+E)).

---

**Q44.** What is the infix expression equivalent of postfix expression AB+C*?

- A) A + B * C
- B) (A + B) * C
- C) A * (B + C)
- D) A + (B * C)

**Answer: B**
**Explanation:** Convert postfix AB+C* to infix: A, B, see + → (A+B), see C, see * → (A+B)*C. Result: **(A + B) * C**. In postfix, operators come after their operands; in infix, between. Postfix is used in stack-based calculators (no parentheses needed).

---

**Q45.** What is the worst-case time complexity of Quick Sort?

- A) O(n log n)
- B) O(n²)
- C) O(n)
- D) O(log n)

**Answer: B**
**Explanation:** Quick Sort worst case is O(n²), occurring when the pivot is always the smallest or largest element (already sorted or reverse sorted array with first/last element as pivot). Solution: Random pivot or Median-of-Three pivot selection makes worst case extremely unlikely in practice.

---

**Q46.** The "two-pointer" technique in algorithms is most useful for:

- A) Traversing binary trees
- B) Graph traversal
- C) Problems on sorted arrays (finding pairs, subarrays)
- D) Heap operations

**Answer: C**
**Explanation:** The two-pointer technique uses two index variables (usually start and end) that traverse an array from different ends or at different speeds. Useful for: finding pairs with target sum in sorted array, removing duplicates, container with most water. O(n) time instead of O(n²) brute force.

---

**Q47.** A deque (double-ended queue) allows:

- A) Insert at front only, delete at rear only
- B) Insert and delete at both front and rear
- C) Insert at rear only, delete at front only
- D) Random access by index

**Answer: B**
**Explanation:** Deque (Double-Ended Queue) supports insert and delete operations at both front and rear. It generalizes both stack (use only front OR rear) and queue (insert at one end, delete from other). Applications: Sliding window maximum problem, palindrome checking, browser history.

---

**Q48.** What is the time complexity of finding the minimum value in a Min-Heap?

- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n log n)

**Answer: C**
**Explanation:** In a Min-Heap, the minimum element is always at the root (index 0 in array). Accessing the root is O(1). Extracting the minimum (and re-heapifying) is O(log n). This makes heaps ideal for priority queues where frequent access to the minimum (or maximum) is needed.

---

**Q49.** Which of the following is an application of a stack?

- A) Print queue management
- B) CPU scheduling
- C) Function call management (call stack)
- D) BFS graph traversal

**Answer: C**
**Explanation:** Stack applications: Function call stack (stores return addresses and local variables), expression evaluation (postfix), backtracking (maze solving), undo operations in editors, browser back button. Queue applications: Print queue, BFS, process scheduling, keyboard buffer.

---

**Q50.** What property does a Red-Black tree maintain?

- A) Every node is red
- B) The tree is always perfectly balanced
- C) Balanced height with colored nodes (O(log n) operations guaranteed)
- D) Parent is always greater than children

**Answer: C**
**Explanation:** Red-Black tree is a self-balancing BST with color properties: 1) Every node is red or black, 2) Root is black, 3) No two consecutive red nodes, 4) All paths from root to leaves have same number of black nodes. These ensure height ≤ 2 log(n+1) = O(log n). Used in Java's TreeMap, C++ std::map.

---

**Q51.** Counting Sort is suitable when:

- A) Elements can be any value
- B) Elements are integers within a known, small range
- C) The array is nearly sorted
- D) Elements are floating-point numbers

**Answer: B**
**Explanation:** Counting Sort is a non-comparison sort that works by counting occurrences of each element. Time complexity: O(n + k) where k = range of input values. Best when k = O(n) (range is not much larger than count). NOT suitable for large ranges or floating-point numbers. Stable when implemented correctly.

---

**Q52.** What is the principle behind Dynamic Programming (DP)?

- A) Divide problem into independent subproblems
- B) Try all possible solutions and pick the best
- C) Store solutions to overlapping subproblems to avoid recomputation
- D) Use randomization to find optimal solutions

**Answer: C**
**Explanation:** Dynamic Programming solves problems by breaking them into overlapping subproblems, solving each once, and storing the result (memoization or tabulation). Two key properties: 1) Optimal substructure (optimal solution contains optimal solutions to subproblems), 2) Overlapping subproblems. Examples: Fibonacci, Knapsack, LCS, Matrix Chain Multiplication.

---

**Q53.** Which data structure efficiently supports prefix queries (e.g., autocomplete)?

- A) Hash Table
- B) Trie (Prefix Tree)
- C) Binary Search Tree
- D) Stack

**Answer: B**
**Explanation:** A Trie (prefix tree) stores strings where each node represents a character. All strings with a common prefix share the same path from root. Used for autocomplete (all words with given prefix), spell checking, IP routing. Search time: O(L) where L = length of string (independent of number of strings).

---

**Q54.** What is the worst-case time complexity of linear search?

- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n²)

**Answer: C**
**Explanation:** Linear (sequential) search checks each element one by one. Worst case: element not in array or at last position → O(n) comparisons. Best case: O(1) (first element). Does NOT require sorted array. Binary search requires sorted array but is O(log n) worst case.

---

**Q55.** In which scenario is a priority queue most appropriate?

- A) Reversing a string
- B) Level-order tree traversal
- C) Dijkstra's shortest path algorithm
- D) Checking balanced parentheses

**Answer: C**
**Explanation:** A priority queue efficiently returns the element with the highest (or lowest) priority. Dijkstra's algorithm uses a min-priority queue to always process the vertex with minimum current distance. Other uses: CPU scheduling (priority scheduling), Huffman coding (min-heap), Prim's MST algorithm.

---

**Q56.** What is the height of a balanced binary tree with n nodes?

- A) O(n)
- B) O(log n)
- C) O(n²)
- D) O(√n)

**Answer: B**
**Explanation:** A balanced binary tree with n nodes has height ⌊log₂(n)⌋ = O(log n). This ensures all operations (search, insert, delete) on BSTs like AVL trees and Red-Black trees run in O(log n). An unbalanced BST can have height O(n) (degenerate case).

---

**Q57.** Floyd-Warshall algorithm finds:

- A) Single source shortest path
- B) Minimum spanning tree
- C) All-pairs shortest paths
- D) Topological ordering

**Answer: C**
**Explanation:** Floyd-Warshall finds shortest paths between ALL pairs of vertices in O(V³) time. It uses dynamic programming and works with negative edge weights (but not negative cycles). Compare: Dijkstra = single source, O((V+E) log V); Bellman-Ford = single source, handles negatives, O(VE).

---

**Q58.** What type of data structure is used to implement BFS?

- A) Stack
- B) Queue
- C) Priority Queue
- D) Deque

**Answer: B**
**Explanation:** BFS uses a Queue: 1) Enqueue start vertex, mark visited. 2) Dequeue vertex, process it. 3) Enqueue all unvisited neighbors. 4) Repeat until queue empty. BFS explores layer by layer. DFS uses a stack (or recursion). Dijkstra uses a priority queue.

---

**Q59.** What is the Bellman-Ford algorithm used for?

- A) Finding MST
- B) Finding single-source shortest path, including graphs with negative edge weights
- C) Finding all-pairs shortest paths faster than Floyd-Warshall
- D) Topological sorting of DAG

**Answer: B**
**Explanation:** Bellman-Ford algorithm finds shortest paths from a single source, even with negative edge weights. It runs in O(VE) time. It can also detect negative weight cycles (if a vertex's distance decreases after V-1 relaxations, a negative cycle exists). Dijkstra's fails with negative edges.

---

**Q60.** What is "amortized analysis" in algorithm analysis?

- A) Worst-case analysis per operation
- B) Average-case analysis over a sequence of operations, distributing costly operations across many
- C) Space complexity analysis
- D) Analysis only of sorting algorithms

**Answer: B**
**Explanation:** Amortized analysis determines average cost per operation over a sequence of operations, even if individual operations vary greatly in cost. Example: Dynamic array (ArrayList) doubling — most appends are O(1), but occasional resize is O(n). Amortized cost per append = O(1). Used for: dynamic arrays, hash table resizing, splay trees.

---
*End of MCQ Set — Data Structures & Algorithms | 60 Questions*
