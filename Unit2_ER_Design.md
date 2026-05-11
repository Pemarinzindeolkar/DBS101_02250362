# Unit 2 – Database Design (ER Model & Relational Model)

## Database Design Stages 

1. **Requirements Collection & Analysis** – talk to users, find business rules, figure out what data is needed.
2. **Conceptual Database Design** – draw ER diagram (no DBMS yet).
3. **Logical Database Design** – turn ER into tables, keys, foreign keys, normalize.
4. **Physical Database Design** – indexes, storage, performance stuff.


---

## Entity-Relationship (ER) Model Basics

### Entity & Entity Set
- **Entity**: real-world object (Student, Course, Dept).
- **Entity set**: collection of same type of entities (e.g., all Students).

### Attribute Types (lecture examples)

| Type | Description | Example |
|------|-------------|---------|
| Simple | Can't split further | Age, Price, StudentID |
| Composite | Has components | Address (Village, Gewog, Dzongkhag), Name (First, Last) |
| Multivalued | Multiple values | Phone numbers {123, 456}, Skills |
| Derived | Calculated from other data | Age from DOB, Experience from Joining date |

> **Note**: Composite + multivalued can nest (e.g., PreviousDegrees(College, Year, Degree, Field) as multivalued composite).

---

## Keys

| Key Type | Meaning | Example |
|----------|---------|---------|
| **Primary Key** | Uniquely identifies a row. Not NULL, minimal. | StudentID |
| **Candidate Key** | Any attribute that *could* be primary key | StudentID, Email |
| **Composite Key** | PK made of 2+ columns | (StudentID, CourseID) in Enrollment |

> Side note: An entity type can have multiple candidate keys. CAR example: VehicleEngineNumber AND (Number, State) as license plate.

---

## Relationships & Cardinalities

### Cardinality (max number)

| Type | Meaning | Example |
|------|---------|---------|
| 1:1 | One-to-one | Person ↔ Passport, Employee manages Department |
| 1:N | One-to-many | Department has many Employees |
| N:1 | Many-to-one | Many Students belong to one Dept |
| M:N | Many-to-many | Students ↔ Courses (needs separate table) |

### Participation Constraints (min number / existence dependency)

- **Total** (double line): every entity must participate → existence-dependent.
  - Example: Every Employee must work for a Department.
- **Partial** (single line): participation optional.
  - Example: Not every Employee manages a Department.

### (min, max) Notation

- Written as (min, max) on each participation.
- Example: Employee in WORKS_FOR → (1,1) means exactly one department.
- Default if no constraint: min=0, max=n.

---

## Weak Entity

- **No key attribute** of its own.
- Depends on an **owner (identifying) entity type**.
- Identified by: **partial key** + owner's primary key.
- Shown with **double rectangle** in ER diagram.

> Example from COMPANY DB: DEPENDENT weak entity, DEPENDENTS_OF identifying relationship with EMPLOYEE.

---

## Recursive Relationship

- Entity relates to itself, different roles.
- Need **role names** to distinguish.
- Example: SUPERVISION – Employee (as boss) supervises Employee (as worker).

---

## Relationship Attributes

- A relationship can have its own attributes.
- Example: WORKS_ON has `HoursPerWeek` (number of hours an employee works on a specific project).

---

## Extended ER (EER) Features

| Feature | Meaning | Example |
|---------|---------|---------|
| **Specialization** | Superclass → subclasses (top-down) | Employee → Manager, Engineer |
| **Generalization** | Multiple entities → superclass (bottom-up) | Car, Truck → Vehicle |
| **Inheritance** | Subclass gets all attributes of superclass | Manager inherits ID, Name from Employee |
| **Categories (Union)** | Entity belongs to multiple entity sets | Owner can be Person OR Company |

> note: Original ER model didn't support these. EER added them.

---

## Converting ER to Relational Schema (Rules from lecture)

| Situation | How to convert |
|-----------|----------------|
| Regular entity | One table. All simple/composite attributes become columns. |
| Multivalued attribute | Separate table with foreign key to owner. |
| M:N relationship | New junction table with PKs of both entities as composite PK. |
| 1:N relationship | Foreign key on the "many" side. |
| 1:1 relationship | Foreign key in either table (choose one). |
| Weak entity | Table includes owner's PK as foreign key. Foreign key is part of weak entity's PK. |

**Example from COMPANY DB:**
- WORKS_ON (M:N) → Junction table: WORKS_ON(EmployeeSSN, ProjectNumber, Hours)

---

## Relational Model Basics 

### Key Terms

- **Relation** = table
- **Tuple** = row
- **Attribute** = column
- **Domain** = allowed values for an attribute (e.g., Age 0-120)

### Properties of Relations 

- Order of rows doesn't matter
- Each row must be unique
- Attribute values must be atomic (no repeating groups)
- Each attribute has a domain

---

## Removing Redundant Attributes 

**Bad design** (redundancy):
- Student table has DeptLocation repeated for every student in same dept.

**Solution:**
- Split into two tables: Department(DeptID, DeptLocation) and Student(StudentID, Name, DeptID)

**Problems redundancy causes:**
- Data inconsistency
- Update anomalies
- Storage inefficiency

---

## Entity vs Attribute vs Relationship (Design Issues)

| Dilemma | Guideline |
|---------|-----------|
| Entity or attribute? | If something has its own properties, make it an entity. Example: Phone number as entity if multiple phones with types. |
| Entity or relationship? | Enrollment should be relationship between Student and Course, not its own entity (unless it has attributes like Grade). |
| Binary or ternary? | Use ternary when relationship involves three entities simultaneously. Example: Supplier supplies Part to Project. |

---