# Constraints and Keys

Rules on table columns: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY (with ON DELETE), CHECK, DEFAULT and AUTO_INCREMENT.

## Constraints

  - Constraints are rules enforced on data columns in a table. They are used to limit the type of data that can go into a table, ensuring the accuracy and reliability of the data.
  - If there is any violation between the constraint and the data action, the action is aborted.
  - Constraints can be column level or table level. Column level constraints apply to a column, and table level constraints apply to the whole table.

### Create Constraints

  - Constraints can be specified when the table is created with the `CREATE TABLE` statement, or after the table is created with the `ALTER TABLE` statement.

### Common Constraints

  - `NOT NULL` - Ensures that a column cannot have a `NULL` value
  - `UNIQUE` - Ensures that all values in a column are different
  - `PRIMARY KEY` - A combination of a `NOT NULL` and `UNIQUE`. Uniquely identifies each row in a table
  - `FOREIGN KEY` - Prevents actions that would destroy links between tables
  - `CHECK` - Ensures that the values in a column satisfies a specific condition
  - `DEFAULT` - Sets a default value for a column when no value is specified
  - `AUTO_INCREMENT` - Automatically generates a unique number for a new record (commonly used for Primary Keys)
  - `CREATE INDEX` - Used to create an index, so data can be retrieved from the database very quickly

## NOT NULL Constraint

  - By default, a column can hold `NULL` values.
  - The `NOT NULL` constraint enforces a column to NOT accept `NULL` values.
  - This enforces a field to always contain a value, which means that you cannot insert a new record, or update a record without adding a value to this field.

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255) NOT NULL,
    Age int
);
```

```sql
ALTER TABLE Persons
MODIFY Age int NOT NULL;
```

## UNIQUE Constraint

  - The `UNIQUE` constraint ensures that all values in a column are different.
  - Both the `UNIQUE` and `PRIMARY KEY` constraints provide a guarantee for uniqueness for a column or set of columns.
  - A `PRIMARY KEY` constraint automatically has a `UNIQUE` constraint.
  - However, you can have many `UNIQUE` constraints per table, but only one `PRIMARY KEY` constraint per table.

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    UNIQUE (ID)
);
```

> **Tip:** If you wanted to ensure every major was unique, you would use this line while creating the table:
> `major VARCHAR(20) UNIQUE`

To name a `UNIQUE` constraint, and to define a `UNIQUE` constraint on multiple columns, use the following SQL syntax:

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    CONSTRAINT UC_Person UNIQUE (ID,LastName)
);
```

```sql
ALTER TABLE Persons
ADD UNIQUE (ID);
```

```sql
ALTER TABLE Persons
ADD CONSTRAINT UC_Person UNIQUE (ID,LastName);
```

```sql
ALTER TABLE Persons
DROP INDEX UC_Person;
```

## PRIMARY KEY Constraint

  - The `PRIMARY KEY` constraint uniquely identifies each record in a table.
  - Primary keys must contain `UNIQUE` values, and cannot contain `NULL` values.
  - A table can have only ONE primary key; and in the table, this primary key can consist of single or multiple columns (fields).

### PRIMARY KEY on CREATE TABLE

  - The following SQL creates a `PRIMARY KEY` on the "ID" column when the "Persons" table is created:

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    PRIMARY KEY (ID)
);
```

To allow naming of a `PRIMARY KEY` constraint, and for defining a `PRIMARY KEY` constraint on multiple columns, use the following SQL syntax:

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    CONSTRAINT PK_Person PRIMARY KEY (ID,LastName)
);
```

**Note:** In the example above there is only ONE `PRIMARY KEY` (PK\_Person). However, the VALUE of the primary key is made up of TWO COLUMNS (ID + LastName).

### PRIMARY KEY on ALTER TABLE

```sql
ALTER TABLE Persons
ADD PRIMARY KEY (ID);
```

```sql
ALTER TABLE Persons
ADD CONSTRAINT PK_Person PRIMARY KEY (ID,LastName);
```

```sql
ALTER TABLE Persons
DROP PRIMARY KEY;
```

## FOREIGN KEY Constraint

  - The `FOREIGN KEY` constraint is used to prevent actions that would destroy links between tables.
  - A `FOREIGN KEY` is a field (or collection of fields) in one table, that refers to the `PRIMARY KEY` in another table.
  - The table with the foreign key is called the child table, and the table with the primary key is called the referenced or parent table.

```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    OrderNumber int NOT NULL,
    PersonID int,
    PRIMARY KEY (OrderID),
    FOREIGN KEY (PersonID) REFERENCES Persons(PersonID)
);
```

```sql
CREATE TABLE Orders (
    OrderID int NOT NULL,
    OrderNumber int NOT NULL,
    PersonID int,
    PRIMARY KEY (OrderID),
    CONSTRAINT FK_PersonOrder FOREIGN KEY (PersonID)
    REFERENCES Persons(PersonID)
);
```

```sql
ALTER TABLE Orders
ADD FOREIGN KEY (PersonID) REFERENCES Persons(PersonID);
```

### ON DELETE

When a row is deleted from a parent table (like `employee`), we need to decide what happens to the rows in other tables that reference it (foreign keys).

The examples use the tables from the [Company Database](../055-Company-Database/README.md).

#### ON DELETE SET NULL

If a foreign key row is deleted, the corresponding value in this table gets set to `NULL`. The row itself remains.

  - **Use Case:** When the data is still useful even without the link (e.g., a branch still exists even if the manager is fired).

```sql
-- Definition: If the manager (employee) is deleted, set mgr_id to NULL
CREATE TABLE branch (
  branch_id INT PRIMARY KEY,
  branch_name VARCHAR(40),
  mgr_id INT,
  mgr_start_date DATE,
  FOREIGN KEY(mgr_id) REFERENCES employee(emp_id) ON DELETE SET NULL
);

-- Example:
DELETE FROM employee
WHERE emp_id = 102;

-- Result: The branch row still exists, but mgr_id is now NULL.
SELECT * FROM branch;
SELECT * FROM employee;
```

#### ON DELETE CASCADE

If a foreign key row is deleted, the corresponding row in *this* table is also deleted.

  - **Use Case:** When the data is useless without the link (e.g., a "branch supplier" cannot exist if the branch itself no longer exists).

```sql
-- Definition: If the branch is deleted, delete this supplier row too
CREATE TABLE branch_supplier (
  branch_id INT,
  supplier_name VARCHAR(40),
  supply_type VARCHAR(40),
  PRIMARY KEY(branch_id, supplier_name),
  FOREIGN KEY(branch_id) REFERENCES branch(branch_id) ON DELETE CASCADE
);

-- Example:
DELETE FROM branch
WHERE branch_id = 2;

-- Result: The supplier rows for Branch 2 are automatically deleted.
SELECT * FROM branch_supplier;
```

## CHECK Constraint

  - The `CHECK` constraint is used to limit the value range that can be placed in a column.
  - If you define a `CHECK` constraint on a column it will allow only certain values for this column.
  - If you define a `CHECK` constraint on a table it can limit the values in certain columns based on values in other columns in the row.

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255),
    CHECK (Age>=18)
);
```

```sql
ALTER TABLE Persons
ADD CHECK (Age>=18);
```

```sql
ALTER TABLE Persons
ADD CONSTRAINT CHK_PersonAge CHECK (Age>=18 AND City='Sandnes');
```

## DEFAULT Constraint

  - The `DEFAULT` constraint is used to set a default value for a column.
  - The default value will be added to all new records, if no other value is specified.

```sql
CREATE TABLE Persons (
    ID int NOT NULL,
    LastName varchar(255) NOT NULL,
    FirstName varchar(255),
    Age int,
    City varchar(255) DEFAULT 'Sandnes'
);
```

```sql
CREATE TABLE Orders (
    ID int NOT NULL,
    OrderNumber int NOT NULL,
    OrderDate date DEFAULT (CURRENT_DATE()) -- a function as default needs brackets (MySQL 8.0.13+)
);
```

```sql
ALTER TABLE Persons
ALTER City SET DEFAULT 'Sandnes';
```

```sql
ALTER TABLE Persons
ALTER City DROP DEFAULT;
```

## Example: student table with constraints

### Table Setup with Constraints

Here we create a table that utilizes several constraints at once to automate data entry and prevent errors.

```sql
CREATE TABLE student (
    student_id INT AUTO_INCREMENT,
    name VARCHAR(20) NOT NULL,
    major VARCHAR(20) DEFAULT 'undefined',
    PRIMARY KEY(student_id)
);
```

### Testing Constraints (Data Insertion)

Notice how we don't need to specify the `student_id` because of `AUTO_INCREMENT`, and if we skip the `major`, it defaults to 'undefined'.

```sql
-- View table before insertion
SELECT * FROM student;

-- 1. Insert name only (ID auto-increments to 1, Major defaults to 'undefined')
INSERT INTO student(name) VALUES('Jack');

-- 2. Insert name and major (ID auto-increments to 2)
INSERT INTO student(name, major) VALUES('Kate', 'Sociology');

-- 3. Columns in different order (ID auto-increments to 3)
INSERT INTO student(major, name) VALUES('English', 'Claire');

-- 4. Duplicate name allowed (ID auto-increments to 4)
INSERT INTO student(name, major) VALUES('Jack', 'Biology');

-- 5. Another standard insert (ID auto-increments to 5)
INSERT INTO student(name, major) VALUES('Mike', 'Computer Science');
```

### Cleanup/Delete Table

```sql
DROP TABLE student;
```

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
