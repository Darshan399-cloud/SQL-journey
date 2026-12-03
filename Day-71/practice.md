# Day 71 - SQL Transactions and Concurrency Practice

## Basic Questions

1. What is a database transaction?
2. What are ACID properties?
3. What is Atomicity?
4. What is Consistency?
5. What is Isolation?
6. What is Durability?
7. What is COMMIT?
8. What is ROLLBACK?
9. What is SAVEPOINT?
10. What is database locking?

## Practical Questions

1. Start a transaction.
2. Update product stock inside a transaction.
3. Commit the transaction.
4. Update stock and roll back the changes.
5. Create a SAVEPOINT.
6. Roll back to a SAVEPOINT.
7. Create a Shared Lock using FOR SHARE.
8. Create an Exclusive Lock using FOR UPDATE.
9. Check the current transaction isolation level.
10. Change the session isolation level to READ COMMITTED.

## Challenge

Create a bank_accounts table.

Columns:
- account_id
- account_holder
- balance

Requirements:

1. Insert two bank accounts.
2. Start a transaction.
3. Deduct 500 from Account 1.
4. Add 500 to Account 2.
5. Commit both operations.
6. Display both account balances.
7. Repeat the operation using ROLLBACK.
8. Explain how ACID properties protect bank transactions.