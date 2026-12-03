# SQL Transactions

## 1. What is a Transaction?

A Transaction is a group of SQL operations executed as a single logical unit.

Example:
Transferring money from one bank account to another.

1. Deduct money from Account A.
2. Add money to Account B.
3. Complete both operations successfully.

If one operation fails, the transaction can be rolled back.

## 2. ACID Properties

ACID represents four important transaction properties.

### A - Atomicity

All operations succeed or none of them are applied.

### C - Consistency

A transaction takes the database from one valid state to another.

### I - Isolation

Concurrent transactions should not interfere incorrectly with each other.

### D - Durability

Committed changes remain saved even after a system failure, subject to the database's durability configuration.

## 3. START TRANSACTION

Starts a new transaction.

Example:

START TRANSACTION;

UPDATE products
SET stock = stock - 1
WHERE product_id = 1;

## 4. COMMIT

COMMIT permanently saves the transaction changes.

Example:

COMMIT;

## 5. ROLLBACK

ROLLBACK cancels uncommitted changes in the current transaction.

Example:

START TRANSACTION;

UPDATE products
SET stock = stock - 10
WHERE product_id = 1;

ROLLBACK;

## 6. SAVEPOINT

SAVEPOINT creates a point inside a transaction to which we can roll back.

Example:

START TRANSACTION;

UPDATE products
SET stock = stock - 1
WHERE product_id = 1;

SAVEPOINT first_update;

UPDATE products
SET stock = stock - 2
WHERE product_id = 2;

ROLLBACK TO SAVEPOINT first_update;

COMMIT;

## 7. Important Points

1. InnoDB supports transactions.
2. COMMIT saves changes.
3. ROLLBACK cancels uncommitted changes.
4. SAVEPOINT allows partial rollback.
5. Many DDL statements cause implicit commits in MySQL.
6. Transaction control should be used carefully.