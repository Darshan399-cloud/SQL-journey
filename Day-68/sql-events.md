# SQL Events

## 1. What is an SQL Event?

An SQL Event is a database object that executes SQL statements automatically at a scheduled time.

It works like a scheduler.

Example:
- Automatically delete expired records.
- Update product information.
- Generate daily reports.
- Perform regular database maintenance.

## 2. Event Syntax

CREATE EVENT event_name
ON SCHEDULE schedule_definition
DO
    SQL_statement;

## 3. One-Time Event

A one-time event executes only once at the scheduled time.

Example:

CREATE EVENT one_time_event
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    UPDATE products
    SET stock = stock + 5
    WHERE product_id = 1;

This event increases product stock after one day.

## 4. Recurring Event

A recurring event executes repeatedly.

Example:

CREATE EVENT daily_event
ON SCHEDULE EVERY 1 DAY
DO
    UPDATE products
    SET stock = stock + 1
    WHERE product_id = 1;

This event increases product stock every day.

## 5. Disable an Event

ALTER EVENT daily_event DISABLE;

## 6. Enable an Event

ALTER EVENT daily_event ENABLE;

## 7. Delete an Event

DROP EVENT IF EXISTS daily_event;

## 8. Advantages of SQL Events

1. Automates database tasks.
2. Reduces manual work.
3. Supports scheduled operations.
4. Supports recurring tasks.
5. Useful for database maintenance.
6. Helps generate scheduled reports.

## 9. Important Points

1. MySQL Event Scheduler must be enabled.
2. Events execute according to their schedule.
3. Events run with the privileges of their DEFINER account.
4. Events can be one-time or recurring.
5. Always test scheduled operations carefully.