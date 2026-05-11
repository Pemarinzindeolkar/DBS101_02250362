# Unit 5 – Normalisation and Functional Dependencies

## Why Normalisation is Needed

Without normalisation, a relation can have serious problems.

**Redundancy** – the same fact gets repeated many times. When a department name and office are stored with every student in that department, the office information appears over and over.

**Update anomaly** – changing one fact requires updating many rows. If a department office changes, every student row for that department must be updated.

**Insertion anomaly** – you cannot insert a fact without adding some unrelated fact. A new department cannot be added until at least one student is enrolled.

**Deletion anomaly** – deleting one fact accidentally removes another useful fact. Deleting the last student in a department also deletes the department information.

The main goal of good relational design is that each fact should be stored in only one place.

---

## Decomposition

Decomposition means splitting a relation into two or more smaller relations to remove redundancy.

### Lossless-Join Decomposition

When you split a relation and then join the pieces back together, you must get exactly the original relation. No extra rows should appear and no rows should disappear.

A decomposition is lossless if the common attributes of the two new relations functionally determine all attributes of at least one of them.

### Dependency Preservation

It is desirable that all functional dependencies from the original relation can still be checked on the decomposed relations without needing to join them back together. When this is true, the decomposition preserves dependencies.

---

## Functional Dependency Theory

A functional dependency (FD) is written as X → Y. It means that whenever two tuples agree on all attributes in set X, they must also agree on all attributes in set Y. In simple terms, X determines Y.

**Important terms:**
- **Determinant** – the left-hand side of an FD
- **Dependent** – the right-hand side
- **Trivial FD** – Y is a subset of X, such as AB → A
- **Nontrivial FD** – Y is not a subset of X
- **Superkey** – a set of attributes that uniquely identifies a tuple
- **Candidate key** – a minimal superkey

### Armstrong's Axioms

These are the basic inference rules for functional dependencies.

**Reflexivity:** If Y is a subset of X, then X → Y. This means trivial dependencies always hold.

**Augmentation:** If X → Y, then XZ → YZ. Adding the same attributes to both sides does not change the dependency.

**Transitivity:** If X → Y and Y → Z, then X → Z. Dependencies chain together.

### Derived Rules

**Union:** If X → Y and X → Z, then X → YZ.

**Decomposition:** If X → YZ, then X → Y and X → Z.

**Pseudotransitivity:** If X → Y and WY → Z, then WX → Z.

### Attribute Closure

The closure of an attribute set X, written as X⁺, is the set of all attributes that can be functionally determined by X using the given set of dependencies.

Closure is used to:
- Test whether X is a superkey
- Test whether a given FD is implied by the dependency set
- Help find all candidate keys

### Canonical Cover

A canonical cover is a minimal equivalent set of functional dependencies. It has:
- No extraneous attributes on either side of any FD
- No redundant dependencies
- One FD per left-hand side whenever possible

---

## Normal Forms

Normal forms are formal standards for organizing relations to reduce redundancy and avoid anomalies.

### First Normal Form (1NF)

A relation is in 1NF if every attribute contains only atomic values. Each cell must hold exactly one value, and there should be no repeating groups or multivalued attributes.

**Violation example:** A PhoneNumbers column containing "17111111, 17222222" in a single cell.

**Fix:** Create separate rows for each phone number so each cell has one value.

1NF is the foundation of the relational model. Without atomic values, relational operations like selection, projection, and joins become problematic.

### Second Normal Form (2NF)

A relation is in 2NF if:
1. It is already in 1NF
2. Every non-prime attribute is fully functionally dependent on the whole of every candidate key

**Important definitions:**
- **Prime attribute** – an attribute that is part of some candidate key
- **Non-prime attribute** – an attribute that is not part of any candidate key
- **Partial dependency** – a non-prime attribute depends on only part of a composite candidate key

**Violation example:** ENROLLMENT(StudentID, CourseID, StudentName, CourseName, Grade) with composite key (StudentID, CourseID). StudentName depends only on StudentID, not on the full key. CourseName depends only on CourseID.

**Fix:** Decompose into:
- STUDENT(StudentID, StudentName)
- COURSE(CourseID, CourseName)
- ENROLLMENT(StudentID, CourseID, Grade)

If a relation has a single-attribute key, partial dependency cannot happen. Such a relation is automatically in 2NF if it is already in 1NF.

### Third Normal Form (3NF)

A relation is in 3NF if:
1. It is in 2NF
2. There is no transitive dependency of a non-prime attribute on a candidate key

The formal definition: For every nontrivial FD X → A, at least one of the following must hold:
- X is a superkey, or
- A is a prime attribute

**What is a transitive dependency?** A transitive dependency occurs when a key determines a non-key attribute, and that non-key attribute determines another non-key attribute. The second non-key attribute depends indirectly on the key.

**Violation example:** EMPLOYEE(EmpID, EmpName, DeptID, DeptName) with key EmpID and dependencies EmpID → DeptID and DeptID → DeptName. Then EmpID → DeptName transitively.

**Fix:** Decompose into:
- EMPLOYEE(EmpID, EmpName, DeptID)
- DEPARTMENT(DeptID, DeptName)

3NF is widely used in practical database design because it removes most common redundancy problems while still often preserving all dependencies. It is considered a good balance between theory and practical implementation.

### Boyce-Codd Normal Form (BCNF)

BCNF is a stronger version of 3NF. A relation is in BCNF if for every nontrivial FD X → A, X must be a superkey.

The difference between 3NF and BCNF is that 3NF allows the right-hand side to be a prime attribute even when the left-hand side is not a superkey. BCNF does not allow this.

BCNF gives stronger redundancy control than 3NF, but a BCNF decomposition may not preserve all functional dependencies. This is why 3NF is often preferred in practice when dependency preservation matters.

### BCNF Decomposition Algorithm

If a relation violates BCNF because of an FD X → Y where X is not a superkey, decompose into:
- R1 = X ∪ Y
- R2 = R - (Y - X)

Repeat the process until every resulting relation is in BCNF. This decomposition is always lossless but may not preserve all dependencies.

### 3NF Synthesis Algorithm

This method produces a dependency-preserving 3NF decomposition:
1. Compute the canonical cover Fc
2. For each FD X → Y in Fc, create a relation containing X ∪ Y
3. If no created relation contains a candidate key, add one relation containing a candidate key
4. Remove any relation that is contained within another relation

This guarantees lossless join, dependency preservation, and 3NF for all resulting schemas.

### Fourth Normal Form (4NF)

A relation is in 4NF if it is in BCNF and has no multivalued dependencies (MVDs). A multivalued dependency X →→ Y means that X determines multiple independent values of Y.

**Example:** A relation storing Student, Hobby, and Language. If hobbies and languages are independent for each student, then Student →→ Hobby and Student →→ Language. Storing them together causes unnecessary repeated combinations even when no problematic functional dependencies exist.

4NF removes redundancy caused by independent multivalued facts.

### Fifth Normal Form (5NF) or Project-Join Normal Form

A relation is in 5NF if every nontrivial join dependency is implied by the candidate keys. This deals with cases where a relation can be losslessly decomposed into several projections, but the redundancy is not explained by functional dependencies or multivalued dependencies alone.

In most undergraduate database work, 1NF, 2NF, 3NF, and BCNF are essential. 4NF is important when multivalued attributes are present. 5NF and DKNF are usually advanced topics.

### Comparison Table

| Normal Form | Main Condition | Removes |
|-------------|----------------|---------|
| 1NF | Atomic values only | Repeating groups, multivalued cells |
| 2NF | No partial dependency | Redundancy from composite key part-dependence |
| 3NF | No transitive dependency | Redundancy among non-key attributes |
| BCNF | Every determinant is a superkey | Redundancy that 3NF misses |
| 4NF | No multivalued dependencies | Independent multivalued fact redundancy |
| 5NF | No join dependencies | Complex join-based redundancy |

---

## Multivalued Dependencies

A multivalued dependency (MVD) is written as X →→ Y. It arises when one attribute set determines multiple independent values of another attribute set.

This becomes important when a relation contains two or more independent multivalued facts about the same key. The classic example is a relation with attributes Student, Hobby, and Language. If hobbies and languages are independent, each combination appears, causing significant redundancy even when no functional dependency violations exist.

The presence of such MVDs indicates that the relation should be decomposed further to reach 4NF.

---

## Atomic Domains and 1NF

An atomic domain means the database treats values in that domain as indivisible for relational operations. Whether a value is considered atomic can depend on the application context. For example, a full address may be atomic in one application but decomposed into street, city, and postcode in another application where separate access to address components is needed.

A table with columns like Phone1, Phone2, Phone3 or a single cell containing multiple comma-separated values usually indicates poor design and should be decomposed.

1NF supports:
- Clear tuple structure
- Standard relational operations
- Easier querying and normalisation

---

## The Database Design Process

Database design is usually described as a sequence from requirements to implementation. In practice, it is iterative. Designers move back and forth between stages as understanding improves.

**Requirements analysis:** Understand user needs, transactions, reports, business rules, constraints, and data items. Talk to stakeholders and identify what data must be stored.

**Conceptual design:** Develop a high-level data model, usually using ER diagrams with entities, relationships, and constraints. This stage is independent of any specific DBMS.

**Logical design:** Convert the conceptual model to a relational schema with tables, attributes, keys, and integrity constraints. This produces the logical structure that will be implemented.

**Schema refinement:** Use functional dependencies, multivalued dependencies, and normal forms to remove redundancy and anomalies. This is where normalisation is applied.

**Physical design:** Choose indexes, storage structures, file organisation, and performance-related details. This stage is DBMS-specific.

**Security, authorisation, and application design:** Define access control, views, transactions, and application logic.

---

## Modelling Temporal Data

Traditional relational design usually captures only the current state of the world. However, many real applications need to represent history and validity periods.

**Valid time** is the time during which a fact is true in the real world. For example, the period during which a person lives at a particular address.

**Transaction time** is the time during which a fact is stored in the database. This is useful for auditing and recovering the history of the database itself.

**Bitemporal data** stores both valid time and transaction time together.

**Snapshot** refers to the value of the data at a specific point in time.

A common practical approach to temporal modelling is to add start_time and end_time columns to a relation. For example, EmployeeSalary(EmployeeID, Salary, StartDate, EndDate). If a record is currently valid, the end date may be set to a large future date or treated as open-ended.

Temporal modelling is useful for tracking historical changes, auditing legal and policy compliance, and answering questions like "What was true on a given date?" rather than only "What is true now?"

However, temporal data complicates keys, constraints, and querying because tuples may represent facts valid over intervals rather than at single points in time. Designers must decide carefully whether time belongs on attributes, entities, relationships, or separate history tables.
