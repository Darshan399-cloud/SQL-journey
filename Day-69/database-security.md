# SQL Database Security

## 1. What is Database Security?

Database Security means protecting database information from unauthorized access, misuse, modification and deletion.

## 2. Authentication

Authentication verifies the identity of a database user.

Example:

CREATE USER 'app_user'@'localhost'
IDENTIFIED BY 'StrongPassword#123';

## 3. Authorization

Authorization controls what actions a user can perform.

Example:

GRANT SELECT, INSERT
ON ecommerce_db.*
TO 'app_user'@'localhost';

## 4. Access Control

Access control determines which database resources users can access.

Types:

1. Read Access
2. Write Access
3. Update Access
4. Delete Access
5. Administrative Access

## 5. SQL Injection

SQL Injection is an attack in which malicious SQL input is used to manipulate database queries.

Unsafe example:

SELECT * FROM users
WHERE username = 'input';

Prevention:

1. Use prepared statements.
2. Validate user input.
3. Avoid dynamic SQL concatenation.
4. Give users limited permissions.
5. Never expose database credentials.

## 6. Password Security

1. Use strong passwords.
2. Avoid sharing passwords.
3. Change compromised passwords.
4. Do not store plain-text passwords in applications.
5. Use secure password hashing such as Argon2 or bcrypt in applications.

## 7. Database Security Best Practices

1. Follow the principle of least privilege.
2. Create separate users for applications.
3. Use strong authentication.
4. Regularly update database software.
5. Take regular backups.
6. Restrict remote database access.
7. Monitor database activity.
8. Encrypt sensitive data where appropriate.
9. Protect database credentials.
10. Test backup restoration regularly.