# Customer Purchase Behavior and Segmentation Analysis in Retail using Python, MYSQL and Power BI

## 📌 Project Overview

This project focuses on analyzing customer purchase behavior and identifying customer segments to uncover meaningful business insights from retail transaction data.

Using **Python, MySQL, and Power BI**, the project explores customer demographics, purchasing patterns, product preferences, revenue distribution, discount usage, shipping preferences, and subscription behavior.

The objective is to transform raw retail data into actionable insights that can support data-driven decisions in customer targeting, marketing strategies, loyalty programs, and revenue optimization.

## 🎯 Business Objectives

- Analyze customer purchasing patterns and spending behavior.
- Understand revenue contribution across different customer segments.
- Evaluate subscription behavior and customer loyalty.
- Identify top-performing and highly rated products.
- Examine discount usage and shipping preferences.
- Develop an interactive dashboard to communicate business insights.

## 📊 Dataset Overview

The dataset contains **3,900 purchase records and 18 columns**, covering three major areas:

- **Customer Demographics:** Age, Gender, Location, Subscription Status.
- **Purchase Details:** Item Purchased, Category, Purchase Amount, Season, Size, Color.
- **Shopping Behavior:** Discount Applied, Previous Purchases, Purchase Frequency, Review Rating, Shipping Type.

**Data Quality:** 37 missing values were identified in the Review Rating column and handled during data preprocessing.

## 🛠️ Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data exploration and preprocessing |
| Pandas | Data cleaning and manipulation |
| MySQL | Database management and business analysis |
| SQL | Querying, aggregations and customer segmentation |
| Power BI | Interactive dashboards and data visualization |
| Jupyter Notebook | Python development and analysis |

## ⚙️ Project Workflow

### 1. Data Exploration & Cleaning – Python
- Loaded and explored the dataset using Pandas.
- Examined data structure, data types, and summary statistics.
- Handled missing review ratings using category-wise median values.
- Standardized column names into snake_case format.
- Removed redundant columns.
- Created new features such as age_group and purchase_frequency_days.

### 2. Database Integration – MySQL
- Connected Python with MySQL.
- Loaded the cleaned dataset into the MySQL database.
- Structured data for SQL-based business analysis.

### 3. Business Analysis – SQL
Performed SQL analysis to answer 10 business questions related to:

- Revenue analysis by gender and age group.
- Customer segmentation based on purchase history.
- Subscriber vs. non-subscriber spending behavior.
- Repeat purchase patterns and subscription preferences.
- Top-rated products and best-selling products by category.
- Discount usage and shipping performance.

### 4. Dashboard Development – Power BI
Developed an interactive Customer Behavior Dashboard featuring:

- Customer purchase KPIs.
- Average purchase amount and review ratings.
- Subscription distribution.
- Revenue and sales by product category.
- Revenue distribution across age groups.
- Interactive filters for subscription status, gender, category, and shipping type.

## 📈 Key Business Insights

- **Total Revenue:** $233,081 generated across 3,900 purchases.
- **Average Purchase Amount:** $59.76.
- **Average Review Rating:** 3.75.
- **Customer Loyalty:** 3,116 Loyal, 701 Returning, and 83 New customers.
- **Subscription Rate:** Approximately 27% of customers are subscribers.
- **Revenue Contribution:** Male customers generated $157,890, while female customers generated $75,191.
- **Top Revenue Segment:** Young Adults contributed the highest revenue of $62,143.
- **Product Performance:** Gloves received the highest average rating of 3.86.
- **Discount Analysis:** 839 discounted purchases were above the average purchase amount.
- **Shipping Analysis:** Express shipping customers had a higher average purchase amount ($60.48) compared to Standard shipping ($58.46).

## 💡 Business Recommendations

1. **Subscription Growth:** Introduce exclusive subscriber benefits to improve subscription adoption.
2. **Customer Retention:** Develop loyalty rewards to encourage repeat buyers to become loyal customers.
3. **Discount Optimization:** Evaluate discount strategies to balance sales growth and profit margins.
4. **Product Positioning:** Promote highly rated and best-selling products through targeted campaigns.
5. **Targeted Marketing:** Focus marketing efforts on high-revenue customer segments.

## 📊 Project Dashboard

The Power BI dashboard provides an interactive view of customer behavior, revenue distribution, product performance, and subscription patterns.

## 🎓 Key Learnings

- Practical experience in data cleaning and feature engineering using Python.
- Improved SQL skills through real-world business problem-solving.
- Understanding customer segmentation and revenue analysis.
- Experience integrating Python with MySQL.
- Developed interactive dashboards using Power BI.
- Strengthened the ability to translate analytical findings into business recommendations.

*This project demonstrates an end-to-end data analytics workflow, from raw data preparation to SQL-based analysis and interactive business intelligence reporting.*
