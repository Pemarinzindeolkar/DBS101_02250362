# Unit 1 – Introduction to Database Systems

## Data and Database
- **Data**: raw facts (e.g., "John", 20).
- **Database**: structured collection of related data stored electronically.
- **DBMS**: software to create, manage, and access databases.

## Purpose of Database Systems
1. Reduce data redundancy.
2. Ensure data consistency.
3. Allow concurrent data sharing.
4. Enforce data integrity (rules).
5. Provide data security (access control).
6. Support backup and recovery.

## Three Levels of Data Abstraction
| Level | Description |
|-------|-------------|
| Physical | How data is stored on disk (indexes, sectors). |
| Logical | What data is stored and its relationships (tables). |
| View | Only part of data shown to specific users. |

## History of Database Systems
- 1950s-60s: File systems (redundancy, inconsistency).
- 1960s: Hierarchical model (IBM IMS, tree structure).
- 1970s: Network model (CODASYL, multiple parents).
- 1970s-present: Relational model (Edgar F. Codd, tables, SQL).
- Modern: NoSQL, object-oriented, distributed, cloud.

## Database Languages
| Language | Purpose | Commands |
|----------|---------|----------|
| DDL (Data Definition) | Define structure | CREATE, ALTER, DROP |
| DML (Data Manipulation) | Manage data | INSERT, UPDATE, DELETE |
| DQL (Data Query) | Retrieve data | SELECT |
| DCL (Data Control) | Access control | GRANT, REVOKE |
| TCL (Transaction Control) | Manage transactions | COMMIT, ROLLBACK |

## Database Architectures
- **1-Tier**: DB and application on same system (e.g., MS Access).
- **2-Tier**: Client application talks directly to database server.
- **3-Tier**: Presentation (UI), Application (logic), Database (storage) – common for web.

## Database Engine
Core component responsible for:
- Data storage
- Query processing
- Transaction management (ACID)
- Concurrency control

Examples: InnoDB (MySQL), PostgreSQL Engine, Oracle Engine.

## ACID Properties
| Property | Meaning |
|----------|---------|
| Atomicity | All or nothing transaction. |
| Consistency | Valid state to valid state. |
| Isolation | Transactions do not interfere. |
| Durability | Committed data survives crashes. |

## Database Users
- **DBA**: manages security, backup, tuning, users.
- **Application programmers**: write code using DB.
- **Sophisticated users**: write complex SQL queries.
- **End users**: use applications (e.g., bank customers).
- **Specialized users**: CAD, AI systems.