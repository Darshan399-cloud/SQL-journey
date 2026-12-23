-- Step 1: Create Database

CREATE DATABASE scalability_db;

USE scalability_db;


-- Step 2: Create Customers Table

CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    city VARCHAR(100)
);


-- Step 3: Insert Customers

INSERT INTO customers
(customer_name, email, city)
VALUES
('Rahul', 'rahul@example.com', 'Mumbai'),
('Priya', 'priya@example.com', 'Pune'),
('Amit', 'amit@example.com', 'Delhi'),
('Sneha', 'sneha@example.com', 'Mumbai'),
('Rohit', 'rohit@example.com', 'Nashik');


-- Step 4: Create Products Table

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100),
    price DECIMAL(10,2),
    stock INT
);


-- Step 5: Insert Products

INSERT INTO products
(product_name, price, stock)
VALUES
('Laptop', 55000, 10),
('Mobile', 20000, 25),
('Keyboard', 1500, 50),
('Monitor', 12000, 15);


-- Step 6: Create Orders Table

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    product_id INT,
    quantity INT,
    order_date DATE,
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id),
    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);


-- Step 7: Insert Orders

INSERT INTO orders
(customer_id, product_id, quantity, order_date)
VALUES
(1, 1, 1, '2026-12-01'),
(2, 2, 2, '2026-12-02'),
(3, 3, 3, '2026-12-03'),
(4, 4, 1, '2026-12-04'),
(5, 1, 1, '2026-12-05');


-- Step 8: View All Customers

SELECT * FROM customers;


-- Step 9: Search Customer by Email

SELECT *
FROM customers
WHERE email = 'rahul@example.com';


-- Step 10: Check Query Execution Plan

EXPLAIN
SELECT *
FROM customers
WHERE email = 'rahul@example.com';


-- Step 11: Create Index

CREATE INDEX idx_customer_email
ON customers(email);


-- Step 12: Check Indexes

SHOW INDEX FROM customers;


-- Step 13: Check Query Plan Again

EXPLAIN
SELECT *
FROM customers
WHERE email = 'rahul@example.com';


-- Step 14: Find Total Orders Per Customer

SELECT
    c.customer_name,
    COUNT(o.order_id) AS total_orders
FROM customers c
LEFT JOIN orders o
ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;


-- Step 15: Find Total Sales Per Product

SELECT
    p.product_name,
    SUM(p.price * o.quantity) AS total_sales
FROM products p
JOIN orders o
ON p.product_id = o.product_id
GROUP BY p.product_id, p.product_name;


-- Step 16: Find Customers From Mumbai

SELECT *
FROM customers
WHERE city = 'Mumbai';


-- Step 17: Check Database Connections

SHOW STATUS LIKE 'Threads_connected';


-- Step 18: Check Maximum Connections

SHOW VARIABLES LIKE 'max_connections';


-- Step 19: Check Running Queries

SHOW FULL PROCESSLIST;


-- Step 20: Check Database Version

SELECT VERSION();