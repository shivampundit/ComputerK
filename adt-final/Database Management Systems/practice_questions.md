# Database Management Systems — Practice Questions

> 30 questions covering ACID, normalization, SQL, transactions, indexing, concurrency control, and recovery.

---

## Section A: Fundamentals

**Q1.** Which of the following is NOT a property of a relational table (relation)?

(A) Each row is unique
(B) The order of rows is significant
(C) Each cell contains a single atomic value (1NF)
(D) Each column has a distinct name

**>> Correct Answer: (B) The order of rows is significant**
**Explanation:** A relation is a set of tuples — sets have no ordering. The order of rows (tuples) in a table is NOT significant and can change between queries. Similarly, column order doesn't matter logically. SQL's ORDER BY imposes display ordering but doesn't change the relation's nature.

---

**Q2.** A "superkey" in a relation is:

(A) A minimal set of attributes that uniquely identifies a tuple
(B) Any set of attributes that uniquely identifies a tuple (not necessarily minimal)
(C) A foreign key referencing another table
(D) The primary key plus all foreign keys

**>> Correct Answer: (B) Any set of attributes uniquely identifying a tuple**
**Explanation:** Superkey: any set of attributes that uniquely identifies every tuple. Candidate key: a minimal superkey (no subset is also a superkey). Primary key: one selected candidate key. Example: {SSN, Name} is a superkey if SSN alone is also a superkey — but {SSN, Name} is not a candidate key.

---

## Section B: Normalization

**Q3.** A relation is in 2NF if it is in 1NF and:

(A) Every non-prime attribute is fully functionally dependent on the primary key
(B) There are no transitive dependencies
(C) No multi-valued dependencies exist
(D) All attributes are atomic

**>> Correct Answer: (A) Every non-prime attribute is fully functionally dependent on the primary key**
**Explanation:** 2NF eliminates partial dependencies. A partial dependency occurs when a non-prime attribute depends on a proper subset of a composite primary key. If the PK is a single attribute, 1NF ≡ 2NF. 3NF additionally eliminates transitive dependencies. BCNF is stricter.

---

**Q4.** Consider a relation R(A, B, C, D) with FD: AB→C, C→D, D→A. The highest normal form this relation satisfies is:

(A) 1NF
(B) 2NF
(C) 3NF
(D) BCNF

**>> Correct Answer: (B) 2NF**
**Explanation:** Candidate keys: {AB, BC, BD}. C→D is a transitive dependency (C is non-prime, D is non-prime). This violates 3NF. Also D→A where D is non-prime and A is part of a candidate key — violates BCNF. The relation is in 2NF (assuming no partial key dependency given CKs).

---

**Q5.** BCNF (Boyce-Codd Normal Form) is stricter than 3NF because:

(A) It handles multi-valued dependencies
(B) For every non-trivial FD X→Y, X must be a superkey
(C) It requires atomic values in all columns
(D) It eliminates all redundancy permanently

**>> Correct Answer: (B) For every non-trivial FD X→Y, X must be a superkey**
**Explanation:** BCNF: for ALL non-trivial FDs X→Y, X must be a superkey. 3NF allows X→Y if Y is a prime attribute (part of a candidate key). A relation can be in 3NF but not BCNF. BCNF decomposition may not always preserve all FDs — 3NF decomposition can preserve FDs.

---

**Q6.** Which normal form handles multi-valued dependencies (MVDs)?

(A) 3NF
(B) BCNF
(C) 4NF
(D) 5NF

**>> Correct Answer: (C) 4NF**
**Explanation:** 4NF: a relation is in 4NF if, for every non-trivial MVD X→→Y, X is a superkey. MVD: a→→b if for each value of a, the set of b values is independent of other attributes. Example: Employee(Name, Skill, Language) — Name→→Skill and Name→→Language. 4NF decomposes this.

---

## Section C: SQL

**Q7.** Consider: `SELECT department, COUNT(*) FROM employees GROUP BY department HAVING COUNT(*) > 5;`
This query returns:

(A) All departments and their employee counts
(B) Departments with more than 5 employees
(C) The top 5 departments by employee count
(D) Employees who belong to departments with more than 5 members

**>> Correct Answer: (B) Departments with more than 5 employees**
**Explanation:** GROUP BY groups rows by department; COUNT(*) counts employees per group. HAVING filters groups (not rows — that's WHERE). Result: one row per department where count > 5. WHERE filters individual rows before grouping; HAVING filters groups after aggregation.

---

**Q8.** The difference between DELETE and TRUNCATE in SQL:

(A) DELETE can have WHERE clause; TRUNCATE removes all rows and is faster/non-logged
(B) TRUNCATE can have WHERE clause; DELETE cannot
(C) Both are DML and can be rolled back
(D) DELETE is DDL; TRUNCATE is DML

**>> Correct Answer: (A) DELETE can have WHERE; TRUNCATE removes all and is faster**
**Explanation:** DELETE (DML): removes rows one-by-one, supports WHERE, fires triggers, can be rolled back. TRUNCATE (DDL in most DBs): removes all rows by deallocating data pages — much faster, not individually logged, resets identity counters. TRUNCATE cannot have WHERE and often cannot be rolled back.

---

**Q9.** What does a LEFT OUTER JOIN return?

(A) Only matching rows from both tables
(B) All rows from the left table and matching rows from the right (NULL if no match)
(C) All rows from both tables with NULLs where there is no match
(D) Rows that exist in the left table but NOT in the right table

**>> Correct Answer: (B) All rows from left + matching rows from right (NULL if no match)**
**Explanation:** LEFT JOIN = LEFT OUTER JOIN: returns all rows from left table regardless of match. For non-matching right rows, NULLs appear in right-side columns. INNER JOIN: only matching rows. FULL OUTER JOIN: all rows from both tables. RIGHT JOIN: all from right.

---

**Q10.** Which SQL clause is used to eliminate duplicate rows from a result set?

(A) UNIQUE
(B) DISTINCT
(C) GROUP BY
(D) HAVING

**>> Correct Answer: (B) DISTINCT**
**Explanation:** `SELECT DISTINCT column FROM table` removes duplicate values from the result. GROUP BY also implicitly deduplicates when used with aggregate functions. DISTINCT has overhead (sorting or hashing). UNIQUE is a constraint, not a SELECT clause.

---

**Q11.** A correlated subquery differs from a regular subquery because:

(A) It returns multiple rows
(B) It references a column from the outer query and is re-evaluated for each row of the outer query
(C) It can only be used in FROM clause
(D) It uses window functions

**>> Correct Answer: (B) References outer query column; re-evaluated per row**
**Explanation:** Correlated subquery: the inner query depends on a value from the outer query — executed once per row. Example: `SELECT e.name FROM employees e WHERE e.salary > (SELECT AVG(salary) FROM employees WHERE department = e.department)`. Non-correlated subqueries run once.

---

## Section D: Transactions & ACID

**Q12.** The ACID property "Isolation" ensures:

(A) Changes are permanent after commit
(B) Concurrent transactions execute as if they were serial
(C) The database remains in a consistent state before and after transactions
(D) A failed transaction leaves no partial effects

**>> Correct Answer: (B) Concurrent transactions appear serial**
**Explanation:** Isolation: concurrent transactions produce the same result as if run serially (serializability). Isolation levels (SQL standard): READ UNCOMMITTED (lowest), READ COMMITTED, REPEATABLE READ, SERIALIZABLE (highest). Higher isolation = less concurrency = more consistency.

---

**Q13.** A schedule is "conflict serializable" if:

(A) All operations are on the same table
(B) It can be transformed into a serial schedule by swapping non-conflicting operations
(C) All transactions commit without rolling back
(D) The transactions have no dependencies

**>> Correct Answer: (B) Transformable to serial schedule by swapping non-conflicting ops**
**Explanation:** Two operations conflict if they: belong to different transactions, access the same data item, and at least one is a write. Conflict serializable: can reorder non-conflicting operations to get a serial schedule. Tested via precedence (serialization) graph — no cycle = conflict serializable.

---

**Q14.** In 2-Phase Locking (2PL), the "shrinking phase" begins when:

(A) The transaction starts
(B) The transaction releases its first lock
(C) All write operations are complete
(D) The commit command is issued

**>> Correct Answer: (B) When the transaction releases its first lock**
**Explanation:** 2PL: Growing phase (acquire locks, no releasing) → Shrinking phase (release locks, no acquiring). Lock point: when all needed locks are acquired (transition point). 2PL guarantees conflict serializability but can cause deadlocks. Strict 2PL releases all locks only at commit/abort (prevents cascading aborts).

---

**Q15.** Deadlock in a database transaction system is detected using:

(A) Timestamps on transactions
(B) Wait-for graph (cycle detection)
(C) Two-phase commit protocol
(D) Checkpoint recovery

**>> Correct Answer: (B) Wait-for graph cycle detection**
**Explanation:** Wait-for graph: nodes are transactions; directed edge Ti→Tj means Ti is waiting for a lock held by Tj. A cycle indicates deadlock. Detection: periodically check for cycles; resolve by aborting (rolling back) one transaction (the victim). Prevention: wait-die or wound-wait schemes based on timestamps.

---

## Section E: Indexing

**Q16.** A clustered index differs from a non-clustered index because:

(A) A clustered index uses hashing; non-clustered uses B-trees
(B) A clustered index physically orders the data rows; only one per table
(C) A non-clustered index is faster for all queries
(D) A clustered index cannot have NULL values

**>> Correct Answer: (B) Clustered index physically orders data; one per table**
**Explanation:** Clustered index: data rows physically stored in the order of the index key — range queries are fast (data is sequential). One per table (data can only be sorted one way). Non-clustered: separate index structure with pointers to data rows. Multiple non-clustered indexes allowed.

---

**Q17.** A B+ tree index differs from a B-tree index in that:

(A) B+ tree only stores keys in leaf nodes; internal nodes have keys only for routing
(B) B-tree has more levels than B+ tree
(C) B+ tree does not allow duplicate keys
(D) B-tree leaf nodes form a linked list

**>> Correct Answer: (A) B+ tree: all data in leaves; internals are routing only**
**Explanation:** B+ tree: all actual data (or record pointers) are in leaf nodes; leaf nodes are linked (for efficient range scans). Internal nodes contain ONLY keys for routing. B-tree stores data in both internal and leaf nodes. B+ trees are preferred in databases because range queries scan the linked leaf list.

---

**Q18.** For which query type is a hash index NOT suitable?

(A) Point lookup: WHERE id = 5
(B) Equality: WHERE name = 'Alice'
(C) Range query: WHERE salary BETWEEN 50000 AND 80000
(D) None — hash index works for all

**>> Correct Answer: (C) Range query**
**Explanation:** Hash index: computes hash(key) to locate the bucket. Only supports exact-match lookups. Range queries require scanning all buckets (no ordering). B-tree indexes maintain sorted order, making range queries efficient (O(log n + result_size)).

---

## Section F: Relational Algebra

**Q19.** In relational algebra, the "Natural Join" of two relations R and S:

(A) Returns the Cartesian product of R and S
(B) Combines R and S on all common attribute names and eliminates duplicate columns
(C) Returns only non-matching tuples
(D) Returns the difference R - S

**>> Correct Answer: (B) Joins on all common attributes, eliminates duplicates**
**Explanation:** Natural Join (⋈): matches tuples where all common attribute values are equal. Combines matched tuples and retains only one copy of each common attribute. Theta join (⋈_condition) joins on any condition; equijoin on an explicit column. Difference (−) returns tuples in R but not S.

---

**Q20.** Projection (π) in relational algebra:

(A) Selects rows based on a condition
(B) Selects a subset of columns (attributes)
(C) Computes the Cartesian product
(D) Combines two relations

**>> Correct Answer: (B) Selects a subset of columns**
**Explanation:** Projection (π_A1,A2(R)): selects columns A1, A2 from relation R, removing other columns. Duplicates are automatically eliminated (it's a set operation). Corresponds to SELECT A1, A2 in SQL (SQL keeps duplicates unless DISTINCT is used). Selection (σ) selects rows by condition.

---

## Section G: Recovery

**Q21.** The Write-Ahead Logging (WAL) protocol requires that:

(A) Data pages are written to disk before the log record
(B) Log records are written to stable storage before the corresponding data is written to disk
(C) Commit is recorded after all data pages are flushed
(D) The log is written after the transaction commits

**>> Correct Answer: (B) Log records to stable storage before data pages**
**Explanation:** WAL (Steal + No-Force policy): before any data modification is written to disk, the corresponding log record must be flushed to stable storage. This ensures UNDO is possible (can undo dirty modifications after crash). Guarantees atomicity and durability. Foundation of ARIES recovery algorithm.

---

**Q22.** During ARIES recovery after a crash, the three phases in order are:

(A) UNDO → REDO → Analysis
(B) Analysis → REDO → UNDO
(C) REDO → UNDO → Analysis
(D) Analysis → UNDO → REDO

**>> Correct Answer: (B) Analysis → REDO → UNDO**
**Explanation:** ARIES recovery: 1) Analysis (scan log from last checkpoint: identify active transactions and dirty pages). 2) REDO (redo ALL operations from log, including uncommitted — restore to crash state). 3) UNDO (undo operations of transactions that did not commit, newest-first). Ensures idempotent recovery.

---

## Section H: ER Modeling

**Q23.** A weak entity in an ER diagram is one that:

(A) Has no attributes
(B) Cannot be uniquely identified without its identifying (owner) entity
(C) Has more than one primary key
(D) Is connected to more than 3 entity sets

**>> Correct Answer: (B) Cannot be uniquely identified without its owner entity**
**Explanation:** Weak entity: lacks a primary key on its own. Identified by a combination of its partial key (discriminator) + the PK of its strong (owner) entity. Example: Order_Item (weak) depends on Order (strong) — item number alone doesn't identify a row without the order number.

---

**Q24.** In an ER diagram, a diamond shape represents:

(A) An entity set
(B) A relationship set
(C) An attribute
(D) A derived attribute

**>> Correct Answer: (B) A relationship set**
**Explanation:** ER notation: rectangles = entity sets, diamonds = relationship sets, ellipses = attributes, double ellipses = multi-valued attributes, dashed ellipses = derived attributes, double rectangles = weak entities, double diamonds = identifying relationships.

---

## Section I: Stored Procedures & Triggers

**Q25.** A trigger in SQL differs from a stored procedure because:

(A) A trigger is called explicitly; stored procedure fires automatically
(B) A trigger fires automatically on specified data events (INSERT/UPDATE/DELETE); stored procedure is called explicitly
(C) A stored procedure cannot return values; a trigger can
(D) Triggers only work on views; stored procedures on tables

**>> Correct Answer: (B) Trigger fires automatically on data events; stored procedure is called explicitly**
**Explanation:** Trigger: automatically executed when a specified DML event (INSERT, UPDATE, DELETE) occurs on a table. Types: BEFORE trigger (can modify data before action), AFTER trigger (audit/cascade). Stored procedure: a precompiled set of SQL statements called explicitly using EXEC or CALL.

---

**Q26.** What is a "phantom read" in database transactions?

(A) A transaction reads a value that has been updated by another uncommitted transaction
(B) A transaction re-reads a row and finds different values due to another committed update
(C) A transaction re-executes a query and finds additional rows due to another committed insert
(D) A transaction reads data that was deleted by another transaction

**>> Correct Answer: (C) Re-executing a query returns new rows due to another insert**
**Explanation:** Phantom read: transaction T1 executes a range query, T2 commits an insert matching that range, T1 re-executes the same query and sees new "phantom" rows. Prevented by SERIALIZABLE isolation level (range locks or MVCC snapshot). Non-repeatable read: same row, different values (prevented by REPEATABLE READ).

---

## Section J: Query Optimization

**Q27.** In query optimization, a "query execution plan" is selected by:

(A) The user manually specifying join order
(B) The query optimizer based on table statistics (cardinality estimates, histograms)
(C) The database administrator at setup time
(D) Alphabetical order of table names in the FROM clause

**>> Correct Answer: (B) Query optimizer using table statistics**
**Explanation:** The query optimizer uses statistics (row counts, value distributions, index availability) to estimate costs of alternative execution plans and select the cheapest one. Plans include: nested loop join, hash join, merge join, index scan vs full table scan. Use EXPLAIN/EXPLAIN ANALYZE to view selected plan.

---

**Q28.** A "covering index" for a query is one that:

(A) Covers all tables in the database
(B) Contains all columns referenced in the query (SELECT + WHERE), eliminating table row lookups
(C) Has automatic column compression
(D) Spans multiple tables

**>> Correct Answer: (B) Contains all query-referenced columns, avoiding row lookups**
**Explanation:** Covering index: the index contains ALL columns needed to satisfy the query — no need to fetch the actual data row ("key lookup" or "RID lookup"). Dramatically improves performance for read-heavy queries. Tradeoff: larger index, more storage, slower writes.

---

**Q29.** VIEW in SQL is:

(A) A physical copy of a table with its own storage
(B) A virtual table defined by a stored SELECT query; no separate data storage
(C) A temporary table that persists for the session
(D) An index on multiple columns

**>> Correct Answer: (B) Virtual table defined by a SELECT; no separate storage**
**Explanation:** A view is a named SQL query stored in the DB catalog. When queried, the DB executes the underlying SELECT. No data is duplicated (unless it's a materialized view). Used for: security (restrict column access), abstraction, simplifying complex queries. Updatable views have restrictions.

---

**Q30.** The CAP theorem states that a distributed database system cannot simultaneously guarantee more than two of:

(A) Consistency, Availability, Partition tolerance
(B) ACID, Speed, Scalability
(C) Consistency, Atomicity, Performance
(D) Replication, Availability, Consistency

**>> Correct Answer: (A) Consistency, Availability, Partition tolerance**
**Explanation:** CAP theorem (Brewer, 2000): in a distributed system, when a network partition occurs, you must choose between Consistency (all nodes return same data) and Availability (system responds). CA systems: traditional RDBMS (no partition tolerance). CP: HBase, Zookeeper. AP: Cassandra, CouchDB, DNS.

---

## Quick Reference: Normal Forms

| Normal Form | Condition |
|---|---|
| 1NF | All attributes atomic; no repeating groups |
| 2NF | 1NF + no partial dependencies (non-prime on part of PK) |
| 3NF | 2NF + no transitive dependencies (non-prime→non-prime) |
| BCNF | 3NF + every determinant of a non-trivial FD is a superkey |
| 4NF | BCNF + no multi-valued dependencies |
