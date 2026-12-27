# Retail Sales & Profitability Dashboard (Power BI)

A four-page interactive Power BI dashboard built on a public sample retail dataset of 9,994 transactions (US regions, three product categories, three customer segments).

## Dashboard pages

| Page | What it shows |
|------|---------------|
| Executive Summary | KPI cards (Total Sales 2.30M, Total Profit 286.40K, Quantity 38K, Discount Impact), sales by category, profit by region, sales by order date, region slicer |
| Regional Analysis | Sales and profit by region, quantity share by region, sales by state (map), customer segment slicer |
| Product Performance | Sales by sub-category, profit by category, category slicer |
| Performance Over Time | Total sales and total profit by order date |

### Screenshots

![Executive Summary](1-executive-summary.png)
![Regional Analysis](2-regional-analysis.png)
![Product Performance](3-product-performance.png)
![Performance Over Time](4-performance-over-time.png)

## Data model
Star-style model with dimension tables for customers, dates, products and regions, linked to a sales table. Key measures: Total Sales, Total Profit, Discount Impact.

## Tools
Microsoft Power BI, DAX

## Note
The data is a public sample dataset, not real company data.
