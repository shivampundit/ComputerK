# [Back to Index](README.md)

# 🗄️ DATABASE MANAGEMENT SYSTEMS — Comprehensive Revision Notes

**Target Exam:** Assistant Director (Systems) — Income Tax Department  
**Level:** Graduate/Advanced | **Negative Marking:** −1/3  
**Format:** Theory → Tables → Diagrams → Section MCQs with Explanations

---

## 📚 TABLE OF CONTENTS
1. DBMS Fundamentals & Architecture
2. Entity-Relationship Model
3. Relational Model
4. SQL (Structured Query Language)
5. Normalization
6. Transaction Management & Concurrency Control
7. Indexing & File Organization
8. Distributed DBMS

---

# 🏛️ MODULE 1: DBMS FUNDAMENTALS

## 1.1 DBMS vs File System

| Aspect | File System | DBMS |
|--------|------------|------|
| Data redundancy | High | Controlled |
| Data inconsistency | Common | Minimized |
| Data sharing | Difficult | Easy |
| Security | File-level | Role-level, attribute-level |
| ACID properties | No | Yes |
| Query support | Programs needed | SQL |

## 1.2 Three-Schema Architecture (ANSI-SPARC)

| Level | Also Called | Defines | Who Uses |
|-------|-------------|---------|----------|
| External | View Level | User views | End users |
| Conceptual | Logical Level | Tables, relationships | DBA |
| Internal | Physical Level | Storage structures | System admin |

- **Physical Data Independence:** Change internal schema without affecting conceptual.
- **Logical Data Independence:** Change conceptual schema without affecting external views.

## 1.3 Database Users

| Role | Responsibility |
|------|----------------|
| **DBA** | Schema definition, access control, performance tuning |
| **Application Programmer** | Write programs using DML |
| **End User** | Query and update data |
| **Data Analyst** | Analysis and reporting |

---

### MCQs — Section 1

## Q1. Physical data independence means:
A. Changing logical schema without affecting application  
B. Changing physical schema without affecting logical schema  
C. Changing views without affecting tables  
D. Changing user interface without affecting storage

> **Correct Option: B**
> **Explanation:** Physical data independence = ability to change how data is stored (indexes, file organization) without changing logical tables.

---

# 📐 MODULE 2: ENTITY-RELATIONSHIP MODEL

## 2.1 ER Diagram Components

| Component | Shape | Description |
|-----------|-------|-------------|
| **Entity** | Rectangle | Real-world object (Student, Course) |
| **Weak Entity** | Double Rectangle | Depends on strong entity |
| **Attribute** | Ellipse | Property of entity |
| **Key Attribute** | Underlined Ellipse | Uniquely identifies entity |
| **Multivalued Attribute** | Double Ellipse | Can have multiple values |
| **Derived Attribute** | Dashed Ellipse | Computed from other attributes |
| **Relationship** | Diamond | Association between entities |
| **Identifying Relationship** | Double Diamond | Relates weak to strong entity |

## 2.2 Cardinality Ratios

| Ratio | Meaning | Example |
|-------|---------|---------|
| **1:1** | One entity maps to one | Person — Passport |
| **1:N** | One entity maps to many | Department — Employees |
| **M:N** | Many entities map to many | Student — Course |

## 2.3 Participation Constraints
- **Total Participation (Double line):** Every entity must participate in relationship.
- **Partial Participation (Single line):** Entity may or may not participate.

## 2.4 ER to Relational Mapping Rules

| ER Construct | Relational Mapping |
|-------------|-------------------|
| Strong entity | Table with all attributes |
| Weak entity | Table with partial key + foreign key to strong entity |
| 1:1 relationship | Merge tables or add FK in either |
| 1:N relationship | Add FK in "many" side |
| M:N relationship | New table with PKs of both entities as composite PK |
| Multivalued attribute | Separate table with FK + attribute |

---

### MCQs — Section 2

## Q2. A weak entity:
A. Has a primary key of its own  
B. Depends on a strong entity for identification  
C. Cannot have relationships  
D. Has only one attribute

> **Correct Option: B**
> **Explanation:** Weak entity lacks a complete primary key and is identified by partial key + foreign key from strong entity.

---

# 🧮 MODULE 3: RELATIONAL MODEL

## 3.1 Relational Terminology

| Term | Definition |
|------|------------|
| **Relation** | Table with rows (tuples) and columns (attributes) |
| **Tuple** | Row in a relation |
| **Attribute** | Column |
| **Domain** | Set of allowed values for an attribute |
| **Degree** | Number of attributes (columns) |
| **Cardinality** | Number of tuples (rows) |
| **Schema** | R(A₁, A₂, ..., Aₙ) — structure definition |

## 3.2 Keys

| Key Type | Definition |
|----------|------------|
| **Super Key** | Any set of attributes that uniquely identify a tuple |
| **Candidate Key** | Minimal super key (no subset is also a super key) |
| **Primary Key** | Chosen candidate key; cannot be NULL |
| **Alternate Key** | Candidate key not chosen as primary |
| **Foreign Key** | Attribute(s) referencing primary key of another relation |
| **Composite Key** | Key with multiple attributes |

## 3.3 Relational Algebra

| Operation | Symbol | Description |
|-----------|--------|-------------|
| **Selection** | σ (sigma) | Filter rows: σ_condition(R) |
| **Projection** | π (pi) | Select columns: π_attrs(R) |
| **Union** | ∪ | R ∪ S (must be union-compatible) |
| **Intersection** | ∩ | R ∩ S |
| **Difference** | − | R − S (tuples in R but not S) |
| **Cartesian Product** | × | All combinations of tuples |
| **Join** | ⋈ | Combine related tuples |
| **Natural Join** | ⋈ | Join on common attributes |
| **Division** | ÷ | Tuples in R related to ALL tuples in S |
| **Rename** | ρ (rho) | Rename relation/attributes |

## 3.4 Join Types

| Join | Returns |
|------|---------|
| **INNER JOIN** | Matching rows in both tables |
| **LEFT OUTER JOIN** | All rows from left + matching from right |
| **RIGHT OUTER JOIN** | All rows from right + matching from left |
| **FULL OUTER JOIN** | All rows from both tables |
| **CROSS JOIN** | Cartesian product |
| **SELF JOIN** | Table joined with itself |

---

### MCQs — Section 3

## Q3. Relational algebra operation that selects rows based on a condition is:
A. Projection  
B. Selection  
C. Join  
D. Division

> **Correct Option: B**
> **Explanation:** Selection (σ) = horizontal operation on rows. Projection (π) = vertical operation on columns.

## Q4. The minimum set of attributes that uniquely identifies a tuple is called:
A. Primary Key  
B. Super Key  
C. Candidate Key  
D. Foreign Key

> **Correct Option: C**
> **Explanation:** Candidate key = minimal super key. Primary key is one chosen candidate key.

---

# 💻 MODULE 4: SQL

## 4.1 SQL Categories

| Category | Commands | Purpose |
|----------|----------|---------|
| **DDL** | CREATE, ALTER, DROP, TRUNCATE | Define/modify structure |
| **DML** | SELECT, INSERT, UPDATE, DELETE | Manipulate data |
| **DCL** | GRANT, REVOKE | Access control |
| **TCL** | COMMIT, ROLLBACK, SAVEPOINT | Transaction control |

## 4.2 SELECT Statement Clauses (In Execution Order)

```sql
SELECT columns          -- 6. What to display
FROM table              -- 1. Which table
WHERE condition         -- 2. Filter rows
GROUP BY column         -- 3. Group rows
HAVING group_condition  -- 4. Filter groups
ORDER BY column         -- 5. Sort results
LIMIT n                 -- 7. Limit results
```

## 4.3 Aggregate Functions

| Function | Description |
|----------|-------------|
| COUNT(*) | Number of rows |
| SUM(col) | Sum of values |
| AVG(col) | Average |
| MAX(col) | Maximum value |
| MIN(col) | Minimum value |

## 4.4 Constraints

| Constraint | Meaning |
|------------|---------|
| PRIMARY KEY | Unique + NOT NULL |
| FOREIGN KEY | References PK of another table |
| UNIQUE | No duplicate values |
| NOT NULL | Column cannot be empty |
| CHECK | Custom condition |
| DEFAULT | Default value if not provided |

## 4.5 Important SQL Concepts
- **Subquery:** Query inside another query.
- **Correlated Subquery:** Subquery references outer query's column.
- **View:** Virtual table based on SELECT query.
- **Index:** Data structure for fast lookup.
- **Trigger:** Auto-executes on INSERT/UPDATE/DELETE.
- **Stored Procedure:** Saved SQL code block; reusable.

---

### MCQs — Section 4

## Q5. Which SQL clause is used to filter groups after GROUP BY?
A. WHERE  
B. HAVING  
C. ORDER BY  
D. SELECT

> **Correct Option: B**
> **Explanation:** WHERE filters individual rows; HAVING filters groups (after GROUP BY).

## Q6. DELETE vs TRUNCATE — which can be rolled back?
A. Both can be rolled back  
B. Neither can be rolled back  
C. DELETE can be rolled back; TRUNCATE cannot  
D. TRUNCATE can be rolled back; DELETE cannot

> **Correct Option: C**
> **Explanation:** DELETE is DML — logs each row deletion, can be rolled back. TRUNCATE is DDL — deallocates data pages, cannot be rolled back in most RDBMS.

---

# 🔧 MODULE 5: NORMALIZATION

## 5.1 Normal Forms

| Normal Form | Condition |
|-------------|-----------|
| **1NF** | All attributes are atomic; no repeating groups; each cell has single value |
| **2NF** | 1NF + no partial dependency (no non-key attribute depends on part of composite PK) |
| **3NF** | 2NF + no transitive dependency (non-key attribute doesn't depend on non-key attribute) |
| **BCNF** | For every FD X→Y, X must be a super key (stronger than 3NF) |
| **4NF** | BCNF + no multi-valued dependencies |
| **5NF** | 4NF + no join dependencies |

## 5.2 Functional Dependencies (FD)
- **X → Y:** Knowing X, you can determine Y.
- **Partial Dependency:** A non-key attribute depends on PART of the composite primary key.
- **Transitive Dependency:** A → B → C where A is PK, B is non-key.
- **Armstrong's Axioms:** Rules to derive FDs (Reflexivity, Augmentation, Transitivity).

## 5.3 Normalization Example
```
Employee(EmpID, Name, DeptID, DeptName, ProjectID, ProjectHours)
PK = {EmpID, ProjectID}

Issues:
- DeptName depends on DeptID (partial dependency on EmpID part)
- EmpID, ProjectID → EmpID → DeptID → DeptName (transitive)

2NF: Split into Employee(EmpID, Name, DeptID) + Project(ProjectID, ...) + Works(EmpID, ProjectID, Hours)
3NF: Split Employee into Employee(EmpID, Name, DeptID) + Dept(DeptID, DeptName)
```

---

### MCQs — Section 5

## Q7. A relation is in 2NF if:
A. It has no repeating groups  
B. It is in 1NF and has no partial dependencies  
C. It is in 1NF and has no transitive dependencies  
D. Every non-key attribute is a primary key

> **Correct Option: B**
> **Explanation:** 2NF = 1NF + elimination of partial dependencies (all non-key attributes fully depend on entire PK).

## Q8. BCNF is stricter than 3NF. A relation in BCNF requires:
A. No partial dependencies  
B. No transitive dependencies  
C. For every X→Y, X must be a super key  
D. All attributes to be atomic

> **Correct Option: C**
> **Explanation:** BCNF: for every functional dependency X→Y, X must be a super key. 3NF allows non-super-key X if Y is a prime attribute.

---

# 🔄 MODULE 6: TRANSACTION MANAGEMENT

## 6.1 ACID Properties

| Property | Meaning | Implemented By |
|----------|---------|----------------|
| **Atomicity** | All or nothing | Undo log / Rollback |
| **Consistency** | DB moves from one valid state to another | Constraints, triggers |
| **Isolation** | Transactions don't interfere | Concurrency control (locks) |
| **Durability** | Committed data persists despite failure | Redo log |

## 6.2 Isolation Levels (ANSI SQL)

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|-----------|---------------------|--------------|
| **Read Uncommitted** | ✅ Possible | ✅ Possible | ✅ Possible |
| **Read Committed** | ❌ | ✅ Possible | ✅ Possible |
| **Repeatable Read** | ❌ | ❌ | ✅ Possible |
| **Serializable** | ❌ | ❌ | ❌ |

## 6.3 Concurrency Problems

| Problem | Description |
|---------|-------------|
| **Dirty Read** | Read uncommitted data from another transaction |
| **Non-Repeatable Read** | Same query returns different results within a transaction |
| **Phantom Read** | New rows appear in repeated query (INSERT by another transaction) |
| **Lost Update** | Two transactions update same data; one update is lost |

## 6.4 Locking Protocols
- **Shared Lock (S-Lock):** Multiple readers allowed; no writer.
- **Exclusive Lock (X-Lock):** Only one writer; no other reader/writer.
- **Two-Phase Locking (2PL):** Acquire all locks before releasing any.
  - **Growing phase:** Acquire locks.
  - **Shrinking phase:** Release locks (no new acquire).
- **Strict 2PL:** Hold exclusive locks until commit/abort.
- **Deadlock:** Two transactions wait for each other's lock → detect with wait-for graph.

## 6.5 Recovery Techniques

| Technique | How |
|-----------|-----|
| **Log-based Recovery** | Write-Ahead Log (WAL): log before changing data |
| **Checkpointing** | Periodically save DB state to reduce recovery time |
| **UNDO** | Rollback uncommitted changes |
| **REDO** | Redo committed changes after crash |

---

### MCQs — Section 6

## Q9. Two-Phase Locking (2PL) ensures:
A. Deadlock freedom  
B. Serializability  
C. Both serializability and deadlock freedom  
D. Atomicity

> **Correct Option: B**
> **Explanation:** 2PL ensures serializability (conflict-serializable schedule). It does NOT prevent deadlock.

## Q10. Dirty read anomaly occurs when:
A. A transaction reads the same row twice with different results  
B. A transaction reads data written by an uncommitted transaction  
C. New rows appear in a re-executed query  
D. An update is lost due to concurrent write

> **Correct Option: B**
> **Explanation:** Dirty read = reading uncommitted data that may be rolled back, giving incorrect/inconsistent results.

---

# 🔍 MODULE 7: INDEXING & FILE ORGANIZATION

## 7.1 Index Types

| Index Type | Description |
|------------|-------------|
| **Primary Index** | On ordered file; on ordering key field |
| **Clustering Index** | On non-key ordered field |
| **Secondary Index** | On non-ordering field; may need buckets |
| **Dense Index** | One index entry per data record |
| **Sparse Index** | One entry per block of records |

## 7.2 B+ Tree Index (Most Used)
- Data only at **leaf nodes**; leaf nodes linked for range queries.
- Internal nodes contain only keys for navigation.
- All leaves at same depth (balanced).
- Used in: MySQL InnoDB, PostgreSQL, Oracle.

## 7.3 Hashing
- **Static Hashing:** Fixed number of buckets; overflow with chaining.
- **Dynamic Hashing (Extendible):** Buckets split as needed; adapts to data growth.

## 7.4 File Organization

| Method | Description | Best For |
|--------|-------------|---------|
| **Heap (Unordered)** | Records in any order | Bulk loading |
| **Sequential (Ordered)** | Ordered by key | Range queries, binary search |
| **Hash** | Stored by hash of key | Exact match queries |
| **Clustered** | Related records physically together | Range queries + joins |

---

# 🌍 MODULE 8: DISTRIBUTED DBMS

## 8.1 Distributed Database Concepts
- **Fragmentation:** Divide data across sites.
  - **Horizontal:** Rows divided by condition.
  - **Vertical:** Columns divided by attribute.
  - **Mixed (Hybrid):** Both.
- **Replication:** Copy of data at multiple sites.
  - **Full:** Complete copy everywhere.
  - **Partial:** Selective copy.
- **Transparency:** Users see it as one database (location, replication, fragmentation transparency).

## 8.2 Two-Phase Commit (2PC)
- Protocol to ensure atomicity in distributed transactions.
- **Phase 1 (Prepare):** Coordinator asks all participants to vote COMMIT or ABORT.
- **Phase 2 (Commit):** If all vote COMMIT → commit; else → ABORT all.

## 8.3 CAP Theorem
- Any distributed system can guarantee only 2 of 3:
  - **C**onsistency: All nodes see same data.
  - **A**vailability: System responds to every request.
  - **P**artition Tolerance: System works despite network partition.

| System Type | Prioritizes | Examples |
|-------------|------------|---------|
| CP | Consistency + Partition | HBase, MongoDB (strong mode) |
| AP | Availability + Partition | Cassandra, DynamoDB |
| CA | Consistency + Availability | Traditional RDBMS (single node) |

---

### MCQs — Section 8

## Q11. The CAP theorem states that a distributed system can guarantee:
A. All three: Consistency, Availability, Partition tolerance  
B. Any two of three: Consistency, Availability, Partition tolerance  
C. Only Consistency and Availability  
D. Only Partition tolerance

> **Correct Option: B**
> **Explanation:** Brewer's CAP theorem (2000): A distributed system can provide only 2 of the 3 guarantees simultaneously.

## Q12. In distributed databases, horizontal fragmentation means:
A. Splitting a table by columns  
B. Splitting a table by rows based on a condition  
C. Replicating all data  
D. Distributing indexes

> **Correct Option: B**
> **Explanation:** Horizontal fragmentation = split rows (tuples) based on a predicate (e.g., customer by region).

---

*End of Topic 07 — Database Management Systems*  
*[← Back to Index](README.md)*
