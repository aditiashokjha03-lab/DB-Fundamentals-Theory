# Q: 2 Database Fundamentals – Conceptual Understanding (Theory)

#### Answer the following questions in your own words, clearly and concisely.

#### Questions to Answer

## 1. Why is db.json not suitable as a database for real projects?
### Explain the limitations of file-based storage
### Mention performance, scalability, and reliability issues

A `db.json` file is essentially a flat file used for storing data in JSON format. While it works for small demos or prototypes, it is not suitable for real-world projects because:
* Performance Issues
  * File-based storage reads and writes the entire file for every operation.
  * This becomes slow as the dataset grows, especially with frequent queries or updates.
* Scalability Limitations
  * Cannot handle large volumes of data efficiently.
  * Lacks indexing, query optimization, and distributed storage capabilities.
* Reliability Concerns
  * No built-in mechanisms for backup, recovery, or fault tolerance.
  * A crash or corruption of the file can result in complete data loss.
* Concurrency Problems
  * Multiple users or processes cannot safely access and update the file at the same time.
  * Risk of overwriting or inconsistent data when concurrent writes occur.


## 2. What are the ideal characteristics of a database system (apart from just storage)?
### Explain characteristics such as:
### Performance
### Concurrency
### Reliability
### Data integrity
### Scalability
### Fault tolerance

A robust database system should provide more than just data storage. Key characteristics include:
* **Performance**
  * Fast query execution and efficient data retrieval.
  * Optimized indexing and caching mechanisms.
* **Concurrency**
  * Supports multiple users accessing and modifying data simultaneously.
  * Ensures consistency through transaction management and locking mechanisms.
* **Reliability**
  * Guarantees data availability even during failures.
  * Provides backup and recovery features.
* **Data Integrity**
  * Enforces rules (constraints, validations) to maintain correctness of data.
  * Prevents invalid or inconsistent entries.
* **Scalability**
  * Handles growing amounts of data and users without performance degradation.
  * Supports vertical (hardware upgrades) and horizontal (distributed systems) scaling.
* **Fault Tolerance**
  * Continues functioning despite hardware or software failures.
  * Uses replication and redundancy to minimize downtime.


## 3. How many types of databases are there? What are their use cases or applications?
### Explain:
### Relational databases
### Non-relational (NoSQL) databases
### Provide real-world use cases for each

There are two types of databases:
1. Relational databases
2. Non-relational (NoSQL) databases

**1. Relational databases**

They store data in structured tables with rows and columns. They use SQL for querying.
* Examples: MySQL, PostgreSQL, Oracle, Microsoft SQL Server.
* Use Cases:
  * Banking systems (transactions, balances).
  * E-commerce platforms (products, orders, customers).
  * Enterprise applications requiring strict consistency and relationships.

**2. Non-Relational Databases (NoSQL)**

They store data in flexible formats (documents, key-value pairs, graphs, wide-column).
* Examples: MongoDB (document-based), Redis (key-value), Cassandra (wide-column), Neo4j (graph).
* Use Cases:
  * Social media apps (handling unstructured posts, comments, likes).
  * Real-time analytics (large-scale event logging).
  * IoT applications (high-volume sensor data).
  * Content management systems (flexible schema for articles, media).

