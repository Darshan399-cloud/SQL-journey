# Database High Availability Architecture
# Database High Availability Architecture

## 1. What is High Availability?

High Availability (HA) is a system design approach that aims to keep applications and databases running with minimal downtime.

Example:

An e-commerce website should continue working even if one database server becomes unavailable.

## 2. Availability Percentage

Availability is commonly measured as a percentage of time a system is operational.

Formula:

Availability = (Uptime / Total Time) ž 100

Examples:

- 99% availability
- 99.9% availability
- 99.99% availability

Higher availability generally means less permitted downtime.

## 3. What is Replication?

Replication copies data from one database server to another.

Example:

Primary Database 