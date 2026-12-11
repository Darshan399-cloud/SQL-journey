# Day 74 - SQL Database Migration and Schema Versioning

## Topics Covered

- Database Migration
- Schema Migration
- Schema Versioning
- Migration Scripts
- Database Rollback
- Flyway
- Liquibase
- Migration Best Practices

## What is Database Migration?

Database migration means changing the database structure or moving data from one database environment to another.

Examples:

- Adding a new column.
- Creating a new table.
- Changing a column datatype.
- Adding indexes.
- Moving data between databases.

## What is Schema Versioning?

Schema versioning means maintaining a history of database structure changes.

Every migration is stored as a separate versioned script.

Example:

- V1: Create customers table.
- V2: Add phone column.
- V3: Create orders table.
- V4: Add index on customer_id.

## Migration Tools

1. Flyway
2. Liquibase

## Benefits

- Tracks database changes.
- Maintains migration history.
- Supports team collaboration.
- Helps maintain development and production databases.
- Makes database updates more organized.

## Learning Outcome

After completing Day 74, you will understand how database changes are managed using migration scripts and schema versioning.