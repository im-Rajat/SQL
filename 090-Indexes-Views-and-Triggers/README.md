# Indexes, Views and Triggers

Indexes to make searches faster, views as virtual tables, and triggers that run SQL code automatically when something happens on a table.

## Indexes (CREATE INDEX)

- The `CREATE INDEX` statement is used to create indexes in tables.
- Indexes are used to retrieve data from the database more quickly than otherwise. The users cannot see the indexes, they are just used to speed up searches/queries.
- Updating a table with indexes takes more time than updating a table without (because the indexes also need an update). So, only create indexes on columns that will be frequently searched against.

### CREATE INDEX Syntax

- Creates an index on a table. Duplicate values are allowed:

```sql
CREATE INDEX index_name
ON table_name (column1, column2, ...);
```

- Creates a unique index on a table. Duplicate values are NOT allowed:

```sql
CREATE UNIQUE INDEX index_name
ON table_name (column1, column2, ...);
```

The SQL statement below creates an index named "idx\_lastname" on the "LastName" column in the "Persons" table:

```sql
CREATE INDEX idx_lastname
ON Persons (LastName);
```

If you want to create an index on a combination of columns, you can list the column names within the parentheses, separated by commas:

```sql
CREATE INDEX idx_pname
ON Persons (LastName, FirstName);
```

### DROP INDEX

```sql
ALTER TABLE table_name
DROP INDEX index_name;
```

## Views

- In SQL, a view is a virtual table based on the result-set of an SQL statement.
- A view contains rows and columns, just like a real table. The fields in a view are fields from one or more real tables in the database.
- You can add SQL statements and functions to a view and present the data as if the data were coming from one single table.
- A view is created with the `CREATE VIEW` statement.

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

```sql
CREATE VIEW `Brazil Customers` AS
SELECT CustomerName, ContactName
FROM Customers
WHERE Country = 'Brazil';
```

```sql
SELECT * FROM `Brazil Customers`;
```

### Updating a View

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

```sql
CREATE OR REPLACE VIEW `Brazil Customers` AS
SELECT CustomerName, ContactName, City
FROM Customers
WHERE Country = 'Brazil';
```

### Dropping a View

```sql
DROP VIEW view_name;
```

```sql
DROP VIEW `Brazil Customers`;
```

## Triggers

A **Trigger** is a block of SQL code that automatically executes ("triggers") when a specific event (like INSERT, UPDATE, or DELETE) occurs on a specific table.

### The Concept of Delimiters

> **Note:** `DELIMITER` is used to change the standard end-of-line symbol (`;`) to something else (like `$$`).
>
> **Why?** Because a Trigger contains multiple lines of code that end with `;`. If we didn't change the delimiter, MySQL would think the first `;` inside the trigger was the end of the whole command. We change it to `$$` so MySQL reads the whole block as one command, then we switch it back to `;`.

### Setup

First, we need a place to log the results of our triggers.

```sql
CREATE TABLE trigger_test (
     message VARCHAR(100)
);
```

### Example 1: Basic Trigger

*Action:* Every time an employee is added, add the message "added new employee" to our test table.

```sql
DELIMITER $$
CREATE
    TRIGGER my_trigger BEFORE INSERT
    ON employee
    FOR EACH ROW BEGIN
        INSERT INTO trigger_test VALUES('added new employee');
    END$$
DELIMITER ;

-- Test the trigger
INSERT INTO employee
VALUES(109, 'Oscar', 'Martinez', '1968-02-19', 'M', 69000, 106, 3);

-- Check result
SELECT * FROM trigger_test;
```

### Example 2: Using the 'NEW' Keyword

*Action:* Log the **first name** of the person being inserted. `NEW.column_name` allows you to access the specific data being added.

```sql
-- (Necessary step: Remove the old trigger to create a new one with the same name)
DROP TRIGGER IF EXISTS my_trigger;

DELIMITER $$
CREATE
    TRIGGER my_trigger BEFORE INSERT
    ON employee
    FOR EACH ROW BEGIN
        INSERT INTO trigger_test VALUES(NEW.first_name);
    END$$
DELIMITER ;

-- Test the trigger
INSERT INTO employee
VALUES(110, 'Kevin', 'Malone', '1978-02-19', 'M', 69000, 106, 3);

-- Check result
SELECT * FROM trigger_test;
```

### Example 3: Conditional Triggers (IF/ELSE)

*Action:* Log a different message depending on the gender of the new employee.

```sql
-- Remove the previous trigger
DROP TRIGGER IF EXISTS my_trigger;

DELIMITER $$
CREATE
    TRIGGER my_trigger BEFORE INSERT
    ON employee
    FOR EACH ROW BEGIN
         IF NEW.sex = 'M' THEN
               INSERT INTO trigger_test VALUES('added male employee');
         ELSEIF NEW.sex = 'F' THEN
               INSERT INTO trigger_test VALUES('added female employee');
         ELSE
               INSERT INTO trigger_test VALUES('added other employee');
         END IF;
    END$$
DELIMITER ;

-- Test the trigger
INSERT INTO employee
VALUES(111, 'Pam', 'Beesly', '1988-02-19', 'F', 69000, 106, 3);

-- Check result
SELECT * FROM trigger_test; -- Should show 'added female employee'
```

### Cleanup

```sql
-- Delete the trigger when finished
DROP TRIGGER my_trigger;
```

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
