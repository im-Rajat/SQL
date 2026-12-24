# Select Queries

Fundamental SQL commands for retrieving, filtering, and sorting data from a table.

The company database examples use the tables from the [Company Database](../055-Company-Database/README.md).

## SELECT

- The `SELECT` statement is used to select data from a database.
- The data returned is stored in a result table, called the result-set.

```sql
SELECT * FROM table_name;
```

```sql
SELECT CustomerName, City, Country FROM Customers;
```

### Example (student table)

We can choose specific columns and determine the order in which results appear.

```sql
-- Select specific columns
SELECT name
FROM student;
```

### Example (company database)

```sql
-- Find all employees
SELECT *
FROM employee;

-- Find all clients
-- Note: Table name matches the singular 'client' created in the Company Database
SELECT *
FROM client;

-- Find the first and last names of all employees
SELECT first_name, last_name
FROM employee;
```

## SELECT DISTINCT

- The `SELECT DISTINCT` statement is used to return only distinct (different) values.
- Inside a table, a column often contains many duplicate values; and sometimes you only want to list the different (distinct) values.

```sql
SELECT DISTINCT column1, column2
FROM table_name;
```

```sql
SELECT DISTINCT Country FROM Customers;
```

```sql
SELECT COUNT(DISTINCT Country) FROM Customers;
```

### Example (company database)

```sql
-- Find out all the different genders
SELECT DISTINCT sex
FROM employee;
```

## WHERE

- The `WHERE` clause filters records that meet a specified condition.

```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

```sql
SELECT * FROM Customers
WHERE Country = 'Mexico';
```

```sql
SELECT * FROM Customers
WHERE CustomerID = 1;
```

### Operators in the WHERE Clause

These are the standard operators used inside the `WHERE` clause.

- `<` : Less than
- `>` : Greater than
- `<=` : Less than or equal to
- `>=` : Greater than or equal to
- `=` : Equal to
- `<>` : Not equal to. Note: In some versions of SQL this operator may be written as `!=`
- `AND` : Both conditions must be true
- `OR` : At least one condition must be true
- `BETWEEN` : Between a certain range
- `LIKE` : Search for a pattern
- `IN` : To specify multiple possible values for a column

### Example (student table)

```sql
-- Filter using Comparison Operators (> Greater Than)
SELECT *
FROM student
WHERE student_id > 3;
```

### Example (company database)

```sql
-- Find all male employees
SELECT *
FROM employee
WHERE sex = 'M';

-- Find all employees at branch 2
SELECT *
FROM employee
WHERE branch_id = 2;

-- Find all employee's ids and names who were born after 1969
SELECT emp_id, first_name, last_name
FROM employee
WHERE birth_day >= '1970-01-01';
```

## AND, OR and NOT

- The `WHERE` clause can be combined with `AND`, `OR`, and `NOT` operators.
- The `AND` and `OR` operators are used to filter records based on more than one condition:
- The `AND` operator displays a record if all the conditions separated by `AND` are TRUE.
- The `OR` operator displays a record if any of the conditions separated by `OR` is TRUE.
- The `NOT` operator displays a record if the condition(s) is NOT TRUE.

```sql
SELECT * FROM Customers
WHERE Country = 'Germany' AND City = 'Berlin';
```

```sql
SELECT * FROM Customers
WHERE City = 'Berlin' OR City = 'Stuttgart';
```

```sql
SELECT * FROM Customers
WHERE NOT Country = 'Germany';
```

### Combining AND, OR and NOT

- You can also combine the `AND`, `OR` and `NOT` operators.

```sql
SELECT * FROM Customers
WHERE Country = 'Germany' AND (City = 'Berlin' OR City = 'Stuttgart');
```

### Example (student table)

```sql
-- Filter using OR logic
SELECT name, major
FROM student
WHERE major = 'Biology' OR name = 'Kate';
```

### Example (company database)

```sql
-- Find all female employees at branch 2
SELECT *
FROM employee
WHERE branch_id = 2 AND sex = 'F';

-- Find all employees who are female & born after 1969 OR who make over 80000
SELECT *
FROM employee
WHERE (birth_day >= '1970-01-01' AND sex = 'F') OR salary > 80000;
```

## ORDER BY

- The `ORDER BY` keyword is used to sort the result-set in ascending or descending order.
- The `ORDER BY` keyword sorts the records in ascending order by default. To sort the records in descending order, use the `DESC` keyword.

```sql
SELECT * FROM Customers
ORDER BY Country;
```

```sql
SELECT * FROM Customers
ORDER BY Country DESC;
```

```sql
SELECT * FROM Customers
ORDER BY Country ASC, CustomerName DESC;
```

### Example (student table)

```sql
-- Select with fully qualified table names (useful for joins later)
-- Ordering by name in Descending order (Z-A)
SELECT student.name, student.major
FROM student
ORDER BY name DESC;

-- Order by Major first, then by Student ID (Descending) for ties
SELECT *
FROM student
ORDER BY major, student_id DESC;
```

### Example (company database)

```sql
-- Find all employees ordered by salary (High to Low)
-- You can use ASC (Ascending) or DESC (Descending)
SELECT *
FROM employee
ORDER BY salary DESC;

-- Find all employees ordered by sex then name
SELECT *
FROM employee
ORDER BY sex, first_name, last_name;
```

## LIMIT

- The `LIMIT` clause is used to specify the number of records to return.
- The `LIMIT` clause is useful on large tables with thousands of records. Returning a large number of records can impact performance.

```sql
SELECT * FROM Customers
LIMIT 3;
```

```sql
SELECT * FROM Customers
WHERE Country='Germany'
LIMIT 3;
```

### Example (student table)

```sql
-- Limit the results (e.g., Top 2 recent students)
SELECT *
FROM student
ORDER BY student_id DESC
LIMIT 2;
```

### Example (company database)

```sql
-- Find the first 5 employees in the table
SELECT *
FROM employee
LIMIT 5;
```

## LIKE and Wildcards

- The `LIKE` operator is used in a `WHERE` clause to search for a specified pattern in a column.
- Wildcards are special characters used to search for data that matches a specific pattern, rather than an exact match. They are used with the `LIKE` operator.
- A wildcard character is used to substitute one or more characters in a string.
- There are two wildcards often used in conjunction with the `LIKE` operator:

| Symbol | Description | Example |
|---|---|---|
| `%` (Percent) | Represents zero, one, or multiple characters | `bl%` finds bl, black, blue, and blob |
| `_` (Underscore) | Represents exactly one single character | `h_t` finds hot, hat, and hit |

- The percent sign and the underscore can also be used in combinations!

### LIKE Examples

| LIKE Operator | Description |
|---|---|
| `WHERE CustomerName LIKE 'a%'` | Finds any values that starts with "a" |
| `WHERE CustomerName LIKE '%a'` | Finds any values that ends with "a" |
| `WHERE CustomerName LIKE '%or%'` | Finds any values that have "or" in any position |
| `WHERE CustomerName LIKE '_r%'` | Finds any values that have "r" in the second position |
| `WHERE CustomerName LIKE 'a__%'` (or `'a_%_%'`) | Finds any values that starts with "a" and are at least 3 characters in length |
| `WHERE ContactName LIKE 'a%o'` | Finds any values that starts with "a" and ends with "o" |

The following SQL statement selects all customers with a CustomerName starting with "a":

```sql
SELECT * FROM Customers
WHERE CustomerName LIKE 'a%';
```

The following SQL statement selects all customers with a CustomerName that does NOT start with "a":

```sql
SELECT * FROM Customers
WHERE CustomerName NOT LIKE 'a%';
```

The following SQL statement selects all customers with a City starting with "ber":

```sql
SELECT * FROM Customers
WHERE City LIKE 'ber%';
```

The following SQL statement selects all customers with a City containing the pattern "es":

```sql
SELECT * FROM Customers
WHERE City LIKE '%es%';
```

The following SQL statement selects all customers with a City starting with any character, followed by "ondon":

```sql
SELECT * FROM Customers
WHERE City LIKE '_ondon';
```

The following SQL statement selects all customers with a City starting with "L", followed by any character, followed by "n", followed by any character, followed by "on":

```sql
SELECT * FROM Customers
WHERE City LIKE 'L_n_on';
```

### Example (company database)

```sql
-- Find any clients who are an LLC
-- matches "John Daly Law, LLC", etc.
SELECT *
FROM client
WHERE client_name LIKE '%LLC';

-- Find any branch suppliers who are in the label business
-- matches any name containing " Label"
SELECT *
FROM branch_supplier
WHERE supplier_name LIKE '% Label%';

-- Find any employee born in October
-- Pattern explanation (format: YYYY-MM-DD):
-- ____ (4 underscores) = YYYY
-- _    (1 underscore)  = -
-- 10   (The match)     = Month 10
-- %    (Wildcard)      = Any day
SELECT *
FROM employee
WHERE birth_day LIKE '_____10%';

-- Find any clients who are schools
SELECT *
FROM client
WHERE client_name LIKE '%Highschool%';
```

## IN

- The `IN` operator allows you to specify multiple values in a `WHERE` clause.
- The `IN` operator is a shorthand for multiple `OR` conditions.

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (SELECT STATEMENT);
```

```sql
SELECT * FROM Customers
WHERE Country IN ('Germany', 'France', 'UK');
```

```sql
SELECT * FROM Customers
WHERE Country NOT IN ('Germany', 'France', 'UK');
```

```sql
SELECT * FROM Customers
WHERE Country IN (SELECT Country FROM Suppliers);
```

### Example (student table)

```sql
-- Filter using IN (checks if value matches any in a list)
SELECT *
FROM student
WHERE name IN ('Claire', 'Kate', 'Mike');
```

### Example (company database)

```sql
-- Find all employees named Jim, Michael, Johnny or David
SELECT *
FROM employee
WHERE first_name IN ('Jim', 'Michael', 'Johnny', 'David');
```

## BETWEEN

- The `BETWEEN` operator selects values within a given range. The values can be numbers, text, or dates.
- The `BETWEEN` operator is inclusive: begin and end values are included.

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20;
```

```sql
SELECT * FROM Products
WHERE Price NOT BETWEEN 10 AND 20;
```

```sql
SELECT * FROM Products
WHERE Price BETWEEN 10 AND 20
AND CategoryID NOT IN (1,2,3);
```

```sql
SELECT * FROM Products
WHERE ProductName BETWEEN 'Carnarvon Tigers' AND 'Mozzarella di Giovanni'
ORDER BY ProductName;
```

```sql
SELECT * FROM Products
WHERE ProductName NOT BETWEEN 'Carnarvon Tigers' AND 'Mozzarella di Giovanni'
ORDER BY ProductName;
```

```sql
SELECT * FROM Orders
WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';
```

### Example (company database)

```sql
-- Find all employees born between 1970 and 1975
SELECT *
FROM employee
WHERE birth_day BETWEEN '1970-01-01' AND '1975-01-01';
```

## Aliases

- Aliases are used to give a table, or a column in a table, a temporary name.
- Aliases are often used to make column names more readable.
- An alias only exists for the duration of that query.
- An alias is created with the `AS` keyword.

```sql
SELECT CustomerID AS ID, CustomerName AS Customer
FROM Customers;
```

Single or double quotation marks are required if the alias name contains spaces:

```sql
SELECT CustomerName AS Customer, ContactName AS "Contact Person"
FROM Customers;
```

The following SQL statement creates an alias named "Address" that combine four columns (Address, PostalCode, City and Country):

```sql
SELECT CustomerName, CONCAT_WS(', ', Address, PostalCode, City, Country) AS Address
FROM Customers;
```

```sql
SELECT o.OrderID, o.OrderDate, c.CustomerName
FROM Customers AS c, Orders AS o
WHERE c.CustomerName='Around the Horn' AND c.CustomerID=o.CustomerID;
```

vs

```sql
SELECT Orders.OrderID, Orders.OrderDate, Customers.CustomerName
FROM Customers, Orders
WHERE Customers.CustomerName='Around the Horn' AND Customers.CustomerID=Orders.CustomerID;
```

### Example (company database)

```sql
-- Find the forename and surnames of all employees (Aliasing)
SELECT first_name AS forename, last_name AS surname
FROM employee;
```

## Comments

- Comments are used to explain sections of SQL statements, or to prevent execution of SQL statements.

### Single Line Comments

- Single line comments start with `--`.
- Any text between `--` and the end of the line will be ignored (will not be executed).
- In MySQL, `--` must be followed by a space (`-- comment`). `#` also starts a single line comment.

```sql
-- Select all:
SELECT * FROM Customers;
```

### Multi-line Comments

- Multi-line comments start with `/*` and end with `*/`.
- Any text between `/*` and `*/` will be ignored.

```sql
/*Select all the columns
of all the records
in the Customers table:*/
SELECT * FROM Customers;
```

```sql
SELECT CustomerName, /*City,*/ Country FROM Customers;
```

## Logical Operators

- `ALL`: `TRUE` if all of the subquery values meet the condition
- `AND`: `TRUE` if all the conditions separated by `AND` is `TRUE`
- `ANY`: `TRUE` if any of the subquery values meet the condition
- `BETWEEN`: `TRUE` if the operand is within the range of comparisons
- `EXISTS`: `TRUE` if the subquery returns one or more records
- `IN`: `TRUE` if the operand is equal to one of a list of expressions
- `LIKE`: `TRUE` if the operand matches a pattern
- `NOT`: Displays a record if the condition(s) is `NOT TRUE`
- `OR`: `TRUE` if any of the conditions separated by `OR` is `TRUE`
- `SOME`: `TRUE` if any of the subquery values meet the condition

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
