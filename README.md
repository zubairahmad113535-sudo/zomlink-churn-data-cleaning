# Zomlink Customer Data Cleaning

Cleaning a messy customer dataset using Python and Pandas.

## Project Overview
Transformed 4,038 raw, unstructured customer records into a reliable dataset for churn analysis by removing duplicates, handling missing values, fixing invalid values, and standardizing data types and column names.

## Dataset
- Raw rows: 4,038
- Cleaned rows: 4,000
- Columns: 19
- Churn rate: 21.62% (865 churned / 4,000 customers)

## Cleaning Steps

| Column | Problem | Fix | Rows Affected |
|---|---|---|---|
| All | Exact duplicate rows | Removed copies | 30 |
| customer_id | Duplicate Customer ID | Kept first, removed rest | 8 |
| tenure_months | -1 and 999 values | Recalculated from signup_date | 5 |
| avg_monthly_data_gb | 9999 value | Replaced with median 211.7 | 3 |
| total_charges | Currency symbols and inconsistent scale | Converted to numeric and validated against monthly_charges x tenure | 3170 checked |
| churn_date | Churn = Yes but date missing | Filled using signup_date + tenure | 2 |
| churn_date | Churn date before signup_date | Recalculated using signup_date + tenure | 90 |
| gender / age_band | Unknown values | Kept as Unknown | 60 / 15 |
| All columns | Messy headers | Standardized to snake_case | 18 columns |
| contract_type | Inconsistent capitalization | Standardized to Month-to-Month | 2184 |

## Files
- `zomlink_cleaned.csv` - Final cleaned dataset
- Jupyter Notebook - Full cleaning code with step-by-step log

## Tools Used
- Python
- Pandas
- Jupyter Notebook

## Result
Final clean dataset with 4,000 rows, correct data types, no duplicates, no invalid tenure or churn dates, ready for analysis.
