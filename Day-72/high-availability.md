# SQL High Availability

## 1. What is High Availability?

High Availability means keeping database services accessible with minimum downtime.

It helps applications continue working when a server fails.

## 2. Why is High Availability Important?

1. Reduces service downtime.
2. Improves application reliability.
3. Supports business continuity.
4. Helps recover from server failures.
5. Improves database availability.

## 3. What is Failover?

Failover is the process of switching database operations to another server when the primary server becomes unavailable.

Example:

Primary Server Failure
        |
        v
Failure Detection
        |
        v
Promote Replica
        |
        v
Application Connects to New Primary

## 4. What is Automatic Failover?

Automatic Failover means the system detects a failure and performs the switch without requiring manual intervention.

It requires suitable monitoring and orchestration.

## 5. What is Database Redundancy?

Database Redundancy means maintaining additional servers or copies of data to reduce the impact of server failure.

## 6. Replication vs Backup

| Replication | Backup |
|---|---|
| Copies changes to another server | Creates a recoverable copy |
| Can support read scaling | Supports data recovery |
| May copy accidental deletions | Can restore an earlier state |
| May replicate corrupted data | Can preserve historical data |

## 7. High Availability Best Practices

1. Monitor database health.
2. Configure replication carefully.
3. Test failover procedures.
4. Maintain regular backups.
5. Monitor replication lag.
6. Use reliable network connections.
7. Secure database communication.
8. Document recovery procedures.

## 8. Important Concepts

RPO - Recovery Point Objective:
The maximum acceptable amount of data loss measured in time.

RTO - Recovery Time Objective:
The maximum acceptable time to restore a service.