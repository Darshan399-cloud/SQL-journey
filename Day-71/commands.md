# Day 71 - SQL Transactions and Locking Commands

USE ecommerce_db;

## 1. Start Transaction

START TRANSACTION;

## 2. Update Product Stock

UPDATE products
SET stock = stock - 1
WHERE product_id = 1;

## 3. Commit Transaction

COMMIT;

## 4. Rollback Example

START TRANSACTION;

UPDATE products
SET stock = stock - 10
WHERE product_id = 1;

ROLLBACK;

## 5. Savepoint Example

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

## 6. Check Product Stock

SELECT product_id, product_name, stock
FROM products;

## 7. Shared Lock

START TRANSACTION;

SELECT *
FROM products
WHERE product_id = 1
FOR SHARE;

COMMIT;

## 8. Exclusive Lock

START TRANSACTION;

SELECT *
FROM products
WHERE product_id = 1
FOR UPDATE;

COMMIT;

## 9. Check Isolation Level

SELECT @@transaction_isolation;

## 10. Set Isolation Level

SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

## 11. Check InnoDB Status

SHOW ENGINE INNODB STATUS;

## 12. Check Table Storage Engine

SHOW TABLE STATUS
WHERE Name = 'products';