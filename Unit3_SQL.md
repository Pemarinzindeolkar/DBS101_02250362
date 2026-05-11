# Unit 3 – Structured Query Language (SQL)

## What is SQL

SQL stands for Structured Query Language. It is the standard language used to interact with relational databases. Data is stored in tables made up of rows and columns. SQL allows users to create tables, insert data, retrieve data, update existing data, and delete data.

---

## Types of SQL Commands

| Category | Purpose | Commands |
|----------|---------|----------|
| DDL (Data Definition Language) | Define and modify database structure | CREATE, ALTER, DROP |
| DML (Data Manipulation Language) | Modify data inside tables | INSERT, UPDATE, DELETE |
| DQL (Data Query Language) | Retrieve data | SELECT |
| DCL (Data Control Language) | Control access permissions | GRANT, REVOKE |
| TCL (Transaction Control Language) | Manage transactions | COMMIT, ROLLBACK |

---

## Data Definition Language (DDL)

DDL commands define the structure of database objects like tables. They also define constraints that ensure data integrity.

### CREATE TABLE

Creates a new table with specified columns and constraints.

```sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT
);
```

### ALTER TABLE

Adds, modifies, or deletes columns in an existing table.

```sql
ALTER TABLE Student ADD Email VARCHAR(100);
```

### DROP TABLE

Deletes a table permanently from the database.

```sql
DROP TABLE Student;
```

### Constraints

Constraints enforce rules on the data in tables.

| Constraint | Meaning |
|------------|---------|
| PRIMARY KEY | Uniquely identifies each row. Cannot be NULL. |
| FOREIGN KEY | Creates a relationship between two tables. |
| NOT NULL | Ensures a column cannot have NULL values. |
| UNIQUE | Ensures all values in a column are different. |

Example with foreign key:

```sql
CREATE TABLE Course (
    CourseID INT PRIMARY KEY,
    StudentID INT,
    FOREIGN KEY (StudentID) REFERENCES Student(StudentID)
);
```

---

## Data Manipulation Language (DML)

DML commands modify the actual data stored inside tables.

### INSERT

Adds new rows to a table.

```sql
-- Single row
INSERT INTO Student (StudentID, Name, Age)
VALUES (1, 'Pema', 19);

-- Multiple rows
INSERT INTO Student VALUES (2, 'Rinzin', 22);
INSERT INTO Student VALUES (3, 'Deolkar', 19);
```

### UPDATE

Changes existing data in a table. Always use WHERE to specify which rows to update. Without WHERE, every row gets updated.

```sql
UPDATE Student
SET Age = 21
WHERE StudentID = 1;
```

### DELETE

Removes rows from a table. Use WHERE carefully. Without WHERE, all rows are deleted.

```sql
DELETE FROM Student WHERE StudentID = 3;

-- Deletes all rows but keeps the table structure
DELETE FROM Student;
```

---

## Data Query Language (SELECT)

The SELECT statement retrieves data from the database.

### Basic SELECT

```sql
-- Select specific columns
SELECT Name, Age FROM Student;

-- Select all columns
SELECT * FROM Student;
```

### WHERE Clause

Filters rows based on conditions. Operators include =, >, <, >=, <=, <>, AND, OR, NOT.

```sql
SELECT Name FROM Student WHERE Age > 18;
SELECT * FROM Student WHERE Age > 18 AND Name = 'Pema';
```

### Pattern Matching with LIKE

Wildcards: % (any sequence of characters) and _ (single character).

```sql
SELECT * FROM Student WHERE Name LIKE 'A%';
```

### Range and Set Checks

```sql
SELECT * FROM Student WHERE Age BETWEEN 18 AND 25;
SELECT * FROM Student WHERE Age IN (18, 20, 22);
```

### ORDER BY

Sorts results. ASC is ascending (default), DESC is descending.

```sql
SELECT Name, Age FROM Student ORDER BY Age DESC;
```

### Aggregate Functions

These functions perform calculations on multiple rows and return a single value.

| Function | Description |
|----------|-------------|
| COUNT(*) | Counts number of rows |
| SUM(column) | Adds up values |
| AVG(column) | Calculates average |
| MAX(column) | Finds highest value |
| MIN(column) | Finds lowest value |

```sql
SELECT COUNT(*) FROM Student;
SELECT AVG(Age) FROM Student;
SELECT MAX(Marks), MIN(Marks) FROM Student;
SELECT SUM(Marks) FROM Student;
```

### GROUP BY

Groups rows that have the same values in specified columns. Aggregate functions then apply to each group.

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age;
```

### HAVING

Filters groups after GROUP BY is applied. WHERE filters individual rows before grouping. HAVING filters groups after grouping.

```sql
SELECT Age, COUNT(*)
FROM Student
GROUP BY Age
HAVING COUNT(*) > 1;
```

---

## Set Operations

Set operations combine results from two or more SELECT queries. Both queries must return the same number of columns with compatible data types.

| Operation | Description |
|-----------|-------------|
| UNION | Combines results and removes duplicates |
| UNION ALL | Combines results and keeps duplicates |
| INTERSECT | Returns rows that appear in both queries |
| EXCEPT | Returns rows from first query not in second |

```sql
SELECT Name FROM Student
UNION
SELECT Name FROM Teacher;

SELECT Name FROM Student
UNION ALL
SELECT Name FROM Teacher;

SELECT Name FROM Student
INTERSECT
SELECT Name FROM Alumni;

SELECT Name FROM Student
EXCEPT
SELECT Name FROM Alumni;
```

> UNION ALL is faster than UNION because it does not need to check for duplicates.

---

## NULL Values

NULL represents missing, unknown, or unavailable data. It is not equal to zero, a blank space, or an empty string.

NULL cannot be checked using = or !=. Use IS NULL or IS NOT NULL instead.

```sql
-- Find rows with NULL in Age column
SELECT * FROM Student WHERE Age IS NULL;

-- Find rows without NULL
SELECT * FROM Student WHERE Age IS NOT NULL;

-- Set a value to NULL
UPDATE Student SET Age = NULL WHERE StudentID = 2;
```

> **Important:** Comparisons like NULL = NULL are not true. Aggregate functions ignore NULL values unless COUNT(*) is used.

---

## Nested Subqueries

A subquery is a query written inside another query. The inner query produces a result that the outer query uses.

### Single-Row Subquery

Returns one value. Useful with comparison operators like >, <, =.

```sql
SELECT Name
FROM Student
WHERE Age > (SELECT AVG(Age) FROM Student);
```

The inner query calculates the average age. The outer query finds students older than that average.

### Multiple-Row Subquery

Returns many values. Used with IN operator.

```sql
SELECT Name
FROM Student
WHERE StudentID IN (SELECT StudentID FROM Course);
```

The inner query returns all StudentIDs found in the Course table. The outer query finds students whose IDs match.

### Correlated Subquery

The inner query depends on the current row being processed by the outer query. The inner query runs once for each row in the outer query.

```sql
SELECT StudentID, Subject, Marks
FROM Exam E
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Exam
    WHERE StudentID = E.StudentID
);
```

For each row in the Exam table, the inner query calculates the average marks of that same student. The outer query keeps only rows where marks are above that student's average.

---

## Summary of Key Points

- SQL is the standard language for relational databases.
- DDL defines structure using CREATE, ALTER, and DROP.
- DML modifies data using INSERT, UPDATE, and DELETE.
- SELECT retrieves data with optional WHERE, ORDER BY, GROUP BY, and HAVING clauses.
- Set operations combine results from multiple queries.
- NULL values require special handling with IS NULL and IS NOT NULL.
- Aggregate functions perform calculations on groups of rows.
- Subqueries nest one query inside another for complex operations.
- Always use WHERE carefully with UPDATE and DELETE to avoid modifying unintended rows.
