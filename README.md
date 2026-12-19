# FUTURE_DS_01
## Business Sales Performance Analytics
**Future Interns – Data Science & Analytics Internship | Task 1**

A data analytics project that explores retail sales performance using the Sample Superstore dataset. The project uses Python for data cleaning and exploratory data analysis, and Microsoft Power BI to develop an interactive business dashboard.

---

## Project Overview

This project analyzes historical retail sales data to understand revenue trends, product profitability, customer segments, regional performance, discount patterns and shipping performance.

The objective is to transform raw transactional data into meaningful business insights and actionable recommendations.

## Objectives

- Analyze overall sales, profit and order performance.
- Identify monthly and yearly sales trends.
- Evaluate product category and sub-category profitability.
- Compare regional sales performance.
- Analyze customer segment contributions.
- Examine discount levels and their relationship with profitability.
- Evaluate shipping methods and order-to-ship processing time.
- Develop an interactive Power BI dashboard.

## Dataset Information

**Dataset:** Sample Superstore

| Attribute | Details |
|---|---|
| Records | 9,994 |
| Columns | 21 |
| Time Period | 2014–2017 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| Format | CSV |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Microsoft Power BI
- Git and GitHub

## Project Structure

```text
FUTURE_DS_01/
├── dashboard/
│   └── Sales_Performance_Dashboard.pbix
├── dataset/
│   ├── raw/
│   │   └── Sample - Superstore.csv
│   └── processed/
│       └── superstore_cleaned.csv
├── notebooks/
│   └── 01_sales_analysis.ipynb
├── reports/
│   ├── Task_1_Business_Sales_Performance_Report.docx
│   └── Task_1_Business_Sales_Performance_Report.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Quantity Sold | 37,873 |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Average Order Value | $458.61 |
| Overall Profit Margin | 12.47% |

## Key Business Insights

1. Total sales reached approximately $2.30 million.
2. Sales were highest in 2017.
3. Technology generated the highest category profit.
4. Furniture had a comparatively low profit margin of 2.49%.
5. The West region recorded the highest sales and profit.
6. Higher discount levels were generally associated with weaker profitability.
7. Consumer customers contributed the largest share of sales.
8. Tables recorded the largest sub-category loss.
9. Standard Class generated the highest sales and profit among shipping modes.
10. November recorded the highest combined monthly sales, while December recorded the highest combined monthly profit.

## Power BI Dashboard

The interactive dashboard contains two pages:

**1. Business Performance Overview**
- Overall business KPIs
- Monthly sales trends
- Product category profitability
- Regional sales performance
- Sub-category profitability
- Year and Region filters

**2. Detailed Business Analysis**
- Discount impact on profitability
- Customer segment analysis
- Top 10 products by sales
- Bottom 10 products by profit
- Shipping mode performance
- Average order-to-ship processing time

## Business Recommendations

- Review high-discount transactions and improve discount policies.
- Investigate the low profitability of Furniture.
- Review loss-making products, particularly Tables.
- Strengthen profitable Technology and Office Supplies categories.
- Investigate regional differences in profitability.
- Use seasonal sales patterns to support inventory planning.
- Monitor shipping performance and operational efficiency.

## How to Run the Analysis

1. Clone or download this repository.
2. Install Python and the required libraries.
3. Open the Jupyter notebook in the `notebooks` folder.
4. Run the notebook cells to explore the dataset and analysis.

Install dependencies using:

```bash
pip install -r requirements.txt
```

To view the interactive dashboard, open `dashboard/Sales_Performance_Dashboard.pbix` using Microsoft Power BI Desktop.

## Project Report

The detailed project report is available in the `reports` folder in both PDF and Word formats.

## Author and Internship

**Internship Organization:** Future Interns  
**Program:** Data Science & Analytics Internship  
**Task:** Task 1 – Business Sales Performance Analytics  
**Repository:** [FUTURE_DS_01](https://github.com/GopineniNikhil/FUTURE_DS_01)

---

*This project demonstrates practical applications of data cleaning, exploratory data analysis, business intelligence and data-driven decision-making.*