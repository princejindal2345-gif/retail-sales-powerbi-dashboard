# Retail Sales & Profitability Dashboard (Power BI)

## Objective
Show which regions, categories and products drive sales and profit in a retail business, so that management can see where profit is made and where it is lost.

## Dataset
Public sample retail dataset, 9,994 transactions (US regions, 3 product categories, 3 customer segments, daily orders 2015 to 2018).

## How I built it
1. Loaded the data into Power BI and set up a star-style model: dimension tables for customers, dates, products and regions, linked to the sales table.
2. Created measures: Total Sales, Total Profit, Discount Impact.
3. Designed four report pages (Executive Summary, Regional Analysis, Product Performance, Performance Over Time) with KPI cards, bar, donut, line and map visuals, plus slicers for region, segment and category.

## Results (from the dashboard)
- Total sales 2.30M, total profit 286.40K (about 12.5% profit margin), 38K units sold.
- West (108.42K, 37.8%) and East (91.52K, 31.96%) generate about 70% of total profit. Central contributes the least (39.71K, 13.86%).
- Technology and Office Supplies earn most of the profit. Furniture has sales close to the other categories but the lowest profit.
- Sales are seasonal with recurring spikes. Daily profit swings widely and often turns negative.

## Next steps
- Add a Profit Margin % measure and show margin by category and region.
- Analyse profit by discount level to find where discounts reduce profit.

## Dashboard pages

### Executive Summary
![Executive Summary](1-executive-summary.png)

### Regional Analysis
![Regional Analysis](2-regional-analysis.png)

### Product Performance
![Product Performance](3-product-performance.png)

### Performance Over Time
![Performance Over Time](4-performance-over-time.png)

## Tools
Microsoft Power BI, DAX

## Note
The data is a public sample dataset, not real company data.
