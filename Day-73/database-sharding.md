# Day 73 - Database Sharding

## 1. What is Database Sharding?

Database sharding is a technique used to distribute a large database across multiple database servers.

Each server stores a portion of the complete dataset. Each portion is called a shard.

Example:

Suppose an application has 1 million customers.

Instead of storing all customers on one server:

- Shard 1: Customers 1 to 300000
- Shard 2: Customers 300001 to 600000
- Shard 3: Customers 600001 to 1000000

Each shard stores a part of the complete customer data.

## 2. Why Do We Need Sharding?

When an application becomes very large:

- Database storage requirements increase.
- Database traffic increases.
- Queries may become slower.
- One database server may reach its capacity.

Sharding distributes data and workload across multiple servers.

## 3. Types of Sharding

### A. Range-Based Sharding

Data is distributed according to ranges.

Example:

- Shard 1: Customer IDs 1 to 100000
- Shard 2: Customer IDs 100001 to 200000
- Shard 3: Customer IDs 200001 to 300000

### B. Hash-Based Sharding

A hash function determines which shard stores a record.

Example:

```text
shard_number = customer_id % 3