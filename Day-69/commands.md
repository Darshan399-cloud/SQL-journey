# Day 69 - SQL Security and Auditing Commands

USE ecommerce_db;

## 1. Create Database User

CREATE USER IF NOT EXISTS
'app_user'@'localhost'
IDENTIFIED BY 'StrongPassword#123';

## 2. Grant Read Permission

GRANT SELECT
ON ecommerce_db.*
TO 'app_user'@'localhost';

## 3. Grant Insert Permission

GRANT INSERT
ON ecommerce_db.*
TO 'app_user'@'localhost';

## 4. Display User Permissions

SHOW GRANTS FOR 'app_user'@'localhost';

## 5. Revoke Insert Permission

REVOKE INSERT
ON ecommerce_db.*
FROM 'app_user'@'localhost';

## 6. Create Audit Table

CREATE TABLE IF NOT EXISTS audit_log (
    audit_id INT AUTO_INCREMENT PRIMARY KEY,
    action_type VARCHAR(50),
    table_name VARCHAR(100),
    action_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    details VARCHAR(255)
);

## 7. Insert Audit Record

INSERT INTO audit_log
(action_type, table_name, details)
VALUES
('UPDATE', 'products', 'Product price updated');

## 8. Display Audit Records

SELECT * FROM audit_log;

## 9. Check Database Users

SELECT user, host
FROM mysql.user;

## 10. Remove Database User

DROP USER IF EXISTS 'app_user'@'localhost';

## 11. Check MySQL Version

SELECT VERSION();

## 12. Check Database Name

SELECT DATABASE();