# Functions and Grouping

Aggregate functions (`MIN`, `MAX`, `COUNT`, `AVG`, `SUM`) to perform calculations on data, the `GROUP BY` statement to categorize those calculations, plus `HAVING`, `CASE` and `NULL` functions.

The company database examples use the tables from the [Company Database](../055-Company-Database/README.md).

## Built-in Functions

- MySQL has many built-in functions: string, numeric, date, and some advanced functions.

## Aggregate Functions

- These functions perform a calculation on a set of values and return a single value.

### MIN() and MAX()

- The `MIN()` function returns the smallest value of the selected column.
- The `MAX()` function returns the largest value of the selected column.

```sql
SELECT MIN(Price) AS SmallestPrice
FROM Products;
```

```sql
SELECT MAX(Price) AS LargestPrice
FROM Products;
```

### COUNT(), AVG() and SUM()

- The `COUNT()` function returns the number of rows that matches a specified criterion.
- The `AVG()` function returns the average value of a numeric column.
- The `SUM()` function returns the total sum of a numeric column.

```sql
SELECT COUNT(ProductID)
FROM Products;
```

```sql
SELECT AVG(Price)
FROM Products;
```

```sql
SELECT SUM(Quantity)
FROM OrderDetails;
```

### Example (company database)

```sql
-- Find the number of employees with supervisors
-- Note: COUNT(column_name) counts non-NULL values.
SELECT COUNT(super_id)
FROM employee;

-- Find the average of all employee's salaries
SELECT AVG(salary)
FROM employee;

-- Find the sum of all employee's salaries
SELECT SUM(salary)
FROM employee;
```

## GROUP BY

- `GROUP BY` allows you to aggregate data based on specific categories (e.g., by gender, by client, or by employee).
- The `GROUP BY` statement groups rows that have the same values into summary rows, like "find the number of customers in each country".
- The `GROUP BY` statement is often used with aggregate functions (`COUNT()`, `MAX()`, `MIN()`, `SUM()`, `AVG()`) to group the result-set by one or more columns.

```sql
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
ORDER BY COUNT(CustomerID) DESC;
```

```sql
SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders FROM Orders
LEFT JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID
GROUP BY ShipperName;
```

### Example (company database)

```sql
-- Find out how many males and females there are
SELECT COUNT(sex), sex
FROM employee
GROUP BY sex;

-- Find the total sales of each salesman
SELECT SUM(total_sales), emp_id
FROM works_with
GROUP BY emp_id;

-- Find the total amount of money spent by each client
SELECT SUM(total_sales), client_id
FROM works_with
GROUP BY client_id;
```

## HAVING

- The `HAVING` clause was added to SQL because the `WHERE` keyword cannot be used with aggregate functions.

```sql
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;
```

```sql
SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
FROM Orders
INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
WHERE LastName = 'Davolio' OR LastName = 'Fuller'
GROUP BY LastName
HAVING COUNT(Orders.OrderID) > 25
```

## CASE

- The `CASE` statement goes through conditions and returns a value when the first condition is met (like an if-then-else statement). So, once a condition is true, it will stop reading and return the result. If no conditions are true, it returns the value in the `ELSE` clause.
- If there is no `ELSE` part and no conditions are true, it returns `NULL`.

```sql
SELECT OrderID, Quantity,
CASE
    WHEN Quantity > 30 THEN 'The quantity is greater than 30'
    WHEN Quantity = 30 THEN 'The quantity is 30'
    ELSE 'The quantity is under 30'
END AS QuantityText
FROM OrderDetails;
```

```sql
SELECT CustomerName, City, Country
FROM Customers
ORDER BY
(CASE
    WHEN City IS NULL THEN Country
    ELSE City
END);
```

## NULL Functions

- `IFNULL()` and `COALESCE()` Functions

### IFNULL()

- The MySQL `IFNULL()` function lets you return an alternative value if an expression is `NULL`.

The example below returns 0 if the value is `NULL`:

```sql
SELECT ProductName, UnitPrice * (UnitsInStock + IFNULL(UnitsOnOrder, 0))
FROM Products;
```

### COALESCE()

- Or we can use the `COALESCE()` function, like this:

```sql
SELECT ProductName, UnitPrice * (UnitsInStock + COALESCE(UnitsOnOrder, 0))
FROM Products;
```

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
