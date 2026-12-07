# Day 73 - SQL Database Partitioning and Sharding

## Topics Covered

- Database Partitioning
- Horizontal and Vertical Partitioning
- RANGE Partitioning
- LIST Partitioning
- HASH Partitioning
- KEY Partitioning
- Partition Pruning
- Partition Management
- Database Sharding
- Shard Key
- Partitioning vs Sharding

## What is Database Partitioning?

Database partitioning is a technique used to divide a large table into smaller parts called partitions.

These partitions are logically part of the same table.

### Benefits

- Improves query performance in suitable workloads.
- Makes large tables easier to manage.
- Helps manage historical data.
- Can reduce the amount of data scanned by queries.

## Types of Partitioning

1. RANGE Partitioning
2. LIST Partitioning
3. HASH Partitioning
4. KEY Partitioning

## What is Database Sharding?

Sharding means distributing database records across multiple database servers.

Each server stores a portion of the complete dataset.

### Benefits

- Distributes database workload.
- Supports horizontal scaling.
- Reduces the amount of data handled by one server.
- Helps large applications scale.

## Partitioning vs Sharding

| Partitioning | Sharding |
|---|---|
| Divides a table into smaller partitions | Distributes data across servers |
| Usually managed within one database server | Uses multiple database servers |
| Helps table management and query performance | Helps horizontal scaling |
| Example: Sales data by year | Example: Customers divided across servers |

## Important MySQL Concepts

- PARTITION BY
- RANGE
- LIST
- HASH
- KEY
- EXPLAIN
- INFORMATION_SCHEMA.PARTITIONS

## Practical Learning

We will create a partitioned sales_records table and inspect its partitions.

Database: sql_partitioning_db

## Learning Outcome

After completing Day 73, you will understand how partitioning organizes large tables and how sharding distributes data across multiple database servers.