# Unit 2 – Database Design (ER Model & Relational Model)

## Database Design Stages
1. Requirements Collection and Analysis – gather user needs, business rules.
2. Conceptual Database Design – create ER diagram (DBMS-independent).
3. Logical Database Design – convert ER to relational tables, keys, normalisation.
4. Physical Database Design – indexes, storage, performance tuning.

## Entity-Relationship (ER) Model

### Entity and Entity Set
- **Entity**: real-world object (Student, Course, Department).
- **Entity set**: collection of similar entities.

### Attribute Types
| Type | Description | Example |
|------|-------------|---------|
| Simple | Atomic, cannot divide | Age, SSN |
| Composite | Can be divided into parts | Address (Street, City, Zip) |
| Multivalued | Multiple values | Phone numbers {123, 456} |
| Derived | Calculated from another attribute | Age from DateOfBirth |

### Keys
- **Primary key**: unique, not NULL, minimal (e.g., StudentID).
- **Candidate key**: any attribute that could be primary key (e.g., StudentID, Email).
- **Composite key**: primary key made of two or more columns (e.g., (StudentID, CourseID)).

### Relationships and Cardinalities
| Cardinality | Meaning | Example |
|-------------|---------|---------|
| 1:1 | One entity relates to one other | Person – Passport |
| 1:N | One entity relates to many others | Department – Employees |
| N:1 | Many entities relate to one other | Students – Department |
| M:N | Many to many | Students – Courses (needs junction table) |

### Participation Constraints
- **Total** (double line): every entity must participate.
- **Partial** (single line): participation is optional.

### Weak Entity
- No own key; depends on an owner entity.
- Identified by partial key + owner's key.
- Example: Dependent (needs Employee).

### Recursive Relationship
- Entity related to itself with different roles.
- Example: Employee supervises Employee.

## Extended ER (EER) Features
- **Specialization**: superclass → subclasses (e.g., Employee → HourlyEmployee, SalariedEmployee).
- **Generalization**: multiple entities → superclass (e.g., Car, Truck → Vehicle).
- **Inheritance**: subclass inherits all attributes of superclass.

## Converting ER to Relational Schema (Rules)
1. Each entity → one table (simple/composite attributes become columns).
2. Each multivalued attribute → separate table with foreign key to owner.
3. M:N relationship → new junction table containing primary keys of both entities.
4. 1:N relationship → add foreign key in the "many" side table.
5. 1:1 relationship → foreign key can go in either table.
6. Weak entity → table includes owner's primary key as foreign key.

## Normalisation (Brief)
- **1NF**: atomic values, no repeating groups.
- **2NF**: no partial dependency on composite key.
- **3NF**: no transitive dependency.

## Integrity Constraints
- Primary key, foreign key, domain constraints (e.g., Age between 0-120).