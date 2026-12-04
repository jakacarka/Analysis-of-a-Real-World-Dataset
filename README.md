# Customer Spending & Product Trends Analysis

## Project Overview
This project analyzes retail transaction data (`master_dataset.csv`, 100 orders totaling $75,571.24) using Python and `pandas` to evaluate customer purchasing behavior, product category and regional performance, customer revenue quartiles, and weekly sales trends.


## Repository Contents
* [`grouping_analysis_.ipynb`](./grouping_analysis_.ipynb) — Complete Jupyter Notebook containing data validation, `groupby` aggregations, quartile segmentation, and weekly time-series resampling.
* [`master_dataset.csv`](./master_dataset.csv) — Original retail order dataset (100 records across 10 columns).
* [`customer_summary.csv`](./customer_summary.csv) — Customer-level summary of total quantity, total revenue, and unique products purchased.
* [`weekly_sales.csv`](./weekly_sales.csv) — Weekly revenue, order count, and average order value summary.


## Key Highlights
* Top Customers: Customer `1035` led total spend at $5,595.07 across 15 units (4 unique products), followed by Customer `1015` at $4,379.59 across 17 units (5 unique products).

* Category & Regional Leaders: `Books` and `Clothing` in the `West` region tied for the highest unit volume at 31 units sold each, with `Books` generating the highest order count overall (40 orders across all regions).

* Weekly Peak: Weekly revenue peaked during the week ending April 6, 2025 at $11,919.40 across 17 orders.
