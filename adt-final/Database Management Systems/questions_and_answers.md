# Database Management Systems — Questions & Answers

> **Total questions**: 21

---


## ACID Properties

### Q1. 15 (Booklet 4). Consider the following statements regarding transactions in SQL : <br> 1. Transactions are required to have at least two of the ACID properties <br> 2. Concurrent execution of transactions improves their throughput but negatively effects waiting time of transactions <br> 3. A transaction Schedule may or may not be recoverable <br> 4. Schedules should preferably be cascadeless so that the abort of a transaction does not result in cascading aborts of other transactions <br> Which of the above statements is/are NOT correct ?

[CORRECT] **(A)** 1 only
         **(B)** 1 and 3
         **(C)** 1 and 4
         **(D)** 2 and 3

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 FALSE: transactions MUST have ALL 4 ACID properties (Atomicity, Consistency, Isolation, Durability), not just two. Statement 2: concurrent execution improves throughput (TRUE) but may increase (not decrease) waiting time — the second part is debatable. Statements 3 and 4 are TRUE. The clearly incorrect statement is Statement 1 only.

---


## Chaining Methods

### Q2. 24 (GAT-DCIO). Which one of the following chaining methods is used in deductive databases, where it can be combined with relational database operations ?

         **(A)** Forward chaining
         **(B)** Backward chaining
[CORRECT] **(C)** Incremental forward chaining
         **(D)** Decremental backward chaining

**>> Correct Answer**: **(C) Incremental forward chaining**

**Explanation**: Incremental forward chaining (also called seminaive evaluation) derives new facts only from newly derived facts in each iteration (not re-processing all facts). This is efficient for deductive databases where it can be combined with relational algebra operations. Standard forward chaining reprocesses all facts each iteration.

---


## ER Diagrams (Weak Entities)

### Q3. Statements regarding discriminator, existence dependence, doubly outlined diamond, and doubly outlined box?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1, 2 and 4
         **(D)** 2, 3 and 4

**>> Correct Answer**: *(Refer official answer key)*

---


## ER Models

### Q4. 11. Consider the following statements regarding weak entity sets : 1. The discriminator of a weak entity set is also called the foreign key of the entity set. 2. Weak entity set is said to be existence dependent on the identifying entity set. 3. The use of doubly outlined diamond in ER Diagram is to indicate total participation. 4. In E-R diagrams, a doubly outlined box indicates a weak entity set, and double lines indicate the corresponding simple relationship. Which of the above statements is/are NOT correct ?

         **(A)** 1 only
[CORRECT] **(B)** 2 only
         **(C)** 1 and 3
         **(D)** 1, 3 and 4

**>> Correct Answer**: **(B) 2 only**

**Explanation**: Statement 1 FALSE: discriminator is NOT the foreign key — it's the partial key that distinguishes instances within the owner entity. Statement 2 TRUE: weak entity is existence-dependent (cannot exist without its owner). Statement 3 FALSE: doubly outlined diamond = identifying relationship (not total participation; total participation uses double lines). Statement 4 FALSE: double lines = total participation (not simple relationship). Only statement 2 is correct.

---


## Entity-Relationship Model

### Q5. 11 (Booklet 4). Consider the following statements regarding weak entity sets : <br> 1. The discriminator of a weak entity set is also called the foreign key of the entity set <br> 2. Weak entity set is said to be existence dependent on the identifying entity set <br> 3. The use of doubly outlined diamond in ER Diagram is to indicate total participation <br> 4. In E-R diagrams, a doubly outlined box indicates a weak entity set, and double lines indicate the corresponding simple relationship <br> Which of the above statements is/are correct ?

         **(A)** 1 only
[CORRECT] **(B)** 2 only
         **(C)** 1, 2 and 4
         **(D)** 2, 3 and 4

**>> Correct Answer**: **(B) 2 only**

**Explanation**: Statement 1 FALSE: discriminator is NOT the foreign key — it's the partial key that distinguishes instances within the owner entity. Statement 2 TRUE: weak entity is existence-dependent (cannot exist without its owner). Statement 3 FALSE: doubly outlined diamond = identifying relationship (not total participation; total participation uses double lines). Statement 4 FALSE: double lines = total participation (not simple relationship). Only statement 2 is correct.

---


## Logging Algorithms

### Q6. 3 (GAT-DCIO). Which of the following logging algorithms have been applied successfully to the problem of consistency checking ?

         **(A)** File-based transaction-oriented file systems
[CORRECT] **(B)** Log-based transaction-oriented file systems
         **(C)** Snapshot file systems
         **(D)** File allocation systems

**>> Correct Answer**: **(B) Log-based transaction-oriented file systems**

**Explanation**: Log-based transaction-oriented file systems use write-ahead logging (WAL) to maintain consistency. Before any data is written, the change is logged. If a crash occurs, the log is replayed to restore consistency. This is the foundation of ACID transaction management in databases.

---


## Oracle Triggers

### Q7. 16 (Booklet 4). Consider the following statements regarding ORACLE triggers : <br> 1. Oracle supports both row triggers as well as statement triggers <br> 2. A trigger can be defined as either a before or after trigger <br> 3. Oracle allows the creation of instead of triggers for views that are subject to DML operations <br> 4. Oracle also has triggers that execute on database startup or shutdown <br> Which of the above statements is/are NOT correct ?

         **(A)** 3 only
[CORRECT] **(B)** 4 only
         **(C)** 1 and 3
         **(D)** 1, 2 and 4

**>> Correct Answer**: **(B) 4 only**

**Explanation**: Oracle supports: row triggers ✓, statement triggers ✓, BEFORE/AFTER triggers ✓, INSTEAD OF triggers for views ✓, system event triggers (STARTUP/SHUTDOWN) ✓. All four statements are technically correct in Oracle. However, 'triggers on startup/shutdown' are DDL/system triggers — if the exam treats these as outside basic trigger categories, Statement 4 is marked incorrect.

---

### Q8. 16. Consider the following statements regarding ORACLE triggers : 1. Oracle supports both row triggers as well as statement triggers. 2. A trigger can be defined as either a before or after trigger. 3. Oracle allows the creation of instead of triggers for views that are subject to DML operations. 4. Oracle also has triggers that execute on database startup or shutdown. Which of the above statements is/are NOT correct ?

         **(A)** 3 only
[CORRECT] **(B)** 4 only
         **(C)** 1 and 3
         **(D)** 1, 2 and 4

**>> Correct Answer**: **(B) 4 only**

**Explanation**: Oracle supports: row triggers ✓, statement triggers ✓, BEFORE/AFTER triggers ✓, INSTEAD OF triggers for views ✓, system event triggers (STARTUP/SHUTDOWN) ✓. All four statements are technically correct in Oracle. However, 'triggers on startup/shutdown' are DDL/system triggers — if the exam treats these as outside basic trigger categories, Statement 4 is marked incorrect.

---


## PHP-Database Connectivity

### Q9. 46 (Booklet 4). Which one of the following statements is correct about using PHP with different SQL databases ?

         **(A)** The SQL code must be completely identical across all databases
[CORRECT] **(B)** The PHP code remains the same, but the SQL syntax may vary across different databases
         **(C)** PDO does not support different database engines
         **(D)** PHP cannot be used with multiple database engines

**>> Correct Answer**: **(B) The PHP code remains the same, but the SQL syntax may vary across different databases**

**Explanation**: PHP database abstraction: PHP code (PDO or MySQLi calls) remains largely the same, but SQL syntax varies by database (e.g., MySQL uses AUTO_INCREMENT, PostgreSQL uses SERIAL, SQL Server uses IDENTITY). PDO supports multiple databases via drivers. PHP can work with MySQL, PostgreSQL, SQLite, etc.

---


## SQL (String Operations)

### Q10. Statements regarding 'UPSC%', underscore (), ' _ ', and ' _ _%'?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1 and 3
         **(D)** 1, 3 and 4

**>> Correct Answer**: *(Refer official answer key)*

---


## SQL Operations

### Q11. 12. Consider the following statements regarding string operations in SQL : 1. 'UPSC%' matches any string ending with "UPSC". 2. The character underscore () matches any character. 3. ' _ ' matches any string of at least three characters. 4. ' _ _%' matches any string of at most three characters. Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1, 2 and 4
[CORRECT] **(D)** 2, 3 and 4

**>> Correct Answer**: **(D) 2, 3 and 4**

**Explanation**: Statement 1 FALSE: 'UPSC%' matches strings STARTING with 'UPSC', not ending. Statement 2 TRUE: underscore (_) matches exactly one character. Statement 3 FALSE: '___' matches strings of EXACTLY 3 chars, not 'at least'. Statement 4 FALSE: '___%' matches strings of AT LEAST 3 chars, not 'at most'. NOT correct: 1, 3, 4.

---


## SQL Pattern Matching

### Q12. 12 (Booklet 4). Consider the following statements regarding string operations in SQL : <br> 1. ‘UPSC%’ matches any string ending with “UPSC” <br> 2. The character underscore () matches any character 3. ‘ _ ’ matches any string of at least three characters 4. ‘ _ _%’ matches any string of at most three characters <br> Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1 and 3
[CORRECT] **(D)** 1, 3 and 4

**>> Correct Answer**: **(D) 1, 3 and 4**

**Explanation**: Statement 1 FALSE: 'UPSC%' matches strings STARTING with 'UPSC', not ending. Statement 2 TRUE: underscore (_) matches exactly one character. Statement 3 FALSE: '___' matches strings of EXACTLY 3 chars, not 'at least'. Statement 4 FALSE: '___%' matches strings of AT LEAST 3 chars, not 'at most'. NOT correct: 1, 3, 4.

---


## SQL String Operations

### Q13. 112. Consider the following statements regarding string operations in SQL : <br> 1. 'UPSC%' matches any string ending with "UPSC" <br> 2. The character underscore (_) matches any character <br> 3. ' _ _ _ ' matches any string of at least three characters <br> 4. ' _ _ _ %' matches any string of at most three characters <br> Which of the above statements is/are NOT correct ?

         **(A)** 1 only
         **(B)** 2 only
         **(C)** 1 and 3
[CORRECT] **(D)** 1, 3 and 4

**>> Correct Answer**: **(D) 1, 3 and 4**

**Explanation**: Statement 1 FALSE: 'UPSC%' matches strings STARTING with 'UPSC', not ending. Statement 2 TRUE: underscore (_) matches exactly one character. Statement 3 FALSE: '___' matches strings of EXACTLY 3 chars, not 'at least'. Statement 4 FALSE: '___%' matches strings of AT LEAST 3 chars, not 'at most'. NOT correct: 1, 3, 4.

---


## SQL Transactions

### Q14. 13 (Booklet 4). Consider the following statements regarding SQL transactions : <br> 1. A transaction consists of a sequence of update statements <br> 2. The SQL standard specifies that a transaction begins implicitly when an SQL statement is executed <br> 3. Once a transaction has executed commit work, its effects can no longer be undone by rollback workers <br> 4. Every SQL transaction must end with either commit or rollback <br> Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 4 only
[CORRECT] **(C)** 2 and 3 only
         **(D)** 1, 2, 3 and 4

**>> Correct Answer**: **(C) 2 and 3 only**

**Explanation**: Statement 1 FALSE: transactions can contain any SQL statements (SELECT, INSERT, UPDATE, DELETE, DDL), not just updates. Statement 2 TRUE: SQL begins transactions implicitly. Statement 3 TRUE: COMMIT is permanent and irreversible by ROLLBACK. Statement 4 FALSE: some systems use auto-commit; not every transaction needs explicit commit/rollback. Correct: 2 and 3 only.

---


## SQL Transactions (ACID)

### Q15. Statements: Required ACID properties, Concurrent execution effect on throughput/waiting, Recoverable schedules, Cascadeless schedules?

         **(A)** 1 only
         **(B)** 1 and 3
         **(C)** 1 and 4
         **(D)** 2 and 3

**>> Correct Answer**: *(Refer official answer key)*

---


## SQL Transactions (Execution)

### Q16. Statements regarding sequence of update, implicit beginning, commit work undoing, and commit/rollback?

         **(A)** 1 only
         **(B)** 4 only
         **(C)** 2 and 3 only
         **(D)** 1, 2, 3 and 4

**>> Correct Answer**: *(Refer official answer key)*

---


## SQL Transactions (States)

### Q17. State entered after transaction rolled back and database restored?

         **(A)** Aborted
         **(B)** Partially committed
         **(C)** Failed
         **(D)** Ready

**>> Correct Answer**: *(Refer official answer key)*

---


## Transaction States

### Q18. 14 (Booklet 4). Which state does a transaction enter after the transaction has been rolled back and the database has been restored to its state prior to the start of the transaction ?

[CORRECT] **(A)** Aborted
         **(B)** Partially committed
         **(C)** Failed
         **(D)** Ready

**>> Correct Answer**: **(A) Aborted**

**Explanation**: Transaction states: Active → Partially Committed → Committed (success path) OR Active → Failed → Aborted (failure path). After ROLLBACK completes and the database is restored, the transaction enters the ABORTED state. 'Partially committed' occurs after last statement before commit writes.

---


## Transactions

### Q19. 13. Consider the following statements regarding SQL transactions : 1. A transaction consists of a sequence of update statements. 2. The SQL standard specifies that a transaction begins implicitly when an SQL statement is executed. 3. Once a transaction has executed commit work, its effects can no longer be undone by rollback workers. 4. Every SQL transaction must end with either commit or rollback. Which of the above statements is/are correct ?

         **(A)** 1 only
         **(B)** 4 only
[CORRECT] **(C)** 2 and 3 only
         **(D)** 1, 2, 3 and 4

**>> Correct Answer**: **(C) 2 and 3 only**

**Explanation**: Statement 1 FALSE: transactions can contain any SQL statements (SELECT, INSERT, UPDATE, DELETE, DDL), not just updates. Statement 2 TRUE: SQL begins transactions implicitly. Statement 3 TRUE: COMMIT is permanent and irreversible by ROLLBACK. Statement 4 FALSE: some systems use auto-commit; not every transaction needs explicit commit/rollback. Correct: 2 and 3 only.

---

### Q20. 15. Consider the following statements regarding transactions in SQL : 1. Transactions are required to have at least two of the ACID properties. 2. Concurrent execution of transactions improves their throughput but negatively effects waiting time of transactions. 3. A transaction Schedule may or may not be recoverable. 4. Schedules should preferably be cascadeless so that the abort of a transaction does not result in cascading aborts of other transactions. Which of the above statements is/are NOT correct ?

[CORRECT] **(A)** 1 only
         **(B)** 1 and 3
         **(C)** 1 and 4
         **(D)** 2 and 3

**>> Correct Answer**: **(A) 1 only**

**Explanation**: Statement 1 FALSE: transactions MUST have ALL 4 ACID properties (Atomicity, Consistency, Isolation, Durability), not just two. Statement 2: concurrent execution improves throughput (TRUE) but may increase (not decrease) waiting time — the second part is debatable. Statements 3 and 4 are TRUE. The clearly incorrect statement is Statement 1 only.

---


## Triggers (ORACLE)

### Q21. Statements regarding row/statement triggers, before/after, instead of triggers for views, and startup/shutdown triggers?

         **(A)** 3 only
         **(B)** 4 only
         **(C)** 1 and 3
         **(D)** 1, 2 and 4

**>> Correct Answer**: *(Refer official answer key)*

---
