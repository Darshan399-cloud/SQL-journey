# SQL Performance Tuning

## 1. What is Performance Tuning?

Performance Tuning means analyzing and improving database performance.

It helps queries execute efficiently.

## 2. What is EXPLAIN?

EXPLAIN is used to understand how MySQL executes a SELECT query.

Example:

EXPLAIN
SELECT *
FROM customers
WHERE customer_id = 1;

## 3. Important EXPLAIN Columns

| Column | Meaning |
|---|---|
| id | Query execution identifier |
| select_type | Type of SELECT query |
| table | Table being accessed |
| type | Access method |
| possible_keys | Possible indexes |
| key | Index selected by optimizer |
| rows | Estimated rows examined |
| Extra | Additional execution information |

## 4. What is a Full Table Scan?

A Full Table Scan occurs when MySQL examines every row in a table to find matching records.

It can be expensive for large tables.

## 5. What is an Index?

An Index is a database structure that helps retrieve records efficiently.

Example:

CREATE INDEX idx_product_name
ON products(product_name);

## 6. What is a Slow Query?

A Slow Query is a query that takes longer than expected to execute.

Slow queries can be analyzed using MySQL's slow query log.

## 7. Enable Slow Query Log

Check current setting:

SHOW VARIABLES LIKE 'slow_query_log';

Check query time threshold:

SHOW VARIABLES LIKE 'long_query_time';

Enable it for the current server session:

SET GLOBAL slow_query_log = ON;

Note:
You may need administrative privileges. Configuration and log-file location depend on your MySQL server setup.

## 8. Query Execution Plan

A Query Execution Plan describes how MySQL plans to retrieve data.

It can show:

1. Table access methods.
2. Index selection.
3. Estimated rows.
4. Join order.
5. Additional operations.

## 9. EXPLAIN ANALYZE

MySQL 8.0.18+ supports EXPLAIN ANALYZE.

Example:

EXPLAIN ANALYZE
SELECT *
FROM products
WHERE price > 1000;

It executes the query and reports actual timing and row information.

Use it carefully because the query really runs.