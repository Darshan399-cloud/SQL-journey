# SQL Cursors

## 1. What is a Cursor?

A Cursor is a database object used to retrieve and process query results one row at a time.

Normally, SQL queries process multiple rows together.
A Cursor allows us to work with each row separately.

## 2. Why are Cursors Used?

1. To process records one by one.
2. To perform row-by-row calculations.
3. To apply different operations to different records.
4. To process query results inside stored procedures.
5. To handle special business logic.

## 3. Cursor Operations

A Cursor mainly uses four steps:

1. DECLARE - Define the cursor.
2. OPEN - Open the cursor.
3. FETCH - Retrieve one row.
4. CLOSE - Close the cursor.

## 4. Basic Cursor Syntax

DECLARE cursor_name CURSOR FOR
SELECT column_name
FROM table_name;

OPEN cursor_name;

FETCH cursor_name INTO variable_name;

CLOSE cursor_name;

Note:
MySQL cursors are used inside stored programs, such as stored procedures.

## 5. Example

DELIMITER //

CREATE PROCEDURE show_customers()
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

Call:

CALL show_customers();

## 6. Advantages of Cursors

1. Processes records one by one.
2. Supports row-level operations.
3. Useful for complex business logic.
4. Can be used inside stored procedures.
5. Helps handle individual records.

## 7. Disadvantages of Cursors

1. Usually slower than normal SQL queries.
2. Requires more code.
3. Uses additional database resources.
4. Can make procedures complex.
5. Not suitable for every large dataset.

## 8. Important Point

Use normal SQL queries whenever possible.
Use cursors only when row-by-row processing is required.