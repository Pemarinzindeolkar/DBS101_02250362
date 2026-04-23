# Unit 3 Flashcards

Q: What does SQL stand for?
A: Structured Query Language.

Q: What is SQL used for?
A: Interacting with relational databases (create, read, update, delete).

Q: What does DDL stand for?
A: Data Definition Language.

Q: What does DML stand for?
A: Data Manipulation Language.

Q: What does DQL stand for?
A: Data Query Language.

Q: What does DCL stand for?
A: Data Control Language.

Q: What does TCL stand for?
A: Transaction Control Language.

Q: Name three DDL commands.
A: CREATE, ALTER, DROP.

Q: Name three DML commands.
A: INSERT, UPDATE, DELETE.

Q: What is the DQL command?
A: SELECT.

Q: Name two DCL commands.
A: GRANT, REVOKE.

Q: Name two TCL commands.
A: COMMIT, ROLLBACK.

Q: What does CREATE TABLE do?
A: Creates a new table.

Q: What does ALTER TABLE do?
A: Adds, modifies, or deletes columns.

Q: What does DROP TABLE do?
A: Deletes the table permanently.

Q: What are the properties of a PRIMARY KEY?
A: Unique, NOT NULL, minimal.

Q: What does a FOREIGN KEY do?
A: Links two tables; references a primary key.

Q: What does a NOT NULL constraint do?
A: Prevents empty values.

Q: What does a UNIQUE constraint do?
A: Prevents duplicate values.

Q: Write the basic SELECT syntax.
A: SELECT column1, column2 FROM table;

Q: How do you select all columns?
A: SELECT * FROM table;

Q: What does the WHERE clause do?
A: Filters rows based on a condition.

Q: What does ORDER BY do?
A: Sorts results (ASC or DESC).

Q: What does GROUP BY do?
A: Groups rows with the same values.

Q: What does HAVING do?
A: Filters groups after GROUP BY.

Q: What is the difference between WHERE and HAVING?
A: WHERE filters rows before grouping; HAVING filters groups after grouping.

Q: What does the LIKE operator do?
A: Pattern matching (% for any characters, _ for one character).

Q: How do you find names starting with 'A'?
A: WHERE Name LIKE 'A%'.

Q: How do you find names ending with 'n'?
A: WHERE Name LIKE '%n'.

Q: What does the BETWEEN operator do?
A: Range check (inclusive).

Q: What does the IN operator do?
A: Matches any value in a list.

Q: What does UNION do?
A: Combines results and removes duplicates.

Q: What does UNION ALL do?
A: Combines results and keeps duplicates.

Q: What does INTERSECT do?
A: Returns rows common to both queries.

Q: What does EXCEPT do?
A: Returns rows in the first query but not in the second.

Q: What does NULL mean?
A: Missing, unknown, or not available (not zero or blank).

Q: How do you check for NULL?
A: WHERE column IS NULL.

Q: How do you check for NOT NULL?
A: WHERE column IS NOT NULL.

Q: What does COUNT(*) do?
A: Counts all rows, including NULLs.

Q: What does COUNT(column) do?
A: Counts non-NULL values in that column.

Q: What does SUM() do?
A: Adds values in a column.

Q: What does AVG() do?
A: Finds the average (ignores NULLs).

Q: What does MAX() do?
A: Finds the highest value.

Q: What does MIN() do?
A: Finds the lowest value.

Q: What is a subquery?
A: A query inside another query.

Q: What does a single-row subquery return?
A: One value.

Q: What does a multiple-row subquery return?
A: Many values.

Q: What is a correlated subquery?
A: A subquery that depends on the outer query row.

Q: Write the INSERT syntax for a single row.
A: INSERT INTO table VALUES (value1, value2);

Q: Write the INSERT syntax for multiple rows.
A: INSERT INTO table VALUES (v1,v2), (v3,v4);

Q: Write the UPDATE syntax.
A: UPDATE table SET column = value WHERE condition;

Q: Write the DELETE syntax.
A: DELETE FROM table WHERE condition;

Q: What happens if you omit WHERE in DELETE?
A: All rows are deleted.

Q: What is the difference between DROP and DELETE?
A: DROP deletes the table; DELETE deletes rows.

Q: When do you use aggregate functions with GROUP BY?
A: To group rows then calculate per group.

Q: Write a query to find the average age.
A: SELECT AVG(Age) FROM Student;

Q: Write a query to count students.
A: SELECT COUNT(*) FROM Student;

Q: Write a query to find the oldest student.
A: SELECT MAX(Age) FROM Student;

Q: Write a query to find the youngest student.
A: SELECT MIN(Age) FROM Student;

Q: Write a query to find total marks.
A: SELECT SUM(Marks) FROM Student;

Q: What is a safe UPDATE practice?
A: Always use a WHERE clause.

Q: What is a safe DELETE practice?
A: Always use a WHERE clause.

Q: Can a foreign key be NULL?
A: Yes, unless NOT NULL is specified.