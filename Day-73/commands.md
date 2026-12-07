# Day 73 - SQL Commands

## 1. Create Database

```sql
CREATE DATABASE sql_partitioning_db;

USE sql_partitioning_db;

CREATE TABLE sales_records (
    sale_id INT NOT NULL,
    sale_date DATE NOT NULL,
    customer_id INT NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (sale_id, sale_date)
)
ENGINE = InnoDB
PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027)
);

INSERT INTO sales_records
VALUES
(1, '2024-01-15', 101, 5000.00),
(2, '2024-06-20', 102, 7000.00),
(3, '2025-02-10', 103, 8500.00),
(4, '2025-08-25', 104, 6000.00),
(5, '2026-03-12', 105, 9500.00),
(6, '2026-09-18', 106, 4000.00);

SELECT
    PARTITION_NAME,
    TABLE_ROWS
FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_SCHEMA = 'sql_partitioning_db'
AND TABLE_NAME = 'sales_records';

EXPLAIN
SELECT *
FROM sales_records
WHERE sale_date >= '2025-01-01'
AND sale_date < '2026-01-01';

