# Unit 6 – Indexing and Query Processing

## What is Indexing

Indexing is a technique used to speed up data retrieval. It works by maintaining a separate structure that stores key values along with pointers to the actual records.

Without an index, the database must perform a linear search, scanning every record one by one. With an index, it can directly locate the required data.

**Why indexing is needed:**
- Reduces search time
- Minimizes disk I/O operations
- Improves performance of SELECT queries

**Simple example:** Searching for a student named 'Sonam' in a table. Without an index, the database checks every row. With an index, it looks up 'Sonam' in the index and jumps directly to the correct row.

---

## Types of Index Structures

### Single-Level Index

A simple list of keys with pointers to records. For example, 10 points to Block1, 20 points to Block2, 30 points to Block3.

The main limitation is that it is not efficient for very large databases.

### Multi-Level Index

This is an index built on top of another index. It reduces the search space significantly because you first use the top-level index to find the correct section, then the lower-level index to find the exact record.

### Tree-Based Index (B-Tree and B+ Tree)

These are balanced tree structures used in modern databases.

**B-Tree properties:**
- Self-balancing tree where nodes are sorted in inorder traversal
- A node can have more than two children
- Height is log M (M is order of tree, N is number of nodes)
- All leaf nodes must be at the same level
- No empty subtrees above leaf nodes

**B+ Tree structure (more important for databases):**
- Internal nodes store only keys (not data pointers)
- Leaf nodes store actual data pointers
- All leaves are at the same level (balanced)
- Leaf nodes are linked together like a linked list, enabling sequential access

**Why B+ Tree is better for indexing:**
- Since data pointers exist only at leaf nodes, all key values appear in the leaves
- The linked leaf nodes allow efficient range queries and ordered access
- Search is faster and more predictable because all keys are available at leaf level

### B-Tree vs B+ Tree Comparison

| Feature | B-Tree | B+ Tree |
|---------|--------|---------|
| Pointers | All internal and leaf nodes have data pointers | Only leaf nodes have data pointers |
| Search Speed | Can take more time since not all keys at leaf | Faster because all keys at leaf |
| Redundant Keys | No duplicate keys maintained | Duplicate keys maintained, all nodes present at leaf |
| Insertion | Takes more time, results not always predictable | Easier, results always the same |
| Deletion | Deleting internal node is complex | Easy because all nodes found at leaf |
| Leaf Nodes | Not stored as structural linked list | Stored as structural linked list |
| Sequential Access | Not possible | Possible like linked list |
| Height | Larger for same number of nodes | Smaller than B-Tree |
| Application | Databases, search engines | Multilevel indexing, database indexing |

> **Important:** Most DBMS like MySQL, Oracle, and PostgreSQL use B+ Tree indexing.

---

## Ordered and Unordered Indices

### Ordered Index

Records are stored in sorted order based on the key column.

**Advantages:**
- Efficient for range queries (BETWEEN, >, <)
- Faster searching

**Disadvantages:**
- Slower insertions because order must be maintained

### Unordered Index (Heap File)

Records are stored in random order, typically appended as they arrive.

**Advantages:**
- Fast insertion (just add to the end)

**Disadvantages:**
- Slow search (must scan everything)

### Comparison

| Feature | Ordered Index | Unordered Index |
|---------|---------------|-----------------|
| Search Speed | Fast | Slow |
| Insert Speed | Slower | Fast |
| Range Query | Efficient | Inefficient |

---

## Indexing for Search

**How an index improves search:** The database uses the index structure to locate relevant rows directly instead of scanning the entire table.

**Types of searches supported by indexes:**
- **Exact match** – Name = 'Sonam'
- **Range query** – Age > 20
- **Pattern matching** – Name LIKE 'S%' (depending on the index type)

**Performance insight:** Without an index, search time is O(n) – linear time. With an index, search time is O(log n) – logarithmic time.

**Important caution:** Too many indexes can slow down INSERT, UPDATE, and DELETE operations because every index must be updated when data changes.

---

## Temporal and Spatial Data Indexing

### Temporal Data Indexing

Temporal data involves time, such as employee salary history or patient records over time. The index is structured around time values, allowing efficient time-based queries and historical analysis.

### Spatial Data Indexing

Spatial data represents location or geometry, such as maps or GPS systems. This requires specialized structures like R-trees and Quad-trees. The key idea is that temporal indexing provides time-based access while spatial indexing provides location-based access.

---

## Query Processing

Query processing is the process of converting an SQL query into an efficient execution plan and retrieving the result. When you write an SQL query, the DBMS does not execute it directly. It first goes through several steps to understand, convert, improve, and finally run the query.

### Steps in Query Processing

**1. SQL Query (user writes)**

The user writes a query, for example:
```sql
SELECT name, age FROM Student WHERE age > 20;
```

**2. Parsing**

The DBMS checks whether the SQL query is written correctly. It verifies:
- Is the SQL syntax correct?
- Does the table Student exist?
- Do the columns name and age exist?
- Is the condition valid?

If there is an error, such as a missing comma between name and age, the DBMS shows an error message. Parsing means checking and understanding the query structure.

**3. Translation into Relational Algebra**

The parsed SQL query is converted into relational algebra operations, which is the internal mathematical form used by the DBMS to process queries. The example query becomes: PROJECT name, age (SELECT age > 20 (Student)). This means take the Student table, select rows where age is greater than 20, then show only the name and age columns.

**4. Optimization**

There can be many ways to execute the same query. The optimizer chooses the fastest and cheapest method. For a query on age, the DBMS might choose between scanning the whole table or using an index on age. If the table is small, scanning may be fine. If the table is large and an index exists, using the index is faster. Optimization mainly tries to reduce disk access, CPU time, memory usage, and overall execution time.

**5. Execution**

The DBMS runs the selected plan and returns the result to the user. This means actually reading the data from disk, applying conditions, and displaying the final output.

**Simple flow:** SQL Query → DBMS checks the query → DBMS converts to internal operations → DBMS chooses best method → DBMS runs query and returns result.

Query processing is the entire journey of an SQL query from what the user writes to the final result produced by the database.

---

## Measures of Query Cost

The cost of executing a query is measured mainly by:
- Disk I/O operations (most important factor)
- CPU time
- Memory usage

For a simple query like SELECT * FROM Student, the cost depends on the number of blocks read from disk. Minimizing disk access is the key to faster queries.

---

## Evaluation of Expressions

A simple query like SELECT * FROM Student WHERE Age > 20 follows these execution steps: read the table, apply the condition (Age > 20), and output the result.

For a more complex query like a join: SELECT * FROM A JOIN B ON A.id = B.id. The steps are: read table A, read table B, then match rows using the join condition.

---

## Choice of Evaluation Plans

A query plan is a specific strategy for executing a query. Different plans can produce the same result but with very different performance.

For a join query, possible strategies include:

**Nested Loop Join:** Compare each row of table A with every row of table B. This is simple but can be slow for large tables.

**Hash Join:** Use a hash table for faster matching. One table is hashed into memory, then the other table probes the hash table.

**Sort-Merge Join:** Sort both tables on the join key, then merge them together.

The query optimizer automatically selects the plan with the lowest estimated cost, aiming for the fastest execution strategy.

---

## Summary

- Indexing improves data retrieval speed by providing direct access paths to records.
- B+ Tree is the most important indexing structure used in modern databases because it supports both exact matches and efficient range queries.
- Ordered indexes support fast search and range queries but have slower inserts.
- Query processing converts an SQL query into execution steps through parsing, translation, optimization, and execution.
- Query optimization selects the best execution plan based on cost estimates, primarily disk I/O.
