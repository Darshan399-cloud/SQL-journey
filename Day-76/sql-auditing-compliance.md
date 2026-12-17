# SQL Auditing and Compliance

## 1. What is SQL Auditing?

SQL auditing is the process of recording and reviewing database activities.

It helps identify:

- Unauthorized access.
- Suspicious login attempts.
- Changes to important records.
- Data deletion.
- Privilege modifications.

## 2. What Activities Can Be Audited?

- User login activity.
- SELECT queries.
- INSERT operations.
- UPDATE operations.
- DELETE operations.
- CREATE and DROP operations.
- GRANT and REVOKE operations.

The exact events captured depend on the auditing solution and its configuration.

## 3. Audit Logs

Audit logs maintain records of database activities.

Example:

| User | Activity | Table |
|---|---|---|
| admin | UPDATE | customers |
| developer | INSERT | orders |
| viewer | SELECT | products |

Audit logs help administrators investigate database activities.

## 4. Database Auditing Methods

### A. MySQL Enterprise Audit

MySQL Enterprise Audit is an auditing solution available in MySQL Enterprise Edition.

It helps monitor database connections and SQL activities.

### B. Audit Tables

Developers can create custom audit tables to record selected database changes.

### C. Application-Level Logging

Applications can maintain logs of important database operations.

## 5. What is Database Compliance?

Database compliance means following applicable laws, regulations and organizational security policies when storing and processing data.

Examples:

- GDPR: General Data Protection Regulation.
- HIPAA: US healthcare information protection requirements.
- PCI DSS: Payment card industry security standard.

Applicability depends on the organization, data and jurisdiction.

## 6. Why is Compliance Important?

- Protects sensitive customer information.
- Helps organizations meet legal requirements.
- Improves data governance.
- Reduces security risks.
- Supports audits and investigations.

## 7. Audit Table Example

A custom audit table can record changes made to customer information.

Example:

```sql
CREATE TABLE customer_audit (
    audit_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    action_type VARCHAR(20),
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);