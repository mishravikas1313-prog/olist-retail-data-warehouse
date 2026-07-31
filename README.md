# 🛒 Olist Retail Data Warehouse

An end-to-end **Retail Data Warehouse** project built using the **Olist Brazilian E-Commerce Dataset** on **Databricks SQL**.

This project demonstrates the complete data warehousing lifecycle—from raw data ingestion to dimensional modeling and business analytics using a Star Schema architecture.

---

## 📌 Project Overview

The objective of this project is to transform raw e-commerce data into an optimized analytical warehouse that supports efficient business reporting and decision-making.

The project follows a layered warehouse architecture:

- Raw Layer
- Staging Layer
- Core Layer
- Dimension Tables
- Fact Tables
- Business Analytics

---

# 🛠️ Tech Stack

- Databricks SQL
- SQL
- Dimensional Data Modeling
- Star Schema
- ETL Concepts
- Data Warehousing

---

# 📂 Project Structure

```text
olist-retail-data-warehouse
│
├── diagrams
│   ├── Architecture.png
│   ├── schema.png
│   └── Star_Schema.png
│
├── docs
│   ├── business_questions.md
│   ├── delivery_performance.png
│   ├── payment_method_analysis.png
│   └── top_sellers.png
│
└── notebooks
    └── olist datawarehouse project.ipynb
```

---

# 🏗️ Data Warehouse Architecture

The warehouse follows a three-layer architecture.

```
CSV Files
        │
        ▼
Raw Layer
        │
        ▼
Staging Layer
(Data Cleaning, Validation, Transformation)
        │
        ▼
Core Layer
        │
        ▼
Dimension Tables + Fact Tables
        │
        ▼
Business Analytics
```

Architecture Diagram

![Architecture](diagrams/Architecture.png)

---

# ⭐ Star Schema

The warehouse is modeled using a Star Schema to improve analytical query performance.

### Dimension Tables

- dim_customer
- dim_products
- dim_seller
- dim_order
- dim_date

### Fact Tables

- fact_sales
- fact_payments

Star Schema Diagram

![Star Schema](diagrams/Star_Schema.png)

---

# 📊 Data Warehouse Layers

## 1️⃣ Raw Layer

Stores the original Olist dataset without any business transformation.

---

## 2️⃣ Staging Layer

The staging layer performs:

- Data Cleaning
- Data Validation
- Data Type Conversion
- Data Transformation

---

## 3️⃣ Core Layer

The core layer contains the analytical warehouse built using dimensions and fact tables.

---

# 📅 Dimension Tables

| Dimension | Description |
|-----------|-------------|
| dim_customer | Customer information |
| dim_products | Product information and English category |
| dim_seller | Seller information |
| dim_order | Order information |
| dim_date | Calendar dimension for analytical reporting |

---

# 📈 Fact Tables

## fact_sales

**Grain**

> One row represents one order item.

Measures:

- Price
- Freight Value

Date Keys

- Purchase Date
- Approved Date
- Shipping Limit Date
- Carrier Date
- Delivered Date
- Estimated Delivery Date

---

## fact_payments

**Grain**

> One row represents one payment transaction.

Measures

- Payment Value

Attributes

- Payment Type
- Payment Installments

---

# 📊 Business Analysis

The warehouse supports analytical queries such as:

- Monthly Sales Trend
- Top Selling Products
- Top Customers
- Revenue by State
- Revenue by Product Category
- Payment Method Analysis
- Average Installments
- Delivery Performance
- Top Sellers

Detailed business questions are available in:

```
docs/business_questions.md
```

Sample outputs are included in the **docs** folder.

---

# 📖 Notebook

Complete implementation is available in:

```
notebooks/olist datawarehouse project.ipynb
```

The notebook includes:

- Database Creation
- Data Loading
- ETL Process
- Data Transformation
- Dimension Creation
- Fact Table Creation
- Business Analysis Queries

---

# 📚 Dataset

Dataset used:

**Olist Brazilian E-Commerce Dataset**

Tables used:

- Customers
- Orders
- Order Items
- Order Payments
- Order Reviews
- Products
- Sellers
- Geolocation
- Product Category Translation

---

# 🚀 Key Concepts Implemented

- ETL Workflow
- Data Warehousing
- OLTP vs OLAP
- Star Schema
- Fact & Dimension Modeling
- Surrogate Keys
- Data Transformation
- Date Dimension
- Business Analytics
- Databricks SQL

---

# 📷 Project Diagrams

Architecture

![Architecture](diagrams/Architecture.png)

Raw Schema

![Schema](diagrams/schema.png)

Star Schema

![Star Schema](diagrams/Star_Schema.png)

---

# 👨‍💻 Author

**Vikas Mishra**

Aspiring Data Engineer | SQL | Data Warehousing | Databricks
