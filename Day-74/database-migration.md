# Database Migration

## 1. What is Database Migration?

Database migration is the process of changing a database structure or transferring data from one database to another.

Example:

An application already has a customers table.

Now the company wants to add a phone column.

This change is called a database schema migration.

## 2. Types of Database Migration

### A. Schema Migration

Changes the database structure.

Examples:

- Creating a table.
- Adding a column.
- Removing a column.
- Changing a datatype.
- Creating an index.

Example:

```sql
ALTER TABLE customers
ADD COLUMN phone VARCHAR(15);