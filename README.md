# Online Bookstore SQL Project

This project demonstrates the design and querying of an **Online Bookstore Database** using SQL.
It covers database creation, table relationships, and multiple real-world SQL queries.

---

## 📂 Database Schema

The database consists of the following tables:

### 📘 BOOOKS
- BOOK_ID (Primary Key)
- TITLE
- AUTHOR
- GENRE
- PUBLISHED_YEAR
- PRICE
- STOCK

### 👤 CUSTOMERS
- CUSTOMER_ID (Primary Key)
- NAME
- EMAIL
- PHONE
- CITY
- COUNTRY

### 🛒 ORDERS
- ORDER_ID (Primary Key)
- CUSTOMER_ID (Foreign Key)
- BOOK_ID (Foreign Key)
- ORDER_DATE
- QUANTITY
- TOTAL_AMOUNT

---

## 🧠 SQL Concepts Covered

- Database & table creation
- Primary Key & Foreign Key constraints
- INNER JOIN
- Aggregate functions (SUM, COUNT, AVG, MAX)
- GROUP BY & HAVING
- Subqueries
- Sorting & filtering data
- Real-world business queries

---

## 🛠 Tools Used

- MySQL
- MySQL Workbench
- GitHub

---

## ▶️ How to Run This Project

1. Open MySQL Workbench
2. Run `schema.sql` to create database and tables
3. Insert or import data into tables
4. Execute queries from `queries.sql`

---

## 🎯 Project Use Case

This project simulates how an online bookstore:
- Manages books and stock
- Tracks customer orders
- Calculates revenue and sales statistics
- Identifies top customers and popular books

---

## 👨‍🎓 Author

Sai Prithvi  
(Student Project – SQL Practice)
