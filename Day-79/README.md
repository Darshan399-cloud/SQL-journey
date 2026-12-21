# Day 79 - SQL Database Clustering and High Availability Architecture

## Overview

Today I learned how database clustering works and how organizations keep database services available during server failures.

## Topics Covered

- Database Clustering
- High Availability (HA)
- Failover
- Failback
- Load Balancing
- Active-Passive Architecture
- Active-Active Architecture
- Database Cluster Nodes
- MySQL InnoDB Cluster
- MySQL Group Replication
- MySQL Router
- Health Checks
- Automatic Failover
- Single Point of Failure

## Important Concepts

### Database Clustering
Database clustering connects multiple database servers so they can work together as a system.

### High Availability
High Availability means designing systems to minimize downtime and keep services accessible.

### Failover
Failover means switching database operations to another available server when the primary server fails.

### Failback
Failback means returning operations to the original or preferred server after recovery.

### Load Balancing
Load balancing distributes incoming requests across multiple servers.

## MySQL Technologies

- MySQL InnoDB Cluster
- MySQL Group Replication
- MySQL Router
- MySQL Shell

## Practical Database

Database: ha_practice_db

Tables:
- servers
- server_health
- application_requests

## Learning Outcome

I learned the purpose of database clustering, high availability, failover, failback, and load balancing.