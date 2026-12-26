# 🛒 Retail Sales Analysis Using SQL

## 📌 Project Overview
This project focuses on analyzing retail sales data using Microsoft SQL Server (SSMS). The main objective is to clean raw sales data, perform exploratory data analysis, and generate meaningful business insights to understand customer purchasing behavior, sales performance, and product category trends.

## 🎯 Project Objectives
- Clean and prepare raw retail sales data.
- Identify and handle missing (NULL) values.
- Explore customer and transaction data.
- Analyze sales performance across different product categories.
- Identify top-performing customers.
- Understand purchasing patterns based on gender and time of purchase.
- Identify the best-performing sales months.

## 🛠️ Tools & Technologies
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- SQL

## 📂 Dataset Information

**Table Name:** `Retail_dat`

The dataset contains the following columns:

| Column Name | Description |
|---|---|
| transactions_id | Unique transaction ID |
| sale_date | Date of transaction |
| sale_time | Time of transaction |
| customer_id | Unique customer ID |
| gender | Customer gender |
| age | Customer age |
| category | Product category |
| quantiy | Quantity purchased |
| price_per_unit | Price per unit |
| cogs | Cost of goods sold |
| total_sale | Total sales amount |

## 🧹 1. Data Cleaning
- Checked the dataset for missing (NULL) values.
- Identified records containing NULL values.
- Removed incomplete records to prepare clean data for analysis.
- Verified the remaining number of records after cleaning.

**Records after cleaning:** 1,997

## 🔍 2. Data Exploration
Performed initial data exploration to understand the dataset:

- Total sales transactions: 1,997
- Unique customers: 155
- Unique product categories: 3
- Product categories: Clothing, Beauty, Electronics

## 📊 3. Business Analysis & SQL Queries

The project answers the following business questions:

1. Retrieve all sales transactions for a specific date.
2. Find clothing transactions with quantity greater than 4 in November 2022.
3. Calculate total sales and total orders for each category.
4. Calculate the average age of customers purchasing Beauty products.
5. Identify transactions with total sales greater than 1,000.
6. Analyze total transactions by gender and product category.
7. Identify the best-performing sales month in each year based on average transaction value.
8. Find the top 5 customers based on total sales.
9. Calculate the number of unique customers in each category.
10. Classify sales transactions into Morning, Afternoon, and Evening shifts.

## 💡 Key SQL Concepts Used

- SELECT, WHERE, ORDER BY
- DELETE, IS NULL
- COUNT(), SUM(), AVG()
- DISTINCT
- GROUP BY, HAVING
- BETWEEN
- YEAR(), MONTH(), DATEPART()
- CASE WHEN
- Common Table Expressions (CTE)
- Window Functions
- RANK()
- PARTITION BY
- Aggregate Functions

## 📈 Business Insights
- Identified the total number of transactions and unique customers.
- Analyzed revenue performance across product categories.
- Evaluated customer purchasing behavior.
- Identified high-value customers based on total sales.
- Compared sales transactions across gender and product categories.
- Analyzed purchasing patterns based on time of day.
- Identified the best-performing months based on average transaction value.

## 🚀 Project Outcome
This project helped develop practical SQL skills by solving real-world retail business problems. It demonstrates the ability to clean raw data, perform data exploration, write analytical SQL queries, and translate business questions into meaningful insights.

## 👨‍💻 Author
**Akash Maurya**

Aspiring Data Analyst | SQL | Python | Power BI | Pyspark | Azure 

