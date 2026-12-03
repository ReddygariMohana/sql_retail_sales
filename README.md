# Retail Sales Analysis DB

## Project Overview

**Project Title**: Retail Sales Analysis  
**Database Platform**: PostgreSQL (p1_retail_db)  
**Tools Used**: PostgreSQL, VS Code, Excel  

---

## 📖 What the Project Does

This project analyzes raw retail transaction data using PostgreSQL to uncover sales trends, customer purchasing behavior, and category performance. It covers the full analysis workflow—setting up the database, cleaning incomplete records, and writing SQL queries to answer real business questions.

**Key Capabilities:**
- **Data Cleaning:** Finds and removes rows with missing transaction, customer, or revenue values so reports stay accurate.
- **Category & Customer Insights:** Breaks down sales revenue, order volume, and average customer age across `Clothing`, `Beauty`, and `Electronics`.
- **Sales & Shift Trends:** Uses CTEs and window functions (`RANK()`) to spot top-performing months, high-value customers, and peak order times (Morning, Afternoon, and Evening shifts).

  ---

## 🎯 Why the Project Is Useful

Building reliable analytics requires more than basic `SELECT` statements. This repository serves as a practical, reproducible blueprint for analysts and developers working with relational data.

- **Data Integrity Enforcement:** Showcases defensive SQL querying to audit and cleanse raw CSV datasets before downstream aggregation.
- **Business Intelligence Translation:** Converts raw transaction logs into actionable metrics—including average order value, top-performing months, and high-value customer rankings.
- **Clean Repository Structure:** Organizes the raw dataset (`SQL - Retail Sales Analysis _utf .csv`) and full query workflow (`sales_analysis.sql`) so anyone can replicate the database locally.

---

## 📊 Key Findings & Business Insights

- **Customer Demographics**: The dataset includes customers across various age groups, with sales distributed across Clothing, Beauty, and Electronics.
- **High-Value Transactions**: Several transactions had a total sale amount greater than 1000, highlighting strong demand for premium and multi-item purchases.
- **Sales & Shift Trends**: Monthly and time-of-day analysis reveals clear variations in order volume, helping identify peak seasons and busiest shopping shifts.
- **Customer Insights**: The analysis identifies the top-spending customers and the highest-performing product categories by revenue and order count.

  ---


