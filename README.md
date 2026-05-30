# Sales Performance Dashboard - Excel Data Analysis Project

## Project Story

This project tells the story of a retail sales operation in India during the first half of 2025. The business recorded 100 orders across 5 major regions, 5 salespersons, 4 product categories, and 4 payment methods. The goal was not only to calculate sales numbers, but to convert raw order-level data into a clear business narrative that helps leaders understand where revenue is coming from, who is driving profit, and which areas deserve attention.

The final output is an interactive-style sales dashboard built with Excel analysis logic and supported by an HTML dashboard view. It summarizes revenue, profit, order activity, customer ratings, regional performance, category trends, payment behavior, and salesperson contribution.

## Business Objective

The dashboard was designed to answer practical sales questions:

- How much revenue and profit did the business generate?
- Which product categories contributed the most to sales?
- Which regions performed best and which need improvement?
- Who are the top-performing salespersons?
- Which months showed the strongest business momentum?
- What payment methods are customers using most?
- Which orders are high-profit and which are low-profit?

## Dataset Overview

The dataset represents sales transactions from January to June 2025.

| Field | Description |
| --- | --- |
| Order ID | Unique order identifier |
| Date / Month | Order period used for trend analysis |
| Region | Sales location across Indian cities |
| Salesperson | Employee responsible for the order |
| Category | Product category sold |
| Revenue | Total sales value generated |
| Profit | Profit earned from the order |
| Discount | Discount applied to the order |
| Payment Method | Customer payment mode |
| Customer Rating | Customer satisfaction score |

## Key Performance Indicators

| KPI | Value | Analyst Interpretation |
| --- | ---: | --- |
| Total Revenue | Rs. 26,48,512 | The business generated strong half-year sales across 100 orders. |
| Total Profit | Rs. 3,95,145 | Profit margin stands at 14.9%, showing healthy but improvable profitability. |
| Total Orders | 100 | The dataset provides a focused view of order-level performance. |
| Average Order Value | Rs. 26,485 | Each order contributes meaningful revenue on average. |
| Average Customer Rating | 3.80 / 5 | Customer experience is positive, but not yet excellent. |
| Highest Single Order | Rs. 92,141 | A large order from Pune shows strong high-value sales potential. |
| Minimum Profit | Rs. 20.07 | Some transactions are barely profitable and need margin review. |

## Executive Summary

The business earned Rs. 26.5 lakh in revenue and Rs. 3.95 lakh in profit during January to June 2025. Clothing was the strongest category by revenue, while Mumbai was the leading region. Amit delivered the highest profit among salespersons, and May was the strongest revenue month.

However, the dashboard also shows that performance is not evenly distributed. Some regions generate high sales but lower profit efficiency, some categories contribute more revenue than others, and a few high-revenue orders do not always translate into high profit. This makes the dashboard useful for both growth planning and margin control.

## Revenue by Category

| Category | Revenue | Profit |
| --- | ---: | ---: |
| Clothing | Rs. 8,92,229 | Rs. 1,29,362 |
| Furniture | Rs. 7,60,766 | Rs. 1,17,587 |
| Groceries | Rs. 5,22,677 | Rs. 77,526 |
| Electronics | Rs. 4,72,841 | Rs. 70,670 |

### Insight

Clothing is the strongest revenue category, contributing the highest sales and profit. Furniture follows closely and also performs well on profit. Electronics has the lowest revenue among the four categories, which may indicate lower demand, lower order volume, or smaller basket size.

### Business Recommendation

The company should continue investing in Clothing and Furniture while reviewing Electronics performance. Electronics may need better pricing, promotional campaigns, product bundling, or region-specific targeting.

## Revenue by Region

| Region | Revenue | Profit |
| --- | ---: | ---: |
| Mumbai | Rs. 6,62,191 | Rs. 94,667 |
| Delhi | Rs. 5,38,252 | Rs. 79,513 |
| Chennai | Rs. 5,11,434 | Rs. 90,785 |
| Bangalore | Rs. 4,84,658 | Rs. 72,655 |
| Pune | Rs. 4,51,977 | Rs. 57,525 |

### Insight

Mumbai is the revenue leader, but Chennai is very strong in profit relative to its revenue. Pune has the lowest revenue and profit among the listed regions, despite having the highest single order in the dataset.

### Business Recommendation

Mumbai should remain a priority market because of its scale. Chennai deserves attention as a profit-efficient region. Pune needs deeper investigation because one large order is not enough to lift overall regional performance.

## Monthly Trend Analysis

| Month | Revenue | Profit |
| --- | ---: | ---: |
| Jan | Rs. 3,40,434 | Rs. 48,458 |
| Feb | Rs. 3,75,650 | Rs. 46,914 |
| Mar | Rs. 5,22,722 | Rs. 94,113 |
| Apr | Rs. 3,15,227 | Rs. 43,151 |
| May | Rs. 6,69,810 | Rs. 97,946 |
| Jun | Rs. 4,24,670 | Rs. 64,562 |

### Insight

May was the strongest month, generating Rs. 6.70 lakh in revenue and Rs. 97,946 in profit. March was also strong, especially in profitability. April was the weakest month, suggesting a possible seasonal dip or reduced sales activity.

### Business Recommendation

Management should review what drove the May spike, such as campaigns, seasonal demand, salesperson activity, or category mix. If the drivers are repeatable, they can be used to improve weaker months like April.

## Salesperson Performance

| Salesperson | Revenue | Profit |
| --- | ---: | ---: |
| Amit | Rs. 7,23,534 | Rs. 1,11,167 |
| Rahul | Rs. 6,55,509 | Rs. 95,522 |
| Sneha | Rs. 4,52,393 | Rs. 80,468 |
| Karan | Rs. 4,68,807 | Rs. 59,275 |
| Priya | Rs. 3,48,270 | Rs. 48,713 |

### Insight

Amit is the strongest contributor by both revenue and profit. Rahul is also a high performer, while Sneha shows good profit generation compared with her revenue. Priya has the lowest revenue and profit, which may reflect territory, product mix, or opportunity pipeline differences.

### Business Recommendation

The sales team can use Amit and Rahul's performance patterns as benchmarks. Sneha's profitability should also be studied because she appears efficient even with lower revenue than Karan.

## Payment Method Analysis

| Payment Method | Revenue |
| --- | ---: |
| Net Banking | Rs. 7,95,122 |
| UPI | Rs. 6,53,158 |
| Card | Rs. 6,11,280 |
| Cash | Rs. 5,88,953 |

### Insight

Net Banking is the highest revenue-generating payment method, followed by UPI. Digital payments dominate the payment mix, which suggests customers are comfortable with non-cash transactions.

### Business Recommendation

The business should continue optimizing digital payment experiences. Since UPI is also strong, offers or cashback campaigns through UPI could increase order conversion.

## High-Profit Order Classification

The dashboard uses an IF-based classification:

```excel
=IF(Profit>5000,"High","Low")
```

Orders with profit greater than Rs. 5,000 are classified as High Profit. Orders below or equal to Rs. 5,000 are classified as Low Profit.

### Insight

This classification quickly separates strong margin orders from weaker ones. For example, some high-revenue orders still fall into the low-profit group, which shows why revenue alone is not enough for decision-making.

### Business Recommendation

The company should review discounts, category margins, and salesperson pricing decisions for low-profit orders. A large order should still protect margin.

## Excel Concepts Used

This project demonstrates core data analyst skills in Excel:

- `SUM` to calculate total revenue and profit
- `AVERAGE` to calculate customer rating and average order value
- `COUNT` and `COUNTIF` to measure order volume and category-specific orders
- `SUMIF` to calculate region-specific revenue
- `MAX` and `MIN` to identify highest and lowest values
- `IF` to classify orders into profit levels
- Pivot-style summaries for categories, regions, months, salespersons, and payment methods
- Dashboard layout design for KPI cards, charts, and tables
- Data storytelling to turn calculations into business recommendations

## Dashboard Features

- KPI summary for revenue, profit, orders, rating, and margin
- Category-wise revenue and profit analysis
- Region-wise sales comparison
- Monthly revenue and profit trend
- Salesperson ranking by profit
- Payment method revenue split
- Top order table with profit classification
- Clean visual design for executive presentation

## Files in This Repository

| File | Purpose |
| --- | --- |
| `sales_dashboard and analysis.xlsx` | Main Excel workbook containing sales data and analysis |
| `Sales_Dashboard.html` | HTML dashboard version with visual storytelling |
| `README.md` | Project documentation and analyst case study |

## Final Business Takeaway

The dashboard shows a business with strong overall sales, led by Clothing, Mumbai, Amit, and the month of May. At the same time, it highlights the importance of profit-focused decision-making. The strongest revenue areas are not always the most efficient profit areas, and some large orders may still need margin control.

From a data analyst perspective, this project proves how Excel can move beyond simple reporting. With the right formulas, summaries, visuals, and business interpretation, raw sales data becomes a decision-making tool.
