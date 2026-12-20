# 🛒 Zepto E-Commerce SQL Data Analysis Project

## 📌 Project Overview

This project focuses on analyzing Zepto e-commerce inventory data using SQL and MySQL. The project explores product pricing, discounts, inventory levels, stock availability, and category-wise revenue to generate meaningful business insights.

The objective is to understand how SQL can be used to solve real-world business problems and support data-driven decision-making in the quick-commerce industry.

This project is useful for:
- 📊 Aspiring Data Analysts building their portfolios.
- 📚 Beginners learning SQL through practical projects.
- 💼 Students preparing for Data Analyst interviews.
- 🛒 Understanding e-commerce product and inventory analysis.

## 🎯 Project Objectives

- Explore product information and inventory data.
- Analyze product pricing and discount percentages.
- Identify out-of-stock products.
- Calculate estimated category-wise revenue.
- Compare product prices based on weight.
- Analyze inventory weight across different categories.
- Generate business insights using SQL queries.

## 📁 Dataset Overview

The dataset contains Zepto product inventory information.

Each row represents a product entry with details about its pricing, category, discount, weight, and stock availability.

### Dataset Columns

| Column Name | Description |
|---|---|
| sku_id | Unique product identifier |
| category | Product category |
| name | Product name |
| mrp | Maximum Retail Price |
| discountPercent | Discount percentage |
| availableQuantity | Available stock quantity |
| discountedSellingPrice | Selling price after discount |
| weightInGms | Product weight in grams |
| outOfStock | Product stock availability |
| quantity | Product package quantity |

## 🛠️ Tools & Technologies

- MySQL
- SQL
- MySQL Workbench
- Git
- GitHub

## 🔄 Project Workflow

### 1. Database & Table Creation

- Created the Zepto database table.
- Defined appropriate SQL data types.
- Used SKU ID as the primary key.
- Structured product inventory information.

### 2. Data Exploration

- Checked total number of records.
- Viewed sample product records.
- Explored product categories.
- Analyzed product pricing and discounts.
- Examined inventory and stock availability.

### 3. Data Analysis & Business Questions

The following 8 business questions were answered using SQL:

**Q1. Find the Top 10 Best-Value Products**

Identified the top 10 products offering the highest discount percentages.

**Q2. Find High-MRP Products That Are Out of Stock**

Identified products with an MRP greater than ₹300 that are currently out of stock.

**Q3. Calculate Estimated Revenue for Each Category**

Calculated estimated revenue by multiplying discounted selling price by available quantity for each category.

**Q4. Find Products with High MRP and Low Discounts**

Identified products with an MRP greater than ₹500 and a discount percentage below 10%.

**Q5. Identify the Top 5 Categories Offering the Highest Average Discounts**

Analyzed average discount percentages and identified the top five categories.

**Q6. Calculate Price Per Gram**

Calculated the price per gram for products weighing at least 100 grams to identify the best-value products.

**Q7. Group Products into Weight Categories**

Used CASE statements to classify products into:
- Low
- Medium
- Bulk

**Q8. Calculate Total Inventory Weight Per Category**

Calculated the total inventory weight for each product category using product weight and available quantity.

## 💡 SQL Concepts Used

- SELECT & DISTINCT
- WHERE Conditions
- ORDER BY
- LIMIT
- Aggregate Functions (SUM, AVG)
- GROUP BY
- CASE Statements
- ROUND()
- Mathematical Calculations
- Filtering & Sorting Data

## 📈 Key Learning Outcomes

Through this project, I gained practical experience in:

- Writing SQL queries to solve business problems.
- Analyzing e-commerce product inventory.
- Understanding product pricing and discount strategies.
- Performing category-wise revenue analysis.
- Using aggregate functions for data analysis.
- Applying conditional logic using CASE statements.
- Developing analytical and problem-solving skills.

## 📂 Project Structure

```text
Zepto-SQL-Data-Analysis/
│
├── Zepto_SQL_data_analysis.sql
└── README.md
```

## 🚀 How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/sajiya1528/Zepto-SQL-Data-Analysis.git
```

2. Open the project in MySQL Workbench.
3. Import the Zepto dataset into your database.
4. Open `Zepto_SQL_data_analysis.sql`.
5. Execute the SQL queries to explore and analyze the data.

## 👩‍💻 About Me

**Sajiya Nazir**

Aspiring Data Analyst | B.Tech Student

I am passionate about Data Analytics and continuously learning technologies like SQL, Python, Excel, Power BI, and Tableau to develop my analytical and problem-solving skills.

### 🔗 Connect With Me

- GitHub: https://github.com/sajiya1528
- LinkedIn: https://www.linkedin.com/in/sajiya-nazir1528/

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!** 🚀
