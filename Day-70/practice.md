# Day 70 - SQL Performance Tuning Practice

## Basic Questions

1. What is Query Optimization?
2. What is Performance Tuning?
3. Why is SELECT * sometimes avoided?
4. What is an SQL Index?
5. What is a Full Table Scan?
6. What is the EXPLAIN command?
7. What is a Query Execution Plan?
8. What is a Slow Query?
9. What is the purpose of LIMIT?
10. What is EXPLAIN ANALYZE?

## Practical Questions

1. Retrieve only customer_id and customer_name.
2. Display products with price greater than 1000.
3. Retrieve only five products.
4. Create an index on customer_name.
5. Display indexes of the customers table.
6. Analyze a customer search query using EXPLAIN.
7. Analyze a JOIN query using EXPLAIN.
8. Analyze a GROUP BY query.
9. Analyze table statistics using ANALYZE TABLE.
10. Drop an existing index.

## Challenge

Optimize the following query:

SELECT *
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
WHERE YEAR(o.order_date) = 2026
ORDER BY o.order_date DESC;

Requirements:

1. Retrieve only required columns.
2. Replace YEAR() with a date range.
3. Analyze the query using EXPLAIN.
4. Check whether useful indexes exist.
5. Compare the execution plans before and after optimization.
6. Explain why the optimized query may perform better.