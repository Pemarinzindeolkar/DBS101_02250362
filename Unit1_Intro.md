# Unit 1 – Introduction to Database Systems

## Data and Database

- **Data**: raw facts & figures (e.g., "John", 20, "A").
- **Database**: structured collection of related data, stored electronically.
- **DBMS**: software to create, manage, and access databases.

---

## Purpose of Database Systems

1. Reduce data redundancy (no random duplication).
2. Ensure data consistency (updates reflect everywhere).
3. Allow concurrent data sharing (multiple users at once).
4. Enforce data integrity (rules like "age can't be negative").
5. Provide data security (access control per user).
6. Support backup and recovery (survive crashes).

> *Why?* Old file systems (1950s style) had redundancy, inconsistency, no sharing.

---

## Three Levels of Data Abstraction

| Level | Description |
|-------|-------------|
| Physical | How data is actually stored on disk (indexes, sectors). |
| Logical | What data is stored + relationships (tables, keys). |
| View | Only part of data shown to specific users (hide details). |

**Example:**  
- **Physical** → blocks on SSD  
- **Logical** → Student(ID, Name, Dept)  
- **View** → Lecturer only sees grades, not personal addresses.

---

## History of Database Systems (lecture notes timeline)

- **1950s-60s**: File systems (huge redundancy, no consistency).
- **1960s**: Hierarchical (tree-like, one parent, IBM IMS).
- **1970s**: Network model (CODASYL, multiple parents).
- **1970s–present**: Relational model (Edgar F. Codd, tables, SQL).
- **Modern**: NoSQL, object-oriented, distributed, cloud.

> *Takeaway*: Relational won because of simplicity + SQL.

---

## Database Languages (one line each)

| Language | Purpose | Commands |
|----------|---------|----------|
| DDL | Define/modify structure | CREATE, ALTER, DROP |
| DML | Manipulate data | INSERT, UPDATE, DELETE |
| DQL | Query/retrieve | SELECT |
| DCL | Access control | GRANT, REVOKE |
| TCL | Transactions | COMMIT, ROLLBACK |

> SQL does all of these.

---

## Database Architectures (how DB + app talk)

- **1-Tier**: Same system (like MS Access on your own PC).
- **2-Tier**: Client app → DB server directly.
- **3-Tier**: UI → Application logic → Database (most common for web).

**Example (3-tier):**  
Browser → Web Server → Database Server.

---

## Database Engine (core of DBMS)

Handles:
- Data storage (on disk)
- Query processing (retrieves requested data)
- Transaction management (ACID)
- Concurrency control (multiple users don't break things)

**Examples:** InnoDB (MySQL), PostgreSQL Engine, Oracle Engine.

---

## ACID Properties (transaction guarantees)

| Property | Meaning |
|----------|---------|
| Atomicity | All or nothing. If any step fails, everything rolls back. |
| Consistency | Valid state → valid state (rules like "balance >= 0" enforced). |
| Isolation | Transactions run like they're alone (no dirty interference). |
| Durability | Once committed, survives crash/power loss. |

> **Real world example**: Bank transfer or food order  
> - Atomic → order fully placed or cancelled  
> - Consistent → payment matches price  
> - Isolated → last seat booked by only one person  
> - Durable → confirmed order stays in system

---

## Database Design Stages (lecture simplified)

1. **Conceptual** → ER model (entities, relationships)
2. **Logical** → convert to relational tables
3. **Physical** → indexes, storage, access methods

**Goal:**  
- Minimal redundancy  
- Data integrity  
- Fast queries

---

## Database Users (who does what)

| User Type | Role |
|-----------|------|
| **DBA (Database Administrator)** | security, backup, tuning, user management |
| **Application programmers** | write apps that interact with DB |
| **Sophisticated users** | write complex SQL queries |
| **End users** | use apps (bank customers, students) |
| **Specialized users** | CAD/AI systems developers |

---

## Where are databases used? (real life)

- Banking (accounts, transactions)
- Airlines (reservations, schedules)
- Universities (grades, registration)
- E-commerce (products, orders)
- Healthcare (patient records)
- Telecom (billing, usage)

> *Also*: Social media, government records, online shopping.

---

