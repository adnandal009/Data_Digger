# Data Digger – MySQL Database Project

## 📌 Project Overview

**Data Digger** is a MySQL-based database management project designed to practice SQL commands and database operations.

This project demonstrates how to create databases and tables, insert records, update and delete data, retrieve information, and perform aggregate calculations using SQL.

## 🛠️ Technologies Used

- **Database:** MySQL
- **Language:** SQL
- **Concepts:** DDL, DML, DQL, Aggregate Functions, Constraints, Filtering, Sorting, and Grouping.

## 📂 Database Name

```sql
CREATE DATABASE IF NOT EXISTS data_digger;
USE data_digger;
```

## 🗄️ Database Tables

This project contains four main tables:

| Table Name | Description |
|---|---|
| Customers | Stores customer information |
| Orders | Stores customer order information |
| Products | Stores product details and stock |
| OrderDetails | Stores individual order items and subtotals |

## 📋 Table Structures

### 1. Customers

Stores customer details.

| Column | Data Type | Description |
|---|---|---|
| CustomerID | INT | Primary Key, Auto Increment |
| Name | VARCHAR(30) | Customer Name |
| Email | VARCHAR(20) | Customer Email |
| Address | VARCHAR(35) | Customer Address |

**Operations performed:**
- Insert customer records
- Display all customers
- Search customers by name
- Update customer addresses
- Delete customer records

### 2. Orders

Stores order information.

| Column | Data Type | Description |
|---|---|---|
| OrderID | INT | Primary Key, Auto Increment |
| OrderDate | DATE | Date of Order |
| TotalAmount | DECIMAL(10,2) | Total Order Amount |
| CustomerID | INT | Foreign Key referencing Customers |

**Operations performed:**
- Insert order records
- Update order amounts
- Delete orders
- Retrieve orders between two dates
- Calculate maximum, minimum, and average order amounts

### 3. Products

Stores product information.

| Column | Data Type | Description |
|---|---|---|
| ProductID | INT | Primary Key, Auto Increment |
| ProductName | VARCHAR(30) | Product Name |
| Price | DECIMAL(10,2) | Product Price |
| Stock | INT | Available Stock |

**Operations performed:**
- Insert multiple products
- Display products by price
- Update product prices
- Delete products based on stock availability
- Filter products using BETWEEN
- Find maximum and minimum prices using MAX() and MIN()

### 4. OrderDetails

Stores details of products included in orders.

| Column | Data Type | Description |
|---|---|---|
| OrderDetailID | INT | Primary Key, Auto Increment |
| OrderID | INT | Order Reference |
| ProductID | INT | Product Reference |
| Quantity | INT | Product Quantity |
| SubTotal | DECIMAL(10,2) | Subtotal Amount |

**Operations performed:**
- Insert order details
- Retrieve all order details
- Calculate total revenue using SUM()
- Find top products based on subtotal
- Count product records using COUNT()

## 📊 SQL Concepts Practiced

### 1. DDL (Data Definition Language)
- CREATE DATABASE
- CREATE TABLE

### 2. DML (Data Manipulation Language)
- INSERT
- UPDATE
- DELETE

### 3. DQL (Data Query Language)
- SELECT
- WHERE
- BETWEEN
- ORDER BY
- GROUP BY
- HAVING

### 4. Aggregate Functions

| Function | Purpose |
|---|---|
| MAX() | Finds the maximum value |
| MIN() | Finds the minimum value |
| AVG() | Calculates the average |
| SUM() | Calculates the total |
| COUNT() | Counts records |

### 5. Constraints
- PRIMARY KEY
- FOREIGN KEY
- NOT NULL
- AUTO_INCREMENT


## 📁 Project Structure

```text
data-digger/
│
├── main.sql
├── output.png
|__ README.md


```
## 🔍 Important SQL Queries

**Find the highest product price:**

```sql
SELECT ProductName, MAX(Price) AS MaximumPrice
FROM Products
GROUP BY ProductName;
```

**Find the lowest product price:**

```sql
SELECT ProductName, MIN(Price) AS MinimumPrice
FROM Products
GROUP BY ProductName;
```

**Calculate total revenue:**

```sql
SELECT SUM(SubTotal) AS Total_Revenue
FROM OrderDetails;
```

**Find orders within a date range:**

```sql
SELECT *
FROM Orders
WHERE OrderDate BETWEEN '2026-11-01' AND '2026-11-30';
```

**Find the top 3 products by subtotal:**

```sql
SELECT ProductID, MAX(SubTotal) AS Top_SubTotal
FROM OrderDetails
GROUP BY ProductID
ORDER BY Top_SubTotal DESC
LIMIT 3;
```

**Count records for each product:**

```sql
SELECT ProductID, COUNT(*)
FROM OrderDetails
GROUP BY ProductID;
```

## ▶️ How to Run the Project

1. Install MySQL Server.
2. Open MySQL Command Line Client or MySQL Workbench.
3. Create and select the database.
4. Execute the SQL statements in the correct order:
   - Create Customers table and insert customer records.
   - Create Orders table and insert order records.
   - Create Products table and insert product records.
   - Create OrderDetails table and insert order details.
5. Execute SELECT queries to view the results.




## Author

```Adnan```
