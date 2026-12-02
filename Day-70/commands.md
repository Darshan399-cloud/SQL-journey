# Day 70 - SQL Performance Tuning Commands

USE ecommerce_db;

## 1. Display All Customers

SELECT * FROM customers;

## 2. Retrieve Required Columns

SELECT customer_id, customer_name
FROM customers;

## 3. Filter Products

SELECT *
FROM products
WHERE price > 1000;

## 4. Limit Records

SELECT *
FROM products
LIMIT 5;

## 5. Create Index

CREATE INDEX idx_customer_name
ON customers(customer_name);

## 6. Show Indexes

SHOW INDEX FROM customers;

## 7. Analyze Query Using EXPLAIN

EXPLAIN
SELECT *
FROM customers
WHERE customer_name = 'Rahul';

## 8. Analyze JOIN Query

EXPLAIN
SELECT
    c.customer_name,
    o.order_id
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id;

## 9. Analyze Query with Sorting

EXPLAIN
SELECT *
FROM products
ORDER BY price DESC;

## 10. Analyze Query with GROUP BY

EXPLAIN
SELECT category_id, COUNT(*)
FROM products
GROUP BY category_id;

## 11. Check Table Statistics

ANALYZE TABLE customers;

## 12. Analyze Actual Query Execution

EXPLAIN ANALYZE
SELECT *
FROM products
WHERE price > 1000;

## 13. Check Slow Query Log

SHOW VARIABLES LIKE 'slow_query_log';

## 14. Check Long Query Time

SHOW VARIABLES LIKE 'long_query_time';

## 15. Drop Index

DROP INDEX idx_customer_name
ON customers;