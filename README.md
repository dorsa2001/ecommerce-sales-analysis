# E-Commerce Sales Analysis (2009–2010)

Python-based exploratory data analysis on 500,000+ real retail transactions
to uncover revenue trends, top-performing products, and high-value customers.

## Tools & Libraries
- Python (Pandas, Matplotlib)
- JupyterLab

## Dataset
Online Retail II dataset from the UCI Machine Learning Repository.
Download here: https://archive.ics.uci.edu/dataset/502/online+retail+ii

Note: Dataset file is not included in this repo due to size (~100MB).
Download it and place it in a `/data` folder to run the notebook.

## Analysis Covers
- Monthly revenue trend (2009–2010)
- Top 10 products by revenue
- Top 10 countries by revenue
- Top 10 customers by revenue

## Key Findings
- Revenue peaked in November 2010 at £1.17M driven by pre-Christmas wholesale ordering
- White Hanging Heart T-Light Holder was the top revenue-generating product
- United Kingdom dominates with £7.3M — all other markets combined under £1M
- Top customer (ID 18102) generated £350k — 40% above the second highest spender
- ~20% of records excluded due to missing Customer ID (guest checkouts)
- ~2% cancelled transactions removed to reflect completed sales only
