# 📊 Superstore Sales & Profitability Analysis | Power BI

## 📌 Project Overview

This project focuses on analyzing Superstore sales data using Microsoft Power BI to understand business performance, profitability, customer purchasing patterns, product performance, and regional sales trends.

An interactive three-page dashboard was developed to transform raw sales data into meaningful business insights and support data-driven decision-making.

## 🎯 Business Objectives

- Analyze overall sales and profit performance.
- Identify top-performing product categories and subcategories.
- Understand customer segment contributions.
- Evaluate regional sales and profitability.
- Analyze the relationship between discounts and profit.
- Monitor monthly sales trends and year-over-year growth.
- Evaluate shipping modes and shipping duration.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- Data Cleaning & Transformation
- Data Modelling

## 📂 Dataset Information

The dataset contains Superstore transactional sales information with 21 columns.

| Category | Columns |
|---|---|
| Order Information | Row ID, Order ID, Order Date, Ship Date |
| Customer Information | Customer ID, Customer Name, Segment |
| Location Information | Country, City, State, Postal Code, Region |
| Product Information | Product ID, Category, Sub-Category, Product Name |
| Sales Information | Sales, Quantity, Discount, Profit |
| Shipping Information | Ship Mode |

## 🔄 Project Workflow

### 1. Data Cleaning & Transformation
- Imported the dataset into Power BI.
- Checked duplicate records and missing values.
- Removed unnecessary spaces from text columns.
- Corrected column data types.
- Performed data quality checks using Power Query.

### 2. Data Modelling
- Created a separate Date Table using DAX.
- Added Year, Month, Quarter, and Year-Month columns.
- Established a relationship between the Date Table and Superstore sales data.
- Marked the Date Table for time intelligence calculations.

### 3. DAX Measures

Created DAX measures to calculate:

- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Total Products
- Total Quantity
- Profit Margin
- Average Order Value (AOV)
- Sales per Customer
- Average Discount
- Average Shipping Days
- Previous Year Sales
- Sales Growth
- Previous Year Profit
- Profit Growth

### 4. Dashboard Development

Developed three interactive dashboard pages.

**Page 1: Sales Overview**
- Key Performance Indicators (KPIs)
- Monthly Sales Trend
- Sales by Product Category
- Profit by Region
- Sales by Customer Segment
- Top 10 Products by Sales

**Page 2: Product & Customer Analysis**
- Sales by Subcategory
- Profit by Subcategory
- Top 10 Customers
- Customer Segment Contribution
- Discount vs Profit Analysis
- Quantity by Category

**Page 3: Regional & Shipping Analysis**
- Top 10 States by Sales
- Profit by Region
- Orders by Shipping Mode
- Average Shipping Days by Ship Mode
- Top 10 Cities by Sales

## 📈 Key Business Questions

This project explores the following business questions:

1. Which product category generates the highest sales?
2. Which category contributes the highest profit?
3. Which region performs best in terms of profitability?
4. Which products or subcategories generate losses?
5. Which customer segment contributes the most revenue?
6. Who are the top 10 customers by sales?
7. How are discounts associated with profitability?
8. Which states and cities generate the highest sales?
9. Which shipping mode is most frequently used?
10. How do sales change over time?

## 🎛️ Dashboard Interactivity

The dashboard includes interactive slicers for:

- Order Year
- Region
- Category
- Customer Segment
- Shipping Mode

Users can filter and explore business performance across different dimensions.

## 💡 Business Value

The analysis helps businesses:

- Understand sales and profitability performance.
- Identify high-performing and low-performing products.
- Evaluate regional business performance.
- Understand customer segment contributions.
- Examine discount patterns and their relationship with profitability.
- Monitor shipping operations and order processing duration.

## 📁 Project Structure

```text
Superstore-Sales-Analysis/
│
├── Dashboard/
│   ├── Sales_Overview.png
│   ├── Product_Customer_Analysis.png
│   └── Regional_Shipping_Analysis.png
│
├── PowerBI/
│   └── Superstore_Sales_Analysis.pbix
│
└── README.md
```

## 👨‍💻 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modelling
- DAX Calculations
- Time Intelligence
- KPI Development
- Interactive Dashboard Design
- Business Analysis
- Data Visualization

## 👤 Author

**Shivraj Gore**

Aspiring Data Analyst

**Technical Skills:** Excel | SQL | Python | Power BI

- GitHub: https://github.com/meranaamshivraj
- LinkedIn: https://www.linkedin.com/in/shivraj-gore-0459873b2/

---

⭐ If you find this project useful, feel free to explore the repository!
