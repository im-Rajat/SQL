# Databases, Tables and Data Types

How to create and drop databases, create and change tables, and which data types a column can have.

> **Note:** Whenever we are creating a database, the first thing we do is define a schema, create all the different tables, and then we start inserting data.

## CREATE DATABASE Statement

- The `CREATE DATABASE` statement is used to create a new SQL database.

```sql
CREATE DATABASE databasename;
```

## DROP DATABASE Statement

- The `DROP DATABASE` statement is used to drop an existing SQL database.

```sql
DROP DATABASE databasename;
```

## CREATE TABLE Statement

- The `CREATE TABLE` statement is used to create a new table in a database.
- This command establishes the structure of your data by defining columns and their data types.

```sql
CREATE TABLE Persons (
    PersonID int,
    LastName varchar(255),
    FirstName varchar(255),
    Address varchar(255),
    City varchar(255)
);
```

### Example (student table)

```sql
-- Create the Student table
CREATE TABLE student (
    student_id INT PRIMARY KEY,
    name VARCHAR(20),
    major VARCHAR(20)
);
```

### Create Table Using Another Table

- A copy of an existing table can also be created using `CREATE TABLE`.
- The new table gets the same column definitions. All columns or specific columns can be selected.
- If you create a new table using an existing table, the new table will be filled with the existing values from the old table.

```sql
CREATE TABLE TestTable AS
SELECT customername, contactname
FROM customers;
```

## ALTER TABLE Statement

- The `ALTER TABLE` statement is used to add, delete, or modify columns in an existing table.
- The `ALTER TABLE` statement is also used to add and drop various constraints on an existing table.

```sql
ALTER TABLE Customers
ADD Email varchar(255);
```

```sql
ALTER TABLE Customers
DROP COLUMN Email;
```

```sql
ALTER TABLE Persons
ADD DateOfBirth date;
```

### ALTER TABLE - MODIFY COLUMN

- To change the data type of a column in a table, use the following syntax:

```sql
ALTER TABLE Persons
MODIFY COLUMN DateOfBirth year;
```

```sql
ALTER TABLE Persons
DROP COLUMN DateOfBirth;
```

### Example (student table): Managing Table Structure

Once a table is created, you can view its details, modify its columns, or delete it entirely.

```sql
-- View the table structure (columns, types, keys)
DESCRIBE student;

-- Add a new column (GPA)
-- DECIMAL(4, 2) means 4 total digits, 2 after the decimal (e.g., 4.00)
ALTER TABLE student ADD gpa DECIMAL(4, 2);

-- Remove a column
ALTER TABLE student DROP COLUMN gpa;

-- Delete the table entirely
DROP TABLE student;
```

## DROP TABLE Statement

- The `DROP TABLE` statement is used to drop an existing table in a database.

```sql
DROP TABLE table_name;
```

## TRUNCATE TABLE

- The `TRUNCATE TABLE` statement is used to delete the data inside a table, but not the table itself.

```sql
TRUNCATE TABLE table_name;
```

## AUTO INCREMENT Field

- Auto-increment allows a unique number to be generated automatically when a new record is inserted into a table.
- Often this is the primary key field that we would like to be created automatically every time a new record is inserted.
- MySQL uses the `AUTO_INCREMENT` keyword to perform an auto-increment feature.
- By default, the starting value for `AUTO_INCREMENT` is 1, and it will increment by 1 for each new record.

```sql
CREATE TABLE Persons (
    Personid int NOT NULL AUTO_INCREMENT,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    PRIMARY KEY (Personid)
);
```

To let the `AUTO_INCREMENT` sequence start with another value, use the following SQL statement:

```sql
ALTER TABLE Persons AUTO_INCREMENT=100;
```

## Dates

- MySQL comes with the following data types for storing a date or a date/time value in the database:
    - `DATE` - format YYYY-MM-DD
    - `DATETIME` - format: YYYY-MM-DD HH:MI:SS
    - `TIMESTAMP` - format: YYYY-MM-DD HH:MI:SS
    - `YEAR` - format YYYY
- Note: The date data type are set for a column when you create a new table in your database!

```sql
SELECT * FROM Orders WHERE OrderDate='2008-11-11'
```

## Data Types

- The data type of a column defines what value the column can hold: integer, character, money, date and time, binary, and so on.
- Each column in a database table is required to have a name and a data type.
- An SQL developer must decide what type of data that will be stored inside each column when creating a table.
- The data type is a guideline for SQL to understand what type of data is expected inside of each column, and it also identifies how SQL will interact with the stored data.
- In MySQL there are three main data types: string, numeric, and date and time.

### String Data Types

| Data type | Description |
|---|---|
| `CHAR(size)` | A FIXED length string (can contain letters, numbers, and special characters). The size parameter specifies the column length in characters - can be from 0 to 255. Default is 1 |
| `VARCHAR(size)` | A VARIABLE length string (can contain letters, numbers, and special characters). The size parameter specifies the maximum column length in characters - can be from 0 to 65535 |
| `BINARY(size)` | Equal to `CHAR()`, but stores binary byte strings. The size parameter specifies the column length in bytes. Default is 1 |
| `VARBINARY(size)` | Equal to `VARCHAR()`, but stores binary byte strings. The size parameter specifies the maximum column length in bytes. |
| `TINYBLOB` | For BLOBs (Binary Large OBjects). Max length: 255 bytes |
| `TINYTEXT` | Holds a string with a maximum length of 255 characters |
| `TEXT(size)` | Holds a string with a maximum length of 65,535 bytes |
| `BLOB(size)` | For BLOBs (Binary Large OBjects). Holds up to 65,535 bytes of data |
| `MEDIUMTEXT` | Holds a string with a maximum length of 16,777,215 characters |
| `MEDIUMBLOB` | For BLOBs (Binary Large OBjects). Holds up to 16,777,215 bytes of data |
| `LONGTEXT` | Holds a string with a maximum length of 4,294,967,295 characters |
| `LONGBLOB` | For BLOBs (Binary Large OBjects). Holds up to 4,294,967,295 bytes of data |
| `ENUM(val1, ...)` | A string object that can have only one value, chosen from a list of possible values. You can list up to 65535 values. If a value is inserted that is not in the list, MySQL gives an error (strict mode, the default). In non-strict mode a blank value is inserted. |
| `SET(val1, ...)` | A string object that can have 0 or more values, chosen from a list of possible values. You can list up to 64 values in a `SET` list |

### Numeric Data Types

| Data type | Description |
|---|---|
| `BIT(size)` | A bit-value type. The number of bits per value is specified in size. The size parameter can hold a value from 1 to 64. The default value for size is 1. |
| `TINYINT(size)` | A very small integer. Signed range is from -128 to 127. Unsigned range is from 0 to 255. |
| `BOOL` | Zero is considered as false, nonzero values are considered as true. |
| `BOOLEAN` | Equal to `BOOL` |
| `SMALLINT(size)` | A small integer. Signed range is from -32768 to 32767. Unsigned range is from 0 to 65535. |
| `MEDIUMINT(size)`| A medium integer. Signed range is from -8388608 to 8388607. Unsigned range is from 0 to 16777215. |
| `INT(size)` | A normal-size integer. Signed range is from -2147483648 to 2147483647. Unsigned range is from 0 to 4294967295. |
| `INTEGER(size)` | Equal to `INT(size)` |
| `BIGINT(size)` | A large integer. Signed range is from -9223372036854775808 to 9223372036854775807. |
| `FLOAT(size, d)` | A floating point number. The total number of digits is specified in size. The number of digits after the decimal point is specified in the d parameter. |
| `FLOAT(p)` | A floating point number. MySQL uses the p value to determine whether to use `FLOAT` or `DOUBLE`. If p is 0-24, it becomes `FLOAT()`. If p is 25-53, it becomes `DOUBLE()`. |
| `DOUBLE(size, d)`| A normal-size floating point number. |
| `DECIMAL(size, d)`| An exact fixed-point number. Max for size is 65. Max for d is 30. Default size is 10, default d is 0. |
| `DEC(size, d)` | Equal to `DECIMAL(size,d)` |

### Date and Time Data Types

| Data type | Description |
|---|---|
| `DATE` | A date. Format: `YYYY-MM-DD`. Supported range is from '1000-01-01' to '9999-12-31' |
| `DATETIME(fsp)`| A date and time combination. Format: `YYYY-MM-DD hh:mm:ss`. Supported range is from '1000-01-01 00:00:00' to '9999-12-31 23:59:59'. |
| `TIMESTAMP(fsp)`| A timestamp. Stored as seconds since the Unix epoch ('1970-01-01 00:00:00' UTC). Format: `YYYY-MM-DD hh:mm:ss`. Supported range is from '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' UTC. |
| `TIME(fsp)` | A time. Format: `hh:mm:ss`. The supported range is from '-838:59:59' to '838:59:59' |
| `YEAR` | A year in four-digit format. Values allowed: 1901 to 2155, and 0000. MySQL 8.0 does not support year in two-digit format. |

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
