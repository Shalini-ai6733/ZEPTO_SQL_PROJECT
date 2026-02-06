# ZEPTO_SQL_PROJECT
End-to-end SQL analysis of e-commerce inventory data. Includes schema design, data cleaning (handling zero-values and currency normalization), and analytical queries focusing on revenue estimation, inventory segmentation, and value-for-money metrics.

#  Project Context
This project analyzes a dataset of ~3,700 products from Zepto. The goal was to transform raw inventory data into actionable insights regarding stock health, pricing strategies, and logistical categorization.

#  Skills Demonstrated
DDL/DML: Table creation with optimized data types (NUMERIC, BOOLEAN).

Data Cleaning: identifying nulls, deduplication, and removing invalid records (MRP = 0).

Unit Normalization: Converting currency from paise to rupees via UPDATE scripts.

Business Logic: Using CASE statements for inventory bucketing and GROUP BY for category-level revenue estimation.

#  Key Analytical Queries & Logic
# 1. Data Integrity & Cleaning
Before analysis, I performed rigorous validation:

Null Check: Scanned all columns for missing data.

Zero-Value Removal: Deleted records where MRP or DiscountedSellingPrice was 0 to prevent skewed averages.

Currency Normalization: Standardized prices by dividing by 100.0.

# 2. Inventory Health (Q2 & Q8)
Lost Revenue Analysis: Identified products with MRP > ₹300 that are currently Out of Stock, highlighting immediate restock priorities.

Logistics Weight: Calculated total weight per category (weightingms * availablequantity) to assist in warehouse capacity planning.

# 3. Pricing & Value Strategy (Q1, Q5, Q6)
Best Value Metrics: Calculated Price per Gram for products > 100g to identify the most cost-effective options for consumers.

Discount Leaders: Aggregated AVG(discountpercent) to see which categories drive the most traffic via aggressive pricing.

# 4. Categorical Segmentation (Q7)
Applied a CASE statement to bucket products into weight categories:

Low: < 1kg

Medium: 1kg - 5kg

Bulk: > 5kg
