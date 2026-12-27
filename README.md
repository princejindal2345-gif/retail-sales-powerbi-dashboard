# Retail Sales & Profitability Dashboard (Power BI)

## Objective
Show which regions, categories and products drive sales and profit in a retail business, so that management can see where profit is made and where it is lost.

## Dataset
Public sample retail dataset, 9,994 order lines (US regions, 3 product categories, 3 customer segments, orders from January 2014 to December 2017).

## How I built it
1. Loaded the data into Power BI and set up a star-style model: dimension tables for customers, dates, products and regions, linked to the sales table.
2. Wrote DAX measures:
   - Total Sales and Total Profit (sums)
   - Profit Margin % (Total Profit divided by Total Sales)
   - YTD Sales, MoM Growth % and Sales Ranking by category
   - Discount Impact (average discount)
3. Designed four report pages (Executive Summary, Regional Analysis, Product Performance, Performance Over Time) with KPI cards, bar, donut, line and map visuals, plus slicers for region, segment and category.

## Results
- Total sales 2.30M and total profit 286.40K, a profit margin of about 12.5%. 38K units sold, average discount about 16%.
- West (108.42K, 37.8%) and East (91.52K, 31.96%) generate about 70% of total profit. Central contributes the least (39.71K, 13.86%).
- Technology and Office Supplies earn most of the profit. Furniture has sales close to the other categories (742K) but by far the lowest profit (18K).
- Order lines with a discount above 20% (1,393 of 9,994) lost about 135K in total, equal to nearly half of the total profit. A 20% discount cap is the clearest way to protect profit.
- Sales are seasonal with recurring spikes, and about 1 in 5 order days ends with a negative profit.

## Next steps
- Add a page that shows profit by discount level, so the loss on discounts above 20% is visible on the dashboard itself.
- Show Profit Margin % by category and region on the report pages.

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
