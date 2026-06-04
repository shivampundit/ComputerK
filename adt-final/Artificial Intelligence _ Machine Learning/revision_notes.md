# AI & Machine Learning — Revision Notes

## 1. Rational Agents & PEAS
- **Agent**: perceives environment via sensors, acts via actuators.
- **PEAS**: Performance measure, Environment, Actuators, Sensors.
- **Rational agent**: maximises expected performance given percept sequence.

## 2. Task Environments (Properties)
| Property | Meaning |
|----------|---------|
| Deterministic | Next state fully determined by current state + action |
| Stochastic | Outcomes are probabilistic |
| Episodic | Each episode independent (no memory across episodes) |
| Sequential | Current action affects future decisions |
| Observable | Agent sees complete state (fully/partially) |
| Single/Multi agent | One or more agents in environment |

## 3. Agent Types (most to least complex)
1. **Simple reflex** — if-then rules on current percept only.
2. **Model-based reflex** — maintains internal world model; acts like reflex but uses model.
3. **Goal-based** — searches for action sequences to reach goal.
4. **Utility-based** — maximises utility function (handles trade-offs).
5. **Learning agent** — improves over time.

## 4. Search Algorithms
| Algorithm | Complete | Optimal | Time | Space |
|-----------|----------|---------|------|-------|
| BFS | Yes (finite) | Yes (unit cost) | O(b^d) | O(b^d) |
| DFS | No | No | O(b^m) | O(bm) |
| IDDFS | Yes | Yes (unit cost) | O(b^d) | O(bd) |
| Uniform Cost | Yes | Yes | O(b^(1+C*/ε)) | same |
| A* | Yes | Yes (admissible h) | Exp | Exp |
| Bidirectional | Yes | Yes | **O(b^(d/2))** | O(b^(d/2)) |

> **IDDFS**: Increases depth limit by 1 each iteration. Space = O(bd). Best for unknown depth.

## 5. Decision Theory
- Combines **probability theory** (uncertainty) + **utility theory** (preferences).
- Expected Utility = Σ P(outcome) × U(outcome).
- Rational choice = action with maximum expected utility.

## 6. Key Terms
- **Admissible heuristic**: Never overestimates — guarantees A* optimality.
- **Consistent heuristic**: h(n) ≤ cost(n→n') + h(n') — stronger than admissible.
- **Forward chaining**: Data-driven inference (facts → conclusions).
- **Backward chaining**: Goal-driven inference (goal → required facts).

## 7. Machine Learning — Supervised vs Unsupervised
| Type | Goal | Algorithms |
|---|---|---|
| Supervised | Learn f(x)→y from labelled data | Linear Regression, Decision Tree, SVM, Neural Network, Naive Bayes, KNN |
| Unsupervised | Find structure in unlabelled data | K-Means, Hierarchical Clustering, PCA, DBSCAN |
| Reinforcement | Learn policy via rewards/penalties | Q-Learning, Policy Gradient, SARSA |

### Decision Tree
- Splits data on feature that maximises **Information Gain** (reduces entropy).
- **Entropy** H(S) = -Σ p_i log₂(p_i); perfectly pure node → H=0.
- **Gini Impurity** = 1 - Σ p_i²  (used by CART).
- Prone to overfitting → pruning (pre-/post-pruning) or ensemble methods.

### K-Nearest Neighbours (KNN)
- Lazy learner: no training phase; classifies by majority vote of k nearest neighbours.
- Distance metric: Euclidean, Manhattan, Minkowski.
- Higher k → smoother boundary (less overfit); k=1 → most complex boundary.

### Support Vector Machine (SVM)
- Finds maximum-margin hyperplane separating classes.
- **Support vectors**: data points closest to the hyperplane.
- Kernel trick: maps data to higher dimension (RBF, polynomial, linear).

### Neural Networks
- Layers: Input → Hidden(s) → Output.
- Activation functions: Sigmoid σ(x) = 1/(1+e^{-x}), ReLU = max(0,x), Tanh.
- **Backpropagation**: computes gradients using chain rule; updates weights via gradient descent.
- **Overfitting prevention**: Dropout, L1/L2 regularisation, early stopping, more data.
- **Vanishing gradient**: deep networks using sigmoid/tanh — ReLU mitigates this.

### Bias-Variance Tradeoff
- **High bias**: underfitting (model too simple, high training + test error).
- **High variance**: overfitting (low training error, high test error).
- Goal: find sweet spot — neither underfitting nor overfitting.

## 8. Probabilistic AI

### Bayes' Theorem
- P(H|E) = P(E|H) × P(H) / P(E)
- **Naive Bayes**: assumes feature independence given class. Fast, works well in text classification.

### Bayesian Network
- DAG where nodes = random variables, edges = conditional dependencies.
- Each node has a CPT (Conditional Probability Table).
- Used for: diagnosis, spam filtering, risk assessment.

### Markov Decision Process (MDP)
- Tuple: (S, A, T, R, γ) — States, Actions, Transition model, Reward, Discount.
- **Policy π**: mapping from state to action.
- **Value function V(s)**: expected cumulative reward from state s.
- **Q-learning**: model-free RL; learns Q(s,a) = expected reward from state s taking action a.

## 9. Natural Language Processing (NLP) Basics
- **Tokenisation**: split text into tokens (words, subwords).
- **Bag of Words (BoW)**: frequency count; ignores order.
- **TF-IDF**: Term Frequency × Inverse Document Frequency — weights important words.
- **Word2Vec, BERT**: dense vector representations capturing semantic meaning.

## 10. Search — Additional Algorithms
### Minimax (Game Trees)
- Used in adversarial games (chess, tic-tac-toe).
- MAX player maximises; MIN player minimises.
- **Alpha-Beta Pruning**: prunes branches that cannot affect final decision.
  - Alpha = best MAX found so far; Beta = best MIN found so far.
  - Prune when alpha ≥ beta; reduces O(b^d) to O(b^(d/2)) in best case.

### Heuristic Quality
- **Effective branching factor (b*)**: satisfies b*^d = N (total nodes generated).
- A* with perfect heuristic (h=h*) expands no extra nodes beyond optimal path.
- **Inadmissible heuristic**: may find suboptimal solution (but faster).

## Exam Tips (Enhanced)
- Bidirectional search complexity = O(b^(d/2)) — frequently tested.
- IDDFS increases depth limit by 1 each iteration (not doubles, not halves).
- Model-based reflex agent ≠ goal-based (no future planning in model-based reflex).
- Decision theory = probability + utility (remember this combination).
- **Alpha-Beta pruning** best case = O(b^(d/2)), same as Bidirectional — common confusion.
- **KNN = lazy learner** (no model trained); SVM = eager learner (hyperplane trained).
- **Overfitting**: high variance, low bias. **Underfitting**: high bias, high variance.
- Naive Bayes: assumes conditional independence of features (strong, often violated, but works well).
- Entropy of a pure node = 0; entropy of a 50/50 split = 1 bit (maximum).
- Supervised vs Unsupervised: labelled vs unlabelled data — a common definitional question.
- **Backpropagation uses chain rule** to compute gradients — not a separate algorithm from gradient descent.
- Watch out: IDDFS space = O(bd), NOT O(b^d) like BFS (key advantage of IDDFS).