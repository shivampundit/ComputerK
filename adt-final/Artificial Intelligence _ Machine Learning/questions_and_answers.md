# Artificial Intelligence & Machine Learning — Questions & Answers

> **Total questions**: 5

---


## AI Agents

### Q1. 21 (GAT-DCIO). Which one of the following models keeps track of the current state of the world, using an internal model, it then chooses an action in the same way as the reflex agent ?

         **(A)** Simple reflex agent
         **(B)** Goal-based reflex agent
         **(C)** Utility-based reflex agent
[CORRECT] **(D)** Model-based reflex agent

**>> Correct Answer**: **(D) Model-based reflex agent**

**Explanation**: The Model-based reflex agent maintains an internal model of the world to handle partially observable environments. Simple reflex agents only use current percepts; goal-based and utility-based agents plan ahead to achieve goals/maximize utility.

---


## Decision Theory

### Q2. 19 (GAT-DCIO). Which one of the following methods is the combination of probability theory with utility theory that provides a formal and complete framework for decisions made under uncertainty ?

[CORRECT] **(A)** Decision theory
         **(B)** Cognitive theory
         **(C)** Psychology theory
         **(D)** Knowledge-based systems

**>> Correct Answer**: **(A) Decision theory**

**Explanation**: Decision theory combines probability theory (to handle uncertainty) with utility theory (to express preferences/outcomes) into one formal framework for rational decision-making under uncertainty. Cognitive theory deals with mental processes, psychology theory is too broad, and knowledge-based systems are reasoning systems.

---


## Search Algorithms

### Q3. 22 (GAT-DCIO). Which one of the following actions occurs in iterative deepening depth-first search if a goal is not found at the current depth limit ?

         **(A)** Stops and returns failure
         **(B)** Switches to breadth-first search
[CORRECT] **(C)** Increases the depth limit by 1
         **(D)** Reverses the search direction

**>> Correct Answer**: **(C) Increases the depth limit by 1**

**Explanation**: IDDFS (Iterative Deepening DFS) increases the depth limit by 1 and restarts the depth-first search. This combines the memory efficiency of DFS with the completeness of BFS. It does NOT switch to BFS or stop on failure at a particular depth.

---


## Search Complexity (Bidirectional)

### Q4. Which one of the following represents the time complexity of bidirectional search?

[CORRECT] **(A)** O(b^(d/2))
         **(B)** O(b^d)
         **(C)** O(bd)
         **(D)** O(b^2)

**>> Correct Answer**: **(A) O(b^(d/2))**

**Explanation**: Bidirectional search runs two simultaneous searches — one forward from start, one backward from goal — meeting in the middle. Each search explores only half the tree depth (d/2), giving O(b^(d/2)) which is far better than O(b^d) for standard BFS.

---


## Task Environments

### Q5. 20 (GAT-DCIO). Which one of the following statements is related to deterministic task environment in artificial intelligence ?

[CORRECT] **(A)** If the next state of the environment is completely determined by the current state and the action executed by the agent
         **(B)** Actions are characterized by their possible outcomes, but no probabilities are attached to them
         **(C)** The agent's experience is divided into atomic episodes. In each episode the agent receives a percept and then performs a single action
         **(D)** Deterministic environment descriptions are usually associated with performance measures that require the agent to succeed for all possible outcomes of its actions

**>> Correct Answer**: **(A) If the next state of the environment is completely determined by the current state and the action executed by the agent**

**Explanation**: A deterministic environment is one where the next state is completely determined by the current state and the agent's action — no randomness involved. Stochastic environments have probabilistic outcomes, and episodic environments relate to episode structure, not determinism.

---
