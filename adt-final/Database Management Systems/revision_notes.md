# Database Management Systems — Revision Notes

## 1. Transaction Properties (ACID)
| Property | Meaning |
|---|---|
| **Atomicity** | All or nothing — complete or fully rolled back |
| **Consistency** | Transaction brings DB from one valid state to another |
| **Isolation** | Concurrent transactions appear serial |
| **Durability** | Committed changes survive crashes |

> Transactions must have **ALL 4** ACID properties, not just some.

## 2. Transaction States
```
Active → Partially Committed → Committed ✓
   ↓
 Failed → Aborted (rolled back, DB restored) ✗
```
- **Aborted**: After ROLLBACK completes and DB is restored to pre-transaction state.

## 3. Concurrency Control
- **Serializable schedule**: equivalent to some serial execution.
- **Recoverable schedule**: Ti reads from Tj only if Tj commits first.
- **Cascadeless schedule**: Ti reads only committed data → prevents cascading aborts.
- **Lock-based**: 2PL (Two-Phase Locking) guarantees serializability.
- **Timestamp-based**: older transactions get priority.

## 4. SQL Key Concepts
### String Patterns (LIKE operator)
| Pattern | Matches |
|---|---|
| `'UPSC%'` | Strings **starting** with UPSC |
| `'%UPSC'` | Strings ending with UPSC |
| `'_'` | Exactly **one** character |
| `'___'` | Exactly **3** characters |
| `'___%'` | **At least** 3 characters |
| `'%___'` | At least 3 characters |

### Transaction Control
```sql
BEGIN TRANSACTION;
  -- SQL statements
COMMIT WORK;      -- permanent, cannot be undone
-- OR
ROLLBACK WORK;    -- undo all changes
```

## 5. ER Diagram Notation
| Symbol | Meaning |
|---|---|
| Rectangle | Entity set |
| **Double rectangle** | **Weak entity set** |
| Diamond | Relationship |
| **Double diamond** | **Identifying relationship** (weak entity's) |
| **Double lines** | **Total participation** |
| Dashed underline | Discriminator (partial key of weak entity) |

- **Weak entity**: depends on identifying (owner) entity for existence.
- **Discriminator**: partial key that distinguishes weak entities within same owner.
- Discriminator ≠ foreign key (discriminator is not necessarily unique globally).

## 6. Triggers (Oracle)
- **Row trigger**: fires once per affected row (`FOR EACH ROW`).
- **Statement trigger**: fires once per triggering statement.
- **BEFORE/AFTER trigger**: fires before or after the DML event.
- **INSTEAD OF trigger**: fires instead of DML on a view (for non-updatable views).
- **System trigger**: fires on database events (STARTUP, SHUTDOWN, LOGON, LOGOFF).

## 7. Indexing
- **B-tree index**: balanced; O(log n) search, insert, delete.
- **B+ tree**: data only in leaves; better range queries (used in most RDBMS).
- **Hash index**: O(1) search; no range queries.
- **Clustered index**: rows stored in index order (one per table).

## 8. Logging & Recovery
- **Write-Ahead Logging (WAL)**: log changes BEFORE writing to disk.
- **REDO log**: replays committed transactions after crash.
- **UNDO log**: rolls back uncommitted transactions.
- **Log-based transaction systems** successfully handle consistency checking.

## 9. Deductive Databases
- **Forward chaining**: derives all possible facts from given data (data-driven).
- **Backward chaining**: works from goal backward (goal-driven, Prolog-style).
- **Incremental forward chaining**: only re-evaluates newly added facts — efficient for DBMS integration.

## 10. Transaction Isolation Levels
| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | ✅ Possible | ✅ Possible | ✅ Possible |
| READ COMMITTED | ❌ Prevented | ✅ Possible | ✅ Possible |
| REPEATABLE READ | ❌ Prevented | ❌ Prevented | ✅ Possible |
| **SERIALIZABLE** | ❌ Prevented | ❌ Prevented | ❌ Prevented |

- **Dirty read**: read uncommitted data from another transaction.
- **Non-repeatable read**: same row read twice; another transaction changed it between reads.
- **Phantom read**: same query returns different rows; another transaction inserted/deleted rows.

## 11. B-Tree vs B+ Tree
| Feature | B-Tree | B+ Tree |
|---|---|---|
| Data storage | In all nodes (internal + leaf) | **Only in leaf nodes** |
| Internal nodes | Keys + data pointers | Keys only (routing) |
| Leaf nodes | No links between leaves | **Linked list → efficient range scans** |
| Space | Less space for data | More internal nodes but faster range |
| Use in RDBMS | — | **Default in MySQL InnoDB, PostgreSQL** |

## 12. Normalisation — Key Rules
| NF | Violation | Example of Violation |
|---|---|---|
| 1NF | Non-atomic values | {Phone1, Phone2} in one column |
| 2NF | Partial dependency | Non-prime depends on PART of composite PK |
| 3NF | Transitive dependency | Non-prime → Non-prime → PK |
| BCNF | Non-superkey determines attribute | Any X→Y where X is not a superkey |
| 4NF | Multi-valued dependency | Course →→ Teacher, Course →→ Textbook |

- **Decomposition**: BCNF always lossless but may not preserve all FDs. 3NF preserves FDs.
- Candidate keys are found by computing **attribute closures**.

## 13. SQL — Joins Quick Reference
```sql
INNER JOIN     -- only matching rows in both tables
LEFT JOIN      -- all rows from left + matched from right (NULL if no match)
RIGHT JOIN     -- all from right + matched from left
FULL OUTER JOIN -- all rows from both (NULLs where no match)
CROSS JOIN     -- Cartesian product (all combinations)
SELF JOIN      -- table joined with itself (aliased)
```
- WHERE filters rows **before** grouping; **HAVING** filters **after** aggregation.
- **ORDER of execution**: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT.

## 14. ARIES Recovery Algorithm
- **Analysis**: Scan log from last checkpoint; identify dirty pages table and active transaction table.
- **REDO**: Redo ALL operations (including uncommitted) from log — restores crash-state.
- **UNDO**: Undo incomplete (uncommitted) transactions in reverse order.
- **WAL rule**: log record must reach stable storage BEFORE corresponding dirty page.

## 15. CAP Theorem & NoSQL
- **CAP**: Consistency, Availability, Partition Tolerance — can only guarantee 2 of 3 in distributed systems.
- **CA**: Traditional RDBMS (no partition tolerance).
- **CP**: HBase, Zookeeper, MongoDB (w/ strong consistency).
- **AP**: Cassandra, CouchDB, DynamoDB (eventual consistency).
- **BASE** (NoSQL alternative to ACID): Basically Available, Soft state, Eventually consistent.

## Exam Tips (Enhanced)
- ACID = ALL 4 properties required (not just 2 or 3).
- After ROLLBACK → transaction state = **Aborted**.
- 'UPSC%' = starts with UPSC (% is wildcard for anything AFTER).
- Double rectangle = weak entity; Double diamond = identifying relationship.
- Discriminator ≠ foreign key (very commonly tested mistake).
- **BCNF vs 3NF**: BCNF may NOT preserve FDs; 3NF always preserves FDs.
- **B+ tree** preferred over B-tree in databases: leaf linked list enables fast range scans.
- **Phantom read** = new rows appear (INSERT by another); non-repeatable = same row changed (UPDATE).
- **ARIES**: Analysis → REDO → UNDO (order matters in exam questions).
- Isolation levels: READ COMMITTED prevents dirty reads; SERIALIZABLE prevents all 3 anomalies.
- **DELETE**: DML, can have WHERE, fires triggers, rollback-able. **TRUNCATE**: DDL, no WHERE, faster.
- Clustered index: one per table (physical row order). Non-clustered: multiple allowed (separate structure).
- Watch out: **2PL guarantees serializability** but can cause deadlock (not same as being deadlock-free).