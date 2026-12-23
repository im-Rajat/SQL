# Insert, Update and Delete

Add rows with `INSERT`, change them with `UPDATE` and remove them with `DELETE`.

## INSERT INTO Statement

  - The `INSERT INTO` statement is used to insert new records in a table.
  - It is possible to write the `INSERT INTO` statement in two ways:
      - Specify both the column names and the values to be inserted:
        ```sql
        INSERT INTO table_name (column1, column2, column3, ...)
        VALUES (value1, value2, value3, ...);
        ```
      - Only the values, without the column names (when adding values for all the columns). Make sure the order of the values is in the same order as the columns in the table.
        ```sql
        INSERT INTO table_name
        VALUES (value1, value2, value3, ...);
        ```

```sql
INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

```sql
INSERT INTO Customers
VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');
```

```sql
INSERT INTO Customers (CustomerName, City, Country)
VALUES ('Cardinal', 'Stavanger', 'Norway');
```

### Example (student table)

First, we ensure the table exists with a Primary Key defined.

```sql
CREATE TABLE student (
    student_id INT,
    name VARCHAR(20),
    major VARCHAR(20),
    PRIMARY KEY(student_id)
);
```

#### Option A: Inserting All Values

If you have data for every column, you can simply list the values in the order the columns were defined.

```sql
INSERT INTO student VALUES(1, 'Jack', 'Biology');
INSERT INTO student VALUES(2, 'Kate', 'Sociology');
```

#### Option B: Inserting Partial Values

If you only have data for specific columns (e.g., you don't know the student's major yet), you must specify which columns you are filling. The unspecified columns will be set to `NULL`.

```sql
-- Inserting only ID and Name; Major will be NULL
INSERT INTO student(student_id, name) VALUES(3, 'Claire');
INSERT INTO student(student_id, name) VALUES(4, 'Jack');
```

#### Verifying Data

Use the `SELECT` statement to see the rows you just added.

```sql
SELECT * FROM student;
```

## INSERT INTO SELECT Statement

  - The `INSERT INTO SELECT` statement copies data from one table and inserts it into another table.
  - The `INSERT INTO SELECT` statement requires that the data types in source and target tables matches.
  - Note: The existing records in the target table are unaffected.

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers;
```

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers
WHERE Country='Germany';
```

## NULL Values

  - **What is a NULL Value?**: A field with a `NULL` value is a field with no value.

### The IS NULL Operator

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NULL;
```

### The IS NOT NULL Operator

```sql
SELECT CustomerName, ContactName, Address
FROM Customers
WHERE Address IS NOT NULL;
```

## UPDATE Statement

  - The `UPDATE` statement is used to modify existing records. You usually use a `WHERE` clause to specify which rows should be updated.

```sql
UPDATE Customers
SET ContactName = 'Alfred Schmidt', City = 'Frankfurt'
WHERE CustomerID = 1;
```

```sql
UPDATE Customers
SET PostalCode = 00000
WHERE Country = 'Mexico';
```

### Update Warning!

  - Be careful when updating records. If you omit the `WHERE` clause, **ALL** records will be updated!

```sql
UPDATE Customers
SET PostalCode = 00000;
```

### Example (student table)

Setup: first, let's recreate the `student` table and populate it with data so we have something to modify.

```sql
CREATE TABLE student (
    student_id INT AUTO_INCREMENT,
    name VARCHAR(20) NOT NULL,
    major VARCHAR(20) DEFAULT 'undefined',
    PRIMARY KEY(student_id)
);

SELECT * FROM student;

INSERT INTO student(name) VALUES('Jack');
INSERT INTO student(name, major) VALUES('Kate', 'Sociology');
INSERT INTO student(major, name) VALUES('English', 'Claire');
INSERT INTO student(name, major) VALUES('Jack', 'Biology');
INSERT INTO student(name, major) VALUES('Mike', 'Computer Science');
```

```sql
-- Change 'Biology' majors to 'Bio'
UPDATE student
SET major = 'Bio'
WHERE major = 'Biology';

-- Change the major to 'Bio' for anyone named 'Jack'
UPDATE student
SET major = 'Bio'
WHERE name = 'Jack';

-- Change major to 'Biochemistry' if the current major is 'Bio' OR 'Chemistry'
UPDATE student
SET major = 'Biochemistry'
WHERE major = 'Bio' OR major = 'Chemistry';

-- Change multiple columns at once (Name and Major) for a specific ID
UPDATE student
SET name = 'Tom', major = 'undefined'
WHERE student_id = 1;
```

## DELETE Statement

  - The `DELETE` statement removes rows from a table. Like `UPDATE`, it is crucial to use a `WHERE` clause unless you intend to wipe the entire table.

```sql
DELETE FROM Customers
WHERE CustomerName='Alfreds Futterkiste';
```

### Delete All Records

  - It is possible to delete all rows in a table without deleting the table. This means that the table structure, attributes, and indexes will be intact:

```sql
DELETE FROM Customers;
```

### Example (student table)

Using the `student` table from the UPDATE example above.

```sql
-- Delete a specific student (ID 3)
DELETE FROM student
WHERE student_id = 3;

-- DANGER: Delete everything from the table (keeps the table structure, removes all data)
DELETE FROM student;
```

Cleanup:

```sql
-- Removes the table structure entirely
DROP TABLE student;
```

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
