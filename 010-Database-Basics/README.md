# Database Basics

What a database, DBMS, RDBMS, table, key, SQL and query are, and what MySQL is.

## What is a Database

Any collection of related information - Phone Book, Shopping List, To do list, Facebook user base, etc.
It can be stored in different ways - on paper, in your mind, on a computer, PowerPoint, comment section, etc.

## Database Management Systems (DBMS)

A special software program that helps users to create and maintain a database

**CRUD:** Create, Read (Retrieve), Update, Delete (the four basic functions of persistent storage)

## Two Types of Databases

1.  **Relational Databases (SQL)**
    * Organize data into one or more tables
        * Each table has columns and rows
        * A unique key identifies each row
2.  **Non-Relational (noSQL / not just SQL)**
    * Organize data in anything but a traditional table
        * Key-value stores/hash
        * Documents (JSON, XML, etc)
        * Graphs (network structures)
        * Flexible Tables
    * Often used for unstructured data

## What is a Relational Database?

- A relational database defines database relationships in the form of tables. The tables are related to each other based on data common to each.

## What is RDBMS?

- RDBMS stands for Relational Database Management System.
- Relational database management systems is a software application which we can use to create and manage different databases.
    - mySQL, Oracle, postgreSQL, mariaDB, etc
- RDBMS is the basis for all modern database systems such as MySQL, Microsoft SQL Server, Oracle, and Microsoft Access.
- RDBMS uses SQL queries to access the data in the database.

## What is a Database Table?

- A table is a collection of related data entries, and it consists of columns and rows.
- A column holds specific information about every record in the table.
- A record (or row) is each individual entry that exists in a table.

## Keys

In a Relational Database, keys are used to establish relationships between tables and uniquely identify records.

* **Primary Key:** A unique identifier for a specific row in a table (cannot be NULL).
* **Surrogate Key:** An artificial key (often a number like 1, 2, 3) that has no business meaning but is used to identify a row.
* **Natural Key:** A key derived from the data itself (e.g., Social Security Number, Email).
* **Foreign Key:** A field that links to the Primary Key of another table (creates relationships).
* **Composite Key:** A key composed of two or more columns to create a unique identifier.

## What is SQL?

- **SQL (Structured Query Language)** is the standard language which is used to interact with relational database management systems.
- SQL is used to insert, search, update, and delete database records.

SQL is actually a hybrid language, it's basically **4 types of languages** in one
* Data Query Language (DQL) - used to fetch data (e.g., `SELECT`)
* Data Definition Language (DDL) - used to define the schema (e.g., `CREATE`, `DROP`, `ALTER`)
* Data Control Language (DCL) - used for permissions (e.g., `GRANT`, `REVOKE`)
* Data Manipulation Language (DML) - used to modify data (e.g., `INSERT`, `UPDATE`, `DELETE`)

## Database Queries

- Queries are requests made to the database management system for specific information (A google search is query)
- A query is a set of instructions given to the RDBMS (written in SQL) that tell the RDBMS what information you want it to retrieve for you.

## How to Use SQL

```sql
SELECT * FROM Customers;
```

## Semicolon after SQL Statements?

- Some database systems require a semicolon at the end of each SQL statement.
- Semicolon is the standard way to separate each SQL statement in database systems that allow more than one SQL statement to be executed in the same call to the server.

## Some of The Most Important SQL Commands

- `SELECT` - extracts data from a database
- `UPDATE` - updates data in a database
- `DELETE` - deletes data from a database
- `INSERT INTO` - inserts new data into a database
- `CREATE DATABASE` - creates a new database
- `ALTER DATABASE` - modifies a database
- `CREATE TABLE` - creates a new table
- `ALTER TABLE` - modifies a table
- `DROP TABLE` - deletes a table
- `CREATE INDEX` - creates an index (search key)
- `DROP INDEX` - deletes an index

## What is MySQL?

- MySQL is a very popular, widely used relational database management system (RDBMS).
- MySQL is open-source.
- MySQL is free.
- MySQL is ideal for both small and large applications.
- MySQL is very fast, reliable, scalable, and easy to use.
- MySQL is cross-platform.
- MySQL is compliant with the ANSI SQL standard.
- MySQL was first released in 1995.
- MySQL is developed, distributed, and supported by Oracle Corporation.
- MySQL is named after co-founder Monty Widenius's daughter: My.

## Wrap Up

- Database is any collection of related information
- Computer are great for storing databases
- Database Management Systems (DBMS) make it easy to create, maintain and secure a database.
- DBMS allow you to perform the C.R.U.D operations and other administrative tasks
- Two types of Databases, Relational & Non-Relational
- Relational databases use SQL and store data in tables with rows and columns
- Non-Relational data store data using other data structures

## Sources

- [W3Schools MySQL Tutorial](https://www.w3schools.com/mySQl/default.asp)
- [SQL Tutorial - Full Database Course for Beginners (freeCodeCamp)](https://www.youtube.com/watch?v=HXV3zeQKqGY&ab_channel=freeCodeCamp.org), [mikedane.com](https://www.mikedane.com/databases/sql/), using PopSQL
