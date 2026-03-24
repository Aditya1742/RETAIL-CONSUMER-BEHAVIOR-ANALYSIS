# RETAIL-CONSUMER-BEHAVIOR-ANALYSIS
Customer Shopping Behavior Analysis
📌 Project Overview

This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories. The goal is to extract meaningful insights into customer spending patterns, preferences, and segmentation to support data-driven business decisions.

📊 Dataset Summary
Total Rows: 3,900
Total Columns: 18
Key Features:
Customer Demographics: Age, Gender, Location, Subscription Status
Purchase Details: Item Purchased, Category, Purchase Amount, Season, Size, Color
Behavioral Data: Discount Applied, Promo Code Used, Frequency, Review Rating, Shipping Type
Missing Values: 37 values in Review Rating column
🧹 Data Preprocessing (Python)
Data loaded using pandas
Performed exploratory analysis (df.info(), df.describe())
Handled missing values using median imputation
Renamed columns to snake_case
Feature Engineering:
Created age_group
Created purchase_frequency_days
Removed redundant column (promo_code_used)
Connected Python to PostgreSQL and stored cleaned data
🗄️ Database Integration
Used SQLAlchemy + PostgreSQL
Loaded processed dataset into database
Enabled SQL-based business analysis
📈 SQL Analysis (Key Insights)

Performed business-focused queries:

Revenue comparison by gender
High-spending customers using discounts
Top 5 products by rating
Shipping type vs average purchase
Subscribers vs non-subscribers analysis
Discount-dependent products
Customer segmentation (New, Returning, Loyal)
Top products per category
Repeat buyers vs subscription behavior
Revenue by age group
📊 Power BI Dashboard
Built an interactive dashboard for visualization
Key metrics:
Total Customers: 3.9K
Average Purchase: $59.76
Average Rating: 3.75
Visuals include:
Revenue by category
Sales by age group
Subscription distribution
