# SQL

SQL (Structured Query Language) is a programming language used to manage and manipulate relational databases. It is a standard language used in database management systems, such as MySQL, Oracle, Microsoft SQL Server, and PostgreSQL. SQL allows users to create, modify, and retrieve data from databases.

## Basic syntax

SQL has a standard syntax for querying and manipulating data in a database. Here is an example of basic syntax for querying data from a table:

```
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

* `SELECT` is used to select the columns that you want to retrieve from the table.
* `FROM` is used to specify the table from which you want to retrieve the data.
* `WHERE` is used to filter the data based on a condition.




## Creating Tables

You can create a table in a database using the CREATE TABLE statement. Here is an example:

``` 
CREATE TABLE table_name (
  column1 datatype,
  column2 datatype,
  column3 datatype,
  ...
);
```

## Inserting Data

You can insert data into a table using the INSERT INTO statement. Here is an example:

``` 
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

## Updating Data

You can update data in a table using the UPDATE statement. Here is an example:

```
UPDATE table_name
SET column1 = new_value1, column2 = new_value2, ...
WHERE condition;
```

## Deleting Data

You can delete data from a table using the DELETE FROM statement. Here is an example:

```
DELETE FROM table_name
WHERE condition;
```


## WHERE

The WHERE clause is used to filter the data based on a condition. It is used to retrieve only the records that meet a certain condition. Here is an example:

```
SELECT column_name
FROM table_name
WHERE condition;
```

## AND, OR, NOT

The AND, OR, and NOT operators are used to combine conditions in the WHERE clause. They allow you to create more complex conditions. Here is an example:

```
SELECT column_name
FROM table_name
WHERE condition1 AND condition2 OR condition3 NOT condition4;
```

## ORDER BY

The ORDER BY clause is used to sort the data in ascending or descending order based on one or more columns. Here is an example:

```
SELECT column_name
FROM table_name
ORDER BY column_name ASC|DESC;
```

## LIMIT

The LIMIT clause is used to limit the number of records returned by a query. It is useful when you want to retrieve only a subset of the data. Here is an example:

```
SELECT column_name
FROM table_name
LIMIT number_of_records;
```

## GROUP BY

The GROUP BY clause is used to group the data by one or more columns. It is used with aggregate functions, such as SUM, COUNT, AVG, MIN, and MAX, to calculate summary information for each group. Here is an example:

```
SELECT column_name, SUM(column_name)
FROM table_name
GROUP BY column_name;
```

## HAVING

The HAVING clause is used to filter the results of a GROUP BY query based on a condition. It is used to retrieve only the groups that meet a certain condition. Here is an example:

```
SELECT column_name, SUM(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

## MIN and MAX

The MIN and MAX functions are used to retrieve the smallest and largest values from a column in a database table, respectively. The syntax for using these functions is as follows:

```
SELECT MIN(column_name)
FROM table_name;
```

```
SELECT MAX(column_name)
FROM table_name;
```

In the above syntax, column_name is the name of the column from which you want to retrieve the minimum or maximum value, and table_name is the name of the table that contains the column.


## COUNT, AVG, and SUM

The COUNT, AVG, and SUM functions are used to perform calculations on a set of data in a column of a database table. The syntax for using these functions is as follows:

```
SELECT COUNT(column_name)
FROM table_name;
```

```
SELECT AVG(column_name)
FROM table_name;
```

```
SELECT SUM(column_name)
FROM table_name;
```

In the above syntax, column_name is the name of the column on which you want to perform the calculation, and table_name is the name of the table that contains the column.


## LIKE and wildcard

The LIKE operator is used to search for a specified pattern in a column of a database table. It is often used in conjunction with wildcard characters to search for data that matches a particular pattern. The two most commonly used wildcard characters are % and _. The % character matches any string of zero or more characters, while the _ character matches any single character. Here is an example:

```
SELECT column_name
FROM table_name
WHERE column_name LIKE 'pattern%';
```

In the above syntax, column_name is the name of the column that you want to search, table_name is the name of the table that contains the column, and pattern is the string pattern that you want to search for.

## IN and BETWEEN

The IN operator is used to specify multiple values in a WHERE clause. It is often used to filter data based on a list of values. Here is an example:

```
SELECT column_name
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

The BETWEEN operator is used to filter data based on a range of values. It is often used to filter data based on a range of dates or numerical values. Here is an example:

```
SELECT column_name
FROM table_name
WHERE column_name BETWEEN value1 AND value2;
```

In the above syntax, column_name is the name of the column that you want to filter, table_name is the name of the table that contains the column, and value1 and value2 are the lower and upper bounds of the range.


## Aliases

Aliases are used to give a table or column a temporary name in a SQL query. They are often used to make the query easier to read and understand. The syntax for using aliases is as follows:

```
SELECT column_name AS alias_name
FROM table_name AS alias_name;
```

## Union

The UNION operator is used to combine the results of two or more SELECT statements into a single result set. The syntax for using UNION is as follows:

```
SELECT column1, column2
FROM table1
UNION
SELECT column1, column2
FROM table2;
```

In the above syntax, column1 and column2 are the columns that you want to select, and table1 and table2 are the names of the tables that you want to combine.

## Exists

The EXISTS operator is used to check if a subquery returns any rows. The syntax for using EXISTS is as follows:

```
SELECT column1, column2
FROM table1
WHERE EXISTS (
   SELECT column1
   FROM table2
   WHERE table1.column = table2.column
);
```

In the above syntax, column1 and column2 are the columns that you want to select, and table1 and table2 are the names of the tables that you want to check.


## Any and All

The ANY and ALL operators are used to compare a value with a set of values. The ANY operator returns TRUE if the value is equal to any of the values in the set, while the ALL operator returns TRUE if the value is equal to all of the values in the set. The syntax for using ANY and ALL is as follows:

```
SELECT column1, column2
FROM table1
WHERE column1 > ANY (
   SELECT column1
   FROM table2
);
```

```
SELECT column1, column2
FROM table1
WHERE column1 > ALL (
   SELECT column1
   FROM table2
);
```

In the above syntax, column1 and column2 are the columns that you want to select, and table1 and table2 are the names of the tables that you want to compare.

## Case

The CASE statement is used to perform conditional logic in SQL. It allows you to evaluate a set of conditions and return a value based on the first condition that is met. The syntax for using CASE is as follows:

```
SELECT column1,
   CASE
      WHEN column2 > 100 THEN 'High'
      WHEN column2 > 50 THEN 'Medium'
      ELSE 'Low'
   END
FROM table1;
```

In the above syntax, column1 and column2 are the columns that you want to select, and table1 is the name of the table that contains the columns.


## Comment

Comments are used to annotate SQL code for documentation or readability purposes. There are two types of comments in SQL:

    Single-line comments
    Multi-line comments

Single-line comments begin with two dashes


## Joins

Joins are used to combine data from two or more tables based on a common column. There are four types of joins:

   * INNER JOIN
   * LEFT JOIN
   * RIGHT JOIN
   * FULL OUTER JOIN

## Inner Join

Inner join returns only the rows that have matching values in both tables. The syntax for using inner join is as follows:

```
SELECT *
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

In the above syntax, table1 and table2 are the names of the tables that you want to join, and column is the common column that you want to join on. Only the rows where the values in column match between the two tables will be returned.


## Left Join

Left join returns all the rows from the left table and the matching rows from the right table. If there are no matching rows in the right table, the result will contain NULL values for the columns from the right table. The syntax for using left join is as follows:

```
SELECT *
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

In the above syntax, table1 and table2 are the names of the tables that you want to join, and column is the common column that you want to join on. All the rows from table1 will be returned, and if there are matching rows in table2, those rows will also be returned. If there are no matching rows in table2, NULL values will be returned for the columns from table2.

## Right Join

Right join returns all the rows from the right table and the matching rows from the left table. If there are no matching rows in the left table, the result will contain NULL values for the columns from the left table. The syntax for using right join is as follows:

```
SELECT *
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

In the above syntax, table1 and table2 are the names of the tables that you want to join, and column is the common column that you want to join on. All the rows from table2 will be returned, and if there are matching rows in table1, those rows will also be returned. If there are no matching rows in table1, NULL values will be returned for the columns from table1.

## Full Join

Full join returns all the rows from both tables, including the rows that have no matching values in the other table. If there are no matching rows in the other table, the result will contain NULL values for the columns from the other table. The syntax for using full join is as follows:

```
SELECT *
FROM table1
FULL JOIN table2
ON table1.column = table2.column;
```

In the above syntax, table1 and table2 are the names of the tables that you want to join, and column is the common column that you want to join on. All the rows from both tables will be returned, and if there are matching rows in the other table, those rows will also be returned. If there are no matching rows in the other table, NULL values will be returned for the columns from the other table.

## Self Join

Self join is a join where a table is joined with itself. It is useful when you want to compare rows within the same table. The syntax for using self join is as follows:

```
SELECT *
FROM table1 t1
JOIN table1 t2
ON t1.column = t2.column
WHERE t
```

## Create Database

To create a new database in SQL, you can use the CREATE DATABASE command. The syntax for creating a new database is as follows:

```
CREATE DATABASE database_name;
```

In the above syntax, database_name is the name of the new database that you want to create.

## Drop Database

To delete an existing database in SQL, you can use the DROP DATABASE command. The syntax for dropping a database is as follows:

```
DROP DATABASE database_name;
```

In the above syntax, database_name is the name of the database that you want to delete.


##Backup Database

To create a backup of an existing database in SQL, you can use the BACKUP DATABASE command. The syntax for backing up a database is as follows:

```
BACKUP DATABASE database_name TO backup_location;
```

In the above syntax, database_name is the name of the database that you want to backup, and backup_location is the location where you want to store the backup.


## Create Table

To create a new table in SQL, you can use the CREATE TABLE command. The syntax for creating a new table is as follows:

```
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype,
    ...
);
```

In the above syntax, table_name is the name of the new table that you want to create, and column1, column2, column3, etc. are the names of the columns in the new table. datatype is the data type of the data that will be stored in the corresponding column.

Here is an example of creating a new table:

```
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(50),
    hire_date DATE
);
```

In the above example, we created a new table called employees with five columns: employee_id, first_name, last_name, email, and hire_date. The employee_id column is the primary key of the table.

Once the table is created, you can use other SQL commands to insert, update, and delete data from the table.


## Drop Table

To delete an existing table in SQL, you can use the DROP TABLE command. The syntax for dropping a table is as follows:

```
DROP TABLE table_name;
```

In the above syntax, table_name is the name of the table that you want to delete.


## Alter Table

To modify an existing table in SQL, you can use the ALTER TABLE command. The syntax for altering a table is as follows:

```
ALTER TABLE table_name action;
```

In the above syntax, table_name is the name of the table that you want to modify, and action is the modification that you want to make to the table. Common actions include adding columns, modifying columns, and deleting columns.


## Constraints

Constraints are rules that are applied to columns in a table to ensure data integrity. SQL provides several types of constraints, including PRIMARY KEY, FOREIGN KEY, and INDEX.


## Primary Key

A PRIMARY KEY is a column or combination of columns that uniquely identifies each row in a table. To create a primary key in SQL, you can use the PRIMARY KEY constraint. The syntax for creating a primary key is as follows:

```
CREATE TABLE table_name (
    column1 datatype PRIMARY KEY,
    column2 datatype,
    column3 datatype,
    ...
);
```

In the above syntax, column1 is the column that you want to designate as the primary key.


## Foreign Key

A FOREIGN KEY is a column or combination of columns in one table that refers to the primary key of another table. This is used to establish relationships between tables. To create a foreign key in SQL, you can use the FOREIGN KEY constraint. The syntax for creating a foreign key is as follows:

```
CREATE TABLE table1 (
    column1 datatype PRIMARY KEY,
    ...
);
```
```
CREATE TABLE table2 (
    column1 datatype PRIMARY KEY,
    foreign_key_column datatype FOREIGN KEY (column_name) REFERENCES table1 (column_name),
    ...
);
```

In the above syntax, table1 is the table that contains the primary key, and table2 is the table that contains the foreign key. column_name is the name of the column in table1 that the foreign key references.


## Index

An INDEX is a database object that improves the speed of data retrieval operations on a table. To create an index in SQL, you can use the CREATE INDEX command. The syntax for creating an index is as follows:

```
CREATE INDEX index_name ON table_name (column_name);
```

In the above syntax, index_name is the name of the index, table_name is the name of the table that the index is being created on, and column_name is the name of the column that the index is being created on.


## Auto Increment

Auto increment is a feature in SQL that automatically generates a unique numeric value for a column whenever a new row is inserted into a table. To create an auto increment column in SQL, you can use the AUTO_INCREMENT keyword. The syntax for creating an auto increment column is as follows:

```
CREATE TABLE table_name (
    column1 INT PRIMARY KEY AUTO_INCREMENT,
    column2 datatype,
    column3 datatype,
    ...
);
```

In the above syntax, column1 is the column that you want to designate as the auto increment column.


In SQL, the USE statement is used to select a specific database to work with. Once you select a database using the USE statement, all subsequent SQL statements will be executed in the context of that database until you change the database again using another USE statement.

The syntax for the USE statement is as follows:

SQL

USE database_name;