
---

## 4. schema-versioning.md

```markdown
# Database Schema Versioning

## 1. What is Schema Versioning?

Schema versioning is the process of maintaining a history of database structure changes.

Each database change is stored as a separate migration script.

Example:

- V1: Create customers table.
- V2: Add phone column.
- V3: Create orders table.
- V4: Add customer index.

This helps developers understand which database changes have been applied.

## 2. Why Do We Need Schema Versioning?

- Maintains migration history.
- Helps multiple developers work together.
- Keeps database environments consistent.
- Tracks database changes.
- Makes deployments organized.

## 3. Migration File Naming

A common Flyway naming format is:

```text
V1__create_customers_table.sql
V2__add_phone_column.sql
V3__create_orders_table.sql
V4__add_customer_index.sql