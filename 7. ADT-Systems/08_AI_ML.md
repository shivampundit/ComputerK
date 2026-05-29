# [Back to Index](README.md)

# 🤖 ARTIFICIAL INTELLIGENCE & MACHINE LEARNING — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. AI Fundamentals & Intelligent Agents
2. Search Algorithms
3. Knowledge Representation & Reasoning
4. Machine Learning Overview
5. Supervised Learning
6. Unsupervised Learning
7. Neural Networks & Deep Learning
8. Natural Language Processing & Expert Systems

---

# 🧠 MODULE 1: AI FUNDAMENTALS & INTELLIGENT AGENTS

## 1.1 What is Artificial Intelligence?
- **AI:** Science of making machines that can simulate human intelligence.
- **Goals:** Reasoning, Learning, Problem-solving, Perception, Language understanding.
- **Turing Test:** Machine is intelligent if human cannot distinguish its responses from a human's.

## 1.2 Types of AI

| Type | Description | Example |
|------|-------------|---------|
| **Narrow AI (ANI)** | Specific task only | Siri, Alexa, Chess engine |
| **General AI (AGI)** | Human-level intelligence on all tasks | Theoretical |
| **Super AI (ASI)** | Surpasses human intelligence | Theoretical |

## 1.3 Intelligent Agents

| Component | Description |
|-----------|-------------|
| **Percepts** | Inputs from environment via sensors |
| **Actions** | Outputs to environment via actuators |
| **Performance Measure** | How success is evaluated |
| **Environment** | What the agent operates in |
| **PEAS** | Performance, Environment, Actuators, Sensors |

## 1.4 Agent Types (by Intelligence)

| Type | Basis for Action |
|------|-----------------|
| **Simple Reflex** | Current percept only; condition-action rules |
| **Model-Based Reflex** | Percept + internal state model |
| **Goal-Based** | Goal + current state + model |
| **Utility-Based** | Maximize utility function (best goal) |
| **Learning Agent** | Improves performance from experience |

## 1.5 Environments

| Property | Options |
|----------|---------|
| Observability | Fully / Partially observable |
| Determinism | Deterministic / Stochastic |
| Episodicity | Episodic / Sequential |
| Dynamism | Static / Dynamic |
| Continuity | Discrete / Continuous |
| Number of agents | Single / Multi-agent |

---

### MCQs — Section 1

## Q1. The Turing Test was proposed to assess:
A. Computer processing speed  
B. Machine intelligence by human indistinguishability  
C. Database query performance  
D. Network bandwidth

> **Correct Option: B**
> **Explanation:** Turing Test (Alan Turing, 1950): If a human evaluator cannot distinguish between machine and human responses, the machine is considered intelligent.

---

# 🔍 MODULE 2: SEARCH ALGORITHMS

## 2.1 Uninformed (Blind) Search

| Algorithm | Complete | Optimal | Time | Space | Strategy |
|-----------|---------|---------|------|-------|---------|
| **BFS** | ✅ | ✅ (uniform cost) | O(b^d) | O(b^d) | Level by level |
| **DFS** | ❌ (infinite) | ❌ | O(b^m) | O(bm) | Depth first |
| **DFS Limited** | ✅ (if l≥d) | ❌ | O(b^l) | O(bl) | DFS with depth limit |
| **Iterative Deepening (IDS)** | ✅ | ✅ | O(b^d) | O(bd) | Best of BFS+DFS |
| **Uniform Cost Search** | ✅ | ✅ | O(b^(C*/ε)) | High | Cheapest path first |

*b = branching factor, d = depth of shallowest goal, m = max depth*

## 2.2 Informed (Heuristic) Search

| Algorithm | Evaluation | Complete | Optimal |
|-----------|-----------|---------|---------|
| **Greedy Best-First** | h(n) only (heuristic) | ❌ | ❌ |
| **A*** | f(n) = g(n) + h(n) | ✅ | ✅ (if h admissible) |
| **IDA*** | Iterative deepening A* | ✅ | ✅ |
| **RBFS** | Recursive Best-First | ✅ | ✅ |

- **A* Algorithm:** Uses f(n) = g(n) + h(n)
  - g(n) = cost from start to n (actual)
  - h(n) = estimated cost from n to goal (heuristic)
  - **Admissible:** h(n) never overestimates actual cost
  - **Consistent:** h(n) ≤ cost(n,n') + h(n')

## 2.3 Local Search
- **Hill Climbing:** Move to best neighbor; may get stuck in local optima.
- **Simulated Annealing:** Accept worse moves with decreasing probability.
- **Genetic Algorithms:** Evolve population using selection, crossover, mutation.

## 2.4 Adversarial Search (Game Playing)
- **Minimax Algorithm:** MAX player maximizes; MIN player minimizes.
- **Alpha-Beta Pruning:** Prune branches that can't affect result; reduces nodes from O(b^m) to O(b^(m/2)).

---

### MCQs — Section 2

## Q2. A* search is optimal if the heuristic is:
A. Consistent  
B. Inadmissible  
C. Admissible  
D. Greater than actual cost

> **Correct Option: C**
> **Explanation:** A* is optimal if h(n) is admissible (never overestimates). Consistency is needed for graph search optimality.

## Q3. Alpha-Beta pruning applied to minimax reduces the branching factor effective exponent from m to approximately:
A. m  
B. m/4  
C. m/2  
D. m/3

> **Correct Option: C**
> **Explanation:** Alpha-beta pruning reduces effective branching factor, allowing search to m/2 depth with same resources as minimax at depth m.

---

# 📚 MODULE 3: KNOWLEDGE REPRESENTATION & REASONING

## 3.1 Propositional Logic
- **Proposition:** Statement that is true or false.
- **Knowledge Base (KB):** Set of sentences in formal language.
- **Inference:** Deriving new sentences from KB.
- **Resolution:** Refutation-based proof (KB ∧ ¬query is unsatisfiable → query is true).

## 3.2 First-Order Logic (FOL)
- **Richer than propositional:** Includes objects, properties, relations.
- **Quantifiers:** ∀ (universal), ∃ (existential).
- **Unification:** Finding substitution to make expressions identical.
- **Resolution in FOL:** Applies unification then resolves clauses.

## 3.3 Knowledge Representation Methods

| Method | Description | Use |
|--------|-------------|-----|
| **Semantic Networks** | Graph of concepts + relationships | Conceptual knowledge |
| **Frames** | Structured representation with slots | Object-oriented AI |
| **Production Rules** | IF-THEN rules | Expert systems |
| **Ontologies** | Formal taxonomy of concepts | Web, Semantic Web |
| **Bayesian Networks** | Probabilistic graphical model | Uncertain reasoning |

## 3.4 Reasoning Under Uncertainty
- **Probability:** P(A) = probability of event A.
- **Bayes' Theorem:** P(H|E) = P(E|H) × P(H) / P(E)
- **Naive Bayes Classifier:** Assumes feature independence; widely used in spam filtering.

---

### MCQs — Section 3

## Q4. In production rule systems, knowledge is represented as:
A. Semantic networks  
B. IF-THEN rules  
C. Decision trees  
D. Bayesian networks

> **Correct Option: B**
> **Explanation:** Production rule systems use IF (condition) THEN (action) rules — the basis of expert systems.

---

# 📊 MODULE 4: MACHINE LEARNING OVERVIEW

## 4.1 Types of Machine Learning

| Type | Learning Signal | Algorithm Examples | Use Cases |
|------|----------------|-------------------|-----------|
| **Supervised** | Labeled data (input-output pairs) | Linear Regression, SVM, Decision Trees, Neural Networks | Classification, Regression |
| **Unsupervised** | Unlabeled data | K-Means, DBSCAN, PCA, Autoencoders | Clustering, Dimensionality reduction |
| **Reinforcement** | Reward/penalty signals | Q-Learning, SARSA, Deep RL | Game playing, Robotics |
| **Semi-supervised** | Mix of labeled and unlabeled | Label Propagation | When labeled data is scarce |
| **Self-supervised** | Labels generated from data | BERT, GPT pretraining | NLP, Vision |

## 4.2 Key ML Terminology

| Term | Definition |
|------|------------|
| **Feature (X)** | Input variable |
| **Label/Target (y)** | Output variable to predict |
| **Training Set** | Data used to train model |
| **Validation Set** | Used to tune hyperparameters |
| **Test Set** | Final evaluation; unseen data |
| **Overfitting** | Model too complex; fits noise; bad generalization |
| **Underfitting** | Model too simple; can't capture patterns |
| **Bias** | Error from wrong assumptions |
| **Variance** | Error from sensitivity to training data |
| **Regularization** | Penalty on complexity to reduce overfitting (L1-Lasso, L2-Ridge) |
| **Cross-validation** | k-fold evaluation for robust estimate |

## 4.3 Bias-Variance Tradeoff
```
Total Error = Bias² + Variance + Irreducible Noise
High Bias → Underfitting → Simpler model
High Variance → Overfitting → More complex model
```

---

### MCQs — Section 4

## Q5. Which type of machine learning uses rewards to learn optimal actions?
A. Supervised Learning  
B. Unsupervised Learning  
C. Reinforcement Learning  
D. Semi-supervised Learning

> **Correct Option: C**
> **Explanation:** Reinforcement Learning: agent interacts with environment, receives rewards (positive) or penalties (negative) and learns optimal policy.

---

# 📈 MODULE 5: SUPERVISED LEARNING

## 5.1 Regression Algorithms

| Algorithm | Type | Key Feature |
|-----------|------|-------------|
| **Linear Regression** | Regression | y = mx + b; MSE loss |
| **Logistic Regression** | Classification | Sigmoid output; binary class |
| **Polynomial Regression** | Regression | Non-linear relationships |
| **Ridge (L2)** | Regression | Penalty = sum of squared weights |
| **Lasso (L1)** | Regression | Penalty = sum of absolute weights; sparsity |

## 5.2 Classification Algorithms

| Algorithm | Description | Pros | Cons |
|-----------|-------------|------|------|
| **KNN (k-Nearest Neighbors)** | Classify by k closest training points | Simple, no training | Slow prediction, high memory |
| **Decision Tree** | Tree of feature splits | Interpretable | Overfits |
| **Random Forest** | Ensemble of decision trees | High accuracy, robust | Black box, slow |
| **SVM** | Find maximum-margin hyperplane | Effective high-dim | Slow for large data |
| **Naive Bayes** | Bayes + feature independence | Fast, good for text | Independence assumption |
| **Gradient Boosting (XGBoost)** | Sequential tree ensemble | State-of-the-art tabular | Complex, slower |

## 5.3 Model Evaluation Metrics

| Metric | Formula | Use |
|--------|---------|-----|
| **Accuracy** | (TP+TN)/(TP+TN+FP+FN) | Balanced classes |
| **Precision** | TP/(TP+FP) | Minimize false positives |
| **Recall (Sensitivity)** | TP/(TP+FN) | Minimize false negatives |
| **F1 Score** | 2×P×R/(P+R) | Imbalanced classes |
| **AUC-ROC** | Area under ROC curve | Binary classification |
| **MSE / RMSE** | Mean (Squared) Error | Regression |
| **R² Score** | Proportion of variance explained | Regression |

---

### MCQs — Section 5

## Q6. Support Vector Machine (SVM) finds:
A. The decision tree with minimum depth  
B. The hyperplane that maximizes margin between classes  
C. The k nearest neighbors  
D. The posterior probability distribution

> **Correct Option: B**
> **Explanation:** SVM finds the optimal hyperplane that maximizes the margin (distance) between the two closest data points from each class (support vectors).

## Q7. Precision measures:
A. How many positive predictions were correct  
B. How many actual positives were found  
C. Overall accuracy of model  
D. Average prediction error

> **Correct Option: A**
> **Explanation:** Precision = TP/(TP+FP) — of all predicted positives, how many were actually positive.

---

# 🔵 MODULE 6: UNSUPERVISED LEARNING

## 6.1 Clustering Algorithms

| Algorithm | Type | Key Parameter | Works Well For |
|-----------|------|---------------|----------------|
| **K-Means** | Centroid-based | k (number of clusters) | Spherical clusters, large data |
| **K-Medoids (PAM)** | Centroid-based | k | Robust to outliers |
| **DBSCAN** | Density-based | ε (radius), MinPts | Arbitrary shapes, noise handling |
| **Hierarchical (Agglomerative)** | Linkage-based | linkage type | Small data, dendrogram needed |
| **Gaussian Mixture Model (GMM)** | Probabilistic | k | Soft cluster assignments |

## 6.2 Dimensionality Reduction

| Method | Type | Key Idea |
|--------|------|----------|
| **PCA (Principal Component Analysis)** | Linear | Project onto directions of maximum variance |
| **LDA (Linear Discriminant Analysis)** | Supervised linear | Maximize class separability |
| **t-SNE** | Non-linear | Preserve local structure for visualization |
| **Autoencoder** | Neural network | Encode to low-dim, reconstruct |
| **Feature Selection** | Various | Select relevant features, remove redundant |

## 6.3 Association Rule Mining

| Metric | Formula | Meaning |
|--------|---------|---------|
| **Support** | P(A∩B) | How often A and B appear together |
| **Confidence** | P(B|A) | How often B appears when A appears |
| **Lift** | P(A∩B)/(P(A)P(B)) | Correlation above chance |

- **Apriori Algorithm:** Frequent itemset mining using downward closure property.
- **FP-Growth:** Faster than Apriori; uses FP-Tree.

---

### MCQs — Section 6

## Q8. K-Means clustering requires the user to specify:
A. The shape of clusters  
B. The number of clusters k in advance  
C. The density threshold  
D. The linkage method

> **Correct Option: B**
> **Explanation:** K-Means requires pre-specifying k. DBSCAN and hierarchical clustering do not require k upfront.

---

# 🧬 MODULE 7: NEURAL NETWORKS & DEEP LEARNING

## 7.1 Artificial Neural Network (ANN)
- **Neuron (Node):** Weighted sum of inputs → activation function → output.
- **Activation Functions:**

| Function | Formula | Use |
|----------|---------|-----|
| **Sigmoid** | 1/(1+e^-x) | Binary classification output |
| **Tanh** | (e^x-e^-x)/(e^x+e^-x) | Hidden layers (zero-centered) |
| **ReLU** | max(0, x) | Most common hidden layer |
| **Leaky ReLU** | max(0.01x, x) | Solves dying ReLU |
| **Softmax** | e^xᵢ/Σe^xⱼ | Multi-class output |

- **Backpropagation:** Compute gradient of loss w.r.t. weights using chain rule; update weights.
- **Gradient Descent Variants:** Batch, Mini-batch, Stochastic (SGD).

## 7.2 Deep Learning Architectures

| Architecture | Use Case | Key Feature |
|--------------|----------|-------------|
| **CNN (Convolutional)** | Images, Vision | Local feature extraction; translation invariance |
| **RNN (Recurrent)** | Sequences, NLP | Hidden state carries information across time |
| **LSTM** | Long sequences | Gates (input, forget, output) solve vanishing gradient |
| **GRU** | Sequences | Simplified LSTM; faster |
| **Transformer** | NLP, Vision | Self-attention; parallel; GPT, BERT |
| **GAN (Generative Adversarial)** | Image generation | Generator vs Discriminator adversarial training |
| **Autoencoder** | Compression, Anomaly detection | Encode-decode; bottleneck layer |

## 7.3 Training Issues

| Problem | Cause | Solution |
|---------|-------|----------|
| **Vanishing Gradient** | Gradients approach 0 in deep nets | ReLU, LSTM, BatchNorm |
| **Exploding Gradient** | Gradients grow exponentially | Gradient clipping |
| **Overfitting** | Model memorizes training data | Dropout, L2 regularization, data augmentation |
| **Dead Neurons (ReLU)** | Neurons always output 0 | Leaky ReLU, proper initialization |

---

### MCQs — Section 7

## Q9. LSTM (Long Short-Term Memory) solves which problem compared to basic RNN?
A. Overfitting  
B. Exploding gradient  
C. Vanishing gradient in long sequences  
D. High computational cost

> **Correct Option: C**
> **Explanation:** LSTM's gating mechanism (forget, input, output gates) allows gradients to flow unchanged over long time steps, solving vanishing gradient.

## Q10. Dropout regularization works by:
A. Adding penalty to large weights  
B. Randomly deactivating neurons during training  
C. Reducing learning rate  
D. Using batch normalization

> **Correct Option: B**
> **Explanation:** Dropout randomly sets fraction of neurons to zero during each training step, preventing co-adaptation and reducing overfitting.

---

# 🗣️ MODULE 8: NLP & EXPERT SYSTEMS

## 8.1 NLP Pipeline
```
Raw Text → Tokenization → Stopword Removal → Stemming/Lemmatization
         → POS Tagging → NER → Parsing → Semantic Analysis
```

## 8.2 NLP Techniques

| Technique | Purpose |
|-----------|---------|
| **Tokenization** | Split text into words/sentences |
| **Stemming** | Reduce word to stem (running → run) |
| **Lemmatization** | Reduce to dictionary base form |
| **POS Tagging** | Tag each word's part of speech |
| **NER (Named Entity Recognition)** | Identify names, organizations, places |
| **TF-IDF** | Word importance in document collection |
| **Word2Vec/GloVe** | Word embeddings (vector representations) |
| **BERT/GPT** | Pre-trained transformers for downstream NLP tasks |

## 8.3 Expert Systems
- **Definition:** AI system that uses knowledge + inference rules to solve expert-level problems.
- **Components:**
  - **Knowledge Base:** Domain-specific rules and facts.
  - **Inference Engine:** Applies rules to KB (forward/backward chaining).
  - **User Interface:** Interacts with user.
  - **Explanation System:** Justifies conclusions.
- **Forward Chaining:** Data-driven; start from facts, apply rules, derive conclusions.
- **Backward Chaining:** Goal-driven; start from goal, find rules that could prove it.

---

### MCQs — Section 8

## Q11. Which of the following is a pre-trained language model based on Transformer architecture?
A. K-Means  
B. SVM  
C. BERT  
D. DBSCAN

> **Correct Option: C**
> **Explanation:** BERT (Bidirectional Encoder Representations from Transformers) is a pre-trained Transformer model for NLP tasks.

## Q12. Forward chaining in an expert system is:
A. Goal-driven reasoning  
B. Data-driven reasoning from facts to conclusions  
C. Backward reasoning from goal to premises  
D. Random search through rule base

> **Correct Option: B**
> **Explanation:** Forward chaining starts from known facts, applies IF-THEN rules, and works forward until a conclusion is reached.

---

*End of Topic 08 — Artificial Intelligence & Machine Learning*  
*[← Back to Index](README.md)*
