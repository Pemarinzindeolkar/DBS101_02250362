
### dbms_notes/flashcards/unit1_flashcards.md

```markdown
# Unit 1 Flashcards

Q: What is data?
A: Raw facts and figures (names, numbers, records).

Q: What is a database?
A: Structured collection of related data stored electronically.

Q: What are the three levels of data abstraction?
A: Physical, Logical, View.

Q: What does the physical level describe?
A: How data is actually stored (hard drives, indexes).

Q: What does the logical level describe?
A: What data is stored and the relationships among them.

Q: What is the view level used for?
A: Showing only specific data to specific users (security).

Q: Name two problems of file systems.
A: Redundancy and inconsistency.

Q: What is data redundancy?
A: Same data stored in multiple places.

Q: What does DDL stand for? Give an example.
A: Data Definition Language. Example: CREATE TABLE Student (ID INT, Name VARCHAR(50));

Q: What does DML stand for? Give an example.
A: Data Manipulation Language. Example: SELECT * FROM Student;

Q: What does DCL do?
A: Controls access (GRANT, REVOKE).

Q: What does TCL do?
A: Manages transactions (COMMIT, ROLLBACK).

Q: What does ACID stand for?
A: Atomicity, Consistency, Isolation, Durability.

Q: What does Atomicity mean?
A: All or nothing transaction.

Q: What does Consistency mean?
A: Database follows rules; moves from valid state to valid state.

Q: What does Isolation mean?
A: Transactions do not interfere; each runs as if alone.

Q: What does Durability mean?
A: Committed data stays even after crash or power loss.

Q: Name two database engine examples.
A: InnoDB (MySQL), PostgreSQL Engine.

Q: What is 1-tier architecture?
A: DB and application on the same system (e.g., MS Access).

Q: What is 2-tier architecture?
A: Application talks directly to the database server.

Q: What are the layers of 3-tier architecture?
A: Presentation, Application, Database.

Q: What are the responsibilities of a DBA?
A: Security, backup, recovery, performance tuning, user management.

Q: What is an example of a sophisticated user?
A: An expert writing complex SQL queries.

Q: Who proposed the relational model?
A: Edgar F. Codd (1970s).

Q: Give an example of a hierarchical database.
A: IBM IMS.

Q: Give an example of a network database model.
A: CODASYL.

Q: Name some modern database types.
A: NoSQL, object-oriented, distributed, cloud.

Q: What is a DBMS?
A: Software to create, manage, and access databases.

Q: What supports data independence?
A: Abstraction levels.

Q: What is concurrency control?
A: Allows multiple users to access data without conflicts.

Q: Which language controls permissions?
A: DCL (Data Control Language).

Q: Which language undoes a transaction?
A: ROLLBACK (TCL).

Q: What is the most widely used database language?
A: SQL.