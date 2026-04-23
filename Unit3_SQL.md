# Unit 3 – Structured Query Language (SQL)

## What is SQL?
Structured Query Language – standard language for relational databases.

## Data Definition Language (DDL)

### CREATE TABLE
```sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    Age INT
);

ALTER TABLE
sql
ALTER TABLE Student ADD Email VARCHAR(100);
ALTER TABLE Student DROP COLUMN Age;

DROP TABLE
sql
DROP TABLE Student;
Data Manipulation Language (DML)

INSERT
sql
-- single row
INSERT INTO Student VALUES (1, 'John', 20);
-- multiple rows
INSERT INTO Student VALUES (2, 'Alice', 22), (3, 'Bob', 19);

UPDATE
sql
UPDATE Student SET Age = 21 WHERE StudentID = 1;
-- Always use WHERE, otherwise updates all rows.

DELETE
sql
DELETE FROM Student WHERE StudentID = 3;
DELETE FROM Student;  -- deletes all rows, table remains.

Querying with SELECT
Basic SELECT
sql
SELECT Name, Age FROM Student;
SELECT * FROM Student;
WHERE Clause
Operators: =, >, <, >=, <=, <>, AND, OR, NOT, LIKE, BETWEEN, IN

sql
SELECT * FROM Student WHERE Age > 18;
SELECT * FROM Student WHERE Name LIKE 'A%';
SELECT * FROM Student WHERE Age BETWEEN 18 AND 22;
SELECT * FROM Student WHERE Age IN (18, 20, 22);

ORDER BY
sql
SELECT Name, Age FROM Student ORDER BY Age DESC;
Aggregate Functions (with GROUP BY)
COUNT(*), SUM(column), AVG(column), MAX(column), MIN(column)

sql
SELECT Age, COUNT(*), AVG(Marks)
FROM Student
GROUP BY Age
HAVING COUNT(*) > 1;
WHERE filters rows before grouping.

HAVING filters groups after grouping.

Set Operations
UNION (removes duplicates)

UNION ALL (keeps duplicates)

INTERSECT (rows in both)

EXCEPT (rows in first but not second)

sql
SELECT Name FROM Student
UNION
SELECT Name FROM Teacher;
NULL Values
NULL = missing/unknown, not zero or empty string.

Use IS NULL or IS NOT NULL.

sql
SELECT * FROM Student WHERE Age IS NULL;
Subqueries
Single-row subquery (returns one value).

Multiple-row subquery (returns many values, used with IN).

Correlated subquery (depends on outer row).

sql
-- Single-row
SELECT Name FROM Student
WHERE Age > (SELECT AVG(Age) FROM Student);

-- Multiple-row (IN)
SELECT Name FROM Student
WHERE StudentID IN (SELECT StudentID FROM Course);

-- Correlated
SELECT StudentID, Subject, Marks
FROM Exam E
WHERE Marks > (SELECT AVG(Marks) FROM Exam WHERE StudentID = E.StudentID);