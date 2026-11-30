# Day 68 - SQL Events Commands

USE ecommerce_db;

## 1. Check Event Scheduler

SHOW VARIABLES LIKE 'event_scheduler';

## 2. Enable Event Scheduler

SET GLOBAL event_scheduler = ON;

## 3. Create One-Time Event

CREATE EVENT one_time_stock_update
ON SCHEDULE AT CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    UPDATE products
    SET stock = stock + 5
    WHERE product_id = 1;

## 4. Create Recurring Event

CREATE EVENT recurring_stock_update
ON SCHEDULE EVERY 1 DAY
STARTS CURRENT_TIMESTAMP + INTERVAL 1 DAY
DO
    UPDATE products
    SET stock = stock + 1
    WHERE product_id = 1;

## 5. Create Event with Start and End Time

CREATE EVENT limited_stock_update
ON SCHEDULE
EVERY 1 DAY
STARTS CURRENT_TIMESTAMP + INTERVAL 1 DAY
ENDS CURRENT_TIMESTAMP + INTERVAL 7 DAY
DO
    UPDATE products
    SET stock = stock + 1
    WHERE product_id = 1;

## 6. View All Events

SHOW EVENTS FROM ecommerce_db;

## 7. View Event Definition

SHOW CREATE EVENT recurring_stock_update;

## 8. Disable Event

ALTER EVENT recurring_stock_update DISABLE;

## 9. Enable Event

ALTER EVENT recurring_stock_update ENABLE;

## 10. Delete Events

DROP EVENT IF EXISTS one_time_stock_update;

DROP EVENT IF EXISTS recurring_stock_update;

DROP EVENT IF EXISTS limited_stock_update;