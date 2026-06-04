# Artificial Intelligence & Machine Learning — Practice Questions

> 30 questions covering all key concepts likely to appear in UPSC CS exams.

---

## Section A: Agents & Environments

**Q1.** Which type of agent uses condition-action rules and reacts only to the current percept without maintaining any internal state?

(A) Model-based reflex agent
(B) Utility-based agent
(C) Simple reflex agent
(D) Goal-based agent

**>> Correct Answer: (C) Simple reflex agent**
**Explanation:** Simple reflex agents map the current percept directly to an action via condition-action (if-then) rules. They have no memory of past percepts and cannot handle partially observable environments.

---

**Q2.** An agent that selects actions based on a happiness/preference measure over states rather than specific goals is called:

(A) Goal-based agent
(B) Utility-based agent
(C) Learning agent
(D) Model-based agent

**>> Correct Answer: (B) Utility-based agent**
**Explanation:** Utility-based agents assign a numeric utility value to each state and choose actions that maximise expected utility. This handles conflicting goals and uncertainty — e.g., "reach the destination quickly AND safely."

---

**Q3.** Which one of the following task environment properties means the agent's sensors give full access to the complete state of the environment at each point in time?

(A) Deterministic
(B) Episodic
(C) Fully observable
(D) Static

**>> Correct Answer: (C) Fully observable**
**Explanation:** In a fully observable environment, the agent's sensors detect all aspects relevant to the choice of action. Chess is fully observable; Poker (hidden cards) is partially observable.

---

**Q4.** A robotic vacuum cleaner that can only detect "clean" or "dirty" at its current location is an example of which type of environment?

(A) Fully observable
(B) Partially observable
(C) Deterministic
(D) Episodic

**>> Correct Answer: (B) Partially observable**
**Explanation:** The vacuum cannot sense dirt in other rooms — it only perceives its current location. This is partial observability. The agent must maintain an internal belief state to handle this.

---

**Q5.** In a multi-agent environment, if one agent's gain directly equals another agent's loss, it is called:

(A) Cooperative environment
(B) Competitive environment
(C) Zero-sum game
(D) Both (B) and (C)

**>> Correct Answer: (D) Both (B) and (C)**
**Explanation:** A zero-sum game is inherently competitive — one agent's gain equals the other's loss (e.g., chess). It is a specific type of competitive multi-agent environment.

---

## Section B: Search Algorithms

**Q6.** Breadth-First Search is guaranteed to find the optimal solution when:

(A) The heuristic is admissible
(B) All step costs are equal (unit cost)
(C) The search space is finite
(D) The branching factor is less than 2

**>> Correct Answer: (B) All step costs are equal (unit cost)**
**Explanation:** BFS always finds the shallowest goal first. When all step costs are equal, the shallowest = cheapest path. For non-uniform costs, Uniform Cost Search (Dijkstra) is needed for optimality.

---

**Q7.** Which search algorithm uses the least memory among BFS, DFS, IDDFS, and A*?

(A) BFS
(B) DFS
(C) IDDFS
(D) A*

**>> Correct Answer: (B) DFS**
**Explanation:** DFS uses O(bm) space (b=branching factor, m=max depth), storing only the current path. BFS stores entire frontier O(b^d), IDDFS is O(bd), A* stores all generated nodes.

---

**Q8.** A heuristic h(n) is said to be admissible if:

(A) It never overestimates the cost to reach the goal
(B) It never underestimates the cost to reach the goal
(C) h(n) = 0 for all nodes
(D) It equals the actual cost to reach the goal

**>> Correct Answer: (A) It never overestimates the cost to reach the goal**
**Explanation:** An admissible heuristic is always optimistic — h(n) ≤ actual cost h*(n). This ensures A* never prunes the optimal path. Manhattan distance for grid navigation is a classic admissible heuristic.

---

**Q9.** In A* search, the evaluation function f(n) is defined as:

(A) f(n) = h(n)
(B) f(n) = g(n)
(C) f(n) = g(n) + h(n)
(D) f(n) = g(n) × h(n)

**>> Correct Answer: (C) f(n) = g(n) + h(n)**
**Explanation:** g(n) = cost from start to node n (known). h(n) = estimated cost from n to goal (heuristic). f(n) = total estimated cost of path through n. A* expands the node with lowest f(n).

---

**Q10.** Which search strategy is complete and optimal but has the same space complexity as BFS?

(A) DFS with depth limit
(B) IDDFS
(C) Greedy Best-First Search
(D) Bidirectional BFS

**>> Correct Answer: (D) Bidirectional BFS**
**Explanation:** Bidirectional BFS runs two BFS searches simultaneously (forward from start, backward from goal). It is complete, optimal for unit costs, but uses O(b^(d/2)) space — same order as BFS in each direction.

---

**Q11.** Greedy Best-First Search expands the node that appears closest to the goal. What is its major drawback?

(A) It is not complete
(B) It is always optimal
(C) It uses too much memory
(D) It cannot use heuristics

**>> Correct Answer: (A) It is not complete**
**Explanation:** Greedy BFS can get stuck in loops or dead ends because it only considers h(n) (estimated cost to goal) and ignores g(n) (cost already paid). It is neither complete nor optimal in general.

---

**Q12.** The hill-climbing search algorithm is analogous to which optimisation problem?

(A) Finding the shortest path in a graph
(B) Gradient descent in optimisation
(C) Finding the minimum spanning tree
(D) Topological sorting

**>> Correct Answer: (B) Gradient descent in optimisation**
**Explanation:** Hill-climbing iteratively moves to a better neighbouring state (like ascending a hill). It is a local search, vulnerable to local maxima, plateaus, and ridges — analogous to gradient descent getting stuck in local minima.

---

## Section C: Knowledge Representation & Logic

**Q13.** In propositional logic, the resolution rule states:

(A) (A ∨ B) ∧ (¬B ∨ C) → (A ∨ C)
(B) A ∧ B → A
(C) A → B is equivalent to ¬A ∨ B
(D) Both (A) and (C) are correct

**>> Correct Answer: (D) Both (A) and (C) are correct**
**Explanation:** Resolution: from (A∨B) and (¬B∨C) infer (A∨C) by resolving on B. Also, implication A→B ≡ ¬A∨B is a fundamental equivalence used in converting to CNF (Conjunctive Normal Form) for resolution.

---

**Q14.** Which of the following is NOT a property of a well-formed formula (wff) in first-order predicate logic?

(A) Every variable is either free or bound
(B) Constants represent specific individuals
(C) Predicates represent properties or relations
(D) Functions can take other functions as arguments to unlimited depth in all implementations

**>> Correct Answer: (D)**
**Explanation:** While nesting of functions is syntactically allowed in FOL, "unlimited depth in all implementations" is not a property of wff. Options A, B, C correctly describe FOL wff components.

---

**Q15.** Forward chaining in rule-based systems is described as:

(A) Goal-driven reasoning — starts from the goal and works backward
(B) Data-driven reasoning — starts from facts and applies rules to derive new facts
(C) Requires complete knowledge of all facts before starting
(D) Used exclusively in Prolog

**>> Correct Answer: (B) Data-driven reasoning**
**Explanation:** Forward chaining (also called data-driven or bottom-up reasoning) starts with known facts and applies inference rules to generate new facts until the goal is reached or no new facts can be derived. Backward chaining (used in Prolog) starts from the goal.

---

## Section D: Machine Learning

**Q16.** In supervised learning, which of the following is used to measure the error between predicted and actual continuous outputs?

(A) Cross-entropy loss
(B) Mean Squared Error (MSE)
(C) Precision-Recall
(D) Gini impurity

**>> Correct Answer: (B) Mean Squared Error (MSE)**
**Explanation:** MSE = (1/n)Σ(actual - predicted)². Used for regression problems with continuous output. Cross-entropy is for classification. Gini impurity is used in decision trees for splitting. Precision-Recall evaluates classifier performance.

---

**Q17.** Overfitting in a machine learning model means:

(A) The model performs poorly on both training and test data
(B) The model performs well on training data but poorly on unseen test data
(C) The model is too simple to capture patterns
(D) The learning rate is too low

**>> Correct Answer: (B) Well on training, poorly on test data**
**Explanation:** An overfitted model memorises training data including noise rather than learning generalizable patterns. Remedies include regularisation (L1/L2), dropout, cross-validation, pruning, and more training data. Underfitting is poor performance on both.

---

**Q18.** Which algorithm builds a model by creating a tree where internal nodes represent feature tests and leaf nodes represent class labels?

(A) K-Nearest Neighbours
(B) Support Vector Machine
(C) Decision Tree
(D) Linear Regression

**>> Correct Answer: (C) Decision Tree**
**Explanation:** Decision trees split data based on feature values at each internal node. Algorithms like ID3 (uses Information Gain), C4.5, and CART (uses Gini impurity) build such trees. They are interpretable and handle both categorical and numerical data.

---

**Q19.** K-Nearest Neighbour (KNN) classification assigns a new point to the class:

(A) With the highest global frequency in the dataset
(B) Of the majority among the K closest training points
(C) That minimises the mean squared error
(D) Predicted by a linear decision boundary

**>> Correct Answer: (B) Majority among K closest training points**
**Explanation:** KNN is a lazy learner — it stores all training data and classifies a new point by majority vote among its K nearest neighbours (using Euclidean, Manhattan, or other distance metrics). Choosing K is critical: small K = noisy, large K = too smooth.

---

**Q20.** The "curse of dimensionality" in machine learning refers to:

(A) Computational complexity growing with dataset size
(B) Performance degradation as feature dimensions increase, making data sparse
(C) The model needing more layers as classes increase
(D) Overfitting caused by too many training epochs

**>> Correct Answer: (B) Performance degradation as feature dimensions increase**
**Explanation:** As dimensions grow, the volume of the space increases exponentially, making data points increasingly sparse. Distance-based algorithms (KNN, clustering) suffer most. Dimensionality reduction (PCA, t-SNE) is used to address this.

---

## Section E: Neural Networks & Deep Learning

**Q21.** In a neural network, the activation function that suffers from the "vanishing gradient" problem is:

(A) ReLU (Rectified Linear Unit)
(B) Sigmoid
(C) Leaky ReLU
(D) Linear

**>> Correct Answer: (B) Sigmoid**
**Explanation:** Sigmoid outputs values in (0,1) and its gradient is at most 0.25. During backpropagation through many layers, multiplying small gradients causes them to vanish — making early layers learn very slowly. ReLU (max(0,x)) avoids this for positive inputs.

---

**Q22.** Backpropagation in neural networks is essentially an application of:

(A) Gradient descent with the chain rule
(B) Forward pass computation
(C) Matrix inversion
(D) Genetic algorithms

**>> Correct Answer: (A) Gradient descent with the chain rule**
**Explanation:** Backpropagation computes gradients of the loss with respect to each weight by applying the chain rule layer by layer (backward). These gradients are then used by gradient descent (or Adam, SGD) to update weights.

---

**Q23.** A Convolutional Neural Network (CNN) is most suitable for:

(A) Time series prediction
(B) Image classification and recognition
(C) Natural language generation
(D) Reinforcement learning control

**>> Correct Answer: (B) Image classification and recognition**
**Explanation:** CNNs exploit spatial structure using learnable filters (convolutions) that detect local features (edges, textures, shapes). Pooling layers provide translation invariance. Famous CNNs: LeNet, AlexNet, VGG, ResNet, inception.

---

**Q24.** In reinforcement learning, the component that tells the agent what is good or bad in each state is the:

(A) Policy
(B) Value function
(C) Reward signal
(D) Model of environment

**>> Correct Answer: (C) Reward signal**
**Explanation:** The reward signal defines the goal in RL — it provides immediate feedback after each action. The policy maps states to actions; the value function estimates long-term expected reward; the model predicts next state and reward.

---

## Section F: Natural Language Processing & Expert Systems

**Q25.** The Turing Test proposed by Alan Turing tests AI intelligence by:

(A) Solving mathematical theorems
(B) A human interrogator distinguishing between a human and a machine through text conversation
(C) Measuring processing speed against human response
(D) Passing all PEAS benchmark scores

**>> Correct Answer: (B) Human interrogator distinguishing human from machine via text**
**Explanation:** The Turing Test (1950): if an interrogator cannot reliably distinguish machine from human responses in natural language conversation, the machine is considered intelligent. It tests linguistic/reasoning capabilities, not physical appearance.

---

**Q26.** In Natural Language Processing, "parsing" refers to:

(A) Converting speech to text
(B) Analysing grammatical structure of a sentence
(C) Translating text between languages
(D) Extracting named entities from text

**>> Correct Answer: (B) Analysing grammatical structure**
**Explanation:** Parsing assigns a syntactic structure (parse tree) to a sentence according to a grammar. Context-Free Grammars (CFG) and dependency parsing are common approaches. It is foundational for tasks like machine translation and information extraction.

---

**Q27.** An expert system consists of which two main components?

(A) Database and query processor
(B) Knowledge base and inference engine
(C) Neural network and training data
(D) User interface and API gateway

**>> Correct Answer: (B) Knowledge base and inference engine**
**Explanation:** Knowledge base = domain knowledge encoded as facts and rules (IF-THEN). Inference engine = applies rules to known facts to derive conclusions (forward/backward chaining). Expert systems mimic human expert reasoning in specific domains (MYCIN for medical diagnosis, DENDRAL for chemistry).

---

**Q28.** Which search technique uses a population of solutions and applies selection, crossover, and mutation operators?

(A) Simulated Annealing
(B) Tabu Search
(C) Genetic Algorithm
(D) Hill Climbing

**>> Correct Answer: (C) Genetic Algorithm**
**Explanation:** Genetic algorithms are population-based metaheuristics inspired by biological evolution. Selection (survival of fittest), crossover (recombination), and mutation (random change) are applied iteratively to evolve better solutions. Simulated annealing and tabu search are single-solution techniques.

---

**Q29.** Which probabilistic graphical model represents conditional independence assumptions using a directed acyclic graph (DAG)?

(A) Markov Random Field
(B) Hidden Markov Model
(C) Bayesian Network
(D) Conditional Random Field

**>> Correct Answer: (C) Bayesian Network**
**Explanation:** A Bayesian Network is a DAG where nodes = random variables and edges = direct causal dependencies. Each node has a conditional probability table (CPT). Used for medical diagnosis, spam filtering, and risk assessment. MRF uses undirected graphs.

---

**Q30.** In the context of AI planning, STRIPS (Stanford Research Institute Problem Solver) represents a problem using:

(A) Finite state automata and transitions
(B) Initial state, goal state, and actions with preconditions and effects
(C) Probability distributions over states
(D) Neural reward functions

**>> Correct Answer: (B) Initial state, goal state, and actions with preconditions/effects**
**Explanation:** STRIPS is a classical planning formalism. Each action has: Preconditions (what must be true to apply the action), Add list (facts that become true), Delete list (facts that become false). The planner finds a sequence of actions from initial state to goal state.

---

## Key Formulas & Quick Reference

| Concept | Formula / Key Point |
|---|---|
| A* evaluation | f(n) = g(n) + h(n) |
| BFS time/space | O(b^d) |
| IDDFS time | O(b^d), Space O(bd) |
| Bidirectional time | O(b^(d/2)) |
| MSE | (1/n) Σ (y_actual - y_pred)² |
| Information Gain | IG = Entropy(parent) - Σ weighted Entropy(children) |
| Entropy | H = -Σ p_i log₂(p_i) |
| Sigmoid | σ(x) = 1/(1+e^(-x)) |
| ReLU | max(0, x) |
