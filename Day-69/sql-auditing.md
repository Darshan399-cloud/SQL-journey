# SQL Auditing

## 1. What is SQL Auditing?

SQL Auditing is the process of recording and monitoring database activities.

It helps administrators understand who accessed the database and what actions were performed.

## 2. Why is Auditing Important?

1. Tracks database activities.
2. Helps identify unauthorized access.
3. Supports security monitoring.
4. Helps investigate suspicious activities.
5. Supports compliance requirements.

## 3. Types of Database Activities

1. SELECT operations
2. INSERT operations
3. UPDATE operations
4. DELETE operations
5. CREATE operations
6. DROP operations
7. User login activities

## 4. Audit Log Table

An audit table can store information about database changes.

Example:

CREATE TABLE audit_log (
    audit_id INT AUTO_INCREMENT PRIMARY KEY,
    action_type VARCHAR(50),
    table_name VARCHAR(100),
    action_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    details VARCHAR(255)
);

## 5. Insert Audit Record

INSERT INTO audit_log
(action_type, table_name, details)
VALUES
('UPDATE', 'products', 'Product price updated');

## 6. Display Audit Records

SELECT * FROM audit_log;

## 7. Important Points

1. Audit logs help track database changes.
2. Access to audit logs should be restricted.
3. Audit records should be protected from unauthorized modification.
4. Audit retention should follow organizational policies.
5. MySQL does not automatically audit every SQL operation using a normal table.
6. Database-level auditing may require additional logging features or tools.