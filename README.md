# 🛍️ Online Retail Sales Dashboard

## 📌 Project Overview
This project presents an **interactive Power BI dashboard** built using an **Online Retail Sales dataset**.  
The dashboard provides meaningful insights into sales performance, customer activity, returns, and product trends.

It is designed to be **interactive, visually appealing, and easy to understand** with KPI cards, charts, and slicers.

---

## 📸 Dashboard Preview

![Online Retail Sales Dashboard](FI-3.png)

---

## 📂 Dataset Information
The dashboard is created using an **Online Retail dataset** containing transactional sales records.

### Columns Used
- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country
- TotalSales
- OrderType

---

## 🧹 Data Cleaning & Preparation
The following data preparation steps were performed before creating the dashboard:

- Converted `InvoiceDate` into proper date format
- Created `TotalSales` column using:

```text
TotalSales = Quantity * UnitPrice
```

- Created `OrderType` column to identify:
  - Sale
  - Return
- Checked missing values
- Formatted data types properly
- Prepared data for visualization

---

## 📊 Dashboard Features

### 🔹 KPI Cards
- Total Sales
- Total Orders
- Total Customers

### 🔹 Visualizations
- 📈 Monthly Sales Trend
- 🍩 Sales vs Returns
- 🌍 Country-wise Sales
- 📦 Product-wise Quantity Sold
- 📊 Product Performance Analysis

### 🔹 Interactive Filters
- Country slicer
- Date slicer

---

## 🛠️ Tools Used
- Power BI
- Power Query
- DAX / Custom Columns

---

## 🎯 Objective
The objective of this project is to transform raw retail sales data into an interactive dashboard for better business insights and decision-making.

---

## 👩‍💻 Created By
**Kashish**
