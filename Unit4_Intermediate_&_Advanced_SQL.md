# Unit 4 – Intermediate & Advanced SQL

## 4.1 Join Expressions

Combine rows from two or more tables based on related columns.

### Types of Joins

| Join Type | Description |
|-----------|-------------|
| INNER JOIN | Returns only matching rows from both tables |
| LEFT OUTER JOIN | All rows from left + matching from right (NULL if no match) |
| RIGHT OUTER JOIN | All rows from right + matching from left |
| FULL OUTER JOIN | All rows from both tables |
| NATURAL JOIN | Joins on same column names (use with caution) |
| CROSS JOIN | Cartesian product (every row pairs with every row) |

### Examples

**Inner join:**
SELECT * FROM student INNER JOIN enrollment ON student.id = enrollment.student_id;

**Left outer join:**
SELECT * FROM student LEFT OUTER JOIN enrollment ON student.id = enrollment.student_id;

**Natural join (same column names):**
SELECT * FROM student NATURAL JOIN department;

---

## 4.2 Views

Virtual tables derived from queries. Do not store data physically.

### Creating Views

CREATE VIEW cs_students AS
SELECT id, name
FROM student
WHERE dept = 'CS';

### Updatable Views (Restrictions)

- No DISTINCT, GROUP BY, HAVING
- No subqueries in SELECT
- Single table only (for simple updates)

### Materialized Views

- Physically stored
- Refreshed periodically
- Used for performance

CREATE MATERIALIZED VIEW dept_stats AS
SELECT dept, COUNT(*) AS cnt
FROM student
GROUP BY dept;

### Drop View

DROP VIEW cs_students CASCADE;  -- Drops dependent views too

---

## 4.3 Transactions

A unit of work that is atomic, consistent, isolated, durable (ACID).

### ACID Properties

| Property | Meaning |
|----------|---------|
| Atomicity | All or nothing |
| Consistency | Constraints preserved |
| Isolation | Concurrent transactions don't interfere |
| Durability | Committed changes persist |

### Transaction Control

BEGIN;           -- Start transaction (or START TRANSACTION)
-- SQL statements
COMMIT;          -- Save changes permanently
ROLLBACK;        -- Undo all changes since BEGIN

### Savepoints

BEGIN;
INSERT INTO student VALUES (1, 'Alice');
SAVEPOINT sp1;
INSERT INTO student VALUES (2, 'Bob');
ROLLBACK TO sp1;   -- Bob undone, Alice kept
COMMIT;

---

## 4.4 Integrity Constraints

Rules to maintain data correctness.

### Types of Constraints

| Constraint | Purpose |
|------------|---------|
| PRIMARY KEY | Unique + NOT NULL |
| FOREIGN KEY | References another table's PK |
| UNIQUE | No duplicates allowed |
| NOT NULL | Cannot store NULL |
| CHECK | Custom condition |
| DEFAULT | Default value if not provided |

### Examples

CREATE TABLE student (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT CHECK (age >= 18),
    status VARCHAR(20) DEFAULT 'active'
);

-- Foreign key with cascade
CREATE TABLE enrollment (
    student_id INT,
    course_id INT,
    FOREIGN KEY (student_id) REFERENCES student(id) 
        ON DELETE CASCADE ON UPDATE CASCADE
);

### Constraint Violation Actions

- ON DELETE CASCADE – Delete child rows too
- ON DELETE SET NULL – Set FK to NULL
- ON DELETE RESTRICT – Prevent deletion
- ON UPDATE CASCADE – Update child rows

---

## 4.5 SQL Data Types and Schemas

### Built-in Data Types

| Category | Types |
|----------|-------|
| Numeric | INT, SMALLINT, DECIMAL(p,s), FLOAT, REAL |
| Character | CHAR(n), VARCHAR(n), TEXT |
| Date/Time | DATE, TIME, TIMESTAMP, INTERVAL |
| Boolean | BOOLEAN |
| Large Object | BLOB, CLOB |
| JSON | JSON, JSONB (PostgreSQL) |

### User-Defined Types (SQL Standard)

CREATE TYPE address_type AS (
    street VARCHAR(100),
    city VARCHAR(50),
    zip CHAR(5)
);

CREATE TABLE person (
    id INT,
    address address_type
);

### Domains (Constraints + Type)

CREATE DOMAIN positive_int AS INT CHECK (VALUE > 0);
CREATE TABLE product (
    id INT,
    price positive_int
);

### Schemas

Logical container for tables, views, etc.

CREATE SCHEMA university;
CREATE TABLE university.student (...);

SET search_path TO university, public;  -- Set default schema
DROP SCHEMA university CASCADE;

---

## 4.6 Index Definition in SQL

Improves query performance (especially WHERE, JOIN, ORDER BY).

### Creating Indexes

-- Simple index
CREATE INDEX idx_student_name ON student(name);

-- Unique index
CREATE UNIQUE INDEX idx_unique_email ON student(email);

-- Composite index
CREATE INDEX idx_enrollment_ids ON enrollment(student_id, course_id);

-- Bitmap index (for low-cardinality columns)
CREATE BITMAP INDEX idx_status ON student(status);

### Dropping Indexes

DROP INDEX idx_student_name;

### Choosing When to Index

**Good candidates:**
- Frequently searched columns (WHERE, JOIN)
- Foreign key columns
- Columns with high selectivity (many unique values)
- Columns used in ORDER BY or GROUP BY

**Avoid indexing:**
- Frequently updated columns (overhead)
- Small tables
- Low selectivity (e.g., boolean, gender)

---

## 4.7 Authorization

Controlling user access.

### Privileges

| Privilege | Description |
|-----------|-------------|
| SELECT | Read data |
| INSERT | Add rows |
| UPDATE | Modify rows |
| DELETE | Remove rows |
| REFERENCES | Create foreign keys |
| ALL PRIVILEGES | All of the above |

### Granting Privileges

GRANT SELECT, INSERT ON student TO 'alice'@'localhost';

GRANT ALL ON university.* TO 'admin'@'%' WITH GRANT OPTION;

### Revoking Privileges

REVOKE INSERT ON student FROM 'alice'@'localhost';

REVOKE GRANT OPTION FOR SELECT ON student FROM 'admin'@'%';

### Roles

CREATE ROLE instructor;
GRANT SELECT, UPDATE ON student TO instructor;
GRANT instructor TO alice, bob;

---

## 4.8 Accessing SQL from a Programming Language

### JDBC (Java)

// Step 1: Load driver
Class.forName("org.postgresql.Driver");

// Step 2: Connect
Connection conn = DriverManager.getConnection(
    "jdbc:postgresql://localhost/db", "user", "pass");

// Step 3: Create statement
Statement stmt = conn.createStatement();

// Step 4: Execute query
ResultSet rs = stmt.executeQuery("SELECT * FROM student");
while (rs.next()) {
    System.out.println(rs.getString("name"));
}

// Step 5: PreparedStatement (prevents SQL injection)
PreparedStatement pstmt = conn.prepareStatement(
    "INSERT INTO student VALUES (?, ?)");
pstmt.setInt(1, 101);
pstmt.setString(2, "Alice");
pstmt.executeUpdate();

// Step 6: Close
rs.close(); stmt.close(); conn.close();

### SQL Injection Prevention

**BAD (vulnerable):**
cursor.execute(f"SELECT * FROM user WHERE name = '{user_input}'")

**GOOD (parameterized):**
cursor.execute("SELECT * FROM user WHERE name = %s", (user_input,))

---

## 4.9 Functions and Stored Procedures

### Functions (Return value)

CREATE FUNCTION get_student_count(dept_name VARCHAR)
RETURNS INT
LANGUAGE SQL

    SELECT COUNT(*) FROM student WHERE dept = dept_name;

Call function
    
    SELECT get_student_count('CS');

### Stored Procedures (No return, can use transactions)

CREATE PROCEDURE transfer_money(
    from_acc INT,
    to_acc INT,
    amount DECIMAL
)
LANGUAGE SQL

    UPDATE account SET balance = balance - amount WHERE id = from_acc;
    UPDATE account SET balance = balance + amount WHERE id = to_acc;

Call procedure

CALL transfer_money(101, 102, 500);

### Procedural Extensions (PL/pgSQL – PostgreSQL)

CREATE FUNCTION calc_bonus(salary DECIMAL, rating INT)
RETURNS DECIMAL
LANGUAGE plpgsql


DECLARE
    bonus DECIMAL;
BEGIN
    IF rating >= 4 THEN
        bonus := salary * 0.20;
    ELSIF rating >= 2 THEN
        bonus := salary * 0.10;
    ELSE
        bonus := 0;
    END IF;
    RETURN bonus;
END;


---

## 4.10 Triggers

Automatically execute on INSERT, UPDATE, DELETE.


### Trigger Types

| Type | Timing |
|------|--------|
| BEFORE | Modify data before write |
| AFTER | Logging, cascading actions |
| INSTEAD OF | On views (complex updates) |
| FOR EACH ROW | Once per affected row |
| FOR EACH STATEMENT | Once per SQL statement |

### Drop Trigger

DROP TRIGGER salary_log_trigger ON employee;

---

## 4.11 Recursive Queries

Queries that reference themselves. Uses Common Table Expression (CTE) with RECURSIVE.

### Example: Hierarchy traversal (Employee to Manager)

WITH RECURSIVE org_chart AS (
    -- Base: CEO (no manager)
    SELECT id, name, manager_id, 1 AS level
    FROM employee
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: employees reporting up
    SELECT e.id, e.name, e.manager_id, oc.level + 1
    FROM employee e
    INNER JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT * FROM org_chart ORDER BY level;

### Example: Fibonacci sequence

WITH RECURSIVE fib(a, b) AS (
    SELECT 0::INT, 1::INT
    UNION ALL
    SELECT b, a + b FROM fib WHERE b < 1000
)
SELECT a FROM fib;

---

## 4.12 Advanced Aggregation Features

### GROUP BY with ROLLUP

Generates subtotals + grand total.

SELECT dept, year, SUM(salary)
FROM employee
GROUP BY ROLLUP(dept, year);
-- Produces: (dept, year), (dept, NULL), (NULL, NULL)

### GROUP BY with CUBE

All combinations of grouping sets.

SELECT dept, year, SUM(salary)
FROM employee
GROUP BY CUBE(dept, year);
-- Produces: (dept,year), (dept,NULL), (NULL,year), (NULL,NULL)

### GROUPING SETS

Custom combinations.

SELECT dept, year, SUM(salary)
FROM employee
GROUP BY GROUPING SETS ((dept, year), (dept), ());

### GROUPING() Function

Identifies NULL from ROLLUP/CUBE vs actual NULL data.

SELECT 
    dept,
    year,
    SUM(salary),
    GROUPING(dept) AS is_dept_null,
    GROUPING(year) AS is_year_null
FROM employee
GROUP BY ROLLUP(dept, year);

### Window Functions

Perform calculations across rows without collapsing.

-- ROW_NUMBER: sequential numbering
SELECT 
    name, 
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS rank;

-- RANK (with ties)
SELECT 
    name, 
    salary,
    RANK() OVER (ORDER BY salary DESC) AS rank;

-- Running total
SELECT 
    date, 
    amount,
    SUM(amount) OVER (ORDER BY date) AS running_total;

-- Partition by department
SELECT 
    name, 
    dept, 
    salary,
    AVG(salary) OVER (PARTITION BY dept) AS dept_avg
FROM employee;

### Common Window Functions

| Function | Description |
|----------|-------------|
| ROW_NUMBER() | Unique row number |
| RANK() | Rank with gaps on ties |
| DENSE_RANK() | Rank without gaps |
| LEAD(column, n) | Value n rows ahead |
| LAG(column, n) | Value n rows behind |
| FIRST_VALUE() | First value in window |
| LAST_VALUE() | Last value in window |

### Example: Year-over-year comparison

SELECT 
    year,
    revenue,
    LAG(revenue, 1) OVER (ORDER BY year) AS prev_year_revenue,
    revenue - LAG(revenue, 1) OVER (ORDER BY year) AS growth
FROM sales;

---
