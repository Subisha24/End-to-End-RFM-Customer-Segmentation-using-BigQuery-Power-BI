# End-to-End-RFM-Customer-Segmentation-using-BigQuery and Power BI

## 🚀 Project Overview
This project presents a complete **end-to-end data analytics workflow** focused on **customer segmentation using RFM analysis (Recency, Frequency, Monetary).**

The goal is to analyse transactional data and classify customers into meaningful segments.

The project follows an industry-standard approach:  

**•	BigQuery (SQL)** → Data cleaning, transformation, and RFM computation

**•	Power BI** → Dashboard and visualization

This architecture ensures scalability, performance, and real-world applicability.

## 📁 Dataset Summary

The dataset consists of **monthly sales transaction tables** combined into a unified dataset.

**Data Includes:**

•	🧾 Order Transactions

•	👥 CustomerID

•	📅 OrderDate

•	💰 OrderValue

**Key Step:**

All monthly datasets were appended into a single table:

CREATE OR REPLACE TABLE sales_2025 AS
SELECT * FROM sales202501

UNION ALL

...

SELECT * FROM sales202512;

This ensures a **complete yearly transactional dataset** for analysis.

## 🔍 Exploratory Data Analysis (EDA)

EDA was performed using SQL in BigQuery to understand customer behaviour and transaction patterns.

**Key Checks:**

•	Data consistency across months

•	Distribution of orders and revenue

•	Customer activity trends

**Observations:**

•	Customers vary widely in purchase behaviour

•	Some customers contribute significantly more revenue

•	Time-based trends influence purchasing

## 🧠 Data Analysis using BigQuery (RFM Model)

The core of the project is **RFM Analysis**, which evaluates customers based on:

**• Recency (R)** → How recently a customer made a purchase

**•	Frequency (F)** → How often they purchase

**•	Monetary (M)** → How much they spend

### ⚙️ Step 1: Create Unified Dataset

All monthly sales tables are combined using UNION ALL.

### ⚙️ Step 2: Calculate RFM Metrics

•	Recency = Days since last purchase

•	Frequency = Number of transactions

•	Monetary = Total spend

Ranks are assigned using window functions:

•	Low recency → better rank

•	High frequency → better rank

•	High monetary → better rank

### ⚙️ Step 3: Assign RFM Scores (Deciles)

Customers are scored using NTILE(10):

•	Score range: **1 (worst) → 10 (best)**

NTILE(10) OVER(ORDER BY r_rank DESC) AS r_score

### ⚙️ Step 4: Calculate Total RFM Score

A combined score is calculated:

rfm_total_score = r_score + f_score + m_score

### ⚙️ Step 5: Customer Segmentation

Customers are categorized into segments:

## 📊 RFM Customer Segmentation

| RFM Score Range | Customer Segment        |
|-----------------|------------------------|
| 28+             | Champions              |
| 24–27           | Loyal VIPs             |
| 20–23           | Potential Loyalists    |
| 16–19           | Promising              |
| 12–15           | Engaged                |
| 8–11            | Requires Attention     |
| 4–7             | At Risk                |
| <4              | Lost/Inactive          |

This final dataset is stored as a **BI-ready table**.

## 📊 Dashboard in Power BI

Power BI is used to visualize RFM insights and customer segments.

### Dashboard Features:

•	📌 KPI Cards:

       o	Total Customers
       
•	📊 Visualizations:

        o	Customer segments distribution

        o	Revenue by segment

### Design Approach:

•	Minimal and insight-driven

•	No heavy transformations in Power BI

•	Direct connection to BigQuery

## 💡 Business Recommendations

**1. Retain Champions**

•	Offer exclusive rewards and loyalty programs

•	Focus on long-term engagement

**2. Nurture Potential Loyalists**
   
•	Target with personalized campaigns

•	Encourage repeat purchases

**3. Re-engage At-Risk Customers**
   
•	Provide discounts or reactivation offers

•	Identify reasons for churn

**4. Reduce Customer Churn**
   
•	Monitor customers with high recency (inactive)

•	Take proactive engagement steps

**5. Increase Revenue**
    
•	Upsell high-frequency customers

•	Promote premium products to high-monetary customers

## 🛠 Tools & Technologies

•	Google BigQuery – Data processing and RFM computation

•	SQL – Data transformation and analysis

•	Power BI – Dashboard and reporting











