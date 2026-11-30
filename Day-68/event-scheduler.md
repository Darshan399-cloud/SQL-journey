# MySQL Event Scheduler

## 1. What is Event Scheduler?

Event Scheduler is a MySQL feature that automatically executes scheduled events.

It works similarly to a task scheduler in an operating system.

## 2. Check Event Scheduler Status

SHOW VARIABLES LIKE 'event_scheduler';

Possible values:

ON
OFF
DISABLED

## 3. Enable Event Scheduler

SET GLOBAL event_scheduler = ON;

Note:
You need the required administrative privileges.

This setting may reset after a MySQL server restart.

## 4. Create a Daily Event

CREATE EVENT daily_stock_update
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    UPDATE products
    SET stock = stock + 1
    WHERE product_id = 1;

## 5. View All Events

SHOW EVENTS FROM ecommerce_db;

## 6. View Event Definition

SHOW CREATE EVENT daily_stock_update;

## 7. Event Status

ALTER EVENT daily_stock_update DISABLE;

ALTER EVENT daily_stock_update ENABLE;

## 8. Delete an Event

DROP EVENT IF EXISTS daily_stock_update;

## 9. Event Scheduler vs Stored Procedure

| Event Scheduler | Stored Procedure |
|---|---|
| Executes automatically | Executes when called |
| Supports scheduling | Does not schedule itself |
| Runs at a scheduled time | Runs using CALL |
| Useful for automation | Useful for reusable SQL logic |