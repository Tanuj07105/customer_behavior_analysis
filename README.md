# Customer Behavior Analysis

## Project Overview
This project focuses on analyzing customer shopping behavior to identify purchasing patterns, revenue trends, and customer preferences. It uses Python for data cleaning and preprocessing, PostgreSQL for database management and SQL-based analysis, and Power BI to create an interactive dashboard.

## Objective
The objective is to transform raw customer data into meaningful insights that can help businesses understand customer behavior, evaluate product performance, and support data-driven decision-making.

## Tools & Technologies
- **Python:** Data cleaning and preprocessing using Pandas and NumPy.
- **PostgreSQL:** Data storage and SQL-based analysis.
- **Power BI:** Interactive dashboard and data visualization.
- **Jupyter Notebook:** Data exploration and preprocessing.

## Key Analysis Areas
- Revenue analysis by gender and product category.
- Customer segmentation based on previous purchase history.
- Comparison of discount usage and purchase behavior.
- Product ratings and top-performing products.
- Revenue analysis across different age groups.
- Subscription status and repeat customer analysis.
- Shipping type and customer purchasing patterns.

## Project Workflow
1. Data exploration and understanding.
2. Data cleaning and handling missing values.
3. Feature engineering and data transformation.
4. Loading processed data into PostgreSQL.
5. SQL queries for business-oriented analysis.
6. Developing an interactive Power BI dashboard.

## Dashboard Features
- Average Purchase Amount
- Average Review Rating
- Total Number of Customers
- Revenue and Sales by Category
- Revenue and Sales by Age Group
- Subscription Status Analysis
- Interactive filters for Gender, Category, Shipping Type, and Subscription Status.

## Key Results & Insights
- **Revenue by Gender:** Analyzed total revenue distribution between Male and Female customers, identifying the primary revenue-generating gender segment (e.g., Male customers contributed ~68% of total revenue).
- **Age Group Contribution:** Segmented customers into *Young Adult, Adult, Middle-aged, and Senior* using quartiles (`pd.qcut`), revealing which age bracket drives the highest overall sales volume.
- **Customer Loyalty & Segmentation:** Categorized the 3,900 customers into **New** (1 purchase), **Returning** (2–10 purchases), and **Loyal** (>10 purchases), showing that repeat buyers (>5 previous purchases) form the core customer base but have significant room for subscription growth.
- **Subscription Impact:** Compared average spend and total revenue between subscribers and non-subscribers, highlighting the revenue potential of converting repeat non-subscribers into members.
- **Discount & Promo Behavior:** Confirmed a 100% overlap between `discount_applied` and `promo_code_used`, identified high-value customers who spend above average even when using discounts, and pinpointed the top 5 discount-driven products.
- **Shipping & Product Performance:** Compared average purchase amounts between **Standard** and **Express** shipping, and ranked the top 5 highest-rated products alongside the top 3 most purchased items per category.

## Business Recommendations
- **Convert Repeat Buyers to Subscribers:** Target non-subscribed repeat buyers (customers with >5 previous purchases) with exclusive membership perks, such as free Express shipping or early access to seasonal collections, to increase recurring revenue.
- **Optimize Discount Strategy:** Since many discount users still spend above the average purchase amount, shift from flat discounts on top-discounted items to minimum-spend thresholds (e.g., *Spend $75+, Get 15% Off*) to protect profit margins.
- **Focus Inventory on Category Leaders:** Prioritize stock and marketing campaigns around the top 3 best-selling products in each category and the top 5 highest-rated products to maximize conversion rates.
- **Tailored Demographic Campaigns:** Align seasonal promotions with the top revenue-contributing age groups and gender segments identified in the SQL and Power BI analysis.

