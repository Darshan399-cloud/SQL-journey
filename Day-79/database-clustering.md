# Database Clustering

## 1. What is Database Clustering?

Database clustering is a technique where multiple database servers (nodes) work together to provide database services.

Each server in a cluster is called a node.

Example:

An online banking application uses multiple database nodes to improve availability and reliability.

## 2. What is a Database Node?

A node is an individual server participating in a database cluster.

Example:

- Node 1: Primary database
- Node 2: Secondary database
- Node 3: Secondary database

These nodes communicate with each other depending on the clustering architecture.

## 3. Why Do We Need Database Clustering?

Without clustering:

If the only database server fails, the application may stop working.

With a properly configured cluster:

Another healthy node may take over database operations.

Benefits:

- Better availability
- Reduced downtime
- Improved fault tolerance
- Better scalability in supported architectures
- Easier maintenance with appropriate design

## 4. Types of Database Clustering

### A. Active-Passive Architecture

In this architecture:

- One node actively handles database operations.
- Another node remains available as a standby.

Example:

Node 1: Primary
Node 2: Standby

If Node 1 fails, Node 2 can take over.

Advantages:
- Easier to understand and manage.
- Clear primary database.
- Useful for failover designs.

Disadvantages:
- Standby resources may be underutilized.
- Failover requires careful configuration.

### B. Active-Active Architecture

In an active-active architecture, multiple nodes actively handle requests.

Example:

Node 1: Handles some application requests.
Node 2: Handles other application requests.

Advantages:
- Can distribute workload.
- Can improve capacity.

Disadvantages:
- More complex data consistency.
- Conflict handling may be required.
- Application routing is more complicated.

Important:

Active-active does not always mean every node can safely accept writes to the same data. The database technology must support the chosen write architecture.

## 5. What is Failover?

Failover is the process of switching operations to another server when the current server becomes unavailable.

Example:

1. Primary database stops working.
2. Cluster detects the failure.
3. A suitable secondary node is selected.
4. Applications are redirected.
5. Database service continues.

Failover may be automatic or manual.

## 6. What is Failback?

Failback means returning operations to the preferred or original server after it has recovered.

Example:

1. Primary server fails.
2. Standby server takes over.
3. Original server is repaired.
4. Data synchronization is checked.
5. Operations are moved back if appropriate.

## 7. Load Balancing

Load balancing distributes incoming requests across multiple servers.

Example:

Application requests:

Request 1 