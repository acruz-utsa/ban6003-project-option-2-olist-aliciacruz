# Olist E-Commerce: What factors contribute to review scores?

BAN 6003: Data Management and Analytics Integration - Final Project     
Alicia Cruz - Fall 2026

## Business question
Review score is a common indicator of customer satisfaction with the buying experience and the product purchased, so this analysis aims to identify factors that contribute to review score. Linear regression was used to identify associations between several order-related variables and the review score The primary finding shows that, overall, a delivered order has a strong positive association with review score, suggesting that customers are more or less happy with their orders. While this should be taken with a grain of salt, certain product categories and having multiple products in an order have negative associations with review score, which provides not causal information but avenues for future research. The main limitation of this analysis is that the regression did not have strong explanatory power, only accounting for about 22% of the variation in review score.

## Data
/ data / customers.csv
/ data / order_items.csv
/ data / order_payments.csv
/ data / order_reviews.csv
/ data / orders.csv
/ data / product_category_name_translation.csv
/ data / products.csv

## How to run
1. Install packages: python -m pip install -r requirements.txt
2. Open notebooks/olist_project_starter.ipynb and choose Restart & Run All.
3. The notebook saves outputs/olist_final_abt.csv and outputs/olist_data_dictionary.csv.

## Files
- notebooks/olist_project_starter.ipynb.ipynb - final report notebook
- outputs/olist_final_abt.csv - final ABT (one row per order)
- outputs/olist_data_dictionary.csv - one row per ABT column
