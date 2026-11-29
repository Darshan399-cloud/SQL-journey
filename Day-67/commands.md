# Day 67 - SQL Cursor Commands

USE ecommerce_db;

## 1. Create a Cursor Procedure

DELIMITER //

CREATE PROCEDURE display_customer_names()
BEGIN
    DECLARE finished INT DEFAULT 0;
    DECLARE customer_name_var VARCHAR(100);

    DECLARE customer_cursor CURSOR FOR
        SELECT customer_name FROM customers;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET finished = 1;

    OPEN customer_cursor;

    read_loop: LOOP

        FETCH customer_cursor INTO customer_name_var;

        IF finished = 1 THEN
            LEAVE read_loop;
        END IF;

        SELECT customer_name_var AS customer_name;

    END LOOP;

    CLOSE customer_cursor;
END //

DELIMITER ;

## 2. Execute Procedure

CALL display_customer_names();

## 3. Cursor with Customer ID

DELIMITER //

CREATE PROCEDURE display_customer_ids()
BEGIN
    DECLARE finished INT DEFAULT 0;
    DECLARE customer_id_var INT;

    DECLARE customer_cursor CURSOR FOR
        SELECT customer_id FROM customers;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET finished = 1;

    OPEN customer_cursor;

    read_loop: LOOP

        FETCH customer_cursor INTO customer_id_var;

        IF finished = 1 THEN
            LEAVE read_loop;
        END IF;

        SELECT customer_id_var AS customer_id;

    END LOOP;

    CLOSE customer_cursor;
END //

DELIMITER ;

CALL display_customer_ids();

## 4. Cursor with Multiple Columns

DELIMITER //

CREATE PROCEDURE display_customer_details()
BEGIN
    DECLARE finished INT DEFAULT 0;
    DECLARE customer_id_var INT;
    DECLARE customer_name_var VARCHAR(100);

    DECLARE customer_cursor CURSOR FOR
        SELECT customer_id, customer_name
        FROM customers;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET finished = 1;

    OPEN customer_cursor;

    read_loop: LOOP

        FETCH customer_cursor
        INTO customer_id_var, customer_name_var;

        IF finished = 1 THEN
            LEAVE read_loop;
        END IF;

        SELECT
            customer_id_var AS customer_id,
            customer_name_var AS customer_name;

    END LOOP;

    CLOSE customer_cursor;
END //

DELIMITER ;

CALL display_customer_details();

## 5. Show Stored Procedures

SHOW PROCEDURE STATUS
WHERE Db = 'ecommerce_db';

## 6. Delete Procedures

DROP PROCEDURE IF EXISTS display_customer_names;

DROP PROCEDURE IF EXISTS display_customer_ids;

DROP PROCEDURE IF EXISTS display_customer_details;