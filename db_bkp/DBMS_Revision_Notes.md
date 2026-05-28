# 📚 DBMS — Complete Revision Notes for Competitive Exams
> **Covers:** GATE | UGC-NET | ISRO | SSC | Banking | PSU Exams  
> **Format:** MCQ-focused | Tables | Diagrams | PYQ-referenced concepts

---

## 📑 Table of Contents

1. [Introduction to DBMS](#1-introduction-to-dbms)
2. [ER Model](#2-er-model)
3. [Relational Model](#3-relational-model)
4. [Relational Algebra & Calculus](#4-relational-algebra--calculus)
5. [SQL](#5-sql)
6. [Normalization](#6-normalization)
7. [Transactions & Concurrency Control](#7-transactions--concurrency-control)
8. [Indexing & Hashing](#8-indexing--hashing)
9. [File Organization](#9-file-organization)
10. [Query Processing & Optimization](#10-query-processing--optimization)
11. [Quick-Fire MCQ Facts](#11-quick-fire-mcq-facts)

---

## 1. Introduction to DBMS

### What is DBMS?
A **Database Management System** is software that manages data by providing an interface between the database and users/applications. It ensures data is consistently organized and remains accessible.

### DBMS vs. File System — Key Differences

| Feature | File System | DBMS |
|---|---|---|
| Data Redundancy | High | Minimal (controlled) |
| Data Inconsistency | High | Low |
| Data Sharing | Difficult | Easy |
| Concurrency Control | Not supported | Supported |
| Data Independence | Not provided | Provided |
| Security | Limited | Fine-grained access control |
| Recovery | Manual | Automatic (logs, backups) |
| Query Language | None | SQL / Query languages |

### 3-Level Architecture (ANSI/SPARC) — ⭐ Most Asked

```
┌─────────────────────────────────────┐
│         EXTERNAL LEVEL              │  ← View 1, View 2, View 3
│  (What different users see)         │     (User Views)
├─────────────────────────────────────┤
│         CONCEPTUAL LEVEL            │  ← Logical structure of
│  (What data is stored & relations)  │     entire database
├─────────────────────────────────────┤
│         INTERNAL LEVEL              │  ← Physical storage
│  (How data is physically stored)    │     (Indexes, pointers)
└─────────────────────────────────────┘
```

### Data Independence

| Type | Definition | Example |
|---|---|---|
| **Physical Data Independence** | Change internal level without affecting conceptual level | Change file organization (heap → indexed) without changing schema |
| **Logical Data Independence** | Change conceptual level without affecting external level | Add a new table/attribute without changing existing views |

> **PYQ Tip:** Logical data independence is **harder to achieve** than physical.

### DBMS Roles

| Role | Responsibilities |
|---|---|
| DBA (Database Administrator) | Schema definition, storage structure, access authorization, performance tuning |
| Application Developer | Writes programs using DML |
| End User | Queries and updates data |

### Database Languages

| Language | Full Form | Purpose |
|---|---|---|
| **DDL** | Data Definition Language | CREATE, DROP, ALTER, TRUNCATE |
| **DML** | Data Manipulation Language | SELECT, INSERT, UPDATE, DELETE |
| **DCL** | Data Control Language | GRANT, REVOKE |
| **TCL** | Transaction Control Language | COMMIT, ROLLBACK, SAVEPOINT |

> **PYQ Note:** SELECT is DML (not DDL). TRUNCATE is DDL; DELETE is DML.

---

## 2. ER Model

### Components of ER Diagram

| Component | Symbol | Description |
|---|---|---|
| **Entity** | Rectangle | Object that exists (e.g., Student, Book) |
| **Weak Entity** | Double Rectangle | Depends on strong entity (no key of own) |
| **Attribute** | Ellipse | Property of entity |
| **Key Attribute** | Underlined Ellipse | Uniquely identifies entity |
| **Multivalued Attribute** | Double Ellipse | Can have multiple values (e.g., Phone) |
| **Derived Attribute** | Dashed Ellipse | Derived from another attribute (e.g., Age from DOB) |
| **Composite Attribute** | Ellipse with child ellipses | Can be divided (e.g., Name → First, Last) |
| **Relationship** | Diamond | Association between entities |
| **Weak Relationship** | Double Diamond | Relates weak entity to strong entity |

### ER Diagram Example

```
[STUDENT]────────◇ ENROLLS ◇────────[COURSE]
  |  (Key: S_ID)     ↑           (Key: C_ID)
  |               (Attributes:
  |                Enroll_Date)
  |
  ├── S_ID (key)
  ├── Name (composite → First, Last)
  ├── Phone (multivalued)
  └── Age (derived from DOB)
```

### Cardinality Ratios — ⭐ Heavily Tested

```
ONE-TO-ONE (1:1)
  A ───── R ───── B
  Each A associates with one B and vice versa

ONE-TO-MANY (1:N)
  A ───── R ═════ B
  One A can associate with many B, but each B with only one A

MANY-TO-ONE (N:1)
  A ═════ R ───── B

MANY-TO-MANY (M:N)
  A ═════ R ═════ B
```

### Participation Constraints

| Constraint | Notation | Meaning |
|---|---|---|
| **Total Participation** | Double line (═) | Every entity in set MUST participate |
| **Partial Participation** | Single line (─) | Some entities may not participate |

### Mapping ER to Relational Tables

| ER Construct | Table Mapping Rule |
|---|---|
| Strong Entity | One table with attributes; PK = key attribute |
| Weak Entity | Table with PK = weak entity key + strong entity PK (composite) |
| 1:1 Relationship | Merge into one table OR add FK on either side |
| 1:N Relationship | Add FK in the "many" side table |
| M:N Relationship | Create a separate relationship table with both PKs |
| Multivalued Attribute | Create a separate table |
| Composite Attribute | Store only the component attributes |
| Derived Attribute | Generally **not stored** (computed when needed) |

> **PYQ Formula:** For a relation with M:N, **minimum tables needed = number of entities + number of M:N relationships**

### Specialization vs. Generalization

| Concept | Direction | Description |
|---|---|---|
| **Generalization** | Bottom-Up | Combine multiple lower entities into higher (e.g., CAR + TRUCK → VEHICLE) |
| **Specialization** | Top-Down | Divide higher entity into lower sub-types (e.g., EMPLOYEE → MANAGER, CLERK) |
| **Aggregation** | — | Treating a relationship as an entity (to relate with another entity) |

---

## 3. Relational Model

### Key Concepts

| Term | Definition |
|---|---|
| **Relation** | A table with rows and columns |
| **Tuple** | A row (one record) |
| **Attribute** | A column |
| **Domain** | Set of allowed values for an attribute |
| **Degree** | Number of attributes (columns) in a relation |
| **Cardinality** | Number of tuples (rows) in a relation |
| **Schema** | Structure/design of the relation (name + attributes) |
| **Instance** | Actual data at a given time |

### Keys — ⭐ Most Asked Topic

| Key | Definition | Example |
|---|---|---|
| **Super Key** | Any set of attributes that uniquely identifies a tuple | {S_ID}, {S_ID, Name}, {S_ID, Name, Age} |
| **Candidate Key** | Minimal super key (no subset is also a super key) | {S_ID}, {Email} |
| **Primary Key** | Chosen candidate key; cannot be NULL | {S_ID} |
| **Alternate Key** | Candidate keys not chosen as primary key | {Email} |
| **Foreign Key** | Attribute that references PK of another (or same) table | Dept_ID in EMPLOYEE refs DEPARTMENT |
| **Composite Key** | Key made of multiple attributes | {Student_ID, Course_ID} |

```
Super Key ⊇ Candidate Key ⊇ Primary Key

All Candidate Keys are Super Keys.
Not all Super Keys are Candidate Keys.
```

### Integrity Constraints

| Constraint | Rule |
|---|---|
| **Domain Constraint** | Attribute value must be in the defined domain |
| **Entity Integrity** | Primary key cannot be NULL |
| **Referential Integrity** | Foreign key value must match PK value in referenced table OR be NULL |
| **Key Constraint** | Primary key value must be unique |

### Referential Integrity Actions

| Action on Parent | Effect on Child |
|---|---|
| **CASCADE** | Delete/Update child rows matching deleted/updated parent |
| **SET NULL** | Set FK in child to NULL |
| **SET DEFAULT** | Set FK in child to default value |
| **RESTRICT / NO ACTION** | Prevent delete/update if child rows exist |

---

## 4. Relational Algebra & Calculus

### Relational Algebra Operators — ⭐ Heavily Tested in GATE

#### Basic Operators

| Operator | Symbol | Description | Example |
|---|---|---|---|
| **Select** | σ (sigma) | Filters rows based on condition | σ(Age>20)(Student) |
| **Project** | π (pi) | Selects specific columns | π(Name, Age)(Student) |
| **Union** | ∪ | All tuples in R or S (removes duplicates) | R ∪ S |
| **Intersection** | ∩ | Tuples in both R and S | R ∩ S |
| **Difference** | − | Tuples in R but not in S | R − S |
| **Cartesian Product** | × | All combinations of tuples | R × S |
| **Rename** | ρ (rho) | Renames relation or attributes | ρ(NewName)(R) |

#### Derived Operators

| Operator | Symbol | Description |
|---|---|---|
| **Natural Join** | ⋈ | Join on common attributes; removes duplicate columns |
| **Equijoin** | ⋈(condition) | Join with equality condition |
| **Left Outer Join** | ⟕ | All rows from left + matching from right (NULL for non-matching) |
| **Right Outer Join** | ⟖ | All rows from right + matching from left |
| **Full Outer Join** | ⟗ | All rows from both, NULL for non-matching |
| **Division** | ÷ | R ÷ S → tuples in R that match ALL tuples in S |
| **Semijoin** | ⋉ | Keeps rows from R that have a match in S (no S attributes) |

### Key Properties

| Property | Details |
|---|---|
| Union Compatibility | R and S must have same number of attributes with compatible domains |
| Natural Join result size | Between max(|R|,|S|) and |R|×|S| |
| If R has m tuples, S has n tuples | R × S has m×n tuples, degree = deg(R) + deg(S) |
| σ(c1 AND c2)(R) | = σ(c1)(σ(c2)(R)) |
| π(A)(π(A,B)(R)) | = π(A)(R) |

### Relational Calculus

| Type | Variable | Example |
|---|---|---|
| **Tuple Relational Calculus (TRC)** | Variable is a tuple | { t \| t ∈ Employee ∧ t.Salary > 50000 } |
| **Domain Relational Calculus (DRC)** | Variable is a domain value | { ⟨name, age⟩ \| ∃id (Employee(id, name, age) ∧ age > 25) } |

> **Safe Expression:** A calculus expression is safe if it is guaranteed to produce a finite result.
> **Codd's Theorem:** Relational Algebra = Safe TRC = Safe DRC (all are equivalent in expressive power)

---

## 5. SQL

### DDL Commands

```sql
CREATE TABLE Employee (
    EmpID   INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    DeptID  INT REFERENCES Department(DeptID) ON DELETE CASCADE,
    Salary  DECIMAL(10,2) DEFAULT 0,
    Age     INT CHECK (Age >= 18)
);

ALTER TABLE Employee ADD COLUMN Email VARCHAR(100);
ALTER TABLE Employee DROP COLUMN Age;
ALTER TABLE Employee MODIFY Salary DECIMAL(12,2);

DROP TABLE Employee;          -- Removes table + data
TRUNCATE TABLE Employee;      -- Removes data, keeps structure (DDL, cannot rollback in most DBs)
```

### DML Commands

```sql
INSERT INTO Employee VALUES (1, 'Alice', 10, 75000);
INSERT INTO Employee (EmpID, Name) VALUES (2, 'Bob');

UPDATE Employee SET Salary = Salary * 1.10 WHERE DeptID = 10;

DELETE FROM Employee WHERE EmpID = 1;

SELECT Name, Salary
FROM Employee
WHERE DeptID = 10
ORDER BY Salary DESC;
```

### SQL Clauses & Execution Order — ⭐ PYQ Frequently Asked

```
Logical Order of Execution:

1. FROM        → Identify tables
2. JOIN        → Combine tables
3. WHERE       → Filter rows (before grouping)
4. GROUP BY    → Group rows
5. HAVING      → Filter groups (after grouping)
6. SELECT      → Choose columns
7. DISTINCT    → Remove duplicates
8. ORDER BY    → Sort results
9. LIMIT/TOP   → Limit rows
```

### WHERE vs. HAVING

| Clause | Used With | Filters | Can Use Aggregates? |
|---|---|---|---|
| **WHERE** | Before GROUP BY | Individual rows | No |
| **HAVING** | After GROUP BY | Groups | Yes |

### Aggregate Functions

| Function | Description |
|---|---|
| `COUNT(*)` | Count all rows including NULLs |
| `COUNT(col)` | Count non-NULL values |
| `SUM(col)` | Sum of non-NULL values |
| `AVG(col)` | Average of non-NULL values |
| `MAX(col)` | Maximum value |
| `MIN(col)` | Minimum value |

> **PYQ Tip:** `COUNT(*)` ≠ `COUNT(column)` — The latter ignores NULLs.

### JOINs Summary

| JOIN Type | Result |
|---|---|
| `INNER JOIN` | Only matching rows from both tables |
| `LEFT JOIN` | All rows from left + matching from right (NULL if no match) |
| `RIGHT JOIN` | All rows from right + matching from left (NULL if no match) |
| `FULL OUTER JOIN` | All rows from both tables |
| `CROSS JOIN` | Cartesian product (no condition) |
| `SELF JOIN` | Table joined with itself |
| `NATURAL JOIN` | Auto-join on same-name columns; removes duplicate columns |

### Subqueries

```sql
-- Correlated Subquery (re-executes for each row)
SELECT Name FROM Employee E1
WHERE Salary > (SELECT AVG(Salary) FROM Employee E2 WHERE E1.DeptID = E2.DeptID);

-- Non-correlated (executes once)
SELECT Name FROM Employee WHERE DeptID IN (SELECT DeptID FROM Department WHERE Location = 'NYC');
```

### NULL Handling — ⭐ Common Trap in MCQs

| Expression | Result |
|---|---|
| `NULL = NULL` | NULL (not TRUE) |
| `NULL != NULL` | NULL |
| `NULL + 5` | NULL |
| `NULL OR TRUE` | TRUE |
| `NULL AND FALSE` | FALSE |
| `NULL AND TRUE` | NULL |
| `IS NULL` | Use to check for NULL |
| `COALESCE(a, b, c)` | Returns first non-NULL value |

### Views

```sql
CREATE VIEW HighEarners AS
SELECT Name, Salary FROM Employee WHERE Salary > 80000;

-- Updatable Views: Views on single table with no aggregates/DISTINCT/GROUP BY/HAVING
-- Non-updatable: Contains JOINs, aggregates, DISTINCT, GROUP BY
```

### Constraints Summary

| Constraint | Description |
|---|---|
| `PRIMARY KEY` | Unique + NOT NULL |
| `UNIQUE` | Unique values (NULLs may be allowed — depends on DBMS) |
| `NOT NULL` | Cannot store NULL |
| `CHECK` | Custom condition |
| `DEFAULT` | Default value if none provided |
| `FOREIGN KEY` | Referential integrity |

---

## 6. Normalization

### Why Normalize?
To eliminate **data redundancy** and prevent **update anomalies** (Insertion, Deletion, Update anomalies).

### Functional Dependency (FD) — ⭐ Core Concept

```
X → Y  means "X functionally determines Y"
       (if two tuples have the same X value, they must have the same Y value)

Types:
- Trivial FD:    X → Y where Y ⊆ X     (e.g., {A,B} → {A})
- Non-Trivial:   X → Y where Y ⊄ X
- Fully Functional FD: Y depends on X but NOT on any proper subset of X
- Partial FD:    Y depends on a PROPER SUBSET of X
- Transitive FD: X → Y and Y → Z, but Y ⊄→ X  ⟹  X → Z (transitively)
```

### Closure of FDs

```
FD Set: {A → B, B → C}
Closure of A (A+) = {A, B, C}   → A is a candidate key if A+ = all attributes

Steps to find A+:
1. Start with {A}
2. For each FD X → Y, if X ⊆ current closure → add Y
3. Repeat until no change
```

### Armstrong's Axioms (Rules of Inference)

| Rule | Statement |
|---|---|
| **Reflexivity** | If Y ⊆ X, then X → Y |
| **Augmentation** | If X → Y, then XZ → YZ |
| **Transitivity** | If X → Y and Y → Z, then X → Z |
| **Union** | If X → Y and X → Z, then X → YZ (derived) |
| **Decomposition** | If X → YZ, then X → Y and X → Z (derived) |
| **Pseudotransitivity** | If X → Y and WY → Z, then WX → Z (derived) |

> Armstrong's Axioms are **Sound** (only valid FDs) and **Complete** (derive all valid FDs).

### Normal Forms — ⭐ Most Tested Topic

```
Unnormalized
    ↓
   1NF  ← Eliminate repeating groups / multivalued attributes
    ↓
   2NF  ← Eliminate Partial Dependencies (FD on part of composite PK)
    ↓
   3NF  ← Eliminate Transitive Dependencies
    ↓
  BCNF  ← Every determinant must be a Candidate Key
    ↓
   4NF  ← Eliminate Multi-Valued Dependencies (MVDs)
    ↓
   5NF  ← Eliminate Join Dependencies
```

### Normal Forms — Detailed Comparison

| NF | Requirement | Anomaly Removed |
|---|---|---|
| **1NF** | Atomic values; no repeating groups; each row is unique | Basic redundancy |
| **2NF** | In 1NF + No partial dependencies (non-key attribute depends on WHOLE key) | Partial dependency |
| **3NF** | In 2NF + No transitive dependencies (non-key → non-key) | Transitive dependency |
| **BCNF** | In 3NF + For every FD X → Y, X must be a super key | All FD anomalies |
| **4NF** | In BCNF + No non-trivial multivalued dependencies | MVD anomalies |
| **5NF** | In 4NF + No join dependencies | Lossless join anomalies |

> **Key Distinction:**  
> - **3NF** allows X → Y if Y is a prime attribute (part of a candidate key) — **lossless + dependency-preserving** decomposition always possible  
> - **BCNF** requires X to be a super key — always **lossless** but may NOT preserve all dependencies  
> **BCNF is stricter than 3NF**

### Example: 1NF → BCNF

```
Original: STUDENT_COURSE(S_ID, S_Name, C_ID, C_Name, Grade, Instructor)

FDs: 
  S_ID → S_Name
  C_ID → C_Name, Instructor
  {S_ID, C_ID} → Grade

Issues:
  - S_Name depends on S_ID (partial dep) → violates 2NF
  - C_Name depends on C_ID (partial dep) → violates 2NF

Decompose to 2NF:
  STUDENT(S_ID, S_Name)
  COURSE(C_ID, C_Name, Instructor)
  ENROLLMENT(S_ID, C_ID, Grade)

Check 3NF: No transitive dependencies → Already in 3NF and BCNF
```

### Decomposition Properties

| Property | Description |
|---|---|
| **Lossless Join** | Joining decomposed relations gives back the original relation exactly |
| **Dependency Preserving** | All original FDs can be verified without joining relations |

```
Test for Lossless Join (2-relation decomposition):
R decomposed into R1 and R2 is lossless if:
  (R1 ∩ R2) → R1   OR   (R1 ∩ R2) → R2
i.e., the common attributes form a super key of R1 or R2
```

### Canonical Cover (Minimal Cover)

A canonical cover Fc of F is a minimal set of FDs equivalent to F:
1. No FD in Fc has a redundant attribute on LHS (extraneous attribute)
2. No FD in Fc is redundant
3. RHS of each FD has exactly one attribute

### Multi-Valued Dependencies (4NF)

```
X →→ Y  (X multi-determines Y)
Means: for each X value, the set of Y values is independent of other attributes Z

Example: EMPLOYEE(EmpID, Skill, Language)
  EmpID →→ Skill     (an employee can have multiple skills)
  EmpID →→ Language  (an employee can speak multiple languages)
→ Violates 4NF → Decompose into:
  EMP_SKILL(EmpID, Skill)
  EMP_LANG(EmpID, Language)
```

---

## 7. Transactions & Concurrency Control

### Transaction Properties — ACID ⭐

| Property | Description | Example |
|---|---|---|
| **Atomicity** | All or nothing — transaction completes fully or not at all | Transfer: debit + credit must both succeed |
| **Consistency** | Transaction brings DB from one valid state to another | Sum of accounts remains same after transfer |
| **Isolation** | Concurrent transactions don't interfere with each other | T1 doesn't see T2's uncommitted changes |
| **Durability** | Once committed, changes persist even after system failure | Written to disk/log |

### Transaction States

```
┌──────────┐     BEGIN     ┌──────────┐    ALL OPS     ┌──────────────┐
│  INITIAL  │ ─────────────▶│  ACTIVE  │ ──────────────▶│  PARTIALLY   │
└──────────┘               └──────────┘                │  COMMITTED   │
                                │                       └──────┬───────┘
                                │ FAIL                         │
                                ▼                    WRITE TO  │ DISK OK
                           ┌──────────┐               LOG      ▼
                           │  FAILED  │──────────▶ ┌──────────────┐
                           └──────────┘  ROLLBACK  │  COMMITTED   │
                                │                  └──────────────┘
                                ▼
                          ┌──────────┐
                          │ ABORTED  │
                          └──────────┘
```

### Concurrency Problems — ⭐ All 4 Must be Memorized

| Problem | Description | Example |
|---|---|---|
| **Dirty Read** | T2 reads data written by T1 that hasn't committed yet; T1 aborts | T1 writes X=50, T2 reads X=50, T1 rolls back → T2 has wrong data |
| **Non-Repeatable Read** | T1 reads same data twice, gets different values because T2 updated it | T1 reads X=10, T2 updates X=20 & commits, T1 reads X=20 |
| **Phantom Read** | T1 re-executes a query, gets different set of rows because T2 inserted/deleted | T1 counts rows=5, T2 inserts a row, T1 counts again → 6 |
| **Lost Update** | T1 and T2 both read X, both update X; T1's update is overwritten by T2 | T1: X=X+10; T2: X=X+20 → if X=100, result should be 130 but may be 120 |

### Schedules

| Type | Definition |
|---|---|
| **Serial Schedule** | Transactions execute one after another (no interleaving) — always consistent |
| **Serializable Schedule** | Equivalent to some serial schedule — correct concurrent execution |
| **Conflict Serializable** | Can be converted to serial by swapping non-conflicting operations |
| **View Serializable** | Equivalent in view (reads initial values, reads same written values, writes same final value) |

> **Conflict Serializable ⊆ View Serializable ⊆ Serializable**

### Conflicting Operations
Two operations **conflict** if:
1. They belong to **different transactions**
2. They access the **same data item**
3. At least **one is a WRITE**

### Precedence Graph (Conflict Serializability Test)

```
Algorithm:
1. Create a node for each transaction
2. For each conflict (Ti writes, Tj reads later → Ti → Tj edge)
3. If graph has NO CYCLE → Schedule is Conflict Serializable
4. If CYCLE exists → Not conflict serializable
```

### Isolation Levels vs. Concurrency Problems

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | Not Possible | Possible | Possible |
| **REPEATABLE READ** | Not Possible | Not Possible | Possible |
| **SERIALIZABLE** | Not Possible | Not Possible | Not Possible |

> **Ordering:** SERIALIZABLE > REPEATABLE READ > READ COMMITTED > READ UNCOMMITTED  
> More isolation = less concurrency (performance trade-off)

### Lock-Based Protocols

| Lock Type | Notation | Compatibility |
|---|---|---|
| **Shared Lock (S)** | read-lock | Multiple transactions can hold S-lock simultaneously |
| **Exclusive Lock (X)** | write-lock | Only ONE transaction at a time |

**Lock Compatibility Matrix:**

|  | S | X |
|---|---|---|
| **S** | ✅ Compatible | ❌ Not Compatible |
| **X** | ❌ Not Compatible | ❌ Not Compatible |

### Two-Phase Locking (2PL) — ⭐

```
                  Lock Point
                      ↓
Growing Phase  ──────────────  Shrinking Phase
 (only acquire)               (only release)

Rule: No new lock can be acquired after the first lock is released.

Types:
- Basic 2PL: Guarantees conflict serializability (but NOT deadlock-free)
- Strict 2PL: All exclusive locks released only after COMMIT/ABORT
- Rigorous 2PL: ALL locks released only after COMMIT/ABORT
- Conservative 2PL: Acquire ALL locks before transaction starts (deadlock-free)
```

> **2PL guarantees serializability but does NOT prevent deadlock.**

### Deadlock

| Concept | Description |
|---|---|
| **Deadlock** | Two or more transactions waiting for each other's locks indefinitely |
| **Detection** | Wait-for graph: cycle = deadlock |
| **Prevention** | Wait-Die (older waits, younger aborts) / Wound-Wait (older wounds younger) |
| **Avoidance** | Banker's algorithm |
| **Recovery** | Abort one or more transactions (victim selection) |

**Wait-Die vs. Wound-Wait:**

| Scheme | Ti older, Tj younger | Ti younger, Tj older |
|---|---|---|
| **Wait-Die** (non-preemptive) | Ti waits | Ti dies (aborts) |
| **Wound-Wait** (preemptive) | Ti wounds Tj (Tj aborts) | Ti waits |

> **Memory trick:** In Wait-Die, older **waits** or younger **dies**. In Wound-Wait, older **wounds**, younger **waits**.

### Timestamp-Based Protocols

Each transaction gets a timestamp (TS) when it starts. Older timestamp = higher priority.

| Rule | Condition | Action |
|---|---|---|
| **Read Rule** | If TS(Ti) < W-TS(X) → Ti reads outdated value | Abort & restart Ti |
| **Read Rule** | If TS(Ti) ≥ W-TS(X) | Allow read; update R-TS(X) = max(R-TS(X), TS(Ti)) |
| **Write Rule** | If TS(Ti) < R-TS(X) → value already read by newer trans | Abort & restart Ti |
| **Write Rule** | If TS(Ti) < W-TS(X) → value already written by newer trans | Abort (Thomas Write Rule: skip the write) |
| **Write Rule** | Otherwise | Perform write; update W-TS(X) = TS(Ti) |

### Recovery Concepts

| Concept | Description |
|---|---|
| **Log / Journal** | Sequential record of all transaction operations |
| **Undo** | Reverse uncommitted/failed transactions |
| **Redo** | Re-apply committed transactions after crash |
| **Checkpoint** | Point in log where committed transactions are confirmed written to disk |
| **WAL (Write-Ahead Log)** | Log record must be written BEFORE the data page is written to disk |
| **Shadow Paging** | Maintain shadow page table; on commit, shadow becomes current |

---

## 8. Indexing & Hashing

### Why Indexing?
Reduce I/O operations when searching for records. Without index → full table scan.

### Types of Indices

| Type | Description |
|---|---|
| **Primary Index** | Built on **ordered** file on the **ordering key field** (unique, one entry per block) |
| **Clustering Index** | Built on **ordered** file on a **non-key ordering field** (one entry per distinct value) |
| **Secondary Index** | Built on **non-ordering** field; file may or may not be ordered on this field |
| **Dense Index** | One index entry for **every** record |
| **Sparse Index** | Index entry only for some records (e.g., one per block); requires ordered file |

> **Primary/Clustering** = always sparse possible | **Secondary** = always dense

### B-Tree vs. B+ Tree — ⭐ Most Asked

| Feature | B-Tree | B+ Tree |
|---|---|---|
| Data storage | In ALL nodes (internal + leaf) | Only in **LEAF nodes** |
| Internal nodes | Store keys AND data pointers | Store only keys (routing) |
| Leaf nodes | Not linked | Linked as a doubly linked list |
| Search | Can end at any level | Always reaches leaf level |
| Range queries | Less efficient | Highly efficient (traverse leaf chain) |
| Height | Can be less (data may be in internal node) | Usually slightly more height |
| Used in | Rarely in DBMS | **Most DBMS use B+ Tree** |

### B+ Tree Properties

```
Order m B+ Tree:
- Each internal node has at most m children
- Each internal node (except root) has at least ⌈m/2⌉ children
- Root has at least 2 children (if not a leaf)
- All leaves are at same level
- Leaf nodes store actual data pointers

Search: O(log_m N) — N = number of records
Insert: O(log_m N) with possible splits
Delete: O(log_m N) with possible merges
```

### Hashing

| Type | Description | Collision Handling |
|---|---|---|
| **Static Hashing** | Fixed number of buckets; h(K) = K mod M | Open Addressing, Chaining |
| **Dynamic Hashing (Extendible)** | Bucket size grows/shrinks dynamically | Directory doubling, local/global depth |
| **Linear Hashing** | Splits one bucket at a time (no directory) | — |

**Collision Resolution:**

| Method | Description |
|---|---|
| **Open Addressing / Linear Probing** | Find next empty slot in same table |
| **Quadratic Probing** | h(K,i) = h(K) + i² mod M |
| **Double Hashing** | h(K,i) = h1(K) + i × h2(K) mod M |
| **Chaining** | Each bucket has a linked list of records |

### When to Use Index vs. Hashing

| Operation | Best Structure |
|---|---|
| Point lookup (equality) | Hashing |
| Range query | B+ Tree |
| Ordering | B+ Tree |
| Frequently updated | Hashing (simpler maintenance) |

---

## 9. File Organization

### Types of File Organization

| Organization | Description | Best For |
|---|---|---|
| **Heap (Unordered)** | Records in any order (insertion order) | Frequent inserts, full scans |
| **Sequential (Ordered)** | Records sorted by a key field | Range queries, ordered access |
| **Hashed** | Records placed based on hash of key | Equality searches |
| **Clustered** | Records physically grouped by value | Range queries on cluster key |
| **ISAM** | Indexed Sequential Access Method; static index | Older systems |

### Cost Comparison (for N blocks)

| Operation | Heap | Ordered | Hashed |
|---|---|---|---|
| **Search (exact)** | N/2 (avg) | log₂ N | ~1 |
| **Search (range)** | N | log₂ N + output | N |
| **Insert** | 1 (at end) | log₂ N + N/2 | ~1 |
| **Delete** | N/2 (find) + 1 | log₂ N + N/2 | ~1 |

---

## 10. Query Processing & Optimization

### Steps in Query Processing

```
SQL Query
    ↓
PARSER & TRANSLATOR
    ↓
Relational Algebra Expression (Parse Tree)
    ↓
QUERY OPTIMIZER
    ↓
Execution Plan (Optimal)
    ↓
EXECUTION ENGINE
    ↓
Result
```

### Heuristic Optimization Rules

| Rule | Benefit |
|---|---|
| **Push σ (select) down** as early as possible | Reduce tuples early |
| **Push π (project) down** | Reduce attributes early |
| **Perform most restrictive σ first** | Minimizes intermediate results |
| **Avoid Cartesian product** (prefer joins) | Drastically reduces size |
| **Pipelining** — don't store intermediate results | Reduces disk I/O |

### Join Algorithms — ⭐ GATE Topic

| Algorithm | Cost (I/O) | Best For |
|---|---|---|
| **Nested Loop Join** | n_R × n_S blocks | Small relations, no index |
| **Block Nested Loop Join** | n_R + (n_R/B-2) × n_S | Better; exploits buffer |
| **Index Nested Loop Join** | n_R + n_R × (index lookup cost) | When index exists on S |
| **Sort-Merge Join** | Sort(R) + Sort(S) + n_R + n_S | Both tables already sorted |
| **Hash Join** | 3(n_R + n_S) | Large tables, equality join |

> Notation: n_R = number of blocks in R, B = buffer size in blocks

### Equivalence Rules for Query Optimization

```
σ(c1 AND c2)(R)   ≡   σ(c1)(σ(c2)(R))           [Selection Cascade]
σ(c)(R ⋈ S)       ≡   σ(c)(R) ⋈ S                [Push selection into join]
π(L)(R ⋈ S)       ≡   π(L1)(R) ⋈ π(L2)(S)        [Push projection into join]
(R ⋈ S) ⋈ T       ≡   R ⋈ (S ⋈ T)                [Associativity]
R ⋈ S             ≡   S ⋈ R                       [Commutativity]
```

---

## 11. Quick-Fire MCQ Facts

### ⭐ High-Yield Facts for Exams

| # | Fact |
|---|---|
| 1 | **Relation in DBMS is a set of tuples** — no duplicate rows, no ordering |
| 2 | **NULL ≠ 0 ≠ empty string** — NULL represents unknown/missing value |
| 3 | **Primary key cannot be NULL; Unique key can have one NULL (in most DBMS)** |
| 4 | **BCNF ⊂ 3NF** — Every BCNF relation is in 3NF, but not vice versa |
| 5 | **2PL guarantees serializability but NOT deadlock prevention** |
| 6 | **Strict 2PL prevents cascading rollbacks (no dirty reads)** |
| 7 | **B+ tree is preferred over B-tree for DBMS indexing** |
| 8 | **All Candidate Keys are Super Keys but not all Super Keys are Candidate Keys** |
| 9 | **For n-ary relation: SELECT reduces rows; PROJECT reduces columns** |
| 10 | **A relation R(A,B,C) where A→B, B→C is in 2NF but not 3NF (transitive dep)** |
| 11 | **Lossless decomposition ≠ Dependency-preserving decomposition** |
| 12 | **TRUNCATE is DDL (cannot be rolled back in most DBMS); DELETE is DML** |
| 13 | **Codd's 12 rules define a fully relational DBMS** |
| 14 | **E.F. Codd proposed the Relational Model** |
| 15 | **Serializability: Conflict Serializable ⊆ View Serializable** |
| 16 | **Thomas Write Rule: a write by Ti is ignored if TS(Ti) < W-TS(X)** |
| 17 | **HAVING clause uses aggregate functions; WHERE does NOT** |
| 18 | **Natural Join = Equijoin with duplicate column removed** |
| 19 | **Degree of relation = number of attributes; Cardinality = number of tuples** |
| 20 | **In ER: double rectangle = weak entity; double diamond = identifying relationship** |
| 21 | **DRC and TRC are non-procedural; Relational Algebra is procedural** |
| 22 | **GRANT and REVOKE are DCL commands** |
| 23 | **Cascading rollback occurs when T1 aborts and T2 (which read T1's data) must also abort** |
| 24 | **WAL (Write-Ahead Logging): log before data page write to disk** |
| 25 | **For a relation with n attributes, maximum number of super keys = 2^n - 1** |
| 26 | **Semi-join reduces communication cost in distributed databases** |
| 27 | **OLTP = high transactions, operational; OLAP = analytical, historical, data warehouse** |
| 28 | **In SQL, GROUP BY must include all non-aggregate SELECT columns** |
| 29 | **EXISTS is faster than IN when subquery returns large result set** |
| 30 | **Hash join cannot be used for non-equality joins (e.g., range joins)** |

### Important Formulas

| Formula | Description |
|---|---|
| Max super keys for n attributes | $2^n - 1$ |
| Number of tuples in R × S | $\|R\| \times \|S\|$ |
| Degree of R × S | $\text{deg}(R) + \text{deg}(S)$ |
| B+ tree height | $\lceil \log_{\lceil m/2 \rceil} N \rceil$ to $\lceil \log_m N \rceil$ |
| Number of tables after mapping M:N | Entities + M:N relationships (minimum) |
| Lossless test (2 relation) | $(R_1 \cap R_2) \to R_1$ or $(R_1 \cap R_2) \to R_2$ |

### PYQ Concept Mapping

| Exam | Frequently Asked Topics |
|---|---|
| **GATE CS** | Normalization, SQL, Relational Algebra, 2PL, B+ trees, Serializability |
| **UGC-NET** | ER Model, Normalization, SQL, ACID, Keys, FDs |
| **ISRO** | All DB basics, Normalization, SQL joins, Indexing |
| **SSC CGL/CHSL** | Basic DBMS intro, SQL commands (DDL/DML), Keys |
| **Bank PO (IBPS/SBI)** | Basic SQL, Keys, ER concepts, Normalization overview |

---

### SQL Practice — Important Query Patterns

```sql
-- 2nd highest salary
SELECT MAX(Salary) FROM Employee WHERE Salary < (SELECT MAX(Salary) FROM Employee);
-- OR
SELECT Salary FROM Employee ORDER BY Salary DESC LIMIT 1 OFFSET 1;

-- Nth highest salary (n=3)
SELECT Salary FROM Employee e1
WHERE 2 = (SELECT COUNT(DISTINCT Salary) FROM Employee e2 WHERE e2.Salary > e1.Salary);

-- Employees in same department as 'Alice'
SELECT Name FROM Employee WHERE DeptID = (SELECT DeptID FROM Employee WHERE Name = 'Alice');

-- Departments with more than 5 employees
SELECT DeptID, COUNT(*) FROM Employee GROUP BY DeptID HAVING COUNT(*) > 5;

-- Find duplicate records
SELECT Name, COUNT(*) FROM Employee GROUP BY Name HAVING COUNT(*) > 1;

-- Self join (find employees and their managers)
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employee e JOIN Employee m ON e.ManagerID = m.EmpID;
```

---

### Quick Comparison Tables

#### DDL vs DML vs DCL vs TCL

| Category | Commands | Auto-Commit? |
|---|---|---|
| DDL | CREATE, DROP, ALTER, TRUNCATE, RENAME | Yes (implicit commit) |
| DML | SELECT, INSERT, UPDATE, DELETE | No (explicit COMMIT needed) |
| DCL | GRANT, REVOKE | Yes |
| TCL | COMMIT, ROLLBACK, SAVEPOINT | N/A (controls transactions) |

#### DELETE vs TRUNCATE vs DROP

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Rows (filtered) | All rows | Entire table |
| WHERE clause | Yes | No | No |
| Rollback possible | Yes | No (mostly) | No |
| Triggers fired | Yes | No | No |
| Slower/Faster | Slower (logs each row) | Faster (logs page) | Fastest |

#### UNION vs UNION ALL vs INTERSECT vs EXCEPT

| Operator | Result | Duplicates? |
|---|---|---|
| `UNION` | Rows in A OR B | Removes duplicates |
| `UNION ALL` | Rows in A OR B | Keeps duplicates |
| `INTERSECT` | Rows in A AND B | Removes duplicates |
| `EXCEPT` / `MINUS` | Rows in A but NOT in B | Removes duplicates |

---

*Revision notes prepared for competitive exams — GATE, UGC-NET, ISRO, SSC, Banking.*  
*Focus: Conceptual clarity + MCQ-ready summaries.*
