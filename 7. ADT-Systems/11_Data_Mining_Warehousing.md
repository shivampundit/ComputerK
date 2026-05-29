# [Back to Index](README.md)

# ⛏️ DATA MINING & DATA WAREHOUSING — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. Data Mining Concepts & KDD Process
2. Data Preprocessing
3. Classification
4. Clustering
5. Association Rule Mining
6. Data Warehousing Architecture
7. ETL Process
8. OLAP Operations

---

# ⛏️ MODULE 1: DATA MINING CONCEPTS & KDD PROCESS

## 1.1 What is Data Mining?
- **Data Mining:** Extracting useful patterns, knowledge, and insights from large datasets.
- **Also called:** KDD — Knowledge Discovery in Databases.

## 1.2 KDD Process (End-to-End)
```
Raw Data
    ↓ Selection
Target Data
    ↓ Preprocessing (cleaning, handling missing values)
Preprocessed Data
    ↓ Transformation (normalization, feature engineering)
Transformed Data
    ↓ Data Mining (apply algorithms)
Patterns
    ↓ Interpretation/Evaluation
Knowledge
```

## 1.3 Data Mining Tasks

| Task | Type | Goal | Algorithms |
|------|------|------|-----------|
| **Classification** | Supervised | Predict category of new instance | Decision Tree, SVM, Naive Bayes |
| **Regression** | Supervised | Predict continuous value | Linear Regression, Neural Nets |
| **Clustering** | Unsupervised | Group similar objects | K-Means, DBSCAN, Hierarchical |
| **Association Rules** | Unsupervised | Find co-occurrence patterns | Apriori, FP-Growth |
| **Anomaly Detection** | Unsupervised | Find outliers | Statistical, Isolation Forest |
| **Sequential Patterns** | Temporal | Find patterns in sequence | GSP, PrefixSpan |
| **Summarization** | Descriptive | Compact description of data | Statistics, visualization |

## 1.4 Types of Data in Mining

| Data Type | Examples |
|-----------|---------|
| Transactional | Market basket, purchase history |
| Time Series | Stock prices, sensor readings |
| Spatial | Geographic, GPS data |
| Text | Documents, emails, social media |
| Web | Web logs, hyperlinks |
| Graph | Social networks, molecular structures |

---

### MCQs — Section 1

## Q1. The KDD process stands for:
A. Key Data Discovery  
B. Knowledge Discovery in Databases  
C. Knowledge Data Distribution  
D. Key-value Data Design

> **Correct Option: B**
> **Explanation:** KDD = Knowledge Discovery in Databases — the overall process of finding useful patterns from data, with Data Mining as the core step.

---

# 🧹 MODULE 2: DATA PREPROCESSING

## 2.1 Why Preprocessing?
- Real-world data is **dirty:** incomplete, noisy, inconsistent, redundant.
- **Rule:** "Garbage in, garbage out" — model quality depends on data quality.

## 2.2 Preprocessing Steps

| Step | Technique | Purpose |
|------|-----------|---------|
| **Data Cleaning** | Handle missing values, remove noise, fix inconsistency | Improve quality |
| **Data Integration** | Merge multiple data sources | Single consistent dataset |
| **Data Reduction** | PCA, sampling, discretization, aggregation | Reduce dimensionality/size |
| **Data Transformation** | Normalization, standardization, encoding | Prepare for algorithms |

## 2.3 Handling Missing Values

| Method | When to Use |
|--------|-------------|
| **Delete rows** | Few missing, data is large |
| **Mean/Median/Mode imputation** | Random missing, not critical |
| **Regression imputation** | Missing values related to other features |
| **KNN imputation** | Use similar instances to fill |
| **Multiple imputation** | Statistical methods for complex missing patterns |

## 2.4 Normalization vs Standardization

| Method | Formula | Range | When to Use |
|--------|---------|-------|-------------|
| **Min-Max Normalization** | (x − min)/(max − min) | [0, 1] | When bounded range needed |
| **Z-score Standardization** | (x − μ)/σ | Unbounded | Normal distribution assumption |
| **Decimal Scaling** | x / 10^j | Reduced | When scale reduction only |

---

### MCQs — Section 2

## Q2. Min-Max normalization transforms data into the range:
A. 0 to 100  
B. −1 to 1  
C. 0 to 1  
D. −∞ to +∞

> **Correct Option: C**
> **Explanation:** Min-Max formula: (x − min)/(max − min) maps values to [0, 1].

---

# 🏷️ MODULE 3: CLASSIFICATION

## 3.1 Classification Process
1. Build model from labeled training data (Learning phase).
2. Apply model to unlabeled test data (Classification phase).

## 3.2 Decision Tree
- **Splits data** based on features at each internal node.
- **Leaf nodes** contain class labels.
- **Splitting criteria:**
  - **Information Gain:** Based on Entropy reduction.
    - Entropy H(S) = −Σ pᵢ log₂(pᵢ)
    - **ID3 algorithm** uses information gain.
  - **Gini Index:** CART algorithm.
    - Gini(S) = 1 − Σ pᵢ²
  - **Gain Ratio:** C4.5 (reduces bias toward multi-valued attributes).

## 3.3 Overfitting & Pruning
- **Overfitting:** Tree fits noise in training data.
- **Pre-pruning:** Stop tree growth early (max depth, min samples per leaf).
- **Post-pruning:** Grow full tree, then remove nodes that don't improve validation accuracy.

## 3.4 Naive Bayes Classifier
- Based on Bayes' theorem with **feature independence** assumption.
- P(C|X) ∝ P(C) × P(X₁|C) × P(X₂|C) × ... × P(Xₙ|C)
- **Pros:** Fast, works well with high-dimensional data, text classification.
- **Cons:** Independence assumption rarely true.

## 3.5 Evaluation Metrics

| Metric | Formula |
|--------|---------|
| **Accuracy** | (TP+TN)/(TP+TN+FP+FN) |
| **Precision** | TP/(TP+FP) |
| **Recall (Sensitivity)** | TP/(TP+FN) |
| **Specificity** | TN/(TN+FP) |
| **F1 Score** | 2×Precision×Recall/(Precision+Recall) |
| **ROC Curve** | Plot of TPR vs FPR at different thresholds |

---

### MCQs — Section 3

## Q3. ID3 algorithm for decision trees uses which criterion for splitting?
A. Gini Index  
B. Information Gain  
C. Chi-Square  
D. Standard Deviation

> **Correct Option: B**
> **Explanation:** ID3 (Iterative Dichotomiser 3) uses Information Gain based on Entropy to select the best attribute to split at each node.

## Q4. Which classifier assumes conditional independence of features?
A. Decision Tree  
B. Support Vector Machine  
C. Naive Bayes  
D. K-Nearest Neighbor

> **Correct Option: C**
> **Explanation:** Naive Bayes' key assumption: all features are conditionally independent given the class — the "naive" assumption.

---

# 🔵 MODULE 4: CLUSTERING

## 4.1 Clustering Concepts
- **Cluster:** Group of similar objects.
- **No predefined labels** (unsupervised).
- **Intra-cluster similarity** high; **inter-cluster similarity** low.

## 4.2 K-Means Algorithm
1. Initialize k centroids randomly.
2. Assign each point to nearest centroid.
3. Recompute centroids as mean of assigned points.
4. Repeat until convergence (no reassignment).

- **Objective:** Minimize within-cluster sum of squared distances (WCSS).
- **Silhouette Score:** Measure cluster quality (−1 to +1; higher is better).
- **Elbow Method:** Plot WCSS vs k; choose k at "elbow."

## 4.3 DBSCAN (Density-Based)
- **Core Point:** Point with ≥ MinPts neighbors within radius ε.
- **Border Point:** Within ε of core point, but < MinPts neighbors.
- **Noise Point:** Not core or border.
- **Advantages:** Finds arbitrary shapes; handles noise; doesn't need k.
- **Disadvantage:** Struggles with varying density.

## 4.4 Hierarchical Clustering

| Method | Description |
|--------|-------------|
| **Agglomerative (bottom-up)** | Start with each point as cluster; merge closest; build dendrogram |
| **Divisive (top-down)** | Start with one cluster; split recursively |

- **Linkage Methods:** Single (min dist), Complete (max dist), Average (avg dist), Ward (minimize variance).
- **Dendrogram:** Tree diagram showing hierarchy; cut at desired level.

---

### MCQs — Section 4

## Q5. DBSCAN is preferred over K-Means when:
A. Number of clusters is known  
B. All clusters are spherical  
C. Clusters have arbitrary shapes and data has noise/outliers  
D. Dataset is very large and memory is limited

> **Correct Option: C**
> **Explanation:** DBSCAN handles arbitrary-shaped clusters and marks outliers as noise. K-Means assumes spherical clusters and is sensitive to outliers.

---

# 📊 MODULE 5: ASSOCIATION RULE MINING

## 5.1 Key Measures

| Measure | Formula | Meaning |
|---------|---------|---------|
| **Support(A→B)** | P(A∪B) = |A∪B|/|T| | How often A and B occur together |
| **Confidence(A→B)** | P(B|A) = Support(A∪B)/Support(A) | How often B occurs given A |
| **Lift(A→B)** | Conf(A→B)/Support(B) | Correlation; >1 positive, =1 independent, <1 negative |

## 5.2 Apriori Algorithm
- **Key property (Downward Closure):** If an itemset is infrequent, all its supersets are also infrequent.
- **Steps:**
  1. Find all frequent 1-itemsets with support ≥ min_support.
  2. Generate candidate (k+1)-itemsets from frequent k-itemsets.
  3. Prune candidates with infrequent subsets.
  4. Repeat until no frequent k-itemsets found.
  5. Generate rules with confidence ≥ min_confidence.

## 5.3 FP-Growth Algorithm
- **Faster than Apriori** — No candidate generation.
- **FP-Tree:** Compressed representation of transactions.
- **Mining:** Extract conditional pattern bases; build conditional FP-trees.
- **Advantages:** 2 scans of database; compact tree representation.

---

### MCQs — Section 5

## Q6. The Apriori property states:
A. Frequent itemsets grow exponentially  
B. All subsets of a frequent itemset are also frequent  
C. All supersets of a frequent itemset are also frequent  
D. Support and confidence are equal

> **Correct Option: B**
> **Explanation:** Apriori/monotonicity/downward closure: if {A,B} is frequent, then {A} and {B} must also be frequent. Contrapositive: if {A} is infrequent, all supersets of {A} are infrequent.

---

# 🏭 MODULE 6: DATA WAREHOUSING ARCHITECTURE

## 6.1 Data Warehouse Concepts
- **Data Warehouse:** Subject-oriented, integrated, non-volatile, time-variant collection of data for decision support.
- **W.H. Inmon's 4 Characteristics:**

| Characteristic | Meaning |
|----------------|---------|
| **Subject-Oriented** | Organized around major subjects (Sales, Customers) |
| **Integrated** | From multiple, disparate sources; consistent format |
| **Non-Volatile** | Data not updated/deleted; only loaded and accessed |
| **Time-Variant** | Historical data; tracks changes over time |

## 6.2 DW Architecture Components

```
 Operational DBs → ETL → Data Warehouse → OLAP Tools / Query Tools
                               ↓
                         Data Marts (subject-specific subsets)
```

## 6.3 DW Schema Types

| Schema | Structure | Pros | Cons |
|--------|-----------|------|------|
| **Star Schema** | Fact table + directly connected dimension tables | Simple queries; fast | Redundancy in dimensions |
| **Snowflake Schema** | Star with normalized dimensions | Less redundancy | Complex joins |
| **Fact Constellation** | Multiple fact tables sharing dimensions | Flexible | Complex |

## 6.4 Fact and Dimension Tables
- **Fact Table:** Contains measurable, quantitative data (metrics/measures). E.g., Sales, Revenue.
- **Dimension Table:** Describes facts. E.g., Time, Product, Customer, Location.
- **Grain:** Level of detail in fact table (e.g., one row per transaction).

---

### MCQs — Section 6

## Q7. Which data warehouse schema has a fact table directly connected to all dimension tables?
A. Snowflake Schema  
B. Star Schema  
C. Fact Constellation  
D. Galaxy Schema

> **Correct Option: B**
> **Explanation:** Star schema: central fact table with spokes to denormalized dimension tables — like a star shape.

## Q8. Data in a data warehouse is:
A. Frequently updated in real-time  
B. Non-volatile — loaded and read only, not modified  
C. Stored only for 24 hours  
D. Stored as denormalized transaction data only

> **Correct Option: B**
> **Explanation:** Non-volatile means data in DW is loaded via ETL and queried for analysis; it is not updated transactionally.

---

# 🔄 MODULE 7: ETL PROCESS

## 7.1 ETL Overview
- **Extract:** Read data from source systems (databases, files, APIs, web).
- **Transform:** Clean, filter, aggregate, convert, join data.
- **Load:** Write to data warehouse (full load or incremental).

## 7.2 ETL vs ELT

| | ETL | ELT |
|-|-----|-----|
| Transform | Before loading | After loading |
| Used With | Traditional DW | Cloud DW (BigQuery, Snowflake) |
| Tools | Informatica, SSIS, Talend | DBT, Spark |
| Speed | Slower (transform upfront) | Faster (leverage DW compute) |

## 7.3 Data Quality in ETL

| Issue | Solution |
|-------|---------|
| Missing values | Default values, flagging |
| Duplicate records | De-duplication, MDM |
| Inconsistent formats | Standardization |
| Referential integrity | Validation rules |

---

### MCQs — Section 7

## Q9. In ETL, the "Transform" step typically involves:
A. Only reading data from source  
B. Cleaning, filtering, aggregating, and converting data  
C. Storing data in the warehouse  
D. Generating reports

> **Correct Option: B**
> **Explanation:** Transform = cleaning inconsistencies, removing duplicates, converting formats, aggregating, joining from multiple sources.

---

# 📊 MODULE 8: OLAP OPERATIONS

## 8.1 OLAP vs OLTP

| Aspect | OLTP | OLAP |
|--------|------|------|
| Purpose | Day-to-day operations | Analysis, decision support |
| Data | Current | Historical (years) |
| Operations | Insert, Update, Delete | Select (read-heavy) |
| Query type | Simple, fast | Complex, long-running |
| DB size | GB | TB to PB |
| Users | Thousands | Hundreds |
| Design | Normalized (3NF) | Denormalized (Star schema) |
| Example | Banking, e-commerce | Business intelligence |

## 8.2 OLAP Operations

| Operation | Description |
|-----------|-------------|
| **Roll-up (Drill-up)** | Aggregate data (day → month → year) |
| **Drill-down (Roll-down)** | Break into finer granularity (year → month → day) |
| **Slice** | Select a single value for one dimension (filter one layer) |
| **Dice** | Select range of values across multiple dimensions |
| **Pivot (Rotate)** | Reorient the cube; swap rows and columns |

## 8.3 OLAP Types

| Type | Where Processing | Notes |
|------|-----------------|-------|
| **MOLAP** | Multidimensional array | Fast; precomputed; storage intensive |
| **ROLAP** | Relational tables | Scalable; SQL-based; slower |
| **HOLAP** | Hybrid | Summary in MOLAP, detail in ROLAP |

---

### MCQs — Section 8

## Q10. Which OLAP operation aggregates data from fine to coarse granularity?
A. Drill-down  
B. Roll-up  
C. Slice  
D. Dice

> **Correct Option: B**
> **Explanation:** Roll-up (Drill-up) aggregates data up the hierarchy (e.g., city → state → country) — reduces detail.

## Q11. OLAP differs from OLTP primarily in that:
A. OLAP is used for transactional inserts and updates  
B. OLAP is optimized for complex analytical queries on historical data  
C. OLAP uses normalized database designs  
D. OLAP handles concurrent users better than OLTP

> **Correct Option: B**
> **Explanation:** OLAP = Online Analytical Processing; designed for complex read-heavy analytical queries on large historical datasets for decision making.

---

*End of Topic 11 — Data Mining & Data Warehousing*  
*[← Back to Index](README.md)*
