# Design & Analysis of Algorithm — Questions & Answers

> **Total questions**: 19

---


## Algorithm Comparison

### Q1. 103. What is the minimum value of n such that an algorithm whose running time is 200n^2 runs faster than an algorithm whose running time is 2^n on the very same machine ?

         **(A)** 16
         **(B)** 04
         **(C)** 13
         **(D)** 07

**>> Correct Answer**: *(Refer official answer key)*

---

### Q2. Min value n where algorithm 200n^2 runs faster than 2^n?

         **(A)** 16
         **(B)** 4
         **(C)** 13
         **(D)** 7

**>> Correct Answer**: *(Refer official answer key)*

---


## Asymptotic Notations

### Q3. 33 (GAT-DCIO). Which one of the following notations provides a strict upper bound for f(n) ?

         **(A)** Omega notation
         **(B)** Big O notation
[CORRECT] **(C)** Small o notation
         **(D)** Theta notation

**>> Correct Answer**: **(C) Small o notation**

**Explanation**: Small-o notation f(n) = o(g(n)) means f grows STRICTLY slower than g — the ratio f(n)/g(n) → 0 as n→∞. Big-O includes equality (f=O(f)). Omega (Ω) is lower bound. Theta (Θ) is tight bound. Small-o is the strict/loose upper bound with no equality.

---


## C++ Code Efficiency

### Q4. 101. Consider the following C++ code : <br>   for (i = 0 ; i < n ; i++) <br>     for (j = 1 ; j < n ; j *= 2) <br>       printf("hello world"); <br> The efficiency of the above loop in terms of number of iterations can be defined as

         **(A)** n^2
         **(B)** log(n)
         **(C)** nlog(n)
         **(D)** n/2

**>> Correct Answer**: *(Refer official answer key)*

---


## Counting Sort

### Q5. 5 (Booklet 4). Consider the following statements regarding counting sort : <br> 1. Counting sort runs in (\Theta)(n) time to sort n integers between 0 to k, when k = O(n²) <br> 2. Counting sort is often used as a subroutine in radix sort <br> 3. Counting sort is unstable <br> Which of the above statements is/are NOT correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 1 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Counting Sort Logic

### Q6. 105. Consider the following statements regarding counting sort : <br> 1. Counting sort runs in ?(n) time to sort n integers between 0 to k, when k = O(n^2) <br> 2. Counting sort is often used as a subroutine in radix sort <br> 3. Counting sort is unstable <br> Which of the above statements is/are NOT correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 1 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Efficiency

### Q7. 1. Consider the following C++ code :<br>for (i = 0; i < n; i++)<br>for (j = 0; j < n; j* = 2)<br>printf("hello world");<br>The efficiency of the above loop in terms of number of iterations can be defined as

         **(A)** n^2
         **(B)** log(n)
         **(C)** nlog(n)
         **(D)** n/2

**>> Correct Answer**: *(Refer official answer key)*

---


## Growth of Functions

### Q8. 3 (Booklet 4). What is the minimum value of n such that an algorithm whose running time is 200n² runs faster than an algorithm whose running time is 2? on the very same machine ?

         **(A)** 16
         **(B)** 4
         **(C)** 13
         **(D)** 7

**>> Correct Answer**: *(Refer official answer key)*

---


## Huffman Algorithm

### Q9. 36. Which one of the following data structures is used to implement Huffman algorithm ?

         **(A)** De-queue
         **(B)** Queue
[CORRECT] **(C)** Priority queue
         **(D)** Circular queue

**>> Correct Answer**: **(C) Priority queue**

**Explanation**: Huffman coding requires always extracting the two nodes with the lowest frequency. A min-heap based priority queue performs this in O(log n), making the overall algorithm O(n log n). A regular queue doesn't maintain frequency order; dequeue and circular queue are not suitable.

---


## Iterative Deepening

### Q10. 22. Which one of the following actions occurs in iterative deepening depth-first search if a goal is not found at the current depth limit ?

         **(A)** Stops and returns failure
         **(B)** Switches to breadth-first search
[CORRECT] **(C)** Increases the depth limit by 1
         **(D)** Reverses the search direction

**>> Correct Answer**: **(C) Increases the depth limit by 1**

**Explanation**: IDDFS (Iterative Deepening DFS) increases the depth limit by 1 and restarts the depth-first search. This combines the memory efficiency of DFS with the completeness of BFS. It does NOT switch to BFS or stop on failure at a particular depth.

---


## Loop Efficiency

### Q11. 1 (Booklet 4). Consider the following C++ code : <br> cpp <br> for (i = 0; i < n; i++) <br> for (j = 0; j < n; j *= 2) <br> printf("hello world"); <br> <br> The efficiency of the above loop in terms of number of iterations can be defined as

         **(A)** n²
         **(B)** log(n)
         **(C)** nlog(n)
         **(D)** n/2

**>> Correct Answer**: *(Refer official answer key)*

---


## Loop Efficiency (Complexity)

### Q12. Consider the following C++ code:<br>for (i = 0; i < n; i++)<br> for (j = 0; j < n; j *= 2)<br> printf("hello world");

         **(A)** n^2
         **(B)** log(n)
         **(C)** nlog(n)
         **(D)** n/2

**>> Correct Answer**: *(Refer official answer key)*

---


## Quicksort

### Q13. 4. Consider the following statements regarding quicksort : 1. Time complexity of Quicksort is Theta(logn), when all elements in the list are same. 2. Average case running time of Randomized Quicksort is nlogn. 3. In Quicksort, running time of PARTITION on the subarray A[p, r] is Theta(n^2). Which of the above statements is/are correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 3
         **(D)** 1 and 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Quicksort Analysis

### Q14. 4 (Booklet 4). Consider the following statements regarding quicksort : <br> 1. Time complexity of Quicksort is (\Theta)(logn), when all elements in the list are same <br> 2. Average case running time of Randomized Quicksort is nlogn <br> 3. In Quicksort, running time of PARTITION on the subarray A[p, r] is (\Theta)(n²) <br> Which of the above statements is/are correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 3
         **(D)** 1 and 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Quicksort Properties

### Q15. 104. Consider the following statements regarding quicksort : <br> 1. Time complexity of Quicksort is ?(logn), when all elements in the list are same <br> 2. Average case running time of Randomized Quicksort is nlogn <br> 3. In Quicksort, running time of PARTITION on the subarray A[p, r] is ?(n^2) <br> Which of the above statements is/are correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 3
         **(D)** 1 and 2

**>> Correct Answer**: *(Refer official answer key)*

---


## Search Complexity

### Q16. 23 (GAT-DCIO). Which one of the following represents the time complexity of bidirectional search ?

[CORRECT] **(A)** O(b^(d/2))
         **(B)** O(b^d)
         **(C)** O(cb^d)
         **(D)** O(b^2)

**>> Correct Answer**: **(A) O(b^(d/2))**

**Explanation**: Bidirectional search runs two simultaneous searches — one forward from start, one backward from goal — meeting in the middle. Each search explores only half the tree depth (d/2), giving O(b^(d/2)) which is far better than O(b^d) for standard BFS.

---


## Sorting

### Q17. 5. Consider the following statements regarding counting sort : 1. Counting sort runs in Theta(n) time to sort n integers between 0 to k, when k = O(n^2). 2. Counting sort is often used as a subroutine in radix sort. 3. Counting sort is unstable. Which of the above statements is/are NOT correct ?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 1 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Sorting (Counting Sort)

### Q18. Counting sort statements regarding integers 0 to k, radix sort subroutine, and stability?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 2
         **(D)** 1 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## Sorting (Quicksort)

### Q19. Quicksort statements regarding ?(logn) vs nlogn complexity and PARTITION running time?

         **(A)** 2 only
         **(B)** 3 only
         **(C)** 1 and 3
         **(D)** 1 and 2

**>> Correct Answer**: *(Refer official answer key)*

---
