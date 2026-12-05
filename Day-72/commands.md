# Day 72 - SQL Replication Commands

## 1. Check MySQL Version

SELECT VERSION();

## 2. Check Binary Log Status

SHOW VARIABLES LIKE 'log_bin';

## 3. Check Server ID

SHOW VARIABLES LIKE 'server_id';

## 4. Display Binary Log Files

SHOW BINARY LOGS;

Note:
Binary logging must be enabled.

## 5. Display Current Binary Log Position

SHOW MASTER STATUS;

Note:
On newer MySQL 8.0 releases, SHOW BINARY LOG STATUS is the preferred command.

## 6. Display Replica Status

SHOW REPLICA STATUS;

Note:
Execute this on a configured replica server.

## 7. Check Replica Hosts

SHOW REPLICAS;

Note:
Execute this on the primary server. Results depend on replication configuration.

## 8. Check Replication-Related Variables

SHOW VARIABLES LIKE 'relay_log%';

## 9. Check Binary Log Format

SHOW VARIABLES LIKE 'binlog_format';

## 10. Check Server Read-Only Setting

SHOW VARIABLES LIKE 'read_only';

## 11. Check InnoDB Status

SHOW ENGINE INNODB STATUS;

## 12. Check Database Size

SELECT
    table_schema,
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2)
    AS size_in_mb
FROM information_schema.tables
WHERE table_schema = 'ecommerce_db'
GROUP BY table_schema;