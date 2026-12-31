# E-commerce Sales Analytics Dashboard

An end-to-end data analytics project on historical e-commerce order data (2016-2018), using Python for data cleaning and analysis, and Power BI for dashboarding.

## Dataset
- Raw data: 584,524 rows and 21 columns
- After cleaning: 576,481 rows and 15 columns
- Period: January 2016 to December 2018

## Tools Used
- Python (Pandas) for data cleaning and analysis
- Jupyter Notebook in VS Code
- Power BI Desktop for the dashboard (including a DAX measure)

## What I Did
1. Explored the data and checked missing values
2. Removed 6 unnecessary columns
3. Handled missing and invalid values like \N
4. Converted the date column using pd.to_datetime
5. Standardized payment method names, for example Easypay was written in three different ways
6. Calculated revenue only from completed orders with grand_total > 0
7. Analyzed revenue by category, year, month and payment method using groupby and crosstab
8. Built a Power BI dashboard with 4 KPI cards and 4 charts

## Key Findings
- Total Revenue: 1.15 Billion
- Average Order Value: 5,121
- Cancellation Rate: 34.4%
- Mobiles & Tablets contributed 42% of total revenue
- Revenue peaked in 2017 (664.8M) and dropped in 2018 (313.2M)
- November alone generated 36% of revenue due to the sales season
- Cancellation was only 8% on COD but over 50% on prepaid payments, which shows a payment process problem
- Expensive categories cancel more: Entertainment 47.8%, Mobiles 46.4%

## Files
- 01_data_cleaning.ipynb - data cleaning in Python
- 02_analysis.ipynb - analysis and findings in Python
- Ecommerce_Dashboard.pbix - Power BI dashboard

## Author
Muhammad Hassan - Aspiring Data Analyst from Lahore, Pakistan
