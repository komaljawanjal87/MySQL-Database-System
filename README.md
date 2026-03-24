# Create and Manage a MySQL Database System

## Project Overview

In this project, I have created and managed a relational database system using MySQL.
The database is designed to store and organize user information such as name, email, gender, and date of birth.

MySQL provides a structured way to store data and perform operations efficiently using SQL queries.
The goal of this project is to demonstrate how to create a database, design tables, and perform essential operations like inserting, retrieving, updating, and deleting data.

---

## Project Objectives

* Create and configure a MySQL database
* Design structured tables using appropriate data types
* Perform CRUD (Create, Read, Update, Delete) operations
* Apply additional SQL queries for data filtering and management

---

## Prerequisites

* MySQL Server installed on the system
* MySQL Workbench or any SQL GUI tool
* Basic knowledge of SQL queries and database concepts

---

## Step 1: Logging In to MySQL Environment

1. Open MySQL Workbench or command-line client
2. Enter your credentials:

   * Username (e.g., root)
   * Password
3. Connect to the MySQL server

---

## Step 2: Creating a Database

```sql
CREATE DATABASE user_management;
```

```sql
USE user_management;
```

---

## Step 3: Creating a Table

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(100),
    gender VARCHAR(10),
    dob DATE
);
```

---

## Step 4: Inserting Data into the Table

```sql
INSERT INTO users VALUES
(1, 'Alice', 'alice@example.com', 'Female', '1995-05-14'),
(2, 'Bob', 'bob@example.com', 'Male', '1992-08-20');
(3, 'Charlie', 'charlie@example.com', 'Other', '1988-02-17'),
(4, 'David', 'david@example.com', 'Male', '2000-08-09'),
(5, 'Eva', 'eva@example.com', 'Female', '1993-12-30');
```

## Step 5: Retrieving Data

```sql
SELECT * FROM users;
```

## Step 6: Updating Data

```sql
UPDATE users
SET email = 'alice_new@example.com'
WHERE id = 1;
```

## Step 7: Deleting Data

```sql
DELETE FROM users
WHERE id = 2;
```

## 🔧 Additional SQL Operations

### 1. Select Specific Columns

```sql
SELECT name, email FROM users;
```

### 2. Filtering Data using WHERE

```sql
SELECT * FROM users
WHERE gender = 'Female';
```

### 3. Sorting Data using ORDER BY

```sql
SELECT * FROM users
ORDER BY name ASC;
```

### 4. Limiting Results

```sql
SELECT * FROM users
LIMIT 1;
```

### 5. Aggregate Function (COUNT)

```sql
SELECT COUNT(*) FROM users;
```

### 6. Grouping Data

```sql
SELECT gender, COUNT(*) 
FROM users
GROUP BY gender;
```

### 7. Alter Table Structure

```sql
ALTER TABLE users
ADD phone VARCHAR(15);
```

### 8. Truncate Table

```sql
TRUNCATE TABLE users;
```

---

## Summary

In this project, I:

* Created and configured a MySQL database
* Designed a structured table for storing user data
* Performed CRUD operations (Create, Read, Update, Delete)
* Applied additional SQL queries for filtering, sorting, and aggregation

This project demonstrates the core concepts of relational database management systems and practical usage of SQL.

---

## Conclusion

MySQL provides an efficient and reliable way to manage structured data.
Through this project, I gained hands-on experience in database creation, table design, and advanced query execution, which are essential skills for backend development.

---

## Note

This project is implemented for learning purposes to understand database management and SQL operations.
