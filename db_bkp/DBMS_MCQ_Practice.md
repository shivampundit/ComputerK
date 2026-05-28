# 🧪 DBMS — MCQ Practice Questions with Answers & Explanations
> **120+ Questions | All Topics Covered | GATE / UGC-NET / ISRO / SSC / Banking Level**

---

## 📑 Index

| # | Topic | Questions |
|---|---|---|
| 1 | [Introduction to DBMS](#topic-1-introduction-to-dbms) | Q1–Q12 |
| 2 | [ER Model](#topic-2-er-model) | Q13–Q24 |
| 3 | [Relational Model & Keys](#topic-3-relational-model--keys) | Q25–Q36 |
| 4 | [Relational Algebra & Calculus](#topic-4-relational-algebra--calculus) | Q37–Q50 |
| 5 | [SQL](#topic-5-sql) | Q51–Q70 |
| 6 | [Normalization](#topic-6-normalization) | Q71–Q90 |
| 7 | [Transactions & Concurrency Control](#topic-7-transactions--concurrency-control) | Q91–Q110 |
| 8 | [Indexing & Hashing](#topic-8-indexing--hashing) | Q111–Q120 |
| 9 | [File Organization & Query Processing](#topic-9-file-organization--query-processing) | Q121–Q128 |

---

## Topic 1: Introduction to DBMS

---

**Q1.** Which of the following is NOT a feature of a DBMS?

- A) Data redundancy is completely eliminated
- B) Data independence is provided
- C) Concurrent access is supported
- D) Data integrity is enforced

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: A**

DBMS **controls** (minimizes) data redundancy, but does **not completely eliminate** it — some redundancy may be intentional (e.g., foreign keys). All other options (data independence, concurrency, integrity) are genuine DBMS features.

</details>

---

**Q2.** The 3-level architecture of a DBMS was proposed by:

- A) E.F. Codd
- B) ANSI/SPARC Committee
- C) IBM Research Labs
- D) Peter Chen

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The **ANSI/SPARC** (American National Standards Institute / Standards Planning and Requirements Committee) proposed the 3-level architecture (External, Conceptual, Internal levels) in 1975. E.F. Codd proposed the Relational Model. Peter Chen proposed the ER model.

</details>

---

**Q3.** Which level of the 3-level architecture describes HOW data is physically stored on disk?

- A) External level
- B) Conceptual level
- C) Internal level
- D) View level

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **Internal level** (also called Physical level) deals with physical storage details — data structures, indexes, file organization, and storage blocks. The Conceptual level describes logical structure; the External level describes user views.

</details>

---

**Q4.** Changing the file organization from sequential to indexed without affecting application programs is an example of:

- A) Logical Data Independence
- B) Physical Data Independence
- C) Schema Independence
- D) View Independence

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Physical Data Independence** means you can change the internal/physical level (how data is stored) without affecting the conceptual level or application programs. Changing file organization (sequential → indexed) is a physical change.

</details>

---

**Q5.** Adding a new table to the database without affecting existing application programs that use other tables is an example of:

- A) Physical Data Independence
- B) Logical Data Independence
- C) View Independence
- D) Both A and B

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Logical Data Independence** means changes to the conceptual schema (e.g., adding new tables or attributes) don't require changes to external schemas/applications. This is **harder to achieve** than physical data independence.

</details>

---

**Q6.** Which of the following is a Data Definition Language (DDL) command?

- A) SELECT
- B) INSERT
- C) GRANT
- D) ALTER

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**ALTER** is a DDL command (modifies table structure). SELECT and INSERT are DML. GRANT is DCL. DDL commands: CREATE, DROP, ALTER, TRUNCATE, RENAME.

</details>

---

**Q7.** Which SQL command is classified as Data Control Language (DCL)?

- A) COMMIT
- B) ROLLBACK
- C) REVOKE
- D) TRUNCATE

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**REVOKE** (and GRANT) are DCL commands — they control access permissions. COMMIT and ROLLBACK are TCL. TRUNCATE is DDL.

</details>

---

**Q8.** Which of the following is responsible for defining the overall logical structure of the database?

- A) End User
- B) Application Developer
- C) DBA (Database Administrator)
- D) Query Optimizer

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **DBA** is responsible for schema definition, access authorization, performance tuning, and maintenance of the database. The application developer writes programs using DML; end users query data.

</details>

---

**Q9.** In a DBMS, which of the following correctly describes a "schema"?

- A) The actual data stored in the database at a given time
- B) The overall design/structure of the database
- C) A virtual table based on a query
- D) A physical storage mechanism

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **schema** is the logical structure/design of the database (table names, column names, data types, constraints). The actual data at a given point in time is called an **instance** (or database state/snapshot).

</details>

---

**Q10.** Which of the following is a property of a relation in the relational model? *(Select the INCORRECT statement)*

- A) Tuples in a relation are ordered
- B) All attribute values are atomic
- C) No two tuples are identical
- D) Each attribute has a distinct name

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: A**

In a formal relation (set theory), **tuples are NOT ordered** — a relation is a set, and sets have no order. Attribute values must be atomic (1NF), all tuples must be unique, and attribute names must be distinct. Note: SQL tables (bags/multisets) can have ordering via ORDER BY, but formal relations do not.

</details>

---

**Q11.** TRUNCATE TABLE differs from DELETE in that:

- A) TRUNCATE can use a WHERE clause
- B) TRUNCATE is a DML command
- C) TRUNCATE cannot be rolled back (in most DBMS) and is faster
- D) TRUNCATE fires row-level triggers

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**TRUNCATE** is DDL — it deallocates data pages directly, so it's faster and typically cannot be rolled back (in MySQL, SQL Server). DELETE is DML, logs each row deletion, fires triggers, and can be rolled back. TRUNCATE does NOT support WHERE clause and does NOT fire row-level triggers.

</details>

---

**Q12.** Which of the following best defines "Data Independence"?

- A) The ability to access data without knowing the programming language
- B) The ability to modify a schema at one level without affecting the schema at the next higher level
- C) The ability to store data independently on multiple servers
- D) Freedom from data redundancy

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Data Independence** is the capacity to change the schema at one level without having to change the schema at the next higher level. Physical DI = internal level change without affecting conceptual. Logical DI = conceptual level change without affecting external.

</details>

---

## Topic 2: ER Model

---

**Q13.** In an ER diagram, a weak entity is represented by a:

- A) Single rectangle
- B) Double rectangle
- C) Diamond
- D) Dashed ellipse

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **weak entity** (one that cannot be uniquely identified by its own attributes alone, depending on a strong entity) is represented by a **double rectangle**. A strong entity uses a single rectangle.

</details>

---

**Q14.** Which attribute type is represented by a dashed ellipse in an ER diagram?

- A) Key attribute
- B) Multivalued attribute
- C) Derived attribute
- D) Composite attribute

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A **derived attribute** (one whose value can be derived from other attributes, e.g., Age derived from Date_of_Birth) is represented by a **dashed/dotted ellipse**. Key = underlined ellipse; Multivalued = double ellipse; Composite = ellipse with sub-ellipses.

</details>

---

**Q15.** In an ER model, a relationship between a weak entity and its identifying strong entity is called:

- A) Binary relationship
- B) Recursive relationship
- C) Identifying relationship
- D) Total relationship

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

An **identifying relationship** (shown by a double diamond) connects a weak entity to its owner/identifying strong entity. It is always a total participation relationship from the weak entity side.

</details>

---

**Q16.** Consider entities STUDENT and COURSE with a many-to-many relationship ENROLLS. How many tables are minimally required when mapping this to relational tables?

- A) 1
- B) 2
- C) 3
- D) 4

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

For M:N relationships, we need: **STUDENT** table + **COURSE** table + **ENROLLS** (junction) table = **3 tables**. The junction table typically contains the primary keys of both entities as a composite primary key.

</details>

---

**Q17.** Which of the following is TRUE about total participation of an entity set in a relationship?

- A) Some entities may not participate in the relationship
- B) Every entity in the set must participate in at least one relationship instance
- C) The entity set has only one relationship instance
- D) Every entity participates in exactly one relationship instance

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Total participation** (shown by double line) means **every** entity in the entity set must participate in at least one relationship instance. Partial participation (single line) means some entities may not participate.

</details>

---

**Q18.** In an ER diagram, if entity A has total participation in relationship R with entity B, and the cardinality is 1:N (A:B), which of the following is the best table design?

- A) Merge A and B into one table
- B) Create separate tables for A and B; add FK (referencing A's PK) in B's table
- C) Create a separate relationship table for R
- D) Add FK (referencing B's PK) in A's table

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

For a **1:N** relationship, the **foreign key goes in the "many" side** (B's table). Since A is on the "1" side, B references A. A separate relationship table is not needed for 1:N.

</details>

---

**Q19.** Generalization is a process of:

- A) Decomposing a higher-level entity into lower-level sub-entities
- B) Combining multiple lower-level entity sets into a higher-level entity set
- C) Creating a relationship between two entities
- D) Converting a multivalued attribute into a separate entity

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Generalization** is a **bottom-up** approach — combining MANAGER and CLERK into EMPLOYEE. **Specialization** is the reverse (top-down) — splitting EMPLOYEE into MANAGER and CLERK.

</details>

---

**Q20.** Aggregation in ER modeling is used when:

- A) An attribute has multiple values
- B) A relationship set participates in another relationship
- C) Two entities have a many-to-many relationship
- D) A weak entity cannot exist without a strong entity

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Aggregation** treats a relationship (and the entities involved) as a higher-level entity so it can participate in another relationship. For example, "EMPLOYEE works on PROJECT" (relationship) is managed by MANAGER — the WORKS_ON relationship is aggregated and treated as an entity.

</details>

---

**Q21.** A derived attribute in an ER model is:

- A) Always stored in the database
- B) Computed from other stored attributes and generally not stored
- C) An attribute that has multiple values
- D) Part of a composite key

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **derived attribute** (e.g., Age from DOB, Experience from JoiningDate) is **generally not stored** — it is computed on the fly when needed. Storing it would cause update anomalies (if DOB changes, stored Age becomes wrong).

</details>

---

**Q22.** In an ER diagram, a relationship with degree 3 (involving three entity sets) is called:

- A) Unary relationship
- B) Binary relationship
- C) Ternary relationship
- D) Quaternary relationship

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Relationships classified by degree (number of entity sets involved): **Unary** (1 entity, recursive), **Binary** (2 entities — most common), **Ternary** (3 entities), **n-ary** (n entities).

</details>

---

**Q23.** Which of the following constraints is NOT directly representable in a basic ER model?

- A) An employee must belong to a department
- B) A student can enroll in multiple courses
- C) An employee's salary must be greater than 10000
- D) A course must be taught by a faculty

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Basic ER model can represent **structural constraints** (participation, cardinality) but **not domain/range constraints** like "salary > 10000". Such constraints are expressed using CHECK constraints in the relational model/SQL.

</details>

---

**Q24.** An employee entity has attributes: EmpID, Name, {Phone} (multivalued), Address (composite: Street, City, Zip). When mapping to relational tables, how many tables are needed?

- A) 1
- B) 2
- C) 3
- D) 4

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Multivalued attributes** require a **separate table**. So:
1. **EMPLOYEE** (EmpID, Name, Street, City, Zip) — composite attributes are stored as component attributes directly
2. **EMP_PHONE** (EmpID, Phone) — for multivalued attribute
Total = **2 tables**.

</details>

---

## Topic 3: Relational Model & Keys

---

**Q25.** Which of the following is a MINIMAL super key?

- A) Super Key
- B) Candidate Key
- C) Foreign Key
- D) Composite Key

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **Candidate Key** is a **minimal super key** — no proper subset of it is also a super key. A super key may contain extra (redundant) attributes. A foreign key references another table's PK. A composite key is just a key with multiple attributes.

</details>

---

**Q26.** Consider relation R(A, B, C, D) with FDs: A→B, A→C, A→D. How many super keys does R have?

- A) 1
- B) 4
- C) 8
- D) 15

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A is the only candidate key (A+ = {A,B,C,D} = all attributes). Any set containing A is a super key. Super keys containing A from {A,B,C,D}:
{A}, {A,B}, {A,C}, {A,D}, {A,B,C}, {A,B,D}, {A,C,D}, {A,B,C,D} = **8 super keys**.
Formula: If 1 candidate key exists among n attributes, super keys = 2^(n-1) = 2^3 = 8.

</details>

---

**Q27.** A foreign key in table R can have:

- A) Only non-NULL values matching a PK in another table
- B) NULL values or values matching a PK in the referenced table
- C) Any value regardless of the referenced table
- D) Only unique values

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **foreign key** can be **NULL** (meaning "no reference") or must match an existing PK value in the referenced table. This is the referential integrity constraint. It does NOT have to be unique (it references the PK of another table, not the PK of its own table).

</details>

---

**Q28.** Which integrity constraint ensures that the primary key attribute cannot contain NULL?

- A) Domain Constraint
- B) Referential Integrity
- C) Entity Integrity
- D) Key Constraint

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Entity Integrity** states that no attribute of a primary key can be NULL. This ensures every tuple can be uniquely identified. **Key Constraint** ensures uniqueness. **Referential Integrity** deals with foreign keys.

</details>

---

**Q29.** Consider relation EMPLOYEE(EmpID, Name, DeptID) and DEPARTMENT(DeptID, DeptName). If an employee's department is deleted from DEPARTMENT, which action will set the DeptID in EMPLOYEE to NULL?

- A) CASCADE
- B) RESTRICT
- C) SET NULL
- D) SET DEFAULT

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**SET NULL** action sets the foreign key in the child table to NULL when the referenced row in the parent table is deleted. CASCADE would delete the child rows. RESTRICT would prevent the deletion. SET DEFAULT would set it to a default value.

</details>

---

**Q30.** Consider a relation R(A, B, C, D, E) with FDs: {A,B} → C, D → E, {A,B} → D. What is the candidate key?

- A) {A, B, C}
- B) {A, B}
- C) {A, B, D}
- D) {D, E}

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

Compute {A,B}+:
- {A,B} → C: closure = {A,B,C}
- {A,B} → D: closure = {A,B,C,D}
- D → E: closure = {A,B,C,D,E} = all attributes

So **{A,B}** is a candidate key. It's minimal (neither A alone nor B alone can determine all attributes).

</details>

---

**Q31.** Which of the following is TRUE about a relation?

- A) Degree = number of tuples
- B) Cardinality = number of attributes
- C) Degree = number of attributes; Cardinality = number of tuples
- D) Degree = number of tuples; Cardinality = number of attributes

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

- **Degree** = number of **attributes (columns)**
- **Cardinality** = number of **tuples (rows)**

This is a classic trap — students often confuse the two. Degree refers to the "dimension" (columns); cardinality refers to the "size" (rows).

</details>

---

**Q32.** The concept of a "domain" in the relational model refers to:

- A) The range of IP addresses a server can serve
- B) The set of all possible values an attribute can take
- C) The number of tables in a database
- D) The primary key of a relation

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **domain** is the set of all valid/atomic values an attribute can hold. For example, domain of "Age" might be integers 0–150; domain of "Gender" might be {'M', 'F', 'Other'}.

</details>

---

**Q33.** When a row is deleted from a parent table, and ON DELETE CASCADE is specified, what happens in the child table?

- A) The child rows are set to NULL
- B) The child rows referencing the deleted row are also deleted
- C) The deletion is prevented
- D) The child rows are set to a default value

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**ON DELETE CASCADE** automatically deletes all rows in the child table that reference the deleted parent row. This maintains referential integrity by propagating the deletion.

</details>

---

**Q34.** In a relation R(A, B, C), if A is the primary key, which of the following is a valid super key?

- A) {B}
- B) {B, C}
- C) {A, B}
- D) {C}

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Any **set containing a candidate key** is a super key. Since A is the primary key (a candidate key), any set containing A — like {A, B} — is a super key. {B} and {C} alone cannot uniquely identify tuples (not specified to be unique). {B,C} may or may not be, but {A,B} is guaranteed.

</details>

---

**Q35.** Which of the following statements about UNIQUE constraint is correct?

- A) UNIQUE columns cannot contain NULL values
- B) UNIQUE constraint is the same as PRIMARY KEY constraint
- C) A table can have multiple UNIQUE constraints
- D) UNIQUE constraint requires a single column

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A table can have **multiple UNIQUE constraints** (alternate keys), but only one PRIMARY KEY. UNIQUE columns **can** contain NULL in most DBMS (NULL is considered distinct). PRIMARY KEY = UNIQUE + NOT NULL.

</details>

---

**Q36.** If relation R has 5 attributes and the only candidate key is a single attribute A, how many possible super keys exist?

- A) 5
- B) 10
- C) 15
- D) 16

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

With 1 candidate key (A) and 4 remaining attributes (B,C,D,E), super keys = all subsets containing A = 2^4 = **16**.
{A}, {A,B}, {A,C}, {A,D}, {A,E}, {A,B,C}, {A,B,D}, {A,B,E}, {A,C,D}, {A,C,E}, {A,D,E}, {A,B,C,D}, {A,B,C,E}, {A,B,D,E}, {A,C,D,E}, {A,B,C,D,E} = 16.

</details>

---

## Topic 4: Relational Algebra & Calculus

---

**Q37.** The SELECT operation in relational algebra (σ) is equivalent to which SQL clause?

- A) SELECT
- B) FROM
- C) WHERE
- D) GROUP BY

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The relational algebra **σ (sigma/select)** filters **rows** based on a condition — equivalent to SQL's **WHERE** clause. The SQL SELECT clause corresponds to relational algebra's **π (project)** operation.

</details>

---

**Q38.** Relation R has 4 tuples and relation S has 6 tuples. What is the maximum number of tuples in R × S (Cartesian product)?

- A) 10
- B) 24
- C) 12
- D) 4

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The **Cartesian product** R × S produces every combination of tuples: |R| × |S| = 4 × 6 = **24 tuples**. The degree (columns) = deg(R) + deg(S).

</details>

---

**Q39.** Which of the following operations requires union compatibility?

- A) Natural Join
- B) Cartesian Product
- C) Set Difference
- D) Projection

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Union compatibility** (same number of attributes with compatible domains) is required for: **Union (∪)**, **Intersection (∩)**, and **Set Difference (−)**. Cartesian product, natural join, and projection do NOT require union compatibility.

</details>

---

**Q40.** Which relational algebra operator is equivalent to "find all students who have taken ALL courses offered"?

- A) Select (σ)
- B) Project (π)
- C) Division (÷)
- D) Natural Join (⋈)

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **Division (÷)** operator is used for "for all" type queries. ENROLLMENT ÷ COURSE gives students who are enrolled in ALL courses. It maps to ∀ (for all) in relational calculus.

</details>

---

**Q41.** A Left Outer Join of R and S:

- A) Returns only matching tuples from both R and S
- B) Returns all tuples from R, and matching tuples from S; unmatched S rows have NULLs
- C) Returns all tuples from R, and matching tuples from S; unmatched R rows have NULLs
- D) Returns all tuples from both R and S with NULLs for non-matching

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Left Outer Join (⟕)**: All tuples from the **left** (R) are included. For tuples in R that don't match any tuple in S, the S-attributes are filled with **NULL**. (Note: The question says "unmatched R rows have NULLs" — meaning R's unmatched rows appear with NULLs in the S columns.)

</details>

---

**Q42.** Consider: σ(A>5)(R ⋈ S). Which equivalence rule can optimize this query?

- A) Push the selection above the join
- B) Push the selection below the join (into R or S, depending on which relation has A)
- C) Replace join with Cartesian product
- D) Push the projection above the selection

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A key **heuristic optimization** is to **push selections down** (below joins) as early as possible to reduce the number of tuples before the join. If attribute A belongs to relation R, then σ(A>5)(R ⋈ S) ≡ σ(A>5)(R) ⋈ S.

</details>

---

**Q43.** Which of the following is TRUE about Natural Join?

- A) It includes duplicate columns for common attributes
- B) It is the same as Cartesian product
- C) It joins on all common attribute names and removes duplicate columns
- D) It always produces more tuples than a Cartesian product

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Natural Join** automatically joins on all attributes with the same name and same domain, and the result contains only one copy of the common attributes (no duplicates). It's different from a Cartesian product (which combines everything and keeps all columns).

</details>

---

**Q44.** In Tuple Relational Calculus (TRC), the expression { t | t ∈ Employee ∧ t.Salary > 50000 } is:

- A) Procedural
- B) Non-procedural
- C) Object-oriented
- D) Imperative

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**TRC (and DRC)** are **non-procedural** — you specify WHAT you want, not HOW to get it. **Relational Algebra** is procedural (step-by-step operations). SQL is based on relational calculus and is also non-procedural.

</details>

---

**Q45.** Codd's Theorem states that:

- A) Every relation must have a primary key
- B) SQL is equivalent to Relational Algebra
- C) Relational Algebra, safe TRC, and safe DRC are equivalent in expressive power
- D) All normal forms above BCNF are unnecessary

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Codd's Theorem** establishes equivalence: **Relational Algebra = Safe TRC = Safe DRC**. The "safe" qualifier is important — an unsafe calculus expression might generate an infinite result set, which is not allowed.

</details>

---

**Q46.** Given R(A,B) with tuples {(1,2),(1,3),(2,4)} and S(B,C) with tuples {(2,5),(4,6)}, what is R ⋈ S (Natural Join)?

- A) {(1,2,5),(2,4,6)}
- B) {(1,2,5),(1,3,?),(2,4,6)}
- C) {(1,2,5),(1,2,5),(2,4,6)}
- D) {(1,2,5)}

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: A**

Natural Join on common attribute B:
- (1,2) matches (2,5) → (1,2,5) ✅
- (1,3) — no matching B=3 in S → dropped
- (2,4) matches (4,6) → (2,4,6) ✅

Result: **{(1,2,5),(2,4,6)}** — only matching tuples; no NULLs (that's Outer Join behavior).

</details>

---

**Q47.** The operation π(A,B)(R) on relation R(A,B,C) will:

- A) Filter rows where column is A or B
- B) Return a relation with only columns A and B
- C) Rename columns A and B
- D) Return rows where A equals B

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Projection (π)** selects specific **columns** (attributes). π(A,B)(R) returns a relation containing only columns A and B, removing column C. Duplicate tuples are also removed (since it's a set operation).

</details>

---

**Q48.** R has degree 3 and 100 tuples; S has degree 4 and 200 tuples. The degree and maximum cardinality of R × S are:

- A) Degree=7, Cardinality=300
- B) Degree=12, Cardinality=20000
- C) Degree=7, Cardinality=20000
- D) Degree=12, Cardinality=300

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

- **Degree** of R × S = deg(R) + deg(S) = 3 + 4 = **7**
- **Cardinality** of R × S = |R| × |S| = 100 × 200 = **20,000**

</details>

---

**Q49.** Which of the following is NOT a basic relational algebra operation?

- A) Select (σ)
- B) Project (π)
- C) Natural Join (⋈)
- D) Cartesian Product (×)

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **basic (primitive) operations** are: σ, π, ∪, −, ×, ρ (rename). **Natural Join** is a **derived** operation (can be expressed using Cartesian product + select + project). Intersection (∩) and division (÷) are also derived.

</details>

---

**Q50.** In DRC, the expression {⟨n, s⟩ | ∃id (Employee(id, n, s) ∧ s > 50000)} retrieves:

- A) All employee IDs with salary > 50000
- B) Employee names and salaries where salary > 50000
- C) All employees who earn more than all others
- D) IDs of employees with salary 50000

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

In **DRC**, variables represent domain values. ⟨n, s⟩ in the result means we're retrieving tuples of (name, salary). The condition ∃id (Employee(id, n, s) ∧ s > 50000) means there exists an employee record with that id, name n, salary s, and s > 50000. Result: **names and salaries of employees earning more than 50000**.

</details>

---

## Topic 5: SQL

---

**Q51.** What is the correct order of execution of SQL clauses?

- A) SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
- B) FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY
- C) FROM → SELECT → WHERE → GROUP BY → HAVING → ORDER BY
- D) WHERE → FROM → SELECT → GROUP BY → HAVING → ORDER BY

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The logical execution order is:
**FROM → (JOIN) → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT**

This is why you cannot use a SELECT alias in the WHERE clause (alias doesn't exist yet at WHERE stage), but can use it in ORDER BY.

</details>

---

**Q52.** Which of the following SQL queries finds the second highest salary?

- A) `SELECT MAX(Salary) FROM Emp WHERE Salary < MAX(Salary)`
- B) `SELECT MAX(Salary) FROM Emp WHERE Salary < (SELECT MAX(Salary) FROM Emp)`
- C) `SELECT Salary FROM Emp ORDER BY Salary LIMIT 2`
- D) `SELECT SECOND(Salary) FROM Emp`

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The correct approach is a subquery: **inner query** finds the MAX salary; **outer query** finds the MAX salary that is less than that. Option A is wrong because you can't use aggregate in WHERE directly. Option C gives the top 2 salaries, not just the 2nd.

</details>

---

**Q53.** What does `COUNT(*)` return compared to `COUNT(column_name)`?

- A) They are always identical
- B) COUNT(*) counts all rows including NULLs; COUNT(column) ignores NULLs
- C) COUNT(*) ignores NULLs; COUNT(column) counts NULLs
- D) COUNT(*) counts distinct values only

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

`COUNT(*)` counts **all rows** including those with NULL values. `COUNT(column_name)` counts only rows where the specified column is **NOT NULL**. This is a very common MCQ trap.

</details>

---

**Q54.** Consider: `SELECT DeptID, AVG(Salary) FROM Employee GROUP BY DeptID HAVING AVG(Salary) > 50000 WHERE Age > 25`. This query is:

- A) Valid — returns departments with avg salary > 50000 for employees over 25
- B) Invalid — WHERE must come before GROUP BY
- C) Invalid — HAVING cannot use aggregate functions
- D) Valid — but returns wrong results

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**WHERE must come before GROUP BY** in SQL syntax. The correct query is:
```sql
SELECT DeptID, AVG(Salary) FROM Employee
WHERE Age > 25
GROUP BY DeptID
HAVING AVG(Salary) > 50000
```
The query as written is syntactically **invalid**.

</details>

---

**Q55.** What is the result of: `SELECT NULL = NULL` in SQL?

- A) TRUE
- B) FALSE
- C) NULL
- D) 1

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

In SQL, **NULL = NULL evaluates to NULL** (not TRUE). NULL represents unknown, so comparing two unknowns gives an unknown result. To check for NULL, you must use `IS NULL` or `IS NOT NULL`.

</details>

---

**Q56.** Which JOIN returns all rows from both tables, placing NULLs where there is no match?

- A) INNER JOIN
- B) LEFT JOIN
- C) RIGHT JOIN
- D) FULL OUTER JOIN

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**FULL OUTER JOIN** returns all rows from BOTH tables. Non-matching rows from either side get NULLs for the other table's columns. INNER JOIN = only matches; LEFT JOIN = all from left + matches from right; RIGHT JOIN = opposite.

</details>

---

**Q57.** Consider two tables: A has 5 rows, B has 3 rows with no FK relationship. What does `SELECT * FROM A CROSS JOIN B` return?

- A) 5 rows
- B) 3 rows
- C) 8 rows
- D) 15 rows

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**CROSS JOIN** (Cartesian product) returns every combination: 5 × 3 = **15 rows**. There is no join condition — every row from A is paired with every row from B.

</details>

---

**Q58.** Which of the following SQL statements will NOT work correctly to find NULL values?

- A) `WHERE col IS NULL`
- B) `WHERE col = NULL`
- C) `WHERE col IS NOT NULL`
- D) `WHERE COALESCE(col, 0) = 0`

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

`WHERE col = NULL` **never returns true** — comparing anything with NULL using `=` yields NULL (not TRUE). The correct syntax is `WHERE col IS NULL`. This is one of the most common SQL traps in MCQs.

</details>

---

**Q59.** What is the difference between UNION and UNION ALL?

- A) UNION ALL removes duplicates; UNION keeps them
- B) UNION removes duplicate rows; UNION ALL keeps all rows including duplicates
- C) UNION ALL is faster but returns fewer rows
- D) They produce identical results

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**UNION** removes duplicate rows (extra sort/comparison step, slower). **UNION ALL** retains all rows including duplicates (faster). Use UNION ALL when you know there are no duplicates or you need all rows for performance.

</details>

---

**Q60.** In SQL, a **correlated subquery** differs from a non-correlated subquery in that:

- A) It executes only once for the entire outer query
- B) It references a column from the outer query and re-executes for each outer row
- C) It is faster because it uses indexes
- D) It cannot use aggregate functions

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **correlated subquery** references a column from the outer query (e.g., `WHERE E1.DeptID = E2.DeptID`), so it must be **re-evaluated for each row** of the outer query — making it slower. A non-correlated subquery executes once and its result is reused.

</details>

---

**Q61.** What does the following query return?
```sql
SELECT Name FROM Employee WHERE DeptID IN (SELECT DeptID FROM Department WHERE Location = 'Mumbai');
```

- A) Names of departments in Mumbai
- B) Names of employees who work in departments located in Mumbai
- C) Names of employees not in Mumbai
- D) Syntax error

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The subquery retrieves all DeptIDs where Location = 'Mumbai'. The outer query retrieves employee Names where their DeptID is IN that list. Result: **names of employees working in Mumbai-located departments**.

</details>

---

**Q62.** Which view is NOT updatable in SQL?

- A) `CREATE VIEW V1 AS SELECT * FROM Employee WHERE Salary > 50000`
- B) `CREATE VIEW V2 AS SELECT EmpID, Name FROM Employee`
- C) `CREATE VIEW V3 AS SELECT DeptID, AVG(Salary) FROM Employee GROUP BY DeptID`
- D) `CREATE VIEW V4 AS SELECT * FROM Employee WHERE DeptID = 10`

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Views containing **GROUP BY, aggregates (AVG, COUNT, etc.), DISTINCT, UNION, or JOINs** are **NOT updatable**. V3 has GROUP BY + AVG — it's not directly updatable. V1, V2, V4 are single-table views without aggregates — generally updatable.

</details>

---

**Q63.** What is the output of:
```sql
SELECT 5 + NULL;
```

- A) 5
- B) 0
- C) NULL
- D) Error

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Any arithmetic operation involving NULL returns **NULL**. NULL propagates through expressions: 5 + NULL = NULL, NULL * 0 = NULL, etc. Use `COALESCE(col, 0)` to treat NULL as 0.

</details>

---

**Q64.** Which of the following correctly uses HAVING with an aggregate?

- A) `SELECT DeptID FROM Employee WHERE COUNT(*) > 5 GROUP BY DeptID`
- B) `SELECT DeptID, COUNT(*) FROM Employee GROUP BY DeptID HAVING COUNT(*) > 5`
- C) `SELECT DeptID FROM Employee HAVING COUNT(*) > 5`
- D) `SELECT DeptID FROM Employee GROUP BY DeptID WHERE COUNT(*) > 5`

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

HAVING must come **after GROUP BY** and can use aggregate functions. WHERE cannot use aggregates. The correct syntax is: `SELECT ... FROM ... GROUP BY ... HAVING aggregate_condition`.

</details>

---

**Q65.** Which SQL constraint ensures a column value falls within a specific range?

- A) NOT NULL
- B) UNIQUE
- C) CHECK
- D) FOREIGN KEY

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **CHECK** constraint allows you to specify a condition that column values must satisfy, e.g., `CHECK (Age >= 18 AND Age <= 65)` or `CHECK (Salary > 0)`. It enforces domain-level business rules.

</details>

---

**Q66.** What does this query return?
```sql
SELECT * FROM A LEFT JOIN B ON A.id = B.id WHERE B.id IS NULL;
```

- A) All rows from A that have matching rows in B
- B) All rows from A that do NOT have a matching row in B
- C) All rows from B with no match in A
- D) All rows from both A and B

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

This is a classic pattern to find **rows in A with no match in B** (equivalent to A MINUS B or LEFT ANTI-JOIN). The LEFT JOIN includes all A rows; filtering `WHERE B.id IS NULL` keeps only those A rows where no matching B row was found.

</details>

---

**Q67.** In SQL, the `COALESCE(a, b, c)` function returns:

- A) The sum of a, b, and c
- B) NULL if any of a, b, c is NULL
- C) The first non-NULL value among a, b, c
- D) The last non-NULL value among a, b, c

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

`COALESCE(a, b, c)` returns the **first non-NULL value** in the list. If a is not NULL, returns a. If a is NULL, checks b. If all are NULL, returns NULL. Very useful for handling NULL values in expressions.

</details>

---

**Q68.** Which of the following is TRUE about a NATURAL JOIN in SQL?

- A) You must specify the join column explicitly
- B) It automatically joins on all columns with the same name and removes duplicate columns
- C) It is the same as a CROSS JOIN
- D) It returns NULLs for non-matching rows

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**NATURAL JOIN** automatically identifies columns with the same name, joins on them, and shows only one copy of those columns in the result. If tables have no common column names, it behaves like a CROSS JOIN.

</details>

---

**Q69.** What does `SELECT DISTINCT Name FROM Employee` do?

- A) Returns employee names with unique IDs
- B) Returns one row per distinct Name value (removes duplicates)
- C) Returns names sorted alphabetically
- D) Returns names that appear only once in the table

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

`DISTINCT` removes **duplicate values** from the result set — if 'Alice' appears 3 times, only 1 'Alice' is returned. This is different from "appears only once" — it returns one instance regardless of how many times it appeared.

</details>

---

**Q70.** Which of the following SQL statements creates a table with a foreign key that prevents deletion of parent rows if child rows exist?

- A) `FOREIGN KEY (DeptID) REFERENCES Dept(DeptID) ON DELETE CASCADE`
- B) `FOREIGN KEY (DeptID) REFERENCES Dept(DeptID) ON DELETE SET NULL`
- C) `FOREIGN KEY (DeptID) REFERENCES Dept(DeptID) ON DELETE RESTRICT`
- D) `FOREIGN KEY (DeptID) REFERENCES Dept(DeptID) ON DELETE SET DEFAULT`

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**ON DELETE RESTRICT** (or NO ACTION) **prevents** the deletion of a parent row if there are child rows referencing it. This is the strictest option for maintaining referential integrity by blocking the deletion.

</details>

---

## Topic 6: Normalization

---

**Q71.** A relation is in 1NF if:

- A) All non-key attributes are fully functionally dependent on the primary key
- B) All attributes are atomically valued (no repeating groups or multi-valued attributes)
- C) No transitive dependencies exist
- D) Every determinant is a candidate key

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**1NF** requires:
- All attribute values are **atomic** (no arrays, lists, or nested relations)
- No repeating groups
- Each row is unique (has a primary key)

Full functional dependency on PK = 2NF; no transitive deps = 3NF; every determinant is candidate key = BCNF.

</details>

---

**Q72.** Consider relation R(A, B, C, D) with PK = {A, B} and FD: B → C. Which normal form does R violate?

- A) 1NF
- B) 2NF
- C) 3NF
- D) BCNF

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

FD B → C means C depends only on **part of the composite PK (B)**, not on the whole key {A,B}. This is a **partial dependency** — a violation of **2NF**. To fix: decompose into R1(A,B,D) and R2(B,C).

</details>

---

**Q73.** Consider R(A, B, C) with PK = A and FDs: A → B, B → C. Which violation exists?

- A) Partial dependency (violates 2NF)
- B) Transitive dependency (violates 3NF)
- C) Multi-valued dependency (violates 4NF)
- D) No violation

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A → B and B → C implies A → C **transitively**. C depends on A through B (non-key → non-key). This is a **transitive dependency** violating **3NF**. Decompose into: R1(A,B) and R2(B,C).

</details>

---

**Q74.** BCNF is violated when:

- A) A non-key attribute partially depends on the primary key
- B) A transitive dependency exists
- C) A determinant of an FD is NOT a super key
- D) Multi-valued dependencies exist

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**BCNF** requires: for every non-trivial FD X → Y, X must be a **super key**. If any determinant (LHS of an FD) is NOT a super key, BCNF is violated. This is stricter than 3NF, which allows exceptions for prime attributes.

</details>

---

**Q75.** The key difference between 3NF and BCNF is:

- A) 3NF allows partial dependencies; BCNF does not
- B) 3NF allows FDs where the RHS is a prime attribute; BCNF does not
- C) BCNF allows transitive dependencies; 3NF does not
- D) They are the same

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

In **3NF**, for X → Y to be acceptable, either X is a super key OR Y is a **prime attribute** (part of some candidate key). In **BCNF**, X MUST be a super key — no exceptions. So BCNF is stricter: it eliminates all FDs that 3NF allows when Y is prime.

</details>

---

**Q76.** Which of the following decomposition properties can ALWAYS be guaranteed for 3NF but NOT always for BCNF?

- A) Lossless join
- B) Dependency preservation
- C) Both lossless and dependency-preserving
- D) Neither

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**3NF** decomposition algorithms (like Bernstein's synthesis) always guarantee both lossless join AND **dependency preservation**. **BCNF** decomposition always guarantees lossless join but may **NOT preserve all FDs** (some FDs might only be verifiable after joining).

</details>

---

**Q77.** The closure of attribute set {A} under FDs {A→B, B→C, C→D} is:

- A) {A, B}
- B) {A, B, C}
- C) {A, B, C, D}
- D) {A}

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Compute A+:
- Start: {A}
- A → B: {A, B}
- B → C: {A, B, C}
- C → D: {A, B, C, D}

No more FDs apply. **A+ = {A, B, C, D}**. If this equals all attributes of a relation, A is a candidate key.

</details>

---

**Q78.** Armstrong's axiom that states "if X → Y, then XZ → YZ" is called:

- A) Reflexivity
- B) Transitivity
- C) Augmentation
- D) Decomposition

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Augmentation**: if X → Y, then for any Z, XZ → YZ (adding the same attributes to both sides preserves the FD). The three primary axioms are: Reflexivity, Augmentation, and Transitivity. Union, Decomposition, and Pseudotransitivity are derived rules.

</details>

---

**Q79.** Which of the following is an example of an insertion anomaly?

- A) When a student name changes, multiple records need updating
- B) When a course can only be added if at least one student is enrolled in it
- C) When deleting the last student in a department also deletes department info
- D) When the same department name is stored in multiple rows

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

An **insertion anomaly** occurs when you cannot insert certain data without inserting other unrelated data. If course info is stored only in the enrollment table, you can't add a course without a student enrolled. Option A = update anomaly; C = deletion anomaly; D = redundancy.

</details>

---

**Q80.** Relation R(StudentID, CourseID, Grade, CourseName, InstructorID, InstructorName) has FDs:
- {StudentID, CourseID} → Grade
- CourseID → CourseName, InstructorID
- InstructorID → InstructorName

The minimum number of tables needed to achieve BCNF is:

- A) 2
- B) 3
- C) 4
- D) 1

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

Decompose to BCNF:
1. **ENROLLMENT** (StudentID, CourseID, Grade) — PK: {StudentID, CourseID}
2. **COURSE** (CourseID, CourseName, InstructorID) — PK: CourseID
3. **INSTRUCTOR** (InstructorID, InstructorName) — PK: InstructorID

All three tables are in BCNF. = **3 tables**.

</details>

---

**Q81.** A lossless decomposition of R(A,B,C) into R1(A,B) and R2(B,C) requires:

- A) A → BC
- B) B → AC or B → A or B → C
- C) B → A (B is a key of R1) OR B → C (B is a key of R2)
- D) A → B and B → C simultaneously

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **lossless join test** for 2-relation decomposition: R1∩R2 = {B}. Lossless if B → R1 = {A,B} or B → R2 = {B,C}. This means B must functionally determine all attributes of R1 (i.e., B → A) OR all attributes of R2 (i.e., B → C). So B must be a key/super key of at least one of the resulting relations.

</details>

---

**Q82.** Which normal form deals specifically with Multi-Valued Dependencies (MVDs)?

- A) 3NF
- B) BCNF
- C) 4NF
- D) 5NF

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**4NF** addresses **Multi-Valued Dependencies (MVDs)** (X →→ Y). A relation in BCNF can still have MVD-based redundancies. 4NF requires: for every non-trivial MVD X →→ Y, X must be a super key.

</details>

---

**Q83.** Consider FD: {A,B} → C and FD: A → B. Is {A,B} → C redundant?

- A) Yes, because A → C can be derived
- B) No, because both B and C are needed
- C) Yes, since A → B and B → C would imply A → C, but A → C is not given
- D) Yes, because by augmentation A → B implies AB → C (i.e., A → C via A → B)

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

Given A → B (augment both sides with A): A → AB (reflexivity). Since A → AB and AB → C, by transitivity A → C. But more directly: A → B means AB has an **extraneous attribute B** on the LHS of AB → C. So AB → C can be simplified to A → C, making {A,B} → C redundant (replace with A → C). This is how canonical covers are computed.

</details>

---

**Q84.** Which of the following decompositions of R(A,B,C,D) with FD A→BCD into R1(A,B,C) and R2(A,D) is:

- A) Lossless but not dependency-preserving
- B) Dependency-preserving but lossy
- C) Both lossless and dependency-preserving
- D) Neither lossless nor dependency-preserving

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Lossless**: R1∩R2 = {A}. A → R1(A,B,C) since A is the key → lossless ✅
**Dependency-preserving**: The only FD A→BCD can be checked in R1 (A→BC) and R2 (A→D) without joining → dependency preserved ✅
Both properties hold.

</details>

---

**Q85.** A relation R(A,B,C) where A→B, A→C (A is the key) is in which normal form?

- A) 1NF only
- B) 2NF only
- C) 3NF only
- D) BCNF

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

A is the only candidate key. Both FDs (A→B, A→C) have A (a super key) on the LHS. No partial deps (single attribute key can't have partial deps). No transitive deps. Every determinant is a super key. **R is in BCNF** (and therefore also in 1NF, 2NF, 3NF).

</details>

---

**Q86.** In the context of normalization, "extraneous attribute" refers to:

- A) An attribute not in any FD
- B) An attribute that can be removed from the LHS of an FD without changing the closure
- C) A multivalued attribute
- D) An attribute that appears in every tuple

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

An **extraneous attribute** is one that can be removed from either the LHS or RHS of an FD without changing the set of FDs that can be derived. Removing extraneous attributes from FDs is part of computing the **canonical/minimal cover**.

</details>

---

**Q87.** R(A,B,C,D) has FDs: AB→C, C→D, D→A. The candidate keys are:

- A) {A,B} only
- B) {A,B} and {B,C}
- C) {A,B}, {B,C}, and {B,D}
- D) {C,D} only

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Find all candidate keys:
- {A,B}+: AB→C, C→D, D→A → {A,B,C,D} ✅ (candidate key)
- {B,C}+: C→D, D→A → {B,C,D,A} = {A,B,C,D} ✅ (candidate key)
- {B,D}+: D→A → {B,D,A}; AB→C → {A,B,C,D} ✅ (candidate key)
- {A,B}, {B,C}, {B,D} are all candidate keys.

</details>

---

**Q88.** Normalization is primarily done to:

- A) Improve query performance
- B) Increase data redundancy
- C) Eliminate data redundancy and update anomalies
- D) Add more tables to the database

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Normalization** aims to eliminate **data redundancy** and prevent **update anomalies** (insertion, deletion, and update anomalies). Note: Normalization may sometimes decrease query performance (more joins needed) — which is why some production databases are intentionally **denormalized** for performance.

</details>

---

**Q89.** Which of the following is NOT a type of anomaly that normalization addresses?

- A) Insertion anomaly
- B) Deletion anomaly
- C) Update anomaly
- D) Concurrency anomaly

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

Normalization addresses **Insertion, Deletion, and Update anomalies** — all related to data redundancy in poorly designed tables. **Concurrency anomalies** (dirty reads, lost updates) are handled by **Concurrency Control** mechanisms (locks, timestamps, isolation levels) — not normalization.

</details>

---

**Q90.** 5NF (Project-Join Normal Form) deals with:

- A) Transitive functional dependencies
- B) Multi-valued dependencies
- C) Join dependencies that cannot be derived from candidate keys
- D) Partial functional dependencies

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**5NF** addresses **join dependencies** — a relation should not be decomposable into smaller relations unless the join dependency is implied by the candidate keys. Every 4NF relation is in 5NF if the only join dependencies are those implied by candidate keys. This is the highest commonly discussed normal form.

</details>

---

## Topic 7: Transactions & Concurrency Control

---

**Q91.** The ACID property that ensures a transaction either completes fully or has no effect at all is:

- A) Consistency
- B) Isolation
- C) Atomicity
- D) Durability

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Atomicity** = "all or nothing". If any part of a transaction fails, the entire transaction is rolled back. Example: In a bank transfer (debit account A, credit account B), both must succeed or neither should happen.

</details>

---

**Q92.** The ACID property that ensures committed transaction results survive system failures is:

- A) Atomicity
- B) Consistency
- C) Isolation
- D) Durability

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**Durability** ensures that once a transaction is committed, its effects are **permanently recorded** even if the system crashes. This is implemented via write-ahead logging (WAL) and checkpointing.

</details>

---

**Q93.** T1 writes a value X = 50. T2 reads X = 50. T1 then aborts (rolls back). Now T2 has an invalid value. This is called:

- A) Non-repeatable read
- B) Phantom read
- C) Dirty read
- D) Lost update

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A **dirty read** occurs when T2 reads data that T1 has modified but **not yet committed**. If T1 aborts, T2 has read "dirty" (invalid) data that was never officially written to the database.

</details>

---

**Q94.** T1 reads a value X = 10. T2 then updates X = 20 and commits. T1 reads X again and gets 20. This is called:

- A) Dirty read
- B) Non-repeatable read
- C) Phantom read
- D) Lost update

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **non-repeatable read** occurs when T1 reads the same data item twice and gets **different values** because another transaction (T2) modified and committed in between. The "repeat" of the read gives a different result.

</details>

---

**Q95.** T1 executes `SELECT COUNT(*) FROM Orders WHERE Status = 'Pending'` and gets 5. T2 then inserts a new pending order and commits. T1 runs the same query and gets 6. This is called:

- A) Dirty read
- B) Non-repeatable read
- C) Phantom read
- D) Lost update

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A **phantom read** occurs when T1 re-executes a query and gets a **different set of rows** because T2 inserted or deleted rows that match T1's query condition. The new row is a "phantom" — it appeared between T1's two identical queries.

</details>

---

**Q96.** At which isolation level are dirty reads prevented but non-repeatable reads are still possible?

- A) READ UNCOMMITTED
- B) READ COMMITTED
- C) REPEATABLE READ
- D) SERIALIZABLE

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**READ COMMITTED** prevents dirty reads (only committed data is read) but allows non-repeatable reads (another transaction can update and commit between two reads by T1). It's the default isolation level in most DBMS (PostgreSQL, Oracle, SQL Server).

</details>

---

**Q97.** Which isolation level prevents ALL three concurrency problems: dirty read, non-repeatable read, and phantom read?

- A) READ UNCOMMITTED
- B) READ COMMITTED
- C) REPEATABLE READ
- D) SERIALIZABLE

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**SERIALIZABLE** is the highest isolation level — it prevents all three anomalies. Transactions execute as if they were serial (one at a time). It provides maximum correctness but minimum concurrency.

</details>

---

**Q98.** In 2-Phase Locking (2PL), the "lock point" is:

- A) The point where the transaction acquires its first lock
- B) The point where the transaction releases its last lock
- C) The point where the last lock is acquired (before any lock is released)
- D) The middle of the transaction

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

The **lock point** in 2PL is the point where the **last lock is acquired** — this is the boundary between the growing phase (acquiring locks) and the shrinking phase (releasing locks). No new lock can be acquired after the lock point.

</details>

---

**Q99.** Which variant of 2PL prevents cascading rollbacks?

- A) Basic 2PL
- B) Strict 2PL
- C) Conservative 2PL
- D) Timestamp-based protocol

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Strict 2PL** holds all **exclusive (write) locks** until the transaction commits or aborts. This prevents other transactions from reading uncommitted data, thus preventing cascading rollbacks (and dirty reads). **Conservative 2PL** prevents deadlocks by acquiring all locks upfront.

</details>

---

**Q100.** In the context of deadlocks, the "Wait-For Graph" is used to:

- A) Show the order in which transactions acquire locks
- B) Detect deadlocks by identifying cycles
- C) Prevent deadlocks by assigning priorities
- D) Determine the optimal lock acquisition order

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The **Wait-For Graph (WFG)** has transactions as nodes and a directed edge Ti → Tj if Ti is waiting for a lock held by Tj. A **cycle** in the WFG indicates a **deadlock**. The system then selects a victim transaction to abort and resolve the cycle.

</details>

---

**Q101.** In the Wound-Wait deadlock prevention scheme, if Ti (older) requests a lock held by Tj (younger):

- A) Ti waits for Tj to release the lock
- B) Ti is aborted (wounds itself)
- C) Tj is aborted (wounded by Ti)
- D) Both Ti and Tj are aborted

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Wound-Wait**: Older transaction is more powerful.
- Older requests lock held by Younger → **Younger is aborted** (wounded) — Ti wounds Tj
- Younger requests lock held by Older → **Younger waits**

Memory: "Old wounds Young; Young waits for Old."

</details>

---

**Q102.** In the Wait-Die deadlock prevention scheme, if Ti (younger) requests a lock held by Tj (older):

- A) Ti waits for Tj
- B) Ti dies (aborts)
- C) Tj dies (aborts)
- D) Ti wounds Tj

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Wait-Die**: Older transaction is allowed to wait; Younger aborts (dies).
- Older requests lock held by Younger → **Older waits**
- Younger requests lock held by Older → **Younger dies (aborts)**

Memory: "Old waits; Young dies."

</details>

---

**Q103.** A schedule is conflict serializable if and only if its:

- A) Lock graph is acyclic
- B) Precedence (serialization) graph is acyclic
- C) Wait-for graph is acyclic
- D) Dependency graph has no transitive edges

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Conflict serializability** is tested using the **precedence graph** (also called serialization graph). An edge Ti → Tj means Ti has a conflicting operation that precedes Tj's conflicting operation. If the graph is **acyclic**, the schedule is conflict serializable.

</details>

---

**Q104.** Two operations conflict if they:

- A) Belong to the same transaction
- B) Access different data items
- C) Belong to different transactions, access the same data item, and at least one is a write
- D) Both perform read operations on the same item

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Conflicting operations** require ALL THREE conditions:
1. Different transactions
2. Same data item
3. At least one is a WRITE

Read-Read on same item = NOT a conflict (reads don't interfere). Write-Write and Read-Write are conflicts.

</details>

---

**Q105.** The Thomas Write Rule is an optimization that:

- A) Allows a late-arriving write to overwrite a more recent write
- B) Ignores (skips) an obsolete write when a newer transaction has already written the same item
- C) Forces a transaction to abort on any write conflict
- D) Allows dirty reads in the timestamp protocol

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The **Thomas Write Rule**: If TS(Ti) < W-TS(X) (a newer transaction has already written X), instead of aborting Ti, simply **skip (ignore) Ti's write**. This makes the timestamp protocol more permissive and avoids unnecessary aborts while still maintaining correctness.

</details>

---

**Q106.** WAL (Write-Ahead Logging) protocol states:

- A) Data must be written to disk before the log record
- B) Log records must be written to disk before the corresponding data page
- C) Logs are written only after a commit
- D) Logs are written only for read operations

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Write-Ahead Logging**: Before any data page is written to disk (after modification), the corresponding **log record must first be written to disk**. This ensures recovery is possible — if a crash occurs after log write but before data write, the system can redo/undo using the log.

</details>

---

**Q107.** A serial schedule is:

- A) Always incorrect due to resource wastage
- B) Always correct (consistent) but may have low concurrency
- C) A schedule that can cause dirty reads
- D) A schedule that is always the most efficient

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **serial schedule** executes transactions one after another (no interleaving) — it is **always correct** by definition. However, it has **low concurrency** (throughput) because CPU/disk is idle while one transaction waits for I/O. Concurrency control aims to find schedules equivalent to serial ones.

</details>

---

**Q108.** Cascading rollback occurs when:

- A) Multiple transactions commit at the same time
- B) T1 aborts and T2 (which read T1's uncommitted data) must also abort
- C) A transaction exceeds its time limit
- D) Two transactions deadlock

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Cascading rollback** (or cascading abort): if T1 writes X, T2 reads that value (dirty read), and T1 aborts → T2 must also abort (because it read invalid data). This cascade can propagate to more transactions. Strict 2PL prevents this.

</details>

---

**Q109.** A schedule S1: T1 reads A, T2 reads A, T1 writes A, T2 writes A. This schedule has which problem?

- A) Dirty read
- B) Non-repeatable read
- C) Lost update
- D) Phantom read

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

Both T1 and T2 read A first, then both write A. T1's write is based on the original value it read. T2's write also based on the original value it read. T2's final write **overwrites T1's write**, so T1's update is **lost**. This is a **lost update** problem.

</details>

---

**Q110.** Which of the following is TRUE about timestamp-based concurrency control?

- A) It uses locks to prevent conflicts
- B) It is deadlock-prone
- C) It is deadlock-free but may cause starvation
- D) It always allows all operations without any abort

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Timestamp-based protocols** are **deadlock-free** because transactions don't wait for each other (they either proceed or abort). However, a transaction that repeatedly gets conflicting timestamps and is repeatedly aborted can suffer **starvation**. This is a trade-off compared to lock-based protocols.

</details>

---

## Topic 8: Indexing & Hashing

---

**Q111.** Which index type has one index entry for every record in the data file?

- A) Sparse Index
- B) Primary Index
- C) Dense Index
- D) Clustering Index

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

A **Dense Index** has **one index entry per record** (every record has an index entry pointing to it). A **Sparse Index** has one entry per block (or per some records), which is smaller but requires sequential scan within a block. Sparse index requires the file to be ordered.

</details>

---

**Q112.** A primary index is built on:

- A) Any non-key field of an ordered file
- B) The ordering key field of an ordered file
- C) Any field of an unordered file
- D) A secondary key field

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **Primary Index** is defined on the **ordering key field** of an **ordered (sequentially sorted) file**. It's a sparse index — one entry per disk block (pointing to the first record in each block). It's built on the field used to physically sort the file.

</details>

---

**Q113.** The main advantage of B+ Tree over B-Tree for database indexing is:

- A) B+ Tree uses less memory
- B) B+ Tree allows range queries efficiently because leaf nodes are linked
- C) B+ Tree has a smaller height
- D) B+ Tree can store more data per node

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

In a **B+ Tree**, all actual data/pointers reside in **leaf nodes**, and leaf nodes are **linked in a doubly linked list**. This allows efficient **range queries** by traversing the leaf chain. B-Tree stores data in all nodes, making range queries less efficient (requires tree traversal up and down).

</details>

---

**Q114.** In a B+ tree of order m, what is the minimum number of keys in an internal (non-root) node?

- A) 1
- B) ⌈m/2⌉ - 1
- C) m - 1
- D) ⌊m/2⌋

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

In a B+ tree of order m:
- Max children per internal node = m
- Min children per internal node (non-root) = ⌈m/2⌉
- Min keys = min children - 1 = **⌈m/2⌉ - 1**
- Max keys = m - 1

</details>

---

**Q115.** Static hashing suffers from which major limitation?

- A) It cannot handle equality queries
- B) It performs poorly when the number of records grows significantly beyond the initial bucket count
- C) It cannot handle collisions
- D) It requires sorted data

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Static hashing** has a fixed number of buckets. If the database grows significantly, buckets overflow, leading to long overflow chains and degraded performance. **Dynamic/Extendible hashing** solves this by allowing the number of buckets to grow/shrink dynamically.

</details>

---

**Q116.** In linear probing (open addressing), if a hash table has size 10 and h(k) = k mod 10, where would key 25 be stored if positions 5, 6, 7 are already occupied?

- A) Position 5
- B) Position 6
- C) Position 7
- D) Position 8

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

h(25) = 25 mod 10 = **5**. Position 5 is occupied → try 6 (occupied) → try 7 (occupied) → try **8** (empty). Linear probing increments by 1 each time until an empty slot is found.

</details>

---

**Q117.** A secondary index differs from a primary index in that:

- A) Secondary index is always sparse
- B) Secondary index is built on a non-ordering field (may be non-key)
- C) Secondary index can only be used for range queries
- D) Secondary index must be a clustered index

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **secondary index** is built on a **non-ordering field** of the file — the file is not physically sorted by this field. Secondary indexes are typically **dense** (one entry per record) because the data is not ordered, so you can't assume records are clustered by the index field.

</details>

---

**Q118.** Which data structure is most suitable for an equality-only query workload (no range queries)?

- A) B+ Tree
- B) B Tree
- C) Hash Index
- D) ISAM

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

**Hash Index** provides O(1) average-case lookup for **equality queries** (e.g., `WHERE id = 5`). B+ trees provide O(log n) for both equality and range queries but are overkill for equality-only workloads. Hashing cannot efficiently support range queries.

</details>

---

**Q119.** In extendible hashing, when a bucket overflows and its local depth equals the global depth:

- A) Only the overflowing bucket is split
- B) The directory is doubled and the bucket is split
- C) A new hash function is chosen
- D) The overflow records are stored in a linked chain

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

In **extendible hashing**: when local depth < global depth → only the bucket is split (directory entry updated). When local depth = global depth → the **directory is doubled** (global depth incremented) and then the bucket is split.

</details>

---

**Q120.** The clustering index:

- A) Is built on a non-key, non-ordering field
- B) Is built on a non-key ordering field where records are physically ordered by that field
- C) Requires a dense index structure
- D) Is the same as a secondary index

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

A **Clustering Index** (or cluster index) is built on a **non-key field** that the file is **physically sorted by** (ordering field). One index entry per distinct value of the field. Since it's a non-key field, multiple records can have the same value (unlike primary index which is on key field).

</details>

---

## Topic 9: File Organization & Query Processing

---

**Q121.** For which type of query is sequential (ordered) file organization MOST efficient?

- A) Point queries (exact match on key)
- B) Range queries on the ordering key
- C) Equality queries on non-ordering fields
- D) Counting total records

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Sequential/Ordered file** organization excels at **range queries** on the ordering key (e.g., `WHERE Salary BETWEEN 50000 AND 80000`) because records are physically sorted — you find the start and read sequentially. For point queries, hashing is better. For non-ordering field queries, both are equally bad (full scan).

</details>

---

**Q122.** Which join algorithm is most efficient when both relations fit in memory?

- A) Block Nested Loop Join
- B) Sort-Merge Join
- C) Hash Join
- D) Index Nested Loop Join

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: C**

If both relations fit in memory, **Hash Join** is typically the most efficient — it builds a hash table of one relation in memory and probes with the other, achieving approximately O(n) time. When relations don't fit in memory, Sort-Merge or Block Nested Loop are used.

</details>

---

**Q123.** The primary purpose of a query optimizer is to:

- A) Ensure SQL syntax is correct
- B) Select the most efficient execution plan among equivalent plans
- C) Rewrite SQL into stored procedures
- D) Cache query results

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The **query optimizer** takes a relational algebra expression (from the parser), generates multiple **equivalent execution plans** using equivalence rules, estimates their costs (using statistics), and selects the **least expensive plan** for execution.

</details>

---

**Q124.** Which heuristic optimization rule should be applied FIRST to a query involving a join and a selection?

- A) Perform the join first, then apply the selection
- B) Push the selection down below the join (apply selection as early as possible)
- C) Replace the join with a Cartesian product
- D) Apply projection before selection

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

The most important heuristic is to **push selections (σ) as far down** in the query tree as possible — apply them before joins to reduce the number of tuples that need to be joined. This dramatically reduces intermediate result sizes.

</details>

---

**Q125.** Pipelining in query execution refers to:

- A) Storing intermediate results on disk between operations
- B) Passing output of one operator directly as input to the next without materializing
- C) Parallel execution on multiple CPUs
- D) Using multiple indexes simultaneously

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Pipelining** avoids materializing (writing to disk) intermediate results. The output tuples of one operator are passed directly as input to the next operator as they are produced. This reduces disk I/O significantly. The alternative is **materialization** — storing intermediate results in temp tables.

</details>

---

**Q126.** Block Nested Loop Join is preferred over Simple Nested Loop Join because:

- A) It uses less memory
- B) It exploits buffer pages to reduce the number of disk I/O operations
- C) It can handle non-equi joins
- D) It is simpler to implement

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: B**

**Block Nested Loop Join** reads the outer relation in blocks (multiple pages at a time) and compares each block against the entire inner relation. This reduces I/O from n_R × n_S (simple NL) to (n_R / B) × n_S (where B = buffer pages available) — a dramatic improvement.

</details>

---

**Q127.** Which of the following operations is equivalent to: `SELECT * FROM R, S WHERE R.A = S.A`?

- A) R ∪ S
- B) R ⋈ S (Natural Join on attribute A, if A is the only common attribute)
- C) R − S
- D) σ(R.A = S.A)(R × S)

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D** (and B is also equivalent if A is the only common attribute)

`SELECT * FROM R, S WHERE R.A = S.A` is equivalent to **σ(R.A = S.A)(R × S)** — select from the Cartesian product where A values match. This is also the definition of an **equijoin**, which is equivalent to natural join if A is the only common attribute name (natural join also removes the duplicate column).

</details>

---

**Q128.** In terms of I/O cost, which join algorithm has the lowest cost when an index exists on the join attribute of the inner relation?

- A) Sort-Merge Join
- B) Block Nested Loop Join
- C) Hash Join
- D) Index Nested Loop Join

<details>
<summary>✅ Answer & Explanation</summary>

**Answer: D**

**Index Nested Loop Join** is optimal when an index exists on the join attribute of the inner (S) relation. For each tuple in the outer (R) relation, instead of scanning all of S, it uses the index to directly find matching S tuples. Cost ≈ n_R + n_R × (index lookup cost), which is much less than full scan.

</details>

---

## 🎯 Rapid-Fire Summary Table

| Topic | Key MCQ Traps |
|---|---|
| DBMS Basics | TRUNCATE=DDL, DELETE=DML; Logical DI harder than Physical DI |
| ER Model | Double rectangle=weak entity, derived=dashed ellipse, M:N needs 3 tables |
| Keys | All CKs are SKs; not all SKs are CKs; FK can be NULL; PK cannot |
| Rel. Algebra | σ=WHERE, π=SELECT; Natural Join ≠ Equijoin (duplicate col removed); ÷ = "for all" |
| SQL | NULL=NULL is NULL; COUNT(*) ≠ COUNT(col); WHERE before GROUP BY |
| Normalization | 2NF=partial deps; 3NF=transitive deps; BCNF=every LHS must be super key; 4NF=MVDs |
| Transactions | REPEATABLE READ prevents non-repeatable read but not phantom |
| 2PL | Guarantees serializability but NOT deadlock-free |
| B+ Tree | Leaf nodes linked; all data in leaves; preferred over B-Tree for DBMS |
| Hashing | O(1) equality only; cannot do range queries efficiently |

---

*Total: 128 MCQs | All major DBMS subtopics covered*  
*Difficulty: Mixed (UGC-NET / GATE / SSC / Banking level)*
