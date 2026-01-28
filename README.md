📊 Customer Behavior Analysis – End-to-End Data Analytics Project
📌 Overview

This project showcases an end-to-end Data Analytics workflow using real-world customer shopping data.
The objective is to analyze customer behavior, uncover patterns, and deliver actionable business insights through Python analysis, SQL querying, and an interactive Power BI dashboard.

The project demonstrates strong skills in data cleaning, exploratory data analysis (EDA), SQL, dashboarding, and reporting, making it suitable for Data Analyst roles.

📂 Dataset

File: customer_shopping_behavior.csv

Contains customer-level shopping data such as:

Demographics

Purchase behavior

Transaction details

Spending patterns

The dataset is first analyzed using Python and then stored in PostgreSQL for SQL-based analysis.

🛠️ Tools & Technologies

Python

Pandas, NumPy

Matplotlib / Seaborn

PostgreSQL

SQL querying and analysis

Power BI

Interactive dashboards and KPIs

Gamma

Business-style presentation (PPT)

Jupyter Notebook

Python EDA and preprocessing

🔄 Project Workflow
1️⃣ Data Loading (Python)

Loaded the CSV dataset using Pandas

Verified schema, data types, and structure

2️⃣ Data Cleaning

Handled missing values

Removed duplicates

Standardized column names

Corrected inconsistent data types

3️⃣ Exploratory Data Analysis (EDA)

Customer purchase patterns

Spending distribution analysis

Category-wise and demographic analysis

Identified trends and anomalies

📁 Notebook: Customer_Behavior_Analysis.ipynb

4️⃣ SQL Analysis (PostgreSQL)

Cleaned data loaded into PostgreSQL

SQL queries written to answer business questions

📁 SQL File: customer_behavior_sql_queries.sql

🔹 Sample SQL Queries
-- Total revenue by customer segment
SELECT customer_segment, SUM(purchase_amount) AS total_revenue
FROM customer_behavior
GROUP BY customer_segment;
-- Repeat customers analysis
SELECT customer_id, COUNT(order_id) AS total_orders
FROM customer_behavior
GROUP BY customer_id
HAVING COUNT(order_id) > 5;
-- Monthly sales trend
SELECT DATE_TRUNC('month', purchase_date) AS month,
       SUM(purchase_amount) AS monthly_sales
FROM customer_behavior
GROUP BY month
ORDER BY month;
5️⃣ Power BI Dashboard

Connected Power BI directly to PostgreSQL

Built an interactive dashboard with:

Revenue KPIs

Customer segmentation

Purchase trends

Category-wise insights

Filters added for dynamic analysis

📁 Power BI File: Customer_behaviour_analysis.pbix

6️⃣ Reporting & Presentation

Created a professional business report using Gamma

Converted technical findings into:

Clear insights

Visual storytelling

Executive-ready conclusions

📊 Dashboard Insights

Identified high-value customer segments

Observed repeat purchase behavior

Analyzed category-wise revenue contribution

Discovered seasonal and monthly trends

▶️ How to Run the Project

Clone the repository

Install required Python libraries:

pip install pandas numpy matplotlib seaborn psycopg2

Run the Jupyter Notebook for EDA and data cleaning

Load cleaned data into PostgreSQL

Execute SQL queries from customer_behavior_sql_queries.sql

Open Customer_behaviour_analysis.pbix in Power BI and refresh data

Review the final presentation created using Gamma

✅ Key Skills Demonstrated

Data Cleaning & EDA

SQL (PostgreSQL)

Business-oriented analysis

Power BI dashboard development

Data storytelling & reporting

End-to-end analytics pipeline

🎯 Project Outcome

This project demonstrates the ability to:

Work with structured datasets

Translate raw data into insights

Use SQL for business questions

Communicate findings through dashboards and presentations
