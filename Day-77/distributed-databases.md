# Distributed Database Systems

## 1. What is a Distributed Database?

A distributed database is a database where related data is stored across multiple computers or locations connected through a network.

These computers communicate with each other to manage and access data.

Example:

A banking application has branches in:
- Mumbai
- Pune
- Delhi

Each branch may maintain data locally while the overall system coordinates access to data across branches.

## 2. Centralized vs Distributed Database

### Centralized Database

All database information is stored and managed at one central location.

Example:

A company stores all employee information on one central database server.

### Distributed Database

Data is stored across multiple database servers or locations.

Example:

A company maintains database servers in Mumbai, Pune, and Delhi.

| Centralized Database | Distributed Database |
|---|---|
| One central database location | Multiple database locations |
| Easier central management | More complex management |
| Central server can become a bottleneck | Work can be distributed |
| Central server failure can affect the whole system | Can provide better fault tolerance when designed properly |

## 3. Types of Distributed Databases

### Homogeneous Distributed Database

All database locations use the same database management system.

Example:

Multiple MySQL servers communicate with each other.

### Heterogeneous Distributed Database

Different database locations use different database management systems.

Example:

One location uses MySQL and another uses Oracle.

## 4. Data Fragmentation

Fragmentation means dividing a database into smaller parts.

There are three important types:

### A. Horizontal Fragmentation

Rows are divided between different locations.

Example:

Mumbai server stores Mumbai branch records.

Pune server stores Pune branch records.

Both servers use the same table structure.

### B. Vertical Fragmentation

Columns are divided between different locations.

Example:

One database stores employee_id and employee_name.

Another database stores employee_id and salary.

A common key is used to connect the fragments.

### C. Hybrid Fragmentation

Combination of horizontal and vertical fragmentation.

## 5. Data Replication

Replication means maintaining copies of data on multiple database servers.

Example:

A company maintains a primary database and one or more replica databases.

Primary Server 