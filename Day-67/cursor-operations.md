# Cursor Operations in MySQL

## 1. DECLARE Cursor

DECLARE is used to define a cursor and specify its SELECT query.

Example:

DECLARE customer_cursor CURSOR FOR
SELECT customer_name FROM customers;

## 2. OPEN Cursor

OPEN is used to start the cursor and make the query result available.

Example:

OPEN customer_cursor;

## 3. FETCH Cursor

FETCH retrieves the next row from the cursor and stores its values in variables.

Example:

FETCH customer_cursor INTO customer_name_var;

## 4. CLOSE Cursor

CLOSE releases the cursor after processing is complete.

Example:

CLOSE customer_cursor;

## 5. NOT FOUND Handler

A NOT FOUND handler is used to detect when no more rows are available.

Example:

DECLARE CONTINUE HANDLER FOR NOT FOUND
SET finished = 1;

## 6. Cursor Processing Flow

1. Declare variables.
2. Declare the cursor.
3. Declare the NOT FOUND handler.
4. Open the cursor.
5. Fetch one row.
6. Process the row.
7. Repeat until all rows are fetched.
8. Close the cursor.

## 7. Important Rules

1. Declare variables before declaring cursors.
2. Declare cursors before declaring handlers.
3. Open a cursor before fetching records.
4. Fetch records inside a loop.
5. Close the cursor after processing.
6. MySQL cursors are read-only and non-scrollable.