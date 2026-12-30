# Customer Shopping Behavior Analysis

End-to-end data analytics project examining customer shopping behavior across **3,900 transactions** using **Python**, **PostgreSQL**, and **Power BI**.

## Dashboard Preview
![Customer Behavior Dashboard](dashboard.png.png)

## Project Workflow
1. **Data Cleaning & Transformation (Python / Jupyter Notebook)**
   - Loaded and inspected the dataset (`customer_shopping_behavior.csv.xlsx`) in `customer_behavior_cleaning.ipynb`.
   - Standardized column names to lowercase snake_case, renamed `purchase_amount_usd` to `purchase_amount`, and created `age_group` quartiles (`Young Adult`, `Adult`, `Middle-aged`, `Senior`).
   - Loaded the cleaned table into PostgreSQL (`customer_behavior` database) using SQLAlchemy.

2. **SQL Business Analysis (PostgreSQL)**
   - Analyzed key business questions directly in SQL inside the notebook:
     - **Q11:** Revenue and average order value by season
     - **Q12:** Top 5 locations by total revenue
     - **Q13:** Payment method performance (orders, revenue, average rating)
     - **Q14:** Category revenue and subscription rate percentage

3. **Data Visualization (Power BI Desktop)**
   - Built an interactive report (`customer_behavior_dashboard.pbix`) tracking customer count, average purchase amount, review ratings, revenue by category/age group, and subscription trends.

## Tools Used
- **Python** (pandas, SQLAlchemy, psycopg2)
- **PostgreSQL** & **pgAdmin 4**
- **Power BI Desktop**
