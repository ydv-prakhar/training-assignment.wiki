


# Introduction to Databases

A database is a collection of data that is organized in a way that allows users to store, retrieve, and manage data efficiently. Databases are used to store and manage large amounts of data across a variety of applications, including web applications, desktop applications, and mobile applications. There are different types of databases such as relational, NoSQL, object-oriented, graph, and document-oriented databases.

# Introduction to SQL

Structured Query Language (SQL) is a programming language used to manage relational databases. SQL is used to perform various operations such as storing, retrieving, updating, and deleting data from a database. SQL is used to communicate with the database management system (DBMS), which is responsible for managing the database.

SQL is used in various types of databases, such as MySQL, Oracle, Microsoft SQL Server, and PostgreSQL. SQL has several key features, including:

* It is easy to learn and understand

* It is a standardized language, which means that it can be used with various database management systems

* It is a powerful language that can handle large amounts of data

# Data Types

SQL supports various data types, which are used to store different types of data. The data types in SQL can be broadly classified into the following categories:


* Numeric data types (e.g., integer, decimal, float)
* Character data types (e.g., char, varchar)
* Date/time data types (e.g., date, time, datetime)
* Boolean data type (e.g., true, false)
* Binary data type (e.g., image)

# Creating Databases

To create a database in SQL, you can use the `CREATE DATABASE` statement. Here is an example of how to create a database named `my_database`:

You can write this command as follows

> **` CREATE DATABASE my_database;
`**

Once you have created a database, you can create tables in the database. To create a table, you can use the `CREATE TABLE` statement. Here is an example of how to create a table named `users` with three columns:

> **`CREATE TABLE users (`**

> **`    id INT PRIMARY KEY,`**

> **`    name VARCHAR(50),`**

> **`    age INT`**

> **`);`**


# Inserting Data
To insert data into a table, you can use the `INSERT INTO` statement. Here is an example of how to insert a row into the `users` table:

> **`INSERT INTO users (id, name, age) VALUES (1, 'Prakhar Yadav', 21);`**


# Retrieving Data
To retrieve data from a table, you can use the `SELECT` statement. Here are some examples of how to use the `SELECT` statement to retrieve data from the `users` table:

Selecting all data from the table:

> **`SELECT * FROM users;`**

Filtering data based on a condition:

> **`SELECT * FROM users WHERE age > 20;`**

Sorting data based on a column:

> **`SELECT * FROM users ORDER BY age DESC;`**

Limiting the number of results:

> **`SELECT * FROM users LIMIT 10;`**

# Updating Data
To update data in a table, you can use the `UPDATE` statement. Here is an example of how to update the age of a user:

> **`UPDATE users SET age = 30 WHERE id = 1;`**

# Deleting Data
To delete data from a table, you can use the `DELETE FROM` statement. Here is an example of how to delete a row from the `users` table:

> **`DELETE FROM users WHERE id = 1;`**

# SQL Joins
SQL Joins allow you to combine data from two or more tables based on a related column between them. There are four types of SQL joins: Inner Join, Left Join, Right Join, and Full Outer Join.

## Inner Join

Inner Join is the most common type of join, and it returns only the rows that have matching values in both tables.

Syntax:

> **`SELECT table1.column1, table2.column2`**

> **FROM table1**

> **`INNER JOIN table2`**

> **`ON table1.column = table2.column;`**

Example:

Suppose we have two tables named "students" and "grades". The "students" table contains information about each student's ID and name, while the "grades" table contains information about their scores for different subjects. To find the scores of each student, we can use an Inner Join query like this:

> **`SELECT students.name, grades.subject, grades.score`**

> **`FROM students`**

> **`INNER JOIN grades`**

> **`ON students.ID = grades.student_id;`**

## Left Join

A Left Join returns all the rows from the left table and the matching rows from the right table. If there are no matching rows in the right table, the result will contain NULL values.

Syntax:

> **`SELECT table1.column1, table2.column2`**

> **`FROM table1`**

> **`LEFT JOIN table2`**

> **`ON table1.column = table2.column;`**

Example:
Suppose we want to find the students who have not taken any exams yet. We can use a Left Join query like this:

> **`SELECT students.name, grades.subject, grades.score`**

> **`FROM students`**

> **`LEFT JOIN grades`**

> **`ON students.ID = grades.student_id`**

> **`WHERE grades.score IS NULL;`**


## Right Join
A Right Join is similar to a Left Join, but it returns all the rows from the right table and the matching rows from the left table. If there are no matching rows in the left table, the result will contain NULL values.

Syntax:

> **`SELECT table1.column1, table2.column2`**

> **`FROM table1`**

> **`RIGHT JOIN table2`**

> **`ON table1.column = table2.column;`**

Example:
Suppose we want to find the subjects that no student has taken yet. We can use a Right Join query like this:

> **`SELECT students.name, grades.subject`**

> **`FROM students`**

> **`RIGHT JOIN grades`**

> **`ON students.ID = grades.student_id`**

> **`WHERE students.name IS NULL;`**

## Full Outer Join
A Full Outer Join returns all the rows from both tables and NULL values for the non-matching rows.

Syntax:

> **`SELECT table1.column1, table2.column2`**

> **`FROM table1`**

> **`FULL OUTER JOIN table2`**

> **`ON table1.column = table2.column;`**

Example:
Suppose we want to find all the students and their grades, even if they have not taken all the subjects. We can use a Full Outer Join query like this:

> **`SELECT students.name, grades.subject, grades.score`**

> **`FROM students`**

> **`FULL OUTER JOIN grades`**

> **`ON students.ID = grades.student_id;`**

# SQL Aggregation
Aggregation in SQL refers to the process of summarizing or grouping data based on certain conditions. SQL offers a variety of functions that allow you to perform different types of aggregations, such as counting the number of rows, summing values, finding the maximum or minimum value, or calculating the average.

## Group by
Group by is a SQL statement that groups data based on one or more columns. The resulting output displays the groupings and the aggregated values for each group. For example, if you have a table with sales data, you can use the GROUP BY statement to group the data by region, and calculate the total sales for each region.

Here's an example of a GROUP BY statement:

> **`SELECT region, SUM(sales) as total_sales`**

> **`FROM sales_table`**

> **`GROUP BY region;`**

This statement will group the data by region and calculate the total sales for each region.

## Count

The COUNT function is used to count the number of rows in a table or the number of rows that meet a specific condition. For example, if you have a table with customer data, you can use the COUNT function to count the number of customers in the table.

Here's an example of a COUNT statement:

> **`SELECT COUNT(*) as num_customers`**

> **`FROM customer_table;`**

This statement will count the number of rows in the customer table.

## Sum
The SUM function is used to calculate the total sum of a specific column in a table. For example, if you have a table with sales data, you can use the SUM function to calculate the total sales.

Here's an example of a SUM statement:

> **`SELECT SUM(sales) as total_sales`**

> **`FROM sales_table;`**

This statement will calculate the total sales in the sales table.

## Average
The AVG function is used to calculate the average value of a specific column in a table. For example, if you have a table with sales data, you can use the AVG function to calculate the average sales.

Here's an example of an AVG statement:

> **`SELECT AVG(sales) as average_sales`**

> **`FROM sales_table;`**

This statement will calculate the average sales in the sales table.

## MAX
The MAX function is used to find the maximum value in a specific column in a table. For example, if you have a table with sales data, you can use the MAX function to find the highest sales value.

Here's an example of a MAX statement:

> **`SELECT MAX(sales) as highest_sales`**

> **`FROM sales_table;`**

This statement will find the highest sales value in the sales table.

## Min
The MIN function is used to find the minimum value in a specific column in a table. For example, if you have a table with sales data, you can use the MIN function to find the lowest sales value.

Here's an example of a MIN statement:

> **`SELECT MIN(sales) as lowest_sales`**

> **`FROM sales_table;`**

This statement will find the lowest sales value in the sales table.

# Subqueries
A subquery, also known as an inner query or nested query, is a query nested inside another query in SQL. It allows you to retrieve data from one table based on the result of another query. Subqueries can be used in a variety of SQL statements, including SELECT, INSERT, UPDATE, and DELETE.

Syntax

The basic syntax for a subquery in SQL is as follows:


> **`SELECT column1, column2, ...`**

> **`FROM table1`**

> **`WHERE column_name operator (SELECT column_name FROM table_name WHERE condition);`**

The subquery is enclosed in parentheses and is executed before the outer query. The result of the subquery is used to evaluate the condition in the outer query.

## Types of Subqueries
There are two types of subqueries: correlated and non-correlated.
### Non-Correlated Subqueries
A non-correlated subquery is an independent query that can be executed on its own, without reference to the outer query. The result of the subquery is used as a condition in the outer query.

Example
Let's say we have a table named `customers` and we want to find all the orders that were placed by customers who live in the same city as a particular customer. We can use a non-correlated subquery to accomplish this:

> **`SELECT *`**

> **`FROM orders`**

> **`WHERE customer_id IN (`**

> **`    SELECT customer_id`**

> **`    FROM customers`**

> **`    WHERE city = 'New York'`**

> **`);`**

In this example, the subquery returns a list of customer IDs for customers who live in New York. The outer query uses the `IN` operator to find all orders that were placed by these customers.

### Correlated Subqueries
A correlated subquery is a subquery that refers to a column from the outer query. The subquery is executed once for each row in the outer query, using the value of the outer query column as a parameter.

Example

Let's say we have two tables: `employees` and `salaries`. The `employees` table has columns for `employee_id`, `first_name`, and `last_name`. The `salaries` table has columns for `employee_id` and `salary`. We want to find the names of employees whose salary is greater than the average salary of all employees. We can use a correlated subquery to accomplish this:

> **`SELECT first_name, last_name`**

> **`FROM employees e`**

> **`WHERE salary > (`**

> **`    SELECT AVG(salary)`**

> **`    FROM salaries s`**

> **`    WHERE s.employee_id = e.employee_id`**

> **`);`**

In this example, the subquery is executed once for each row in the `employees` table, using the `employee_id` value from the outer query as a parameter. The subquery returns the average salary for the employee with the given `employee_id`. The outer query uses this value to find all employees whose salary is greater than the average salary.

# Constraints
Constraints are used to specify rules that ensure the data in a table is consistent and correct. Constraints are used to enforce business rules, data integrity, and to improve database performance. SQL constraints are used to specify rules for the data in a table. Constraints are used to limit the type of data that can go into a table. This ensures the accuracy and reliability of the data in the table.

## Types of Constraints
SQL supports several types of constraints:

### NOT NULL Constraint
The NOT NULL constraint enforces a column to not accept NULL values.

> **`CREATE TABLE employees (`**

> **`    id INT PRIMARY KEY,`**

> **`    name VARCHAR(255) NOT NULL,`**

> **`    age INT NOT NULL`**

> **`);`**

### UNIQUE Constraint
The UNIQUE constraint ensures that all values in a column are distinct.

> **`CREATE TABLE employees (`**

> **`    id INT PRIMARY KEY,`**

> **`    email VARCHAR(255) UNIQUE,`**

> **`    phone VARCHAR(255) UNIQUE`**

> **`);`**

PRIMARY KEY Constraint
The PRIMARY KEY constraint uniquely identifies each record in a table.

> **`CREATE TABLE employees (`**

> **`    id INT PRIMARY KEY,`**

> **`    name VARCHAR(255),`**

> **`    age INT`**

> **`);`**

### FOREIGN KEY Constraint
The FOREIGN KEY constraint is used to prevent actions that would destroy links between tables.

> **`CREATE TABLE employees (`**

> **`    id INT PRIMARY KEY,`**

> **`    name VARCHAR(255),`**

> **`    department_id INT,`**

> **`    FOREIGN KEY (department_id) REFERENCES departments(id)`**

> **`);`**

### CHECK Constraint
The CHECK constraint ensures that all values in a column satisfy a specific condition.

> **`CREATE TABLE employees (`**

> **`    id INT PRIMARY KEY,`**

> **`    name VARCHAR(255),`**

> **`    age INT CHECK (age >= 18)`**

> **`);`**