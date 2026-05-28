# 🗄️ MCQ Practice — Subject 4: DBMS
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What does DBMS stand for?

- A) Data Binary Management System
- B) Database Management System
- C) Data Block Management Scheme
- D) Distributed Binary Management System

**Answer: B**
**Explanation:** DBMS stands for Database Management System — software that manages databases, providing mechanisms to store, retrieve, and manipulate data. Examples: MySQL, Oracle, PostgreSQL, MongoDB, MS SQL Server.

---

**Q2.** The three-level architecture of a DBMS consists of:

- A) Physical, Logical, and View levels
- B) Internal, Conceptual, and External levels
- C) Hardware, Software, and Network levels
- D) Schema, Instance, and Transaction levels

**Answer: B**
**Explanation:** DBMS 3-level architecture (ANSI/SPARC): External level (user views — different users see different subsets), Conceptual level (logical structure of the entire database — tables, relationships), Internal level (physical storage — how data is actually stored on disk). This provides data independence.

---

**Q3.** Which key uniquely identifies each record in a table and cannot be NULL?

- A) Foreign Key
- B) Candidate Key
- C) Primary Key
- D) Super Key

**Answer: C**
**Explanation:** Primary Key: Uniquely identifies each row in a table; cannot be NULL; cannot have duplicates; only ONE per table. Candidate Key: Any key that could be primary key (unique + not null). Foreign Key: References primary key of another table. Super Key: Any set of attributes that uniquely identifies a row.

---

**Q4.** In an ER diagram, a rectangle represents:

- A) Relationship
- B) Attribute
- C) Entity
- D) Weak entity (special case)

**Answer: C**
**Explanation:** ER Diagram symbols: Rectangle = Entity (strong entity). Double Rectangle = Weak Entity. Diamond = Relationship. Double Diamond = Identifying Relationship. Ellipse = Attribute. Double Ellipse = Multivalued Attribute. Dashed Ellipse = Derived Attribute.

---

**Q5.** What is a foreign key?

- A) A key that is encrypted for security
- B) An attribute in one table that references the primary key of another table
- C) A key from a foreign database
- D) A key that is not a primary key in any table

**Answer: B**
**Explanation:** A foreign key is an attribute (or set of attributes) in one table that references the primary key of another table. It enforces referential integrity — you cannot insert a foreign key value that doesn't exist in the referenced table. Example: Orders table has customer_id (FK) referencing Customers table's customer_id (PK).

---

**Q6.** SQL command to retrieve all columns from a table named "employees":

- A) `GET * FROM employees;`
- B) `FETCH ALL FROM employees;`
- C) `SELECT * FROM employees;`
- D) `SHOW ALL employees;`

**Answer: C**
**Explanation:** `SELECT * FROM employees;` retrieves all columns and all rows. `SELECT column1, column2 FROM employees WHERE condition;` for specific columns/rows. SELECT is a DML (Data Manipulation Language) command. DDL commands: CREATE, ALTER, DROP, TRUNCATE.

---

**Q7.** Which SQL clause is used to filter rows based on a condition?

- A) HAVING
- B) GROUP BY
- C) ORDER BY
- D) WHERE

**Answer: D**
**Explanation:** WHERE filters rows BEFORE grouping. HAVING filters groups AFTER GROUP BY. ORDER BY sorts results. GROUP BY groups rows with same values. Example: `SELECT dept, COUNT(*) FROM emp WHERE salary > 50000 GROUP BY dept HAVING COUNT(*) > 5 ORDER BY dept;`

---

**Q8.** What is the difference between DELETE and TRUNCATE?

- A) No difference — both remove all rows
- B) DELETE can filter with WHERE; TRUNCATE removes all rows, faster, cannot be rolled back (in most DBs)
- C) TRUNCATE removes only one row; DELETE removes all
- D) DELETE is DDL; TRUNCATE is DML

**Answer: B**
**Explanation:** DELETE: DML, can use WHERE to delete specific rows, can be rolled back (in transaction), fires triggers, slower. TRUNCATE: DDL, removes all rows, cannot use WHERE, cannot be rolled back (auto-committed in most DBs), doesn't fire row-level triggers, resets auto-increment, faster. DROP removes the table itself.

---

**Q9.** In SQL, NULL represents:

- A) The number 0
- B) An empty string ''
- C) An unknown or missing value
- D) A false boolean value

**Answer: C**
**Explanation:** NULL represents unknown or missing value — it is NOT zero or empty string. NULL comparisons are special: NULL = NULL evaluates to UNKNOWN (not TRUE). Use `IS NULL` or `IS NOT NULL`. Any arithmetic with NULL returns NULL. Aggregate functions (SUM, AVG) ignore NULLs.

---

**Q10.** What type of JOIN returns all records from the left table and matching records from the right table?

- A) INNER JOIN
- B) RIGHT OUTER JOIN
- C) LEFT OUTER JOIN
- D) FULL OUTER JOIN

**Answer: C**
**Explanation:** LEFT OUTER JOIN: Returns ALL rows from left table + matching rows from right table. Non-matching rows from right table show NULL. RIGHT OUTER JOIN: opposite. INNER JOIN: only matching rows from both. FULL OUTER JOIN: all rows from both, NULLs where no match.

---

**Q11.** First Normal Form (1NF) requires:

- A) No partial dependencies
- B) No transitive dependencies
- C) All attributes contain atomic (indivisible) values; no repeating groups
- D) All attributes depend on the primary key

**Answer: C**
**Explanation:** 1NF requirements: 1) All column values must be atomic (indivisible, single value). 2) No repeating groups or arrays in a cell. 3) Each column must have a unique name. 4) Order of rows/columns doesn't matter. Example: Storing multiple phone numbers in one cell violates 1NF.

---

**Q12.** A relation is in 2NF if:

- A) It is in 1NF and has no transitive dependencies
- B) It is in 1NF and every non-key attribute is fully functionally dependent on the entire primary key
- C) All attributes are atomic
- D) Every non-key attribute depends on a candidate key

**Answer: B**
**Explanation:** 2NF requires: 1) In 1NF, AND 2) No partial dependencies — every non-key attribute must depend on the WHOLE primary key (not just part of it). Partial dependency only occurs with composite keys. If PK is a single attribute, 1NF → 2NF automatically.

---

**Q13.** 3NF requires elimination of:

- A) Partial dependencies
- B) Multi-valued dependencies
- C) Transitive dependencies
- D) Repeating groups

**Answer: C**
**Explanation:** 3NF requires: 1) In 2NF, AND 2) No transitive dependencies — non-key attributes should not depend on other non-key attributes. If A→B and B→C (where A is PK, B and C are non-key), then B→C is a transitive dependency. Move B,C to a separate table.

---

**Q14.** BCNF (Boyce-Codd Normal Form) is a stricter version of:

- A) 1NF
- B) 2NF
- C) 3NF
- D) 4NF

**Answer: C**
**Explanation:** BCNF (also called 3.5NF) is stricter than 3NF. BCNF requires: For every non-trivial functional dependency X → Y, X must be a **superkey**. Every BCNF relation is in 3NF, but not vice versa. Most 3NF relations are also in BCNF; exceptions involve multiple overlapping candidate keys.

---

**Q15.** What is a functional dependency?

- A) A relationship between two tables
- B) X → Y means the value of X uniquely determines the value of Y
- C) A constraint on a primary key
- D) A dependency between stored procedures

**Answer: B**
**Explanation:** Functional dependency X → Y: Given a value of X, there is exactly ONE corresponding value of Y. Example: employee_id → employee_name (given ID, we know exactly one name). Used in normalization to identify and eliminate redundancies.

---

**Q16.** Armstrong's axioms include: (select the correct set)

- A) Reflexivity, Augmentation, Transitivity
- B) Reflexivity, Symmetry, Commutativity
- C) Closure, Augmentation, Union
- D) Transitivity, Decomposition, Associativity

**Answer: A**
**Explanation:** Armstrong's Axioms for deriving functional dependencies: 1) **Reflexivity**: If Y ⊆ X, then X → Y. 2) **Augmentation**: If X → Y, then XZ → YZ. 3) **Transitivity**: If X → Y and Y → Z, then X → Z. These are complete and sound for deriving all valid FDs.

---

**Q17.** What does ACID stand for in database transactions?

- A) Atomicity, Consistency, Integrity, Durability
- B) Atomicity, Concurrency, Isolation, Durability
- C) Atomicity, Consistency, Isolation, Durability
- D) Availability, Consistency, Integrity, Durability

**Answer: C**
**Explanation:** ACID properties of transactions: **Atomicity** (all-or-nothing), **Consistency** (DB moves from one valid state to another), **Isolation** (concurrent transactions don't interfere), **Durability** (committed transactions survive system failures). These ensure reliable transaction processing.

---

**Q18.** Which SQL command is used to start a transaction?

- A) START TRANSACTION / BEGIN
- B) OPEN TRANSACTION
- C) INIT TRANSACTION
- D) NEW TRANSACTION

**Answer: A**
**Explanation:** Transaction control: START TRANSACTION or BEGIN starts a transaction. COMMIT saves all changes permanently. ROLLBACK undoes all changes since the last COMMIT. SAVEPOINT creates a save point within a transaction. In some DBs (like MySQL), `SET autocommit = 0` disables auto-commit.

---

**Q19.** What problem occurs when a transaction reads a value, another transaction modifies and commits it, and the first transaction reads it again with a different value?

- A) Dirty Read
- B) Non-repeatable Read
- C) Phantom Read
- D) Lost Update

**Answer: B**
**Explanation:** Non-repeatable Read: Transaction T1 reads a value; T2 updates/deletes that row and commits; T1 reads again and gets a different value. Dirty Read: Reading uncommitted changes of another transaction. Phantom Read: Re-executing a query returns different rows because another transaction inserted/deleted rows.

---

**Q20.** Which isolation level prevents dirty reads but allows non-repeatable reads?

- A) READ UNCOMMITTED
- B) READ COMMITTED
- C) REPEATABLE READ
- D) SERIALIZABLE

**Answer: B**
**Explanation:** Isolation levels: READ UNCOMMITTED (all problems possible), READ COMMITTED (prevents dirty reads), REPEATABLE READ (prevents dirty + non-repeatable reads), SERIALIZABLE (prevents all: dirty, non-repeatable, phantom). Higher isolation = fewer concurrency problems but lower performance.

---

**Q21.** What is a "dirty read" in database concurrency?

- A) Reading corrupted data from disk
- B) Reading uncommitted data from another transaction that may be rolled back
- C) Reading data from a deleted table
- D) Reading data with NULL values

**Answer: B**
**Explanation:** Dirty Read: Transaction T1 reads data modified by T2, but T2 hasn't committed yet. If T2 rolls back, T1 has read data that never officially existed. Prevented by READ COMMITTED isolation level (only read committed data). Very serious in financial applications.

---

**Q22.** What is the Two-Phase Locking (2PL) protocol?

- A) Lock entire database for each transaction
- B) Phase 1 (growing): only acquire locks; Phase 2 (shrinking): only release locks
- C) Two different locks: shared and exclusive applied simultaneously
- D) Lock the first two tables in a transaction

**Answer: B**
**Explanation:** 2PL (Two-Phase Locking): Growing Phase — transaction can acquire locks but not release. Shrinking Phase — transaction can release locks but not acquire. This ensures serializability. Strict 2PL holds all locks until commit (avoids cascading rollbacks). Basic 2PL can cause deadlocks.

---

**Q23.** What is the difference between a shared lock (S) and an exclusive lock (X)?

- A) S lock allows read only; X lock allows read and write
- B) S lock allows write only; X lock allows read only
- C) S lock is for system; X lock is for users
- D) S and X locks are identical

**Answer: A**
**Explanation:** Shared (S) lock: Multiple transactions can hold S locks simultaneously (read concurrently). Exclusive (X) lock: Only one transaction can hold X lock; no other locks allowed. Compatibility: S-S compatible (multiple readers OK), S-X incompatible, X-X incompatible (only one writer at a time).

---

**Q24.** An index in a database is used to:

- A) Maintain data integrity
- B) Speed up data retrieval operations
- C) Enforce primary key constraints
- D) Backup data

**Answer: B**
**Explanation:** An index is a data structure that improves the speed of data retrieval operations. Like a book's index — instead of scanning every row (full table scan), the DB looks up the index to find the row's location quickly. Tradeoff: faster reads but slower inserts/updates (index must be maintained).

---

**Q25.** B+ tree is commonly used for database indexing because:

- A) It supports only integer keys
- B) All data is stored in leaf nodes; internal nodes only store keys; efficient range queries
- C) It uses less memory than hash indexes
- D) It supports only equality searches

**Answer: B**
**Explanation:** B+ tree advantages for DB indexing: All actual data records at leaf nodes (internal nodes only store key copies for routing). Leaf nodes linked (efficient range queries: traverse leaf-level). Balanced (O(log n) access). Most databases (MySQL InnoDB, Oracle) use B+ trees for primary and secondary indexes.

---

**Q26.** What is a "view" in a database?

- A) A physical table stored on disk
- B) A virtual table based on a SELECT query result
- C) A backup copy of a table
- D) A sorted version of a table

**Answer: B**
**Explanation:** A view is a virtual table defined by a stored SELECT query. It doesn't physically store data (usually) — it shows data from underlying tables. Benefits: simplify complex queries, restrict access (show subset of data), provide data abstraction. `CREATE VIEW view_name AS SELECT ...`

---

**Q27.** Relational algebra operator σ (sigma) represents:

- A) Projection
- B) Selection (WHERE clause equivalent)
- C) Natural Join
- D) Union

**Answer: B**
**Explanation:** Relational Algebra operators: σ (sigma) = Selection (filter rows based on condition, like WHERE). π (pi) = Projection (select specific columns, like SELECT column list). ⋈ (bowtie) = Join. ∪ = Union. ∩ = Intersection. - = Difference. × = Cartesian Product. ρ (rho) = Rename.

---

**Q28.** Which SQL keyword removes duplicate rows from query results?

- A) UNIQUE
- B) DISTINCT
- C) SINGLE
- D) NODUPLICATE

**Answer: B**
**Explanation:** `SELECT DISTINCT column FROM table;` returns only unique values in the specified column, removing duplicate rows. Without DISTINCT, all rows (including duplicates) are returned. DISTINCT applies to the entire row combination when multiple columns are specified.

---

**Q29.** What does the HAVING clause do?

- A) Filters rows before grouping
- B) Filters groups after GROUP BY based on aggregate conditions
- C) Orders the result set
- D) Joins two tables

**Answer: B**
**Explanation:** HAVING filters groups (post-aggregation). Example: `SELECT dept, AVG(salary) FROM employees GROUP BY dept HAVING AVG(salary) > 60000;` — this shows departments where average salary > 60000. WHERE filters individual rows; HAVING filters groups. HAVING is always used with GROUP BY.

---

**Q30.** In ER modeling, a "weak entity" is:

- A) An entity with few attributes
- B) An entity that cannot be uniquely identified by its own attributes alone; depends on a strong entity
- C) An entity that participates in many relationships
- D) An entity with optional participation

**Answer: B**
**Explanation:** A weak entity depends on a strong (owner) entity for its identification. It uses a discriminator (partial key) + foreign key from owner entity to form its composite key. Example: ORDER_ITEM is weak (depends on ORDER). Represented by double rectangle. Its identifying relationship is a double diamond.

---

**Q31.** SQL aggregate function that counts rows including NULLs is:

- A) COUNT(column_name)
- B) COUNT(*)
- C) COUNT(DISTINCT)
- D) COUNT(ALL)

**Answer: B**
**Explanation:** COUNT(*) counts all rows including those with NULL values. COUNT(column_name) counts rows where that column is NOT NULL. COUNT(DISTINCT column) counts unique non-null values. Example: `SELECT COUNT(*), COUNT(salary), COUNT(DISTINCT dept) FROM employees;`

---

**Q32.** Which normal form deals with multi-valued dependencies?

- A) 2NF
- B) 3NF
- C) BCNF
- D) 4NF

**Answer: D**
**Explanation:** 4NF deals with multi-valued dependencies (MVD). A → →B (A multi-determines B) means for each value of A, there is a set of B values independent of other attributes. Example: Employee has multiple skills AND multiple hobbies — these are independent multi-valued facts. 4NF decomposes such tables.

---

**Q33.** What is a "cursor" in database programming?

- A) A temporary table
- B) A database object used to traverse rows of a result set one at a time
- C) A pointer to a stored procedure
- D) A type of index

**Answer: B**
**Explanation:** A cursor is a database object that allows row-by-row processing of a query result set. While SQL is set-based (processes all rows at once), cursors provide procedural row-by-row processing. Operations: DECLARE cursor, OPEN, FETCH (get row), CLOSE, DEALLOCATE. Cursors are generally less efficient than set-based SQL.

---

**Q34.** What is a stored procedure?

- A) A predefined query saved as a view
- B) A precompiled set of SQL statements stored in the database and executed as a unit
- C) A procedure that stores backup data
- D) An automatic trigger for data validation

**Answer: B**
**Explanation:** A stored procedure is a precompiled collection of SQL statements stored in the database. Advantages: reduced network traffic (one call, multiple queries executed server-side), reusability, security (grant execute permission without exposing tables), performance (precompiled). Syntax: `CREATE PROCEDURE proc_name(...) BEGIN ... END;`

---

**Q35.** What is the purpose of a database trigger?

- A) Start/stop the database server
- B) Automatically execute stored SQL code when a specified event (INSERT/UPDATE/DELETE) occurs
- C) Create indexes automatically
- D) Schedule periodic database backups

**Answer: B**
**Explanation:** A trigger is a stored procedure that automatically executes when a specified DML event (INSERT, UPDATE, DELETE) occurs on a table/view. Types: BEFORE/AFTER trigger, ROW/STATEMENT level. Used for: audit logging, enforcing complex business rules, maintaining derived data.

---

**Q36.** Which SQL join returns rows from both tables even when there is no match?

- A) INNER JOIN
- B) LEFT OUTER JOIN
- C) RIGHT OUTER JOIN
- D) FULL OUTER JOIN

**Answer: D**
**Explanation:** FULL OUTER JOIN returns ALL rows from both tables. Where there's a match, data from both; where no match, NULLs fill the missing side. INNER JOIN: only matched rows. LEFT JOIN: all left + matched right. RIGHT JOIN: all right + matched left. Note: MySQL doesn't have FULL OUTER JOIN; use UNION of LEFT and RIGHT joins.

---

**Q37.** In SQL, which operator tests for the existence of rows returned by a subquery?

- A) IN
- B) EXISTS
- C) LIKE
- D) BETWEEN

**Answer: B**
**Explanation:** EXISTS: Returns TRUE if a subquery returns at least one row. More efficient than IN for large datasets because EXISTS stops at the first matching row. Example: `SELECT * FROM Customers WHERE EXISTS (SELECT 1 FROM Orders WHERE Orders.cust_id = Customers.id);`

---

**Q38.** What is "lossless decomposition" in normalization?

- A) Decomposition where no data is lost from the original relation
- B) Decomposition that reduces attributes
- C) Decomposition that eliminates all functional dependencies
- D) Decomposition into the minimum number of relations

**Answer: A**
**Explanation:** Lossless (lossless-join) decomposition: When a relation R is decomposed into R1 and R2, the natural join R1 ⋈ R2 must give back exactly R (no spurious tuples). A decomposition is lossless if R1 ∩ R2 → R1 or R1 ∩ R2 → R2 (the common attributes form a key for at least one of the relations).

---

**Q39.** What is "data independence" in DBMS?

- A) Data is stored independently on multiple servers
- B) Ability to change the schema at one level without affecting the schema at higher levels
- C) Data is encrypted independently from the application
- D) Different databases can share data independently

**Answer: B**
**Explanation:** Data independence: Physical data independence = change physical storage without affecting conceptual schema. Logical data independence = change conceptual schema (add/remove tables) without affecting external schema (user views). Achieved through the 3-level architecture of DBMS.

---

**Q40.** Which SQL command is used to modify the structure of an existing table?

- A) MODIFY
- B) UPDATE
- C) ALTER TABLE
- D) CHANGE

**Answer: C**
**Explanation:** ALTER TABLE modifies table structure: add column (`ALTER TABLE t ADD column type`), drop column (`ALTER TABLE t DROP COLUMN col`), modify column (`ALTER TABLE t MODIFY col type`), rename column, add/drop constraints. UPDATE modifies data (row values), not structure.

---

**Q41.** A composite key is:

- A) A key made of multiple foreign keys
- B) A key that combines two or more attributes to uniquely identify a row
- C) A key with multiple values per row
- D) An encrypted primary key

**Answer: B**
**Explanation:** A composite key (compound key) consists of two or more attributes that together uniquely identify a row. No single attribute alone is unique, but the combination is. Example: (student_id, course_id) as PK in an Enrollment table, since a student can take multiple courses.

---

**Q42.** What does SQL's LIKE operator do?

- A) Check exact equality
- B) Pattern matching using wildcards (% and _)
- C) Check if a value exists in a list
- D) Check for NULL values

**Answer: B**
**Explanation:** LIKE does pattern matching: `%` = any sequence of characters (including empty), `_` = exactly one character. Examples: `name LIKE 'A%'` (starts with A), `name LIKE '%son'` (ends with son), `name LIKE '_a_'` (3 chars, middle is 'a'). Case-sensitive in some DBs (MySQL case-insensitive by default for LIKE).

---

**Q43.** What is the Cartesian product of two tables with 4 and 5 rows respectively?

- A) 4 rows
- B) 5 rows
- C) 9 rows
- D) 20 rows

**Answer: D**
**Explanation:** Cartesian product (cross join) of table A (m rows) and table B (n rows) = m × n rows = 4 × 5 = **20 rows**. Every row from A is combined with every row from B. In SQL: `SELECT * FROM A CROSS JOIN B;` or `SELECT * FROM A, B;` (without WHERE condition). Usually combined with WHERE to create meaningful joins.

---

**Q44.** Which type of index stores data rows at the leaf level, making the table itself a B+ tree?

- A) Non-clustered index
- B) Bitmap index
- C) Clustered index
- D) Hash index

**Answer: C**
**Explanation:** Clustered index: The data rows are physically stored in the order of the index key. The leaf pages of the B+ tree contain the actual data rows. Each table can have only ONE clustered index (since data can only be sorted one way). In MySQL InnoDB, the primary key is automatically a clustered index.

---

**Q45.** Normalization in DBMS is the process of:

- A) Organizing data to improve redundancy and consistency
- B) Organizing data to reduce redundancy and improve data integrity
- C) Adding more tables to improve query performance
- D) Encrypting data for security

**Answer: B**
**Explanation:** Normalization eliminates data redundancy (storing the same data in multiple places) and reduces update anomalies (insert, update, delete anomalies). It organizes tables and relationships following normal form rules (1NF, 2NF, 3NF, BCNF). However, highly normalized databases may require more joins (denormalization is sometimes used for performance).

---

**Q46.** What is a "surrogate key"?

- A) A key from another table
- B) An artificially created system-generated key with no business meaning
- C) A backup for the primary key
- D) A key used only in views

**Answer: B**
**Explanation:** A surrogate key is a system-generated, meaningless identifier (e.g., auto-increment integer, UUID) used as the primary key. Benefits: stable (never changes even if business attributes change), simple (single column), no data privacy concerns. Natural key = key from business data (SSN, email). Surrogate keys are widely preferred.

---

**Q47.** SQL command to add a constraint to an existing table:

- A) `UPDATE TABLE employees ADD CONSTRAINT...`
- B) `MODIFY TABLE employees ADD CONSTRAINT...`
- C) `ALTER TABLE employees ADD CONSTRAINT constraint_name...`
- D) `INSERT CONSTRAINT INTO employees...`

**Answer: C**
**Explanation:** `ALTER TABLE employees ADD CONSTRAINT fk_dept FOREIGN KEY (dept_id) REFERENCES departments(dept_id);`. ALTER TABLE is used for all structural changes. `ADD CONSTRAINT` adds a new constraint (UNIQUE, CHECK, FOREIGN KEY, PRIMARY KEY) to an existing table.

---

**Q48.** What is "impedance mismatch" in databases?

- A) Slow query performance due to missing indexes
- B) Conceptual differences between relational database model and object-oriented programming model
- C) Mismatch between stored data types and query types
- D) Network connectivity issues between app and database

**Answer: B**
**Explanation:** Impedance mismatch: The difference between the relational model (tables, rows, SQL) and the object-oriented programming model (objects, classes, inheritance). ORMs (Object-Relational Mappers) like Hibernate, SQLAlchemy bridge this gap. NoSQL databases (MongoDB) reduce this by using document model similar to objects.

---

**Q49.** Which SQL function returns the number of rows in a group?

- A) SUM()
- B) COUNT()
- C) TOTAL()
- D) NUM()

**Answer: B**
**Explanation:** COUNT() is an aggregate function that counts rows. `COUNT(*)` counts all rows. `COUNT(column)` counts non-NULL values in that column. Used with GROUP BY to count per group. Other aggregates: SUM(), AVG(), MAX(), MIN(). All aggregate functions ignore NULLs except COUNT(*).

---

**Q50.** What is meant by "referential integrity"?

- A) Data in tables must be logically correct
- B) Foreign key values must match existing primary key values (or be NULL)
- C) Primary keys must be numbers
- D) All tables must have foreign keys

**Answer: B**
**Explanation:** Referential integrity ensures that foreign key values refer to existing valid primary key values. Example: If Orders.customer_id references Customers.customer_id, you cannot insert an Order for a non-existent customer. ON DELETE: CASCADE (delete child when parent deleted), SET NULL, RESTRICT/NO ACTION.

---

**Q51.** What is a "phantom read" anomaly?

- A) Reading uncommitted data
- B) Reading data that has been deleted
- C) Re-executing a query and getting additional rows because another transaction inserted new rows
- D) Reading the same value twice in the same transaction

**Answer: C**
**Explanation:** Phantom Read: Transaction T1 executes a query (e.g., `SELECT * WHERE salary > 50000`), gets 10 rows. T2 inserts a new row with salary > 50000 and commits. T1 re-executes the same query and gets 11 rows — the new "phantom" row appears. Prevented by SERIALIZABLE isolation.

---

**Q52.** Which SQL statement is used to remove an entire table including its structure?

- A) DELETE TABLE employees;
- B) REMOVE TABLE employees;
- C) DROP TABLE employees;
- D) TRUNCATE TABLE employees;

**Answer: C**
**Explanation:** DROP TABLE employees; removes the table structure AND all its data permanently. Cannot be rolled back (DDL). TRUNCATE removes all data but keeps the structure. DELETE removes rows (can use WHERE to filter). DROP TABLE also removes associated indexes, triggers, constraints.

---

**Q53.** What is a "transaction log" used for?

- A) Count the number of transactions
- B) Record all changes to the database for recovery purposes
- C) Log user login/logout activity
- D) Store backup copies of tables

**Answer: B**
**Explanation:** Transaction log (redo/undo log): Records every change made to the database. Used for: Recovery after crash (redo committed transactions, undo uncommitted ones), point-in-time recovery, replication. WAL (Write-Ahead Logging): Changes are first written to log before being applied to the actual database.

---

**Q54.** In SQL, which keyword is used to retrieve unique values?

- A) UNIQUE
- B) DISTINCT
- C) DIFFERENT
- D) SEPARATE

**Answer: B**
**Explanation:** `SELECT DISTINCT city FROM customers;` returns each unique city only once. `UNIQUE` is a constraint (for defining that a column must have unique values). DISTINCT is used in SELECT to eliminate duplicate rows from the result.

---

**Q55.** What does the GROUP BY clause do?

- A) Groups rows based on ORDER
- B) Groups rows with the same values in specified columns into summary rows
- C) Creates groups of tables
- D) Groups SQL statements for batch execution

**Answer: B**
**Explanation:** GROUP BY groups rows sharing the same values in specified columns, allowing aggregate functions (SUM, COUNT, AVG, MAX, MIN) to be applied per group. Example: `SELECT department, COUNT(*), AVG(salary) FROM employees GROUP BY department;` — one row per department with count and avg salary.

---

**Q56.** What is the output of: SELECT 5 + NULL in SQL?

- A) 5
- B) NULL
- C) 0
- D) Error

**Answer: B**
**Explanation:** Any arithmetic operation with NULL returns NULL. NULL represents "unknown" — if one operand is unknown, the result is unknown. `5 + NULL = NULL`. `NULL = NULL` evaluates to UNKNOWN (not TRUE). Use COALESCE() or IFNULL() to handle NULLs: `COALESCE(5, NULL) = 5`.

---

**Q57.** Which relational algebra operation selects specific columns from a relation?

- A) Select (σ)
- B) Project (π)
- C) Join (⋈)
- D) Union (∪)

**Answer: B**
**Explanation:** π (Pi) — Projection: Selects specific columns (attributes) from a relation, eliminating duplicates. Equivalent to `SELECT col1, col2` in SQL. σ (Sigma) — Selection: Filters rows by condition, equivalent to SQL WHERE. Example: π_{name,salary}(employees) returns only name and salary columns.

---

**Q58.** A dense index contains:

- A) An index entry for every other data record
- B) An index entry for every data record in the file
- C) Only index entries for unique values
- D) An index entry for every data block

**Answer: B**
**Explanation:** Dense index: One index entry for every data record (row). Always points to the actual record. Sparse index: One index entry per data block; works only when data is sorted. Dense indexes require more storage but allow faster lookups. Primary indexes on sorted files can be sparse.

---

**Q59.** What is the purpose of SQL's UNION operator?

- A) Join two tables on a common column
- B) Combine the result sets of two SELECT queries, removing duplicates
- C) Merge two databases
- D) Find common rows between two queries

**Answer: B**
**Explanation:** UNION combines results of two or more SELECT queries into one result set, removing duplicates. UNION ALL keeps duplicates (faster, no duplicate check). Requirements: Both queries must have same number of columns with compatible data types. INTERSECT = common rows; EXCEPT/MINUS = rows in first but not second.

---

**Q60.** What is "data warehousing"?

- A) Physical storage of database servers
- B) A system for reporting and data analysis — stores historical, read-optimized data from multiple sources
- C) Temporary storage of transaction data
- D) Backup and recovery system for databases

**Answer: B**
**Explanation:** A Data Warehouse stores large volumes of historical data from multiple sources (OLTP databases, files) for analysis and reporting. Optimized for READ (OLAP — Online Analytical Processing) not WRITE. Key concepts: ETL (Extract, Transform, Load), Star Schema, Snowflake Schema, Fact tables, Dimension tables, OLAP cubes.

---
*End of MCQ Set — DBMS | 60 Questions*
