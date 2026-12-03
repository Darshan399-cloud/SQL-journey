# SQL Locking and Concurrency Control

## 1. What is Database Locking?

Database Locking controls access to data when multiple transactions try to access or modify the same records.

It helps prevent conflicting operations.

## 2. Types of Locks

### Shared Lock (S Lock)

A Shared Lock allows multiple transactions to read the same data.

Example:

START TRANSACTION;

SELECT *
FROM products
WHERE product_id = 1
FOR SHARE;

COMMIT;

### Exclusive Lock (X Lock)

An Exclusive Lock is used when a transaction needs to modify data.

Example:

START TRANSACTION;

SELECT *
FROM products
WHERE product_id = 1
FOR UPDATE;

COMMIT;

## 3. What is Concurrency?

Concurrency means multiple transactions execute during overlapping periods.

Example:

- User A checks product stock.
- User B updates product stock.
- Both operations happen at nearly the same time.

Concurrency control helps maintain correct database results.

## 4. What is a Deadlock?

A Deadlock occurs when two or more transactions wait for each other to release locks.

Example:

- Transaction A locks Row 1 and waits for Row 2.
- Transaction B locks Row 2 and waits for Row 1.

MySQL detects deadlocks and normally rolls back one transaction.

## 5. Isolation Levels

Isolation levels control how transactions interact with each other.

| Isolation Level | Description |
|---|---|
| READ UNCOMMITTED | Allows reading uncommitted changes |
| READ COMMITTED | Reads only committed changes |
| REPEATABLE READ | Repeated reads return consistent results within a transaction |
| SERIALIZABLE | Provides the strictest standard isolation |

InnoDB uses REPEATABLE READ by default in MySQL.

## 6. Important SQL Commands

START TRANSACTION;

SELECT * FROM products
WHERE product_id = 1
FOR UPDATE;

COMMIT;

## 7. Best Practices

1. Keep transactions short.
2. Lock only required records.
3. Access records in a consistent order.
4. Handle deadlock errors in applications.
5. Avoid unnecessary long-running transactions.
6. Use appropriate isolation levels.
7. Always commit or roll back transactions.