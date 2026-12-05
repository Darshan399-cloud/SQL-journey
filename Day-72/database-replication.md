# SQL Database Replication

## 1. What is Database Replication?

Database Replication is the process of copying data from one database server to another.

It helps maintain multiple copies of database information.

## 2. Why is Replication Used?

1. Improves data availability.
2. Supports read scaling.
3. Helps with disaster recovery.
4. Maintains additional data copies.
5. Reduces read workload on the primary server.

## 3. Primary Server

The Primary Server is the main database server that accepts write operations in a typical primary-replica setup.

Example:

INSERT INTO customers
(customer_name, email, city)
VALUES
('Rahul', 'rahul@example.com', 'Pune');

## 4. Replica Server

A Replica Server receives replicated changes from the primary server.

It can be used for read operations, reporting, and backups.

## 5. Replication Architecture

Primary Server
       |
       | Binary Log
       |
       v
Replica Server
       |
       | Relay Log
       |
       v
Updated Replica Data

## 6. Binary Log

The Binary Log records database changes that can be replicated to other servers.

It is commonly used for replication and point-in-time recovery.

## 7. Relay Log

The Relay Log stores replication events received by a replica before they are applied.

## 8. Types of Replication

### Asynchronous Replication

The primary server does not wait for the replica to confirm that changes have been applied.

### Semisynchronous Replication

The primary waits for acknowledgement that at least one replica has received the transaction, subject to configuration.

### Group Replication

Multiple MySQL servers coordinate to provide fault tolerance and consistency.

## 9. Advantages

1. Supports read scaling.
2. Improves availability options.
3. Provides additional data copies.
4. Helps disaster recovery.
5. Supports reporting workloads.

## 10. Limitations

1. Replication can have delay.
2. Configuration requires care.
3. Network failures can interrupt replication.
4. Replication does not replace backups.
5. Failover requires proper planning.