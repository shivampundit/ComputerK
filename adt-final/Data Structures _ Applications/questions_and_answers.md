# Data Structures & Applications — Questions & Answers

> **Total questions**: 21

---


## Array-based Trees

### Q1. 9 (Booklet 4). The maximum and minimum size of an array needed to store a binary tree with 15 nodes are

[CORRECT] **(A)** maximum : 32767, minimum : 15
         **(B)** maximum : 16384, minimum : 16
         **(C)** maximum : 32767, minimum : 32
         **(D)** maximum : 16384, minimum : 15

**>> Correct Answer**: **(A) maximum : 32767, minimum : 15**

**Explanation**: Array-based tree: node at index i has children at 2i and 2i+1. Minimum: a perfect/complete tree with 15 nodes needs array of size 15 (indices 1-15). Maximum: a right-skewed tree has rightmost leaf at depth 14, position 2^14 = 16384 → but for 15 nodes in a right chain, last node is at position 2^15-1 = 32767. Min=15, Max=32767.

---


## BST Balance

### Q2. Statements: Height balanced always BST, Complete BST may not be height balanced, Height balanced always complete BST?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1 and 3
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## BST Operations

### Q3. 7 (Booklet 4). The running time of TREE-SUCCESSOR procedure to find the successor of a node in a Binary Search Tree of height h and Number of nodes n is defined as

         **(A)** O(h)
         **(B)** O(h + n)
         **(C)** O(n?)
         **(D)** O(nh)

**>> Correct Answer**: *(Refer official answer key)*

---


## Balanced Search Trees

### Q4. 10 (Booklet 4). Consider the following statements regarding Binary Search Tree : <br> 1. A height balanced tree is always a Binary Search Tree <br> 2. A complete Binary Search Tree may not be height balanced <br> 3. A height balanced tree is always a complete binary search tree <br> Which of the above statements is/are correct ?

         **(A)** 1 only
[CORRECT] **(B)** 2 only
         **(C)** 1 and 3
         **(D)** 2 and 3

**>> Correct Answer**: **(B) 2 only**

**Explanation**: Statement 1: Height-balanced ≠ BST (balanced refers to heights, not key ordering). FALSE. Statement 2: A complete BST may NOT be height-balanced — e.g., if last level has only leftmost node, left subtree height > right subtree height by more than 1 in some configurations. TRUE (depending on definition). Statement 3: Height-balanced tree is NOT always complete. FALSE. Answer: 2 only.

---


## Binary Search Tree

### Q5. 10. Consider the following statements regarding Binary Search Tree : 1. A height balanced tree is always a Binary Search Tree. 2. A complete Binary Search Tree may not be height balanced. 3. A height balanced tree is always a complete binary search tree. Which of the above statements is/are correct ?

         **(A)** 1 only
[CORRECT] **(B)** 2 only
         **(C)** 1 and 3
         **(D)** 2 and 3

**>> Correct Answer**: **(B) 2 only**

**Explanation**: Statement 1: Height-balanced ≠ BST (balanced refers to heights, not key ordering). FALSE. Statement 2: A complete BST may NOT be height-balanced — e.g., if last level has only leftmost node, left subtree height > right subtree height by more than 1 in some configurations. TRUE (depending on definition). Statement 3: Height-balanced tree is NOT always complete. FALSE. Answer: 2 only.

---


## Binary Search Trees (Successor)

### Q6. Running time of TREE-SUCCESSOR for node in BST of height h and n nodes?

         **(A)** O(h)
         **(B)** O(h + n)
         **(C)** O(n^h)
         **(D)** O(nh)

**>> Correct Answer**: *(Refer official answer key)*

---


## Binary Tree Array Storage

### Q7. Max and min size of array needed to store binary tree with 15 nodes?

         **(A)** max: 32767, min: 15
         **(B)** max: 16384, min: 16
         **(C)** max: 32767, min: 32
         **(D)** max: 16384, min: 15

**>> Correct Answer**: *(Refer official answer key)*

---


## Binary Tree Properties

### Q8. 8 (Booklet 4). Consider the following TREE: <br> 1 -> (2, 3); 2 -> (4, 5); 3 -> (6, 7); 4 -> (8, 9); 5 -> (10, 11); 6 -> (12, 13); 7 -> (14, 15) <br> 1. The Tree is a Binary Tree with height 4 <br> 2. The Tree is a Complete Binary Tree <br> 3. The maximum number of nodes possible (without altering its height) in this tree are 31. <br> Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---

### Q9. 4-level balanced tree with 15 nodes statements: Binary Tree height 4, Complete Binary Tree, Max nodes 31?

         **(A)** 1 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Binary Tree Structure

### Q10. 108. Consider the following TREE : <br> [Node 1 connects to 2 and 3; Node 2 connects to 4 and 5; Node 3 connects to 6 and 7; Nodes 4-7 connect respectively to leaf pairs: 4(8,9), 5(10,11), 6(12,13), 7(14,15)] <br> 1. The Tree is a Binary Tree with height 4 <br> 2. The Tree is a Complete Binary Tree <br> 3. The maximum number of nodes possible (without altering its height) in this tree are 31. <br> Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Expressions (Postfix)

### Q11. Postfix for: (((((A + B) * C) + D) + (E * F)) - G)

         **(A)** AB + C * D + E * F - G +
         **(B)** AB + C * D + EF * + G -
         **(C)** AB + C * D + EFG * + -
         **(D)** EF * AB + C * D + + G -

**>> Correct Answer**: *(Refer official answer key)*

---


## Hash Table Load

### Q12. 106. The load factor ? for a given hash table T with 5 slots that stores 20 elements is

         **(A)** 0.25
         **(B)** 2
[CORRECT] **(C)** 4
         **(D)** 5

**>> Correct Answer**: **(C) 4**

**Explanation**: Load factor α = (number of elements)/(number of slots) = 20/5 = 4. A load factor > 1 indicates more elements than slots, meaning chaining (multiple elements per slot) is being used. Load factor affects average search time in hash tables.

---


## Hash Table Load Factor

### Q13. 6 (Booklet 4). The load factor (\alpha) for a given hash table T with 5 slots that stores 20 elements is

         **(A)** 0.25
         **(B)** 2
[CORRECT] **(C)** 4
         **(D)** 5

**>> Correct Answer**: **(C) 4**

**Explanation**: Load factor α = (number of elements)/(number of slots) = 20/5 = 4. A load factor > 1 indicates more elements than slots, meaning chaining (multiple elements per slot) is being used. Load factor affects average search time in hash tables.

---


## Hashing (Load Factor)

### Q14. Load factor ? for hash table T with 5 slots and 20 elements?

         **(A)** 0.25
         **(B)** 2
         **(C)** 4
         **(D)** 5

**>> Correct Answer**: *(Refer official answer key)*

---


## Huffman Coding

### Q15. 36 (GAT-DCIO). Which one of the following data structures is used to implement Huffman algorithm ?

         **(A)** De-queue
         **(B)** Queue
[CORRECT] **(C)** Priority queue
         **(D)** Circular queue

**>> Correct Answer**: **(C) Priority queue**

**Explanation**: Huffman coding requires always extracting the two nodes with the lowest frequency. A min-heap based priority queue performs this in O(log n), making the overall algorithm O(n log n). A regular queue doesn't maintain frequency order; dequeue and circular queue are not suitable.

---


## Memory Management (JVM)

### Q16. Data structure used to store code during execution on JVM by the OS in java?

         **(A)** Stack
         **(B)** Queue
         **(C)** Linked list
         **(D)** Tree

**>> Correct Answer**: *(Refer official answer key)*

---


## Postfix Expression

### Q17. 102. The Postfix expression for the following Infix expression is <br> (((((A + B) * C) + D) + (E * F)) - G)

         **(A)** AB + C * D + E * F - G +
[CORRECT] **(B)** AB + C * D + EF * + G -
         **(C)** AB + C * D + EFG * + -
         **(D)** EF * AB + C * D ++ G -

**>> Correct Answer**: **(B) AB + C * D + EF * + G -**

**Explanation**: Applying operator precedence and stack-based conversion: A+B → AB+; ×C → AB+C*; +D → AB+C*D+; E×F → AB+C*D+EF*; combined → AB+C*D+EF*+; -G → AB+C*D+EF*+G-. Answer: AB+C*D+EF*+G-

---


## Sparse Matrix

### Q18. 34 (GAT-DCIO). Which one of the following statements is not correct regarding sparse matrix ?

         **(A)** Sparse matrix is a matrix that has large number of elements with a zero value
[CORRECT] **(B)** In the sparse matrix, all the elements above the main diagonal have a zero value
         **(C)** In the sparse matrix, elements with a non-zero value can appear only on the diagonal or immediately above or below the diagonal
         **(D)** In the sparse matrix, arrays can be stored in either row major order or column major order

**>> Correct Answer**: **(B) In the sparse matrix, all the elements above the main diagonal have a zero value**

**Explanation**: A sparse matrix is simply one with mostly zero values — zeros can be ANYWHERE, not just above the diagonal. Option B incorrectly describes an upper triangular matrix (all zeros ABOVE diagonal) or lower triangular, which is a specific type, not the general definition of sparse. Sparse matrices store only non-zero elements to save memory.

---


## Stack Applications

### Q19. 2 (Booklet 4). The Postfix expression for the following Infix expression is (((((A + B) * C) + D) + (E * F)) - G)

         **(A)** AB + C * D + E * F - G +
[CORRECT] **(B)** AB + C * D + EF * + G -
         **(C)** AB + C * D + EFG * + -
         **(D)** EF * AB + C * D ++ G -

**>> Correct Answer**: **(B) AB + C * D + EF * + G -**

**Explanation**: Applying operator precedence and stack-based conversion: A+B → AB+; ×C → AB+C*; +D → AB+C*D+; E×F → AB+C*D+EF*; combined → AB+C*D+EF*+; -G → AB+C*D+EF*+G-. Answer: AB+C*D+EF*+G-

---


## Task Maintenance Structures

### Q20. Which one of the following data structures is widely used in operating systems for task maintenance?

         **(A)** Stack
[CORRECT] **(B)** Queue
         **(C)** Circular linked list
         **(D)** Tree

**>> Correct Answer**: **(B) Queue**

**Explanation**: Operating systems use queues (ready queue, I/O wait queue) to maintain tasks awaiting CPU time or I/O. FCFS, SJF, and priority scheduling are all queue-based. Queues follow FIFO order matching the 'waiting to run' semantics of OS process scheduling.

---


## Trees

### Q21. 8. Consider the following TREE structure: A complete full binary tree where Root(1) has children (2,3); Node(2) has children (4,5); Node(3) has children (6,7); Node(4) has children (8,9); Node(5) has children (10,11); Node(6) has children (12,13); Node(7) has children (14,15). <br>1. The Tree is a Binary Tree with height 4.<br>2. The Tree is a Complete Binary Tree.<br>3. The maximum number of nodes possible (without altering its height) in this tree are 31.<br>Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---
