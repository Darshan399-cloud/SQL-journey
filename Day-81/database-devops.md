# Database DevOps

## 1. What is Database DevOps?

Database DevOps is a practice that combines database development and database operations.

It helps teams manage database changes through automation, version control, testing, and deployment.

Example:

A developer adds a new column to an employee table.

Instead of manually changing the database on every environment, the developer creates a migration script and commits it to Git.

The deployment pipeline applies the approved migration to the target database.

## 2. Why Do We Need Database DevOps?

Without database DevOps:
- Developers may make manual changes.
- Database structures may differ between environments.
- Deployment errors may occur.
- Tracking database changes becomes difficult.

With database DevOps:
- Database changes are version controlled.
- Deployments can be automated.
- Testing becomes repeatable.
- Teams can track schema changes.

## 3. Database Version Control

Version control tracks changes made to database scripts and configuration files.

Example:

A project contains:

- V1__create_employee_table.sql
- V2__add_employee_email.sql
- V3__create_department_table.sql

Each file represents a database change.

Git can track these files.

Important:
Git tracks migration files, not the live database itself.

## 4. What is Database Migration?

Database migration means changing the database schema or data in a controlled and repeatable way.

Examples:

- Creating a table.
- Adding a column.
- Creating an index.
- Changing a column definition.
- Adding constraints.

Example SQL:

ALTER TABLE employees
ADD COLUMN email VARCHAR(150);

## 5. What is Flyway?

Flyway is a database migration tool.

It manages database changes using versioned migration files.

Example naming format:

V1__create_employee_table.sql

V2__add_employee_email.sql

V3__create_department_table.sql

The V number represents the migration version.

Flyway stores migration history in a schema history table, commonly named:

flyway_schema_history

Benefits:
- Tracks applied migrations.
- Maintains migration order.
- Supports repeatable deployment.
- Integrates with Java and Spring Boot.