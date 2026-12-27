-- Day 81: SQL Practical Commands
-- MySQL 8.0+


-- Step 1: Create Database

CREATE DATABASE devops_db;

USE devops_db;


-- Step 2: Create Departments Table

CREATE TABLE departments (
    department_id INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(100) NOT NULL
);


-- Step 3: Create Employees Table

CREATE TABLE employees (
    employee_id INT PRIMARY KEY AUTO_INCREMENT,
    employee_name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);


-- Step 4: Insert Departments

INSERT INTO departments (department_name)
VALUES
('IT'),
('HR'),
('Finance');


-- Step 5: Insert Employees

INSERT INTO employees
(employee_name, salary, department_id)
VALUES
('Rahul', 35000, 1),
('Priya', 30000, 2),
('Amit', 45000, 3);


-- Step 6: View Employees

SELECT * FROM employees;


-- Step 7: Add Email Column
-- Simulates a database schema migration.

ALTER TABLE employees
ADD COLUMN email VARCHAR(150);


-- Step 8: Update Employee Emails

UPDATE employees
SET email = 'rahul@example.com'
WHERE employee_id = 1;

UPDATE employees
SET email = 'priya@example.com'
WHERE employee_id = 2;

UPDATE employees
SET email = 'amit@example.com'
WHERE employee_id = 3;


-- Step 9: View Updated Table

SELECT * FROM employees;


-- Step 10: Create Index

CREATE INDEX idx_employee_email
ON employees(email);


-- Step 11: Check Indexes

SHOW INDEX FROM employees;


-- Step 12: Test Employee and Department Relationship

SELECT
    e.employee_name,
    e.email,
    d.department_name
FROM employees e
JOIN departments d
ON e.department_id = d.department_id;


-- Step 13: Check Table Structure

DESCRIBE employees;


-- Step 14: Check Database Tables

SHOW TABLES;


-- Step 15: Check Database Version

SELECT VERSION();


-- Step 16: Check Database Information

SELECT DATABASE();