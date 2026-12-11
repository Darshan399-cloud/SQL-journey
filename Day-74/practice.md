
---

## 6. practice.md

```markdown
# Day 74 - SQL Practice Questions

## Basic Questions

1. What is database migration?
2. What is schema migration?
3. What is data migration?
4. What is schema versioning?
5. Why do applications need database migrations?

## Migration Questions

6. What is the purpose of ALTER TABLE?
7. How do you add a new column to an existing table?
8. How do you modify a column datatype?
9. What is database rollback?
10. Why should we take backups before migration?

## Schema Versioning Questions

11. What is Flyway?
12. What is Liquibase?
13. What is flyway_schema_history?
14. What is DATABASECHANGELOG?
15. What is the difference between Flyway and Liquibase?
16. Why should migration files be stored in Git?
17. Why should applied migration files generally not be modified?

## Practical Tasks

1. Create a database named migration_db.
2. Create a customers table.
3. Insert three customer records.
4. Add a phone column using ALTER TABLE.
5. Update phone numbers.
6. Create an orders table.
7. Add a foreign key.
8. Create an index on customer email.
9. Display table structure using DESCRIBE.
10. Write a reverse operation for adding the phone column.

## Interview Questions

1. Explain database migration with a real-world example.
2. What is the difference between schema migration and data migration?
3. Why is schema versioning important?
4. How does Flyway work?
5. How does Liquibase work?
6. What happens when a migration fails?
7. Why should production migrations be tested?
8. Can every MySQL DDL operation be rolled back using ROLLBACK?