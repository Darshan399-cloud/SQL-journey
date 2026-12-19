# Day 77 - SQL Database Disaster Recovery and Business Continuity
# Day 77 - SQL Database Disaster Recovery and Business Continuity

## Overview
Today I learned how to protect databases against unexpected failures and recover data when a disaster occurs.

## Topics Covered
- Database Backup
- Database Restore
- Disaster Recovery (DR)
- Business Continuity (BC)
- Full Backup
- Incremental Backup
- Differential Backup
- Point-in-Time Recovery (PITR)
- Recovery Point Objective (RPO)
- Recovery Time Objective (RTO)
- Binary Logging
- Backup Best Practices

## Important Concepts

### Disaster Recovery (DR)
Disaster Recovery is the process of restoring a database after unexpected failures such as hardware damage, accidental deletion, or system crashes.

### Business Continuity (BC)
Business Continuity means keeping important business operations running during and after unexpected problems.

### RPO (Recovery Point Objective)
RPO defines how much data loss a business can accept.

Example:
If RPO is 1 hour, the business should be able to recover data with no more than 1 hour of data loss.

### RTO (Recovery Time Objective)
RTO defines how much time a business can accept for restoring its service.

Example:
If RTO is 2 hours, the database should be recovered within 2 hours.

## Backup Types

1. Full Backup - Copies the complete database.
2. Incremental Backup - Saves changes made since the previous backup.
3. Differential Backup - Saves changes made since the last full backup.

## Practical Database
Database: dr_practice_db

Table: employees

## Tools
- MySQL 8.0+
- MySQL Workbench
- mysqldump
- mysql command-line client

## Learning Outcome
I learned how to create database backups, restore databases, understand disaster recovery strategies, and protect important business data.