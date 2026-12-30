# Database Testing

## 1. What is Database Testing?

Database testing is the process of checking whether a database
stores, retrieves, updates, and deletes data correctly.

It verifies that database operations work according to
business requirements.

Example:

In an e-commerce application, when a customer places an order,
the database should store the correct customer ID, product ID,
quantity, and order amount.

## 2. Why is Database Testing Important?

Database testing is important because:

1. It prevents incorrect data.
2. It identifies duplicate records.
3. It checks database relationships.
4. It verifies business rules.
5. It improves database reliability.
6. It helps identify performance issues.
7. It protects data integrity.

## 3. Types of Database Testing

### A. Unit Testing

Unit testing checks individual database components
such as functions, procedures, and queries.

Example:

Checking whether a stored function calculates the correct
total price.

### B. Integration Testing

Integration testing checks whether different application
components work correctly with the database.

Example:

Checking whether a Java Spring Boot application
successfully inserts customer data into MySQL.

### C. Functional Testing

Functional testing verifies whether database operations
produce the expected results.

Example:

Checking whether a customer can place an order.

### D. Regression Testing

Regression testing checks whether new changes have
affected previously working database functionality.

Example:

After adding a new column to the customer table,
checking whether existing customer queries still work.

### E. Performance Testing

Performance testing checks how efficiently a database
executes queries.

Example:

Checking how long a SELECT query takes on a large table.

### F. Load Testing

Load testing checks database behavior when many users
or requests access it simultaneously.

Example:

Testing an application when 1,000 users access
the database at the same time.

### G. Security Testing

Security testing checks whether database information
is protected from unauthorized access.

Example:

Checking whether a normal application user can
access restricted tables.

### H. Data Integrity Testing

Data integrity testing checks whether stored data
is accurate and consistent.

Example:

Every order should reference an existing customer.

## 4. Database Constraints Testing

Constraints help maintain valid database information.

Important constraints:

### PRIMARY KEY

Uniquely identifies each record.

### FOREIGN KEY

Maintains relationships between tables.

### UNIQUE

Prevents duplicate values in a column or column combination.

### NOT NULL

Prevents empty NULL values.

### CHECK

Validates values against a condition.

Example:

```sql
CREATE TABLE test_students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT CHECK (age >= 18),
    email VARCHAR(150) UNIQUE
);