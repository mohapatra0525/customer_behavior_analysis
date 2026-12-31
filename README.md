# Customer Shopping Behavior Analysis

## Overview
An end-to-end data analytics project examining **3,900 retail customer transactions** to uncover revenue drivers, product performance, spending habits, and subscription opportunities. The project demonstrates a complete analytics workflow—from data cleaning and exploratory data analysis (EDA) in Python, to business querying in MySQL, and interactive visualization in Power BI.

## Dataset
* **Records:** 3,900 customer transactions (`customer.csv`)
* **Key Attributes:** Customer demographics (age, gender), product details (item purchased, category, size, color), purchase metrics (purchase amount, review rating, frequency of purchases), shipping type, discount/promo code usage, and subscription status.

## Tools & Technologies
* **Python:** Pandas, NumPy (Data loading, cleaning, and EDA in Jupyter Notebook)
* **Database:** MySQL (Data storage and 10 business analysis queries)
* **Visualization:** Power BI (Interactive dashboard)

## Project Steps
1. **Data Loading & Cleaning (Python):** Loaded the raw dataset in Jupyter Notebook, handled missing values, standardized column names, mapped purchase frequencies to numerical days, and exported the cleaned dataset.
2. **Exploratory Data Analysis (Python):** Inspected distributions, checked for anomalies/redundant columns, and verified data readiness for SQL loading.
3. **SQL Analysis (MySQL):** Loaded all 3,900 records into `customer_db.customer` and ran 10 business queries using aggregations, subqueries, CTEs, and window functions (`ROW_NUMBER()`) to answer key revenue, discounting, and customer segmentation questions.
4. **Dashboarding (Power BI):** Connected Power BI directly to MySQL and built an interactive single-page dashboard featuring KPI cards, category/age-group breakdowns, and dynamic slicers.

## Power BI Dashboard

<img width="638" height="356" alt="customer_dashboard" src="https://github.com/user-attachments/assets/e56de5c6-f707-4beb-92f4-71250c7c4158" />


The interactive dashboard highlights core business metrics and allows filtering by key customer segments:
* **KPI Cards:** `3.9K` Total Customers | `$59.76` Average Purchase Amount | `3.75` Average Review Rating
* **Visuals:**
  * % of Customers by Subscription Status (Donut chart)
  * Revenue by Category & Sales by Category (Column charts)
  * Revenue by Age Group & Sales by Age Group (Bar charts)
* **Interactive Slicers:** Subscription Status, Gender, Category (`Accessories`, `Clothing`, `Footwear`, `Outerwear`), and Shipping Type (`2-Day Shipping`, `Express`, `Free Shipping`, `Next Day Air`, `Standard`, `Store Pickup`)

## Key Results & Insights
* **Subscription Gap:** Only **27%** of customers are subscribed (**73%** non-subscribers), pointing to a strong opportunity for targeted loyalty and subscription campaigns.
* **Top Categories:** **Clothing** leads both revenue (~$100K+) and sales volume, followed by **Accessories**, **Footwear**, and **Outerwear**.
* **Top Age Segments:** **Young Adults** generate the highest revenue (~$62K+) and sales volume, followed closely by **Middle-aged** customers.

## How to Run This Project
1. **Clone or download the repository:**
   ```bash
   git clone [https://github.com/mohapatra0525/customer_behavior_analysis.git](https://github.com/mohapatra0525/customer_behavior_analysis.git)
