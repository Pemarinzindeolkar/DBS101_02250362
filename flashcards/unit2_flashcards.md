# Unit 2 Flashcards

Q: What is database design?
A: Process of creating efficient database structure with integrity, consistency, minimal redundancy.

Q: Name the four stages of database design.
A: Requirements, Conceptual, Logical, Physical.

Q: What is an ER model used for?
A: Conceptual database design.

Q: What is the output of conceptual design?
A: An ER diagram.

Q: What is an entity?
A: A real-world object (e.g., Student, Course, Instructor).

Q: What is an attribute?
A: A property of an entity (e.g., Name, Age).

Q: What is a relation?
A: A table with rows and columns.

Q: What is a tuple?
A: A row in a table.

Q: What is a domain?
A: The set of allowed values for an attribute.

Q: Give an example of a simple attribute.
A: Age.

Q: Give an example of a composite attribute.
A: Address (Street, City, Country).

Q: Give an example of a multivalued attribute.
A: Phone numbers {123, 456}.

Q: Give an example of a derived attribute.
A: Age derived from DateOfBirth.

Q: What are the characteristics of a primary key?
A: Unique, not NULL, minimal.

Q: What is a candidate key?
A: Any attribute that can uniquely identify a row.

Q: What is a composite key?
A: A primary key made of two or more attributes.

Q: Give an example of a 1:1 cardinality.
A: Person – Passport.

Q: Give an example of a 1:N cardinality.
A: Department – Employees.

Q: Give an example of an M:N cardinality.
A: Students – Courses.

Q: How do you handle an M:N relationship in a relational schema?
A: Create a junction table (e.g., Enrollment).

Q: What is normalisation?
A: Organising tables to reduce redundancy.

Q: What is a weak entity?
A: An entity that depends on another; has no unique own key.

Q: Give an example of a weak entity.
A: Dependent (needs Employee).

Q: How do you convert a multivalued attribute?
A: Create a separate table for it.

Q: What is specialisation?
A: Dividing a superclass into subclasses.

Q: What is generalisation?
A: Combining multiple entities into a superclass.

Q: What is inheritance in EER?
A: Subclass inherits attributes of the superclass.

Q: Give an example of a binary relationship.
A: Student enrolls Course.

Q: Give an example of a ternary relationship.
A: Supplier supplies Part to Project.

Q: What is UML used for in database design?
A: Alternative notation: classes, attributes, relationships.

Q: What does Crow's foot notation show?
A: Cardinality.

Q: What is a foreign key?
A: An attribute in one table that references the primary key in another table.

Q: What is 1NF?
A: Atomic values, no repeating groups.

Q: What is a superclass?
A: A higher-level entity (e.g., Vehicle).

Q: What is a subclass?
A: A lower-level entity (e.g., Car).

Q: What is ORM?
A: Object Role Modelling – focuses on roles in relationships.