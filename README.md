
# Project Title

A brief description of what this project does and who it's for

# IKEA Gifting: Customer Segmentation and Churn Analysis

**SQL | Python | Power BI**

> **Credit:** Built with the help of a tutorial by **manshi G** on YouTube: [watch the video](https://www.youtube.com/watch?v=LQa0SiuZfhA&t=22s)

## Disclaimer

IKEA Gifting is a fictional company name created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation in any way. All financial figures, customer counts, and business metrics are derived entirely from a public, anonymized transactional dataset and do not reflect any real company's performance. The IKEA visual branding in the dashboard is for design and storytelling purposes only.

## Project Overview

This project simulates a real-world analytics engagement for a fictional UK-based gifting and home decor ecommerce brand. The goal was to take raw, messy transactional data all the way to a decision-ready business intelligence dashboard: define the business problem, clean and validate the data in SQL, build the analytical logic in Python, and deliver the insight through an interactive Power BI report.

I built it with the help of a YouTube tutorial, to learn and practise SQL, Python, and Power BI together as one connected skillset.

## My Learning Process

The project starts with a Business Requirements Document before touching any data, so every technical step traces back to a clear business question.

It uses the Online Retail II dataset in its raw form, so it includes real data quality problems: mixed date formats, invalid row types, duplicate transactions, and missing customer identifiers. Working through these is a large part of what this project demonstrates.

## Business Problem

The business wants to identify its most valuable customers and reduce churn among those at risk of leaving. Leadership has no structured view of customer value, so retention efforts are reactive instead of targeted.

## Business Questions Answered

- Who are our most valuable customers, and how much revenue do they contribute?
- Which customers have gone quiet and are at risk of churning?
- How do customer value and retention trend by month, quarter, and year?
- How do customer value and churn differ across geographic markets?
- What specific actions should the business take for each customer segment?

## Key Findings

- **Champions** are roughly 22% of customers but generate close to 68% of total revenue.
- **Overall churn** is 50.86% (90-day inactivity threshold), a significant business risk.
- **Average customer value** ranges from a few hundred for Lost customers to several thousand for Champions.
- **Revenue** shows clear seasonal spikes in Q4, consistent with a gifting-focused product category.

## Data Source

[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), UCI Machine Learning Repository, donated by Daqing Chen. A real, anonymized dataset from a UK-based, non-store online retailer selling all-occasion giftware, covering December 2009 to December 2011, with 1,067,371 raw transaction rows across two sheets. Licensed under CC BY 4.0.

## Tools and Tech Stack

| Tool | Purpose |
|---|---|
| SQL Server / SSMS | Data import, cleaning, deduplication, and exploratory querying |
| Python (pandas) | RFM calculation, scoring, segmentation, and churn flagging |
| Jupyter Notebook | Development environment for the Python analysis |
| Power BI Desktop | Three-page interactive dashboard |
| DAX | Measures for customer counts, revenue totals, and average customer value |

## Core Concepts Demonstrated

- **RFM Analysis:** scoring customers on Recency, Frequency, and Monetary value
- **Customer Segmentation:** turning RFM scores into groups (Champions, Loyal, At Risk, New, Needs Attention, Lost)
- **Churn Flagging:** applying a fixed inactivity threshold to identify customers at risk
- **Data Quality Handling:** resolving mixed date formats, type conversion issues, and duplicates using SQL window functions
- **Dimensional Modeling for BI:** one unified table shared by multiple report pages
- **Interactive BI Design:** slicers, bookmark-based toggles, and multi-page navigation

## Project Workflow

1. **Business Requirements Document:** defined scope, business questions, key definitions, and success criteria.
2. **SQL, cleaning and exploration:** imported both sheets into SQL Server, corrected data types, resolved a mixed date format issue affecting over half the dataset, removed 32,907 exact duplicate rows, and validated row counts against the published UCI total.
3. **Python, RFM segmentation:** calculated Recency, Frequency, and Monetary value per customer, scored each from 1 to 5, assigned 5,881 customers to six segments, and added a 90-day churn flag.
4. **Power BI, dashboard build:** merged the segmentation results onto transaction-level data and built a three-page report.

## Dashboard Structure

- **Page 1, Home:** project title, navigation, and a glossary defining Recency, Frequency, Monetary, and Churned %.
- **Page 2, Business Overview:** total customers, total revenue, churn %, and average customer value, with a revenue/customer toggle, segment breakdowns, and month/quarter/year trends. Filters: month, quarter, year, country, segment, and churn status.
- **Page 3, RFM Analysis:** segment summary table (customer count, revenue, average R/F/M scores), average customer value by segment, and churn % over time.

## Sample SQL: Handling Mixed Date Formats

```sql
SELECT
    Invoice, StockCode, Description, Quantity,
    COALESCE(
        TRY_CONVERT(datetime2, InvoiceDate, 120),
        TRY_CONVERT(datetime2, InvoiceDate, 105)
    ) AS InvoiceDate,
    TRY_CONVERT(decimal(10,2), Price) AS Price,
    Customer_ID, Country
INTO dbo.RetailCombined
FROM dbo.[Year 2009-2010];
```

## Sample Python: RFM Scoring

```python
rfm['R_Score'] = pd.qcut(rfm['Recency'], 5, labels=[5, 4, 3, 2, 1]).astype(int)
rfm['F_Score'] = pd.qcut(rfm['Frequency'].rank(method='first'), 5, labels=[1, 2, 3, 4, 5]).astype(int)
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 5, labels=[1, 2, 3, 4, 5]).astype(int)
```

## How to Reproduce This Project

1. Download the Online Retail II dataset from the UCI Machine Learning Repository.
2. Run the SQL scripts in `01_sql` in order to create the cleaned `RetailCleaned` table.
3. Export `RetailCleaned` to CSV and run the notebook in `02_python` to generate the segmented dataset.
4. Open the Power BI file in `03_powerbi` and point it to the exported Excel file to refresh.
