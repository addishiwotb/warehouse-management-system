# warehouse-management-system
# 🏭 Warehouse Management System (MySQL)

![MySQL](https://img.shields.io/badge/Database-MySQL-blue)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Project Overview

This Warehouse Management System is a relational database project developed using MySQL. It is designed to efficiently manage warehouse operations by tracking products, suppliers, customers, warehouses, inventory, purchase orders, sales orders, and stock movements.

The project demonstrates database design principles including normalization, primary and foreign keys, one-to-many relationships, SQL queries, joins, filtering, aggregation, and inventory management.

---

## 🚀 Features

- Product Management
- Category Management
- Supplier Management
- Customer Management
- Employee Management
- Warehouse Management
- Inventory Tracking
- Purchase Order Management
- Sales Order Management
- Stock Movement Tracking
- SQL Reporting Queries

---

## 🗂️ Database Structure

The database contains the following tables:

- Category
- Supplier
- Product
- Warehouse
- Employee
- Customer
- Inventory
- PurchaseOrder
- PurchaseOrderDetail
- SalesOrder
- SalesOrderDetail
- StockMovement

---

## 🏗️ Entity Relationship Diagram

![ER Diagram]<img width="1536" height="1024" alt="er diagram" src="https://github.com/user-attachments/assets/123d9dd9-e9a1-477b-b5cd-808bdfd02c06" />


---

## 📷 Project Screenshots

### Database Tables

![Tables] <img width="1909" height="958" alt="image" src="https://github.com/user-attachments/assets/3bcab3f6-003a-443e-9c63-072fbc9b3160" />


### SQL Queries

![Queries] <img width="1161" height="529" alt="image" src="https://github.com/user-attachments/assets/2fb51ca7-e825-48f9-9604-6f6ed4cd7519" />

<img width="1123" height="507" alt="image" src="https://github.com/user-attachments/assets/eb567c47-92ef-47a0-a14b-13b6bb82b0cf" />
<img width="1111" height="525" alt="image" src="https://github.com/user-attachments/assets/5a633798-6610-47b6-9347-dfe0548a3ec9" />
<img width="1144" height="496" alt="image" src="https://github.com/user-attachments/assets/30f80f7c-fb33-4e55-95fd-cf90fa69acd1" />



### MySQL Workbench

![Workbench]<img width="1900" height="1002" alt="image" src="https://github.com/user-attachments/assets/1a121398-c2bf-4ce8-82b8-2867898be711" />


---

## 🛠️ Technologies Used

- MySQL
- MySQL Workbench
- SQL
- Excel (Sample Data)

---

## 📁 Project Structure
Warehouse-Management-System/
│
├── Database/
│   ├── 01_Create_Database.sql
│   ├── 02_Create_Tables.sql
│   ├── 03_Insert_Data.sql
│   ├── 04_Queries.sql
│
├── ER_Diagram/
│   └── Warehouse_ER_Diagram.png
│
├── Screenshots/
│   ├── database_tables.png
│   ├── sql_queries.png
│   └── mysql_workbench.png
│
├── Sample_Data/
│   ├── Product.xlsx
│   ├── Customer.xlsx
│   ├── Supplier.xlsx
│   └── Inventory.xlsx
│
└── README.md

---

## 📊 Example SQL Queries

### Products that need restocking
SELECT *
FROM Product
WHERE StockQuantity <= ReorderLevel;

### Current inventory by warehouse
SELECT
WarehouseName,
ProductName,
Quantity
FROM Inventory
JOIN Warehouse
ON Inventory.WarehouseID = Warehouse.WarehouseID
JOIN Product
ON Inventory.ProductID = Product.ProductID;

### Top 5 Best Selling Products
SELECT
ProductName,
SUM(Quantity) AS TotalSold
FROM SalesOrderDetail
JOIN Product
ON SalesOrderDetail.ProductID = Product.ProductID
GROUP BY ProductName
ORDER BY TotalSold DESC
LIMIT 5;

---

## 🎯 Learning Outcomes

This project strengthened my understanding of:

- Relational Database Design
- ER Diagrams
- Primary Keys
- Foreign Keys
- One-to-Many Relationships
- SQL Joins
- Aggregate Functions
- Inventory Management
- Data Manipulation Language (DML)

---

## 👩‍💻 Author

Addishiwot Berhanu 
data & Business Intelligence analyst | AI Automation Specialist passionate about building data driven solutions using SQL, Power BI, Excel, and AI technologies.

---

⭐ If you found this project interesting, feel free to star the repository.
