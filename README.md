# Gross Margin & Cost-Volume-Profit (CVP) Variance Analysis 
![Power BI](https://shields.io)
![Dax](https://shields.io)
![Management Accounting](https://shields.io)

## 1. Executive Summary & Business Problem
Across $2.30M in total revenue and $2.01M in direct actual costs, overall gross margin stood at 12.47%. However, underlying product performance revealed a -$34.62K (Unfavorable) total cost variance and $567K in gross revenue lost to customer discounting.
Management needed clear visibility into which product lines were compressing overall profitability and whether margin erosion stemmed from input cost overruns or aggressive promotional discounting. This project pairs Management Accounting variance analysis with Power BI to diagnose profit drivers across categories, regions, and customer segments.

## 2. Dashboard Preview
![Gross Margin & CVP Variance Dashboard](dashboard_overview.png)

## 3. Data Preparation & Financial Logic
Raw transactional retail data (9,994 order lines) was cleaned and modeled in Power Query and DAX using standard Management Accounting principles:
* **Data Cleansing (Power Query): **Standardized regional currency and date formats, verified numeric precision across sales, profit, and discount fields, and derived unit cost baselines (`Actual Cost = Sales - Profit`).
  
### Core DAX Measures:
Financial Metric
Accounting Purpose
DAX Implementation
Total Revenue
Top-line net sales recognised
`SUM('Sample - Superstore'[Sales])`
* **Total Actual Cost - Direct Cost of Goods Sold (COGS):
`SUM('Sample - Superstore'[Sales]) - SUM('Sample - Superstore'[Profit])`

* **Actual Gross Margin % - Overall gross profitability ratio:
`DIVIDE([Total Revenue] - [Total Actual Cost], [Total Revenue], 0)`

* **Cost Variance - Standard cost benchmark vs. actual cost (`+` Favorable / `-` Unfavorable)
`SUMX('Sample - Superstore', ('Sample - Superstore'[Sales] - 'Sample - Superstore'[Profit]) * (SWITCH('Sample - Superstore'[Category], "Furniture", 94/100, "Technology", 103/100, 98/100) - 1))`

* **Discount Erosion - Pre-discount gross revenue sacrificed via promotional markdowns
`SUMX('Sample - Superstore', DIVIDE('Sample - Superstore'[Sales], 1 - 'Sample - Superstore'[Discount], 0) - 'Sample - Superstore'[Sales])`

## 4. Key Financial Insights & Management Commentary
Category Margin Divergence: While Technology, Furniture, and Office Supplies each generated comparable top-line revenue (~$0.7M–$0.8M per category), Furniture's gross margin dropped to ~2.5% compared to ~17% in Technology and Office Supplies.
Primary Driver of Unfavorable Variance: Cost overruns in Furniture and Office Supplies outweighed favorable cost efficiencies in Technology, resulting in a net -$34.62K unfavorable cost variance.
Discounting Impact: Promotional discounts eroded $567K in gross top-line value (~19.8% of pre-discount sales), severely compressing net contribution on high-cost, bulky items.

## 5. Actionable Recommendations
Enforce Discount Guardrails: Cap maximum allowable sales discounts on Furniture SKUs unless bundled with higher-margin Technology or Office Supplies items.
Supplier Cost Review: Audit procurement contracts and freight/handling costs for underperforming Furniture lines where actual costs exceeded standard cost benchmarks.
Segment-Level Pricing Optimization: Use the interactive Region and Segment slicers during monthly FP&A reviews to tighten margin floors in high-discount territories.

## 6. How to View & Interact With This Report
Download `gross_margin_variance.pbix` from this repository.
Open the file in Power BI Desktop (free).
Filter by Region and Segment using the bottom slicers to inspect localized gross margin and cost variance performance.
