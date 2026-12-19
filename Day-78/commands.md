# Day 78 - SQL Practical Commands

# Step 1: Create Database

CREATE DATABASE distributed_db;

USE distributed_db;

# Step 2: Create Branches Table

CREATE TABLE branches (
    branch_id INT PRIMARY KEY AUTO_INCREMENT,
    branch_name VARCHAR(100) NOT NULL,
    city VARCHAR(100) NOT NULL
);

# Step 3: Insert Branch Records

INSERT INTO branches (branch_name, city)
VALUES
('Main Branch', 'Mumbai'),
('North Branch', 'Delhi'),
('West Branch', 'Pune'),
('South Branch', 'Bangalore');

# Step 4: View Branches

SELECT * FROM branches;

# Step 5: Create Branch Sales Table

CREATE TABLE branch_sales (
    sale_id INT PRIMARY KEY AUTO_INCREMENT,
    branch_id INT NOT NULL,
    product_name VARCHAR(100),
    amount DECIMAL(10,2),
    sale_date DATE,
    FOREIGN KEY (branch_id) REFERENCES branches(branch_id)
);

# Step 6: Insert Sales Records

INSERT INTO branch_sales
(branch_id, product_name, amount, sale_date)
VALUES
(1, 'Laptop', 55000, '2026-12-01'),
(1, 'Mobile', 20000, '2026-12-02'),
(2, 'Laptop', 60000, '2026-12-03'),
(3, 'Keyboard', 1500, '2026-12-04'),
(4, 'Monitor', 12000, '2026-12-05');

# Step 7: View All Sales

SELECT * FROM branch_sales;

# Step 8: Join Branches and Sales

SELECT
    b.branch_name,
    b.city,
    s.product_name,
    s.amount
FROM branches b
JOIN branch_sales s
ON b.branch_id = s.branch_id;

# Step 9: Calculate Total Sales Per Branch

SELECT
    b.branch_name,
    SUM(s.amount) AS total_sales
FROM branches b
JOIN branch_sales s
ON b.branch_id = s.branch_id
GROUP BY b.branch_id, b.branch_name;

# Step 10: Find Sales From Mumbai

SELECT
    b.city,
    s.product_name,
    s.amount
FROM branches b
JOIN branch_sales s
ON b.branch_id = s.branch_id
WHERE b.city = 'Mumbai';

# Step 11: Find Sales Above 10000

SELECT *
FROM branch_sales
WHERE amount > 10000;

# Step 12: Use a Transaction

START TRANSACTION;

INSERT INTO branch_sales
(branch_id, product_name, amount, sale_date)
VALUES
(2, 'Mouse', 800, '2026-12-06');

SELECT * FROM branch_sales;

COMMIT;

# Step 13: Check Query Execution Plan

EXPLAIN
SELECT *
FROM branch_sales
WHERE branch_id = 1;

# Step 14: Create Index

CREATE INDEX idx_branch_id
ON branch_sales(branch_id);

# Step 15: Check Indexes

SHOW INDEX FROM branch_sales;

# Important Note

These exercises simulate data belonging to different branches inside one MySQL database.

They help us understand how branch-wise data can be queried, but they do not create actual distributed database servers.

A real distributed database requires multiple database instances or nodes connected through a network.