# Database Security

## 1. What is Database Security?

Database security is the process of protecting databases from unauthorized access, data theft and accidental modification.

Example:

A banking application stores:

- Customer details
- Account numbers
- Transaction history
- Account balances

These records must be protected from unauthorized users.

## 2. Authentication vs Authorization

### Authentication

Authentication verifies the identity of a user.

Example:

- Username
- Password
- Multi-factor authentication (MFA)

### Authorization

Authorization determines what an authenticated user is allowed to do.

Example:

- SELECT
- INSERT
- UPDATE
- DELETE

## 3. SQL User Privileges

MySQL provides different privileges.

| Privilege | Purpose |
|---|---|
| SELECT | Read data |
| INSERT | Insert records |
| UPDATE | Modify records |
| DELETE | Delete records |
| CREATE | Create database objects |
| DROP | Delete database objects |
| ALTER | Modify table structure |

## 4. Role-Based Access Control (RBAC)

RBAC assigns permissions to roles instead of granting every permission individually to each user.

Example:

Admin Role:
- SELECT
- INSERT
- UPDATE
- DELETE

Viewer Role:
- SELECT

Developer Role:
- SELECT
- INSERT
- UPDATE

## 5. Encryption

Encryption converts readable data into an encoded form to protect it.

Two important types:

### A. Encryption at Rest

Protects stored database files and backups.

### B. Encryption in Transit

Protects data while travelling between the application and database server.

Example:

Using TLS to secure MySQL client connections.

## 6. Data Masking

Data masking hides sensitive information from users who do not need to see the complete value.

Example:

Original phone number:

9876543210

Masked phone number:

******3210

Data masking can be implemented using SQL expressions, views or application-level controls.

## 7. Database Security Best Practices

- Use strong passwords.
- Grant minimum required privileges.
- Avoid using root accounts in applications.
- Use encrypted database connections.
- Take regular backups.
- Monitor database activities.
- Protect sensitive information.
- Update database software regularly.
- Restrict remote database access.