# Database Design Using Semantic Models

## 📊 Database Normalization Exercise

This project demonstrates a simplified process of **database normalization** from an unnormalized table structure to **Third Normal Form (3NF)**, following practices for relational database design.

### 🎯 Project Objectives
- Understand and apply database normalization principles
- Eliminate data redundancy and improve data integrity
- Practice semantic modeling techniques

## 🗂️ Normalized Orders Table Diagram

**Database schema designed in MySQL Workbench**

![Database Diagram](data/diagram.svg)

*The diagram above illustrates the final normalized database structure with proper relationships between entities.*

### 📁 Project Resources

This project includes the following supporting files:

- **📊 [Schema Overview](data/schemas.png)** - Visual representation of the database structure and tables
- **🛢️ [SQL Database Script](data/mydb.sql)** - Complete SQL script for creating the normalized database (without data)

These resources provide both the visual design and the implementation code for the normalized database structure.

---

## 📋 Overview Of The Simplified Normalization Process

This document provides a **step-by-step walkthrough** of transforming an unnormalized dataset into a properly structured relational database, progressing through each normal form:

### Initial Table (Unnormalized)

**Initial data structure with normalization violations:**

| order_number | product_name_and_quantity | customer_address | order_date | client     |
| ------------ | ------------------------- | ---------------- | ---------- | ---------- |
| 101          | Laptop: 3, Mouse: 2       | Khreschatyk 1    | 2023-03-15 | Melnik     |
| 102          | Printer: 1                | Pool 2           | 2023-03-16 | Shevchenko |
| 103          | Mouse: 4                  | Computerna 3     | 2023-03-17 | Kovalenko  |

---

## Step 1: Normalization to 1NF

### 📋 Requirement

Each column must contain only **atomic (indivisible) values**.

### ⚠️ Problem Identified

The `product_name_and_quantity` column contains multiple products and quantities in a single cell, violating the atomic value principle.

### 🔧 Transformation

Split products into separate rows to ensure each cell contains only one value.

### 📊 Result: OrderDetails (1NF)

| order_number | product_name | quantity | customer_address | order_date | client     |
| ------------ | ------------ | -------- | ---------------- | ---------- | ---------- |
| 101          | Laptop       | 3        | Khreschatyk 1    | 2023-03-15 | Melnik     |
| 101          | Mouse        | 2        | Khreschatyk 1    | 2023-03-15 | Melnik     |
| 102          | Printer      | 1        | Pool 2           | 2023-03-16 | Shevchenko |
| 103          | Mouse        | 4        | Computerna 3     | 2023-03-17 | Kovalenko  |

---

## Step 2: Normalization to 2NF

### 📋 Requirement

-   Must be in 1NF
-   All non-key attributes must depend on the **whole primary key**, not just part of it

### 🔑 Current Composite Key

`(order_number, product_name)`

### ⚠️ Problem Identified

-   `customer_address`, `order_date`, and `client` depend only on `order_number`
-   These attributes don't depend on `product_name`
-   **Partial dependency exists** → violates 2NF

### 🔧 Transformation

Split into two separate tables to eliminate partial dependencies.

### 📊 Result: Two Tables in 2NF

##### Orders Table

| order_number | customer_address | order_date | client     |
| ------------ | ---------------- | ---------- | ---------- |
| 101          | Khreschatyk 1    | 2023-03-15 | Melnik     |
| 102          | Pool 2           | 2023-03-16 | Shevchenko |
| 103          | Computerna 3     | 2023-03-17 | Kovalenko  |

##### OrderDetails Table

| order_number | product_name | quantity |
| ------------ | ------------ | -------- |
| 101          | Laptop       | 3        |
| 101          | Mouse        | 2        |
| 102          | Printer      | 1        |
| 103          | Mouse        | 4        |

---

## Step 3: Normalization to 3NF

### 📋 Requirement

-   Must be in 2NF
-   No **transitive dependencies** (non-key attributes must depend only on the primary key)

### ⚠️ Problem Identified

In the **Orders** table:

-   `client` determines `customer_address` (assuming each client has one address)
-   This creates a transitive dependency: `order_number` → `client` → `customer_address`

### 🔧 Transformation

Separate clients into their own table to eliminate transitive dependencies.

### 📊 Result: Three Tables in 3NF

##### Clients Table

| client_id | client     | customer_address |
| --------- | ---------- | ---------------- |
| 1         | Melnik     | Khreschatyk 1    |
| 2         | Shevchenko | Pool 2           |
| 3         | Kovalenko  | Computerna 3     |

##### Orders Table

| order_number | order_date | client_id |
| ------------ | ---------- | --------- |
| 101          | 2023-03-15 | 1         |
| 102          | 2023-03-16 | 2         |
| 103          | 2023-03-17 | 3         |

##### Products Table _(Optional Enhancement)_

_Recommended if products are frequently reused_

| product_id | product_name |
| ---------- | ------------ |
| 1          | Laptop       |
| 2          | Mouse        |
| 3          | Printer      |

##### OrderDetails Table _(Enhanced Version)_

| order_number | product_id | quantity |
| ------------ | ---------- | -------- |
| 101          | 1          | 3        |
| 101          | 2          | 2        |
| 102          | 3          | 1        |
| 103          | 2          | 4        |

---

### 📋 Summary

✅ **Achieved Normalization Goals:**

-   **1NF**: Eliminated composite values
-   **2NF**: Removed partial dependencies
-   **3NF**: Eliminated transitive dependencies

🎯 **Benefits:**

-   Reduced data redundancy
-   Improved data integrity
-   Better maintainability
-   Optimized storage efficiency

## 🤝 Contributing

This is a homework project for the GoIT React course. If you're also a student working on similar exercises, feel free to use this as a reference, but make sure to understand the concepts and implement your own solution.

## 📄 License

This project is created for educational purposes as part of the GoIT React course curriculum.
