# Sales Trend Analysis Using Aggregations
# Project Description

This project focuses on analyzing monthly revenue and order volume from an online sales dataset using SQL aggregations. The goal is to understand sales trends over time and extract actionable insights.

# Objective

Analyze monthly revenue and order volume from the Online_Sales_Data table.

Learn to use SQL functions to group, aggregate, and sort time-series data.

# Tools Used

MySQL (can also be implemented in PostgreSQL or SQLite)

SQL queries for data aggregation and analysis

# Dataset

The dataset used is Online_Sales_Data containing details of online transactions.

# Columns in Online_Sales_Data:

order_id – Unique transaction ID

order_date – Date of the order

product_category – Category of the product

product_name – Name of the product

units_sold – Number of units sold

unit_price – Price per unit

amount – Total revenue per line item

region – Region of sale

payment_method – Payment type

# SQL Query

SELECT
    YEAR(order_date) AS year,
    MONTH(order_date) AS month,
    SUM(amount) AS monthly_revenue,
    COUNT(DISTINCT order_id) AS order_volume
FROM Online_Sales_Data
WHERE order_date IS NOT NULL
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY YEAR(order_date), MONTH(order_date);

# Results

| year | month | monthly_revenue | order_volume |
| ---- | ----- | --------------- | ------------ |
| 2025 | 11    | 80567.85        | 240          |


Note: The result shows total revenue and order volume aggregated by month. Ensure that order_date is stored as DATE type to get correct month/year extraction.

# Summary

Total revenue for the dataset: 80,567.85

Total order volume: 240

Issue: Month/year extraction returned NULL in some cases, likely due to order_date being stored as a string.

Recommendation: Convert order_date to proper DATE format (YYYY-MM-DD) to accurately analyze monthly trends.

# Outcome

Learned how to group and aggregate data by month and year.

Gained insights into monthly sales trends and order volumes.

Strengthened SQL skills for real-world sales analysis tasks.
