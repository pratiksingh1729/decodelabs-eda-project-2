# decodelabs-eda-project-2
Exploratory data analysis of an e-commerce orders dataset using Python and pandas.
# Project 2: Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![pandas](https://img.shields.io/badge/pandas-EDA-green)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## Overview
This project explores an e-commerce orders dataset to find patterns, trends, outliers and
relationships, and to turn them into business insights.

## Dataset
- Cleaned data from Project 1: 1,200 orders, January 2023 to June 2025
- Key columns: product, quantity, unit_price, total_price, order_status, coupon_code,
  referral_source, payment_method

## Tools Used
Python, pandas, NumPy, matplotlib, seaborn, Google Colab

## What I Did
1. Calculated mean, median, count, standard deviation and skew for numeric columns
2. Checked distribution shapes with histograms
3. Detected outliers with the IQR method and Z-score
4. Analyzed trends by month and year
5. Measured relationships with a correlation heatmap
6. Compared products, coupons, referral sources and payment methods
7. Created charts with insight-based titles and wrote the key observations

## Key Observations
- Order value is right-skewed: mean 1,053.97 vs median 823.62, so the median is the better
  measure of a typical order
- 8 orders are outliers on total price (above 3,330.41). They are genuine large orders, so
  they were kept. Z-score found none, which shows IQR works better for skewed data
- total_price correlates with unit_price (0.72) and quantity (0.62), as expected from the formula
- Only 19.3% of orders are Delivered, and 41.4% are Cancelled or Returned
  (519,674 of 1,264,762 total order value)
- Orders fell 10% from 2023 (510) to 2024 (459), and valid revenue fell 9.1%
- Printer and Chair lead valid revenue; cancel and return rates are similar across products
  (39% to 44%)
- Almost all customers bought once (1,189 unique customers for 1,200 orders)

## Business Recommendations
- Investigate why 4 in 10 orders are Cancelled or Returned
- Monitor the year-on-year decline in orders and revenue
- Test marketing changes before investing, because no coupon or channel clearly stands out
- Test a retention program for repeat purchases

## Limitations
- total_price is before discounts, so coupon effects cannot be measured
- Pending orders are counted as valid revenue, but some may still be cancelled
- The data has no cancellation reasons, so causes cannot be confirmed
- Correlation does not prove causation

## Files
| File | Description |
|---|---|
| Project2_EDA.ipynb | Full analysis with charts and observations |
| cleaned_data.csv | Cleaned data from Project 1 |

## How to Run
1. Open the notebook in Google Colab
2. Upload cleaned_data.csv when asked
3. Run all cells from top to bottom

## Author
Pratik Singh
- GitHub: https://github.com/pratiksingh1729
- LinkedIn: https://www.linkedin.com/in/pratik-singh-b894ab331
