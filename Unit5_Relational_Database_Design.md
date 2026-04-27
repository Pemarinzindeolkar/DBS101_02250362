# Unit 5 – Normalisation & Functional Dependencies

## Why Normalisation?

**Problems without normalisation:**
- Redundancy (same fact repeated)
- Update anomaly (change in many rows)
- Insertion anomaly (can't insert without unrelated fact)
- Deletion anomaly (deleting one removes another)

**Goal:** One fact stored in one place only.

---

## Decomposition

### Lossless-Join
- Joining back gives **original** relation, no extra rows
- Condition: `R1 ∩ R2 → R1` or `R1 ∩ R2 → R2`

### Dependency Preservation
- Constraints checked on decomposed relations separately
- No joins needed for integrity checking

---

## Normal Forms (Summary)

| NF | Main Rule | Removes |
|----|-----------|---------|
| **1NF** | Atomic values only | Repeating groups, multivalued cells |
| **2NF** | No partial dependency (composite key problem) | Key-part redundancy |
| **3NF** | No transitive dependency | Non-key attribute redundancy |
| **BCNF** | Every determinant is a superkey | Stronger than 3NF |
| **4NF** | No multivalued dependencies | Independent multivalued facts |
| **5NF** | No join dependencies | Complex redundancy |

---

## 1NF – First Normal Form

**Rule:** Each cell = single atomic value


---

## 2NF – Second Normal Form

**Rules:**
1. In 1NF
2. No **partial dependency** (non-prime depends on part of composite key)

**❌ Bad:** `ENROLLMENT(StudentID, CourseID, StudentName, CourseName, Grade)`
- `StudentName` depends only on `StudentID` (partial)
- `CourseName` depends only on `CourseID` (partial)

**✅ Decompose:**
- `STUDENT(StudentID, StudentName)`
- `COURSE(CourseID, CourseName)`
- `ENROLLMENT(StudentID, CourseID, Grade)`

> **Note:** Single-attribute key = automatically in 2NF if in 1NF

---

## 3NF – Third Normal Form

**Rules:**
1. In 2NF
2. No **transitive dependency** (non-key → non-key)

 Bad: `EMPLOYEE(EmpID, EmpName, DeptID, DeptName)`
- `EmpID → DeptID → DeptName` (transitive)

Decompose:
- `EMPLOYEE(EmpID, EmpName, DeptID)`
- `DEPARTMENT(DeptID, DeptName)`

**Formal definition:** For every FD `X → A`:
- `X` is a superkey, **OR**
- `A` is a prime attribute

> **3NF is the practical sweet spot** – good balance of redundancy removal and dependency preservation

---

## Functional Dependency Theory

**FD:** `X → Y` means X determines Y

### Armstrong's Axioms
1. **Reflexivity:** `Y ⊆ X ⇒ X → Y`
2. **Augmentation:** `X → Y ⇒ XZ → YZ`
3. **Transitivity:** `X → Y, Y → Z ⇒ X → Z`

### Derived Rules
- **Union:** `X → Y, X → Z ⇒ X → YZ`
- **Decomposition:** `X → YZ ⇒ X → Y, X → Z`

### Attribute Closure `X⁺`
- Set of all attributes determined by X
- Used to: find superkeys, check FD implication, find candidate keys

### Canonical Cover
- Minimal equivalent set of FDs
- No extraneous attributes, no redundant FDs

---

## Decomposition Algorithms

### BCNF Decomposition
- If FD `X → Y` violates BCNF (X not superkey):
  - `R1 = X ∪ Y`
  - `R2 = R - (Y - X)`
- **Lossless** but may **lose dependencies**

### 3NF Synthesis
1. Compute canonical cover `Fc`
2. For each `X → Y` in Fc, create relation `X ∪ Y`
3. If no relation contains candidate key, add one with candidate key
4. Remove redundant relations
- **Lossless + dependency preserving**

---

## BCNF vs 3NF

| BCNF | 3NF |
|------|-----|
| Stronger redundancy control | Slightly weaker |
| May lose dependencies | Preserves dependencies |
| Every determinant = superkey | Allows prime attribute on RHS |

---

## Multivalued Dependencies (MVD)

**Definition:** `X →→ Y` – X determines multiple independent values of Y

**Example:** Student →→ Hobby, Student →→ Language

**4NF removes MVDs**

---

## Temporal Data

| Concept | Meaning |
|---------|---------|
| **Valid time** | When fact is true in real world |
| **Transaction time** | When fact stored in DB |
| **Bitemporal** | Both valid + transaction time |


---

## Database Design Process

1. **Requirements Analysis** – user needs, business rules
2. **Conceptual Design** – ER diagram
3. **Logical Design** – relational schema
4. **Schema Refinement** – normalisation
5. **Physical Design** – indexes, storage
6. **Security & Application Design**

> **Iterative process** – move back and forth as understanding improves

---
