# Day 79 - SQL Practical Commands

These practical exercises simulate a simple server-monitoring system using one MySQL database.

They do not create a real database cluster.

## Step 1: Create Database

CREATE DATABASE ha_practice_db;

USE ha_practice_db;

## Step 2: Create Servers Table

CREATE TABLE servers (
    server_id INT PRIMARY KEY AUTO_INCREMENT,
    server_name VARCHAR(100) NOT NULL,
    server_role VARCHAR(50),
    server_location VARCHAR(100)
);

## Step 3: Insert Server Records

INSERT INTO servers (server_name, server_role, server_location)
VALUES
('MySQL-Node-1', 'Primary', 'Mumbai'),
('MySQL-Node-2', 'Replica', 'Pune'),
('MySQL-Node-3', 'Replica', 'Delhi');

## Step 4: View Servers

SELECT * FROM servers;

## Step 5: Create Server Health Table

CREATE TABLE server_health (
    health_id INT PRIMARY KEY AUTO_INCREMENT,
    server_id INT NOT NULL,
    server_status VARCHAR(30),
    cpu_usage DECIMAL(5,2),
    memory_usage DECIMAL(5,2),
    checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (server_id) REFERENCES servers(server_id)
);

## Step 6: Insert Health Records

INSERT INTO server_health
(server_id, server_status, cpu_usage, memory_usage)
VALUES
(1, 'Online', 65.50, 70.20),
(2, 'Online', 35.20, 45.80),
(3, 'Offline', 0.00, 0.00);

## Step 7: View Server Health

SELECT * FROM server_health;

## Step 8: Find Online Servers

SELECT *
FROM server_health
WHERE server_status = 'Online';

## Step 9: Find Servers With High CPU Usage

SELECT *
FROM server_health
WHERE cpu_usage > 60;

## Step 10: Join Server and Health Information

SELECT
    s.server_name,
    s.server_role,
    h.server_status,
    h.cpu_usage,
    h.memory_usage
FROM servers s
JOIN server_health h
ON s.server_id = h.server_id;

## Step 11: Simulate a Failover Role Change

UPDATE servers
SET server_role = 'Primary'
WHERE server_id = 2;

UPDATE servers
SET server_role = 'Standby'
WHERE server_id = 1;

SELECT * FROM servers;

IMPORTANT:
This only changes sample records. It does not perform a real database failover.

## Step 12: Create Application Requests Table

CREATE TABLE application_requests (
    request_id INT PRIMARY KEY AUTO_INCREMENT,
    server_id INT,
    request_type VARCHAR(50),
    request_status VARCHAR(30),
    FOREIGN KEY (server_id) REFERENCES servers(server_id)
);

## Step 13: Insert Application Requests

INSERT INTO application_requests
(server_id, request_type, request_status)
VALUES
(1, 'SELECT', 'Success'),
(2, 'SELECT', 'Success'),
(2, 'INSERT', 'Success'),
(3, 'SELECT', 'Failed');

## Step 14: Count Requests Per Server

SELECT
    s.server_name,
    COUNT(a.request_id) AS total_requests
FROM servers s
LEFT JOIN application_requests a
ON s.server_id = a.server_id
GROUP BY s.server_id, s.server_name;

## Step 15: Check Database Information

SELECT VERSION();

SELECT DATABASE();

SHOW TABLES;