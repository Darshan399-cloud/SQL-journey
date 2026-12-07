# Database Partitioning

## 1. What is Partitioning?

Partitioning divides a large database table into smaller logical parts.

Example:

Suppose a company stores 10 million sales records.

Instead of keeping all records in one partition, we can divide them by year.

- Partition 1: 2024 sales
- Partition 2: 2025 sales
- Partition 3: 2026 sales

All partitions belong to the same logical table.

## 2. Types of Partitioning

### A. RANGE Partitioning

RANGE partitioning divides records based on a range of values.

Example:

Sales records divided by year.

```sql
PARTITION BY RANGE (YEAR(sale_date)) (
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION p2025 VALUES LESS THAN (2026),
    PARTITION p2026 VALUES LESS THAN (2027)
);