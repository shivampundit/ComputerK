# 🗄️ Subject 4: Database Management Systems (DBMS)
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: SQL, ER model, Normalization, Transactions, Integrity

---

## 📑 Table of Contents
1. [Introduction to DBMS](#1-introduction-to-dbms)
2. [ER Model](#2-er-model)
3. [Relational Model & Keys](#3-relational-model--keys)
4. [SQL — Core Queries](#4-sql--core-queries)
5. [SQL — Joins & Subqueries](#5-sql--joins--subqueries)
6. [Relational Algebra](#6-relational-algebra)
7. [Normalization](#7-normalization)
8. [Transactions & ACID](#8-transactions--acid)
9. [Concurrency Control](#9-concurrency-control)
10. [Database Recovery](#10-database-recovery)
11. [Integrity Constraints](#11-integrity-constraints)
12. [Quick-Fire MCQ Facts](#12-quick-fire-mcq-facts)

---

## 1. Introduction to DBMS

### DBMS vs File System

| Feature | File System | DBMS |
|---|---|---|
| Data Redundancy | High | Controlled/Minimal |
| Data Inconsistency | High | Low |
| Data Sharing | Difficult | Easy |
| Concurrency Control | Not supported | Supported |
| Data Independence | Not provided | Provided |
| Security | Limited | Fine-grained |
| Recovery | Manual | Automatic |
| Query Language | None | SQL |

### 3-Level Architecture (ANSI/SPARC)

```
┌─────────────────────────────────┐
│  EXTERNAL LEVEL (User Views)    │  ← View 1, View 2
├─────────────────────────────────┤
│  CONCEPTUAL LEVEL (Logical)     │  ← Full schema
├─────────────────────────────────┤
│  INTERNAL LEVEL (Physical)      │  ← Storage, indexes
└─────────────────────────────────┘
```

| Level | Describes |
|---|---|
| **External** | What different users/apps see (views) |
| **Conceptual** | Logical structure of entire database |
| **Internal** | Physical storage details |

### Data Independence

| Type | Meaning |
|---|---|
| **Physical DI** | Change physical storage without affecting logical schema |
| **Logical DI** | Change logical schema without affecting user views |

> **Logical DI is harder to achieve** than physical data independence.

### SQL Command Categories

| Category | Commands | Function |
|---|---|---|
| **DDL** | CREATE, ALTER, DROP, TRUNCATE | Define/modify schema |
| **DML** | SELECT, INSERT, UPDATE, DELETE | Manipulate data |
| **DCL** | GRANT, REVOKE | Access control |
| **TCL** | COMMIT, ROLLBACK, SAVEPOINT | Transaction control |

---

## 2. ER Model

### ER Diagram Symbols

| Symbol | Represents |
|---|---|
| **Rectangle** | Entity |
| **Double Rectangle** | Weak Entity |
| **Ellipse** | Attribute |
| **Underlined Ellipse** | Key Attribute |
| **Double Ellipse** | Multivalued Attribute |
| **Dashed Ellipse** | Derived Attribute |
| **Diamond** | Relationship |
| **Double Diamond** | Identifying Relationship (weak entity) |

### ER Diagram Example

```
[STUDENT] ─── ENROLLS ─── [COURSE]
   |                          |
 S_ID(key)                 C_ID(key)
 Name                      C_Name
 {Phone}(multi)            Credits
 Age*(derived)
```

### Cardinality Ratios

| Type | Symbol | Meaning |
|---|---|---|
| **One-to-One (1:1)** | ─── | Each entity related to max 1 other |
| **One-to-Many (1:N)** | ──< | One on left related to many on right |
| **Many-to-Many (M:N)** | >──< | Many on each side |

### Participation Constraints

| Type | Notation | Meaning |
|---|---|---|
| **Total** | Double line (═) | Every entity MUST participate |
| **Partial** | Single line (─) | Some entities may not participate |

### ER to Relational Mapping

| ER Construct | Table Mapping |
|---|---|
| Strong Entity | One table; PK = key attribute |
| Weak Entity | Table with PK = weak key + owner's PK |
| 1:1 Relationship | Add FK to either side |
| 1:N Relationship | Add FK in the "many" side |
| M:N Relationship | Separate junction table with both PKs |
| Multivalued Attribute | Separate table |
| Composite Attribute | Store components directly |
| Derived Attribute | Usually NOT stored |

---

## 3. Relational Model & Keys

### Key Types

| Key | Definition |
|---|---|
| **Super Key** | Set of attributes that uniquely identifies a tuple |
| **Candidate Key** | Minimal super key |
| **Primary Key** | Chosen candidate key; NOT NULL, unique |
| **Alternate Key** | Candidate keys not chosen as PK |
| **Foreign Key** | References PK of another table; ensures referential integrity |
| **Composite Key** | Key with multiple attributes |

```
Super Key ⊇ Candidate Key ⊇ Primary Key

n attributes with 1 candidate key A → Number of super keys = 2^(n-1)
```

### Relation Properties

| Property | Value |
|---|---|
| **Degree** | Number of attributes (columns) |
| **Cardinality** | Number of tuples (rows) |
| **Domain** | Set of valid values for an attribute |

### Referential Integrity Actions

| Action | Effect on Child when Parent Row Deleted |
|---|---|
| **CASCADE** | Delete matching child rows too |
| **SET NULL** | Set FK in child to NULL |
| **SET DEFAULT** | Set FK to default value |
| **RESTRICT / NO ACTION** | Prevent deletion if child rows exist |

---

## 4. SQL — Core Queries

### SQL Execution Order

```
1. FROM       → Identify source tables
2. JOIN       → Combine tables
3. WHERE      → Filter individual rows
4. GROUP BY   → Group rows
5. HAVING     → Filter groups (uses aggregates)
6. SELECT     → Choose columns
7. DISTINCT   → Remove duplicates
8. ORDER BY   → Sort results
9. LIMIT      → Limit rows
```

### Basic DDL

```sql
-- Create Table
CREATE TABLE Employee (
    EmpID   INT PRIMARY KEY,
    Name    VARCHAR(50) NOT NULL,
    DeptID  INT REFERENCES Department(DeptID),
    Salary  DECIMAL(10,2) DEFAULT 0,
    Age     INT CHECK (Age >= 18)
);

-- Modify Table
ALTER TABLE Employee ADD Email VARCHAR(100);
ALTER TABLE Employee DROP COLUMN Age;

-- Remove Table
DROP TABLE Employee;          -- Deletes table + data
TRUNCATE TABLE Employee;      -- Deletes data only (faster)
```

### Basic DML

```sql
-- Insert
INSERT INTO Employee VALUES (1, 'Alice', 10, 75000);
INSERT INTO Employee (EmpID, Name) VALUES (2, 'Bob');

-- Update
UPDATE Employee SET Salary = Salary * 1.10 WHERE DeptID = 10;

-- Delete
DELETE FROM Employee WHERE EmpID = 1;

-- Select
SELECT Name, Salary FROM Employee WHERE Salary > 50000 ORDER BY Salary DESC;
```

### Aggregate Functions

| Function | Description |
|---|---|
| `COUNT(*)` | Count ALL rows (including NULLs) |
| `COUNT(col)` | Count non-NULL values |
| `SUM(col)` | Sum of non-NULL values |
| `AVG(col)` | Average of non-NULL values |
| `MAX(col)` | Maximum value |
| `MIN(col)` | Minimum value |

### GROUP BY and HAVING

```sql
-- Departments with more than 5 employees
SELECT DeptID, COUNT(*) AS EmpCount
FROM Employee
WHERE Age > 25          -- WHERE filters ROWS (before grouping)
GROUP BY DeptID
HAVING COUNT(*) > 5;    -- HAVING filters GROUPS (after grouping)
```

> **Key Difference:**  
> `WHERE` → applied **before** GROUP BY, **cannot** use aggregate functions  
> `HAVING` → applied **after** GROUP BY, **can** use aggregate functions

### NULL Handling in SQL

| Expression | Result |
|---|---|
| `NULL = NULL` | NULL (not TRUE!) |
| `NULL + 5` | NULL |
| `NULL OR TRUE` | TRUE |
| `NULL AND FALSE` | FALSE |
| `IS NULL` | Correct way to check for NULL |
| `COALESCE(a,b,c)` | Returns first non-NULL value |

### SQL Constraints

| Constraint | Purpose |
|---|---|
| `PRIMARY KEY` | Unique + NOT NULL |
| `UNIQUE` | Unique (can have one NULL) |
| `NOT NULL` | Cannot store NULL |
| `CHECK(condition)` | Must satisfy condition |
| `DEFAULT value` | Default if not specified |
| `FOREIGN KEY` | Referential integrity |

### DELETE vs TRUNCATE vs DROP

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Type | DML | DDL | DDL |
| Removes | Rows (can filter) | All rows | Table + data |
| WHERE clause | Yes | No | No |
| Rollback | Yes | No (mostly) | No |
| Triggers | Yes | No | No |
| Speed | Slow | Fast | Fastest |

---

## 5. SQL — Joins & Subqueries

### JOIN Types

| JOIN | Result |
|---|---|
| `INNER JOIN` | Only matching rows from both tables |
| `LEFT JOIN` | All rows from left + matching from right (NULL if no match) |
| `RIGHT JOIN` | All rows from right + matching from left (NULL if no match) |
| `FULL OUTER JOIN` | All rows from both tables |
| `CROSS JOIN` | Cartesian product — every combination |
| `SELF JOIN` | Table joined with itself |
| `NATURAL JOIN` | Auto-join on same-name columns; removes duplicate columns |

```sql
-- Inner Join
SELECT E.Name, D.DeptName
FROM Employee E
INNER JOIN Department D ON E.DeptID = D.DeptID;

-- Left Join (all employees, even those without department)
SELECT E.Name, D.DeptName
FROM Employee E
LEFT JOIN Department D ON E.DeptID = D.DeptID;

-- Self Join (employee and their manager)
SELECT E.Name AS Employee, M.Name AS Manager
FROM Employee E
JOIN Employee M ON E.ManagerID = M.EmpID;
```

### Subqueries

```sql
-- Employees earning more than average
SELECT Name FROM Employee
WHERE Salary > (SELECT AVG(Salary) FROM Employee);

-- Employees in departments located in Mumbai
SELECT Name FROM Employee
WHERE DeptID IN (SELECT DeptID FROM Department WHERE City = 'Mumbai');

-- Correlated subquery (re-evaluates for each row)
SELECT Name FROM Employee E1
WHERE Salary > (SELECT AVG(Salary) FROM Employee E2 WHERE E2.DeptID = E1.DeptID);
```

### UNION, INTERSECT, EXCEPT

| Operator | Result | Duplicates |
|---|---|---|
| `UNION` | Rows in A OR B | Removed |
| `UNION ALL` | Rows in A OR B | Kept |
| `INTERSECT` | Rows in A AND B | Removed |
| `EXCEPT / MINUS` | Rows in A but NOT B | Removed |

### Common SQL Patterns

```sql
-- 2nd highest salary
SELECT MAX(Salary) FROM Employee
WHERE Salary < (SELECT MAX(Salary) FROM Employee);

-- Find duplicates
SELECT Name, COUNT(*) FROM Employee GROUP BY Name HAVING COUNT(*) > 1;

-- Rows in A with no match in B (LEFT ANTI JOIN)
SELECT * FROM A LEFT JOIN B ON A.id = B.id WHERE B.id IS NULL;
```

---

## 6. Relational Algebra

### Basic Operators

| Operator | Symbol | Description |
|---|---|---|
| **Select** | σ (sigma) | Filter rows (equivalent to WHERE) |
| **Project** | π (pi) | Select columns (equivalent to SELECT) |
| **Union** | ∪ | All tuples in R or S (removes duplicates) |
| **Intersection** | ∩ | Tuples in both R and S |
| **Difference** | − | Tuples in R but not in S |
| **Cartesian Product** | × | All combinations of tuples |
| **Rename** | ρ (rho) | Rename relation or attributes |

### Derived Operators

| Operator | Symbol | Description |
|---|---|---|
| **Natural Join** | ⋈ | Join on common attributes; removes duplicate columns |
| **Left Outer Join** | ⟕ | All from left + matching from right (NULLs for non-match) |
| **Right Outer Join** | ⟖ | All from right + matching from left |
| **Full Outer Join** | ⟗ | All from both with NULLs |
| **Division** | ÷ | R ÷ S = tuples in R matching ALL of S (∀ queries) |

### Key Properties

| Property | Details |
|---|---|
| Union compatibility | R and S must have same degree and compatible domains |
| R × S cardinality | |R| × |S| tuples |
| R × S degree | deg(R) + deg(S) |
| σ is commutative | σ(c1)(σ(c2)(R)) = σ(c2)(σ(c1)(R)) |
| Relational Algebra is **procedural** (step-by-step) |  |
| TRC / DRC are **non-procedural** (declarative) |  |

---

## 7. Normalization

### Why Normalize?
Eliminate data **redundancy** and prevent **update anomalies** (Insertion, Deletion, Update).

### Functional Dependency (FD)

```
X → Y  means X functionally determines Y
       (same X value → always same Y value)

Types:
- Trivial FD: Y ⊆ X  (e.g., {A,B} → A)
- Partial FD: Y depends on PART of composite PK
- Transitive FD: X→Y and Y→Z (non-key → non-key → non-key)
- Full FD: Y depends on the WHOLE key
```

### Normal Forms

```
Unnormalized
    ↓  Eliminate repeating groups / non-atomic values
   1NF
    ↓  Eliminate Partial Dependencies
   2NF
    ↓  Eliminate Transitive Dependencies
   3NF
    ↓  Every determinant must be a Candidate Key
  BCNF
    ↓  Eliminate Multi-Valued Dependencies
   4NF
    ↓  Eliminate Join Dependencies
   5NF
```

### Normal Form Requirements

| NF | Requirement |
|---|---|
| **1NF** | All values atomic; no repeating groups |
| **2NF** | In 1NF + No partial dependencies (on whole PK) |
| **3NF** | In 2NF + No transitive dependencies |
| **BCNF** | In 3NF + For every FD X→Y, X is a super key |
| **4NF** | In BCNF + No non-trivial multi-valued dependencies |
| **5NF** | In 4NF + No join dependencies beyond CKs |

### BCNF vs 3NF

| Feature | 3NF | BCNF |
|---|---|---|
| Strictness | Less strict | More strict |
| Exception | Allows X→Y if Y is prime attribute | No exceptions — X must be super key |
| Lossless join | Always possible | Always possible |
| Dependency preserving | Always possible | NOT always possible |

### Normalization Example

```
R(S_ID, S_Name, C_ID, C_Name, Grade, Instructor)
FDs:
  {S_ID, C_ID} → Grade
  S_ID → S_Name
  C_ID → C_Name, Instructor

Issues:
  - S_Name depends on S_ID only (partial dependency) → violates 2NF
  - C_Name, Instructor depend on C_ID only → violates 2NF

Decompose to 2NF/3NF:
  STUDENT(S_ID, S_Name)
  COURSE(C_ID, C_Name, Instructor)
  ENROLLMENT(S_ID, C_ID, Grade)
→ Now in BCNF
```

### Armstrong's Axioms

| Axiom | Rule |
|---|---|
| **Reflexivity** | If Y ⊆ X, then X → Y |
| **Augmentation** | If X → Y, then XZ → YZ |
| **Transitivity** | If X → Y and Y → Z, then X → Z |

### Lossless Decomposition Test

For R decomposed into R1 and R2:
- **Lossless** if: (R1 ∩ R2) → R1 OR (R1 ∩ R2) → R2
- Common attributes must be a super key of at least one decomposed relation

---

## 8. Transactions & ACID

### ACID Properties

| Property | Description | Example |
|---|---|---|
| **Atomicity** | All or nothing | Bank transfer: debit AND credit must both succeed |
| **Consistency** | DB goes from valid state to valid state | Sum of accounts preserved after transfer |
| **Isolation** | Concurrent transactions don't interfere | T1 doesn't see T2's uncommitted changes |
| **Durability** | Committed changes persist after crash | Written to disk; survives power failure |

### Transaction States

```
NEW → ACTIVE → PARTIALLY COMMITTED → COMMITTED
                     ↓
                  FAILED → ABORTED
```

### Concurrency Problems

| Problem | Description |
|---|---|
| **Dirty Read** | T2 reads T1's uncommitted data; T1 aborts → T2 has invalid data |
| **Non-Repeatable Read** | T1 reads X twice; T2 updates X in between → different values |
| **Phantom Read** | T1 re-queries; T2 inserts/deletes rows matching T1's condition → different row set |
| **Lost Update** | T1 and T2 both update same data; one update overwrites the other |

### Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom Read |
|---|---|---|---|
| **READ UNCOMMITTED** | Possible | Possible | Possible |
| **READ COMMITTED** | Not Possible | Possible | Possible |
| **REPEATABLE READ** | Not Possible | Not Possible | Possible |
| **SERIALIZABLE** | Not Possible | Not Possible | Not Possible |

---

## 9. Concurrency Control

### Locking

| Lock Type | Symbol | Compatibility |
|---|---|---|
| **Shared Lock (S)** | read-lock | Multiple S locks allowed simultaneously |
| **Exclusive Lock (X)** | write-lock | Only ONE at a time; incompatible with all |

**Lock Compatibility Matrix:**

| | S | X |
|---|---|---|
| **S** | ✅ | ❌ |
| **X** | ❌ | ❌ |

### Two-Phase Locking (2PL)

```
Phase 1 (Growing): Only ACQUIRE locks (no releasing)
Phase 2 (Shrinking): Only RELEASE locks (no acquiring)

Lock Point = Maximum lock held = end of growing phase
```

- **2PL guarantees conflict serializability**
- **Does NOT prevent deadlocks**
- **Strict 2PL**: Release X locks only after commit/abort → prevents cascading rollbacks

### Schedules & Serializability

| Term | Definition |
|---|---|
| **Serial Schedule** | Transactions execute one after another; always correct |
| **Serializable** | Equivalent to some serial schedule |
| **Conflict Serializable** | Can be made serial by swapping non-conflicting ops |
| **Precedence Graph** | Test for conflict serializability; acyclic = serializable |

### Deadlock Conditions (Coffman's)

1. **Mutual Exclusion**
2. **Hold and Wait**
3. **No Preemption**
4. **Circular Wait**

---

## 10. Database Recovery

### Recovery Techniques

| Technique | Description |
|---|---|
| **Log-Based Recovery** | Write-Ahead Log (WAL): log before data written to disk |
| **Shadow Paging** | Maintain shadow copy; on commit shadow becomes current |
| **UNDO** | Roll back uncommitted transactions after crash |
| **REDO** | Re-apply committed transactions after crash |
| **Checkpoint** | Mark point where all committed data is on disk |

### WAL (Write-Ahead Logging)

> **Rule:** Log record must be written to disk **BEFORE** the corresponding data page.

This ensures:
- **UNDO** possible: Log has pre-update value of aborted transactions
- **REDO** possible: Log has post-update value of committed transactions

---

## 11. Integrity Constraints

### Types of Constraints

| Constraint | Description |
|---|---|
| **Domain Constraint** | Values must belong to attribute's domain |
| **Entity Integrity** | Primary key cannot be NULL |
| **Referential Integrity** | FK must reference existing PK or be NULL |
| **Key Constraint** | PK must be unique |
| **Check Constraint** | Attribute must satisfy a condition |

### Views

```sql
-- Updatable view (single table, no aggregate)
CREATE VIEW HighEarners AS
SELECT Name, Salary FROM Employee WHERE Salary > 80000;

-- NOT updatable (contains GROUP BY / aggregate)
CREATE VIEW DeptAvg AS
SELECT DeptID, AVG(Salary) FROM Employee GROUP BY DeptID;
```

**Non-updatable views:** contain GROUP BY, DISTINCT, aggregates, JOINs, UNION.

---

## 12. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | DDL: CREATE/ALTER/DROP/TRUNCATE; DML: SELECT/INSERT/UPDATE/DELETE |
| 2 | TRUNCATE = DDL (cannot rollback, no WHERE); DELETE = DML |
| 3 | PK = NOT NULL + UNIQUE; UNIQUE can have NULL |
| 4 | FK can be NULL; it references PK of another table |
| 5 | WHERE filters rows; HAVING filters groups (after GROUP BY) |
| 6 | NULL = NULL evaluates to NULL (use IS NULL to check) |
| 7 | ACID: Atomicity, Consistency, Isolation, Durability |
| 8 | Dirty read prevented at READ COMMITTED level |
| 9 | 2PL guarantees serializability but NOT deadlock freedom |
| 10 | Inorder traversal of BST = sorted sequence |
| 11 | 2NF: no partial deps; 3NF: no transitive deps; BCNF: every LHS is super key |
| 12 | BCNF stricter than 3NF; 3NF always dependency-preserving (BCNF may not be) |
| 13 | σ = WHERE (filter rows); π = SELECT (project columns) |
| 14 | Division (÷) answers "for all" queries |
| 15 | E.F. Codd proposed the Relational Model |
| 16 | Peter Chen proposed the ER (Entity-Relationship) Model |
| 17 | Lossless decomposition: common attributes form super key of one relation |
| 18 | COUNT(*) counts all rows; COUNT(col) ignores NULLs |
| 19 | INNER JOIN = only matching rows; LEFT JOIN = all left + matching right |
| 20 | Referential integrity ensures FK values match existing PK values or are NULL |
| 21 | Degree = number of attributes; Cardinality = number of tuples |
| 22 | Phantom read: different set of rows in re-executed query |
| 23 | WAL: log must be written BEFORE data page is written to disk |
| 24 | Cascading rollback: T1 aborts → T2 (read T1's data) must also abort |
| 25 | SERIALIZABLE isolation prevents all concurrency problems |

---

*Subject 4 Complete | Next: Networking & Internet*
