# Joins, Unions and Nested Queries

How to combine data from more than one table or query: joins, unions, nested queries (subqueries), `EXISTS` and `ANY`/`ALL`.

The company database examples use the tables from the [Company Database](../055-Company-Database/README.md).

## Joins

- Joins are used to combine rows from two or more tables based on a related column between them.

<img src="https://i.postimg.cc/bJ6rdgGL/joins.png" alt="joins" width="600">

### Setup (company database)

First, we add a new branch called "Buffalo" that currently has **no manager**. This helps illustrate how different joins handle missing data.

```sql
-- Add the extra branch
INSERT INTO branch VALUES(4, 'Buffalo', NULL, NULL);
```

### INNER JOIN

- An `INNER JOIN` (or just `JOIN`) returns records that have matching values in **both** tables.

```sql
SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
FROM Orders
INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;
```

Example (company database):

- *Result:* Only lists employees who are also branch managers.

```sql
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
JOIN branch
ON employee.emp_id = branch.mgr_id;
```

### LEFT JOIN

- A `LEFT JOIN` returns **all** records from the left table, and the matched records (if any) from the right table.
- The `LEFT JOIN` keyword returns all records from the left table (Customers), even if there are no matches in the right table (Orders).

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

Example (company database), left table `employee`, right table `branch`:

- *Result:* Lists **every** employee. If they are not a manager, the branch name will be `NULL`.

```sql
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
LEFT JOIN branch
ON employee.emp_id = branch.mgr_id;
```

### RIGHT JOIN

- A `RIGHT JOIN` returns **all** records from the right table, and the matched records (if any) from the left table.
- The `RIGHT JOIN` keyword returns all records from the right table (Employees), even if there are no matches in the left table (Orders).

```sql
SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
ORDER BY Orders.OrderID;
```

Example (company database), right table `branch`, left table `employee`:

- *Result:* Lists **every** branch. Since "Buffalo" has no manager, the employee name will be `NULL`.

```sql
SELECT employee.emp_id, employee.first_name, branch.branch_name
FROM employee
RIGHT JOIN branch
ON employee.emp_id = branch.mgr_id;
```

### CROSS JOIN

- The `CROSS JOIN` keyword returns all records from both tables (table1 and table2).
- The `CROSS JOIN` keyword returns every combination of rows: each row of table1 is paired with each row of table2. So if "Customers" has 10 rows and "Orders" has 5 rows, the result has 10 x 5 = 50 rows.
- If you add a `WHERE` clause (if table1 and table2 has a relationship), the `CROSS JOIN` will produce the same result as the `INNER JOIN` clause:

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
CROSS JOIN Orders
WHERE Customers.CustomerID=Orders.CustomerID;
```

### Self Join

- A self join is a regular join, but the table is joined with itself.

```sql
SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID
AND A.City = B.City
ORDER BY A.City;
```

## UNION

The `UNION` operator allows you to combine the results of multiple `SELECT` statements into a single result set.

> **Rules for Union:**
> 1. You must have the same number of columns in both statements.
> 2. The columns must have similar data types (e.g., both are text or both are numbers).
> 3. The columns in every `SELECT` statement must also be in the same order.
> 4. The columns in the result set will take the name of the *first* SELECT statement.

```sql
SELECT City FROM Customers
UNION
SELECT City FROM Suppliers
ORDER BY City;
```

### Single Column Union (company database)

Merging two lists of names into one column.

```sql
-- Find a list of employee and branch names
-- We alias the column in the first SELECT statement to name the final result.
SELECT employee.first_name AS Employee_Branch_Names
FROM employee
UNION
SELECT branch.branch_name
FROM branch;
```

### Multi-Column Union (company database)

Merging lists that contain multiple data points (e.g., Name and Branch ID). Note that both SELECT statements request exactly two columns.

```sql
-- Find a list of all clients & branch suppliers' names
SELECT client.client_name AS Non_Employee_Entities, client.branch_id AS Branch_ID
FROM client
UNION
SELECT branch_supplier.supplier_name, branch_supplier.branch_id
FROM branch_supplier;
```

### UNION ALL

The `UNION` operator selects only distinct values by default. To allow duplicate values, use `UNION ALL`:

```sql
SELECT City, Country FROM Customers
WHERE Country='Germany'
UNION ALL
SELECT City, Country FROM Suppliers
WHERE Country='Germany'
ORDER BY City;
```

## Nested Queries (Subqueries)

Nested queries (or subqueries) are queries embedded inside another query. They are often used in the `WHERE` clause to filter results based on logic that requires a separate lookup steps.

### Using IN with Subqueries

This is useful when the inner query returns a list of values.

```sql
-- Find names of all employees who have sold over 50,000
SELECT employee.first_name, employee.last_name
FROM employee
WHERE employee.emp_id IN (
    SELECT works_with.emp_id
    FROM works_with
    WHERE works_with.total_sales > 50000
);
```

### Using Equality with Subqueries

This is used when the inner query returns exactly **one** value (like a specific ID).

```sql
-- Find all clients who are handled by the branch that Michael Scott manages
-- Scenario 1: Assume you know Michael's ID (102)
SELECT client.client_id, client.client_name
FROM client
WHERE client.branch_id = (
    SELECT branch.branch_id
    FROM branch
    WHERE branch.mgr_id = 102
);
```

### Deeply Nested Queries

You can nest a query inside a query inside a query. Here, we find the client -> based on branch -> based on manager's name.

```sql
-- Find all clients who are handled by the branch that Michael Scott manages
-- Scenario 2: Assume you DON'T know Michael's ID
SELECT client.client_id, client.client_name
FROM client
WHERE client.branch_id = (
    SELECT branch.branch_id
    FROM branch
    WHERE branch.mgr_id = (
        SELECT employee.emp_id
        FROM employee
        WHERE employee.first_name = 'Michael' AND employee.last_name = 'Scott'
        LIMIT 1
    )
);
```

### Complex Filtering

Combining standard conditions (`AND`) with subqueries.

```sql
-- Find the names of employees who work with clients handled by the Scranton branch
SELECT employee.first_name, employee.last_name
FROM employee
WHERE employee.branch_id = 2
AND employee.emp_id IN (
    SELECT works_with.emp_id
    FROM works_with
);
```

### Subqueries in the FROM Clause

Sometimes you need to perform a calculation (like a Sum) first, treat that result as a temporary table, and *then* filter it.

```sql
-- Find the names of all clients who have spent more than 100,000 dollars
SELECT client.client_name
FROM client
WHERE client.client_id IN (
    SELECT client_id
    FROM (
        SELECT SUM(works_with.total_sales) AS totals, client_id
        FROM works_with
        GROUP BY client_id
    ) AS total_client_sales
    WHERE totals > 100000
);
```

## EXISTS Operator

- The `EXISTS` operator is used to test for the existence of any record in a subquery.
- The `EXISTS` operator returns `TRUE` if the subquery returns one or more records.

```sql
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (SELECT ProductName FROM Products WHERE Products.SupplierID = Suppliers.supplierID AND Price < 20);
```

## ANY and ALL Operators

- The `ANY` and `ALL` operators allow you to perform a comparison between a single column value and a range of other values.

### The ANY Operator

- The `ANY` operator:
    - returns a boolean value as a result
    - returns `TRUE` if `ANY` of the subquery values meet the condition
- `ANY` means that the condition will be true if the operation is true for any of the values in the range.
- The operator must be a standard comparison operator (`=`, `<>`, `!=`, `>`, `>=`, `<`, or `<=`).

The following SQL statement lists the ProductName if it finds `ANY` records in the OrderDetails table has Quantity equal to 10 (this will return `TRUE` because the Quantity column has some values of 10):

```sql
SELECT ProductName
FROM Products
WHERE ProductID = ANY
  (SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10);
```

### The ALL Operator

- The `ALL` operator:
    - returns a boolean value as a result
    - returns `TRUE` if `ALL` of the subquery values meet the condition
    - is used with `SELECT`, `WHERE` and `HAVING` statements
- `ALL` means that the condition will be true only if the operation is true for all values in the range.

The following SQL statement lists the ProductName only if `ALL` the records in the OrderDetails table with Quantity equal to 10 have that same ProductID. This will of course return `FALSE` because the rows with Quantity 10 have many different ProductID values (not only one):

```sql
SELECT ProductName
FROM Products
WHERE ProductID = ALL
  (SELECT ProductID
  FROM OrderDetails
  WHERE Quantity = 10);
```

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
