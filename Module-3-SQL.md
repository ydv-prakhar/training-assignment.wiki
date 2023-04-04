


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
