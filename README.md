# BANK_CHURN_ANALYSIS_PROJECT
# Bank Customer Churn Analysis

## Executive Summary & Key Findings

* **Overall Churn Rate:** **20.38%** (**2,037** churned out of **9,997** deduplicated customers), representing **€185,588,092** in balances held by churned accounts.
* **Geography:** **Germany** has a churn of 814 customers) **France** has a churn of 810 customers and **Spain** has a churn of 413 customers.
* **Age Group:** Churn in **Pre_Retirement** (`51–69`) is at (548 of 1,110),in **Mid_Career**(`30–50`)it's at(1350 of7095), in **Senior** (`> 70`)it's at (11 of 133) and in **Young_Adult** (`< 30`) it's at 124 of 641
* **Account Activity:** Inactive members (`IsActiveMember = No`) churn at (1,302 of 4,848) versus (735 of 5,149) for active members.
* **Product Holdings:** Customers with **4 products**(60) have the lowest churn whereas customers with **1 product**  show extreme churn.
* **Balance & Credit Score Tiers:** Customers in the **Medium** balance tier (`€100,000–€200,000`) churn at 1192 customers versus 19 customers in the **High** tier (`> €200,000`), while **Low** credit score (`< 500`) have a churn of 150 customers  versus 1263 in the **Medium** tier (`500-699`).


## Repository Structure

| File | Description |
| :--- | :--- |
| `Bank_Churn_Messy.xlsx` | Raw source workbook containing `Customer_Info` and `Account_Info` sheets. |
| `BANK CHURN CLEANING.ipynb` | Jupyter Notebook performing data inspection, cleaning, feature engineering, table merging, and Excel export. |
| `BANK_CHURN_CLEANED.xlsx` | Cleaned multi-sheet workbook (`Customer`, `Accounts`, `Merged`) and Excel churn rate / Pivot Table analysis. |
| `Bank_Churn_Data_Dictionary.csv` | Field-level schema documentation covering source attributes, data types, transformations, and engineered groups. |


## Data Cleaning & Transformation Workflow (Python)

1. **Deduplication & Missing Values:** Removed exact duplicate rows in `Customer_Info` and `Account_Info` and dropped incomplete customer records (`9,997` final merged records on `CustomerId`).
2. **Currency & Type Standardization:** Stripped `€` symbols and extra whitespace from `EstimatedSalary` and `Balance`, converted values to numeric, rounded to whole euros, cast to nullable `Int64`, and renamed columns to `EstimatedSalary(Euros)` and `Balance(Euros)`.
3. **Category Standardization:** Standardized inconsistent country labels (`FRA` and `French` $\rightarrow$ `France`).
4. **Feature Engineering:**
   * `CS_Group`: `Low` (`< 500`), `Medium` (`500–699`), `High` (`>= 700`).
   * `Age_Group`: `Young_Adult` (`< 30`), `Mid_Career` (`30–50`), `Pre_Retirement` (`51–69`), `Senior` (`> 70`).
   * `Balance_Category`: `Low` (`< €100,000`), `Medium` (`€100,000–€200,000`), `High` (`> €200,000`).



## Tools & Skills Demonstrated

* **Python:** `pandas`, `numpy`, `openpyxl` (data cleaning, string parsing, conditional segmentation, relational joins, workbook export)
* **Microsoft Excel:** PivotTables,`COUNTIF`, percentage formatting, data dictionary documentation


## Recommended Business Actions

* **Targeted Retention for German & Pre-Retirement Customers:** Focus relationship management and proactive outreach on inactive customers aged `51–69`, particularly in Germany.
* **Product Bundle Review:** Audit customers holding 3–4 products to identify fee friction, pricing changes, or service gaps driving high attrition.
* **Engagement Campaigns for Inactive Accounts:** Re-engage inactive members (`IsActiveMember = No`) with tailored incentives before balances exit the bank.
