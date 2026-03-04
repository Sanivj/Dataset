# ShopSmart Customer Behavior Dataset

## Overview
ShopSmart is a mid-sized Indian e-commerce platform facing a customer 
retention crisis. Despite record order volumes, retention dropped from 
74% to 51% in 18 months while marketing spend grew 40% with only 8% 
revenue growth. This dataset represents 5,080 customer records collected 
by the ShopSmart data team to discover hidden customer segments through 
unsupervised clustering analysis.

The dataset is synthetically generated using Python (NumPy, Pandas) 
based on statistical distributions simulating real-world e-commerce 
behavior. It contains intentional data quality issues including missing 
values, noisy categorical labels, sentinel values, outliers, duplicate 
records, and mixed scale errors — designed to simulate a realistic 
messy industry dataset requiring thorough preprocessing.

---

## File Structure

| File | Format | Rows | Description |
| :--- | :--- | :--- | :--- |
| shopsmart_customers.csv | CSV | 5080 | Main dataset containing all customer records with 24 columns including demographics, financial behavior, shopping behavior, digital footprint features, and hidden ground truth segment labels |

---

## Features

| # | Feature Name | Data Type | Description |
| :--- | :--- | :--- | :--- |
| 1 | Customer_ID | string | Unique identifier for each customer record |
| 2 | Age | integer | Customer age in years. Contains sentinel values: 0 and 999 indicate unknown age |
| 3 | Gender | string | Customer gender. Intentionally noisy — same value recorded as Male/male/MALE/M etc |
| 4 | City_Tier | string | City classification. Intentionally noisy — same value recorded as Tier1/TIER1/T1/tier-1 etc |
| 5 | Account_Age_Days | float | Number of days since customer account was created. Contains 6% missing values |
| 6 | Annual_Income | float | Customer annual income in INR. Contains 32% missing values — lower income customers tend to skip this field |
| 7 | Total_Orders | object | Total number of orders placed. Contains outliers (up to 2000), negative values (data corruption), and string corruption values like N/A, NULL, unknown |
| 8 | Avg_Order_Value | object | Average value per order in INR. Contains 8% missing values and string corruption values |
| 9 | Total_Spend | float | Total lifetime spend in INR. Contains extreme outliers up to 20 million |
| 10 | Discount_Usage_Pct | float | Proportion of orders using discounts. Mixed scale error — some values on 0-1 scale, others on 0-100 scale. Contains 10% missing values |
| 11 | Return_Rate | float | Proportion of orders returned. Sentinel value -1 indicates return data not recorded |
| 12 | Preferred_Category | string | Most shopped product category. Intentionally noisy — 56 unique values representing only 7 actual categories |
| 13 | Days_Since_Last_Order | integer | Days elapsed since most recent order. Sentinel value 9999 indicates customer never ordered after registration |
| 14 | App_Sessions_Per_Week | float | Average weekly app sessions. Sentinel value -999 indicates customer never used the app |
| 15 | Wishlist_Items | integer | Number of items currently in wishlist. Contains extreme outliers up to 1000 |
| 16 | Support_Tickets | integer | Total support tickets raised. Contains extreme outliers up to 200 |
| 17 | Library_Visits | float | Number of help/library page visits. Contains 12% missing values |
| 18 | School_Type | string | Type of school attended. Noisy — recorded as Public/public/Govt/government etc |
| 19 | Payment_Method | string | Preferred payment method. Contains 7% missing values |
| 20 | Device_Type | string | Primary device used. Contains 5% missing values |
| 21 | Browser_Language | string | Browser language setting. Noise feature — no predictive value for shopping behavior |
| 22 | Screen_Resolution | string | Screen resolution of device. Noise feature — no predictive value for shopping behavior |
| 23 | Signup_Source | string | Channel through which customer signed up. Contains 9% missing values |
| 24 | True_Segment | integer | Hidden ground truth cluster label (0-4). To be used ONLY for post-clustering validation, not as input feature |

---

## Target Variable — True_Segment

| Segment | Label | Size | Description |
| :--- | :--- | :--- | :--- |
| 0 | Bargain Hunters | 1200 | Low income, high discount usage, frequent small orders |
| 1 | Loyal Big Spenders | 1100 | High income, low discount usage, high order values |
| 2 | Luxury Occasional Buyers | 600 | Very high income, rare but extremely high value orders |
| 3 | Window Shoppers | 1100 | High app sessions and wishlist items but very low actual orders |
| 4 | Churning Customers | 1000 | Previously active customers now going quiet with high return rates |

---

## Data Quality Issues Summary

| Issue | Column(s) Affected | Detail |
| :--- | :--- | :--- |
| Sentinel values | Age, Days_Since_Last_Order, Return_Rate, App_Sessions_Per_Week | Values like 0, 999, 9999, -1, -999 indicate unknown/missing data |
| Missing values | Annual_Income, Library_Visits, Discount_Usage_Pct, Avg_Order_Value, others | Up to 32% missing in some columns |
| Noisy categories | Gender, City_Tier, Preferred_Category, School_Type | Same value written in many different formats |
| Mixed scales | Discount_Usage_Pct | Mix of 0-1 and 0-100 scale in same column |
| Outliers | Total_Orders, Total_Spend, Support_Tickets, Wishlist_Items | Extreme values far beyond normal range |
| Negative values | Total_Orders | Data corruption producing negative order counts |
| Wrong data types | Total_Orders, Avg_Order_Value | String values like NULL, N/A, ? in numeric columns |
| Duplicate rows | All columns | 80 near-duplicate records with modified Customer_ID |
| Noise features | Browser_Language, Screen_Resolution | Irrelevant features that may mislead clustering algorithms |
| Correlated features | Total_Spend, Avg_Order_Value | Highly correlated — convey redundant information |
