# Coffee Shop Sales

### From raw sales data to an Excel dashboard

**Manny (Akinrolayo Faith Emmanuel)** · 5 January–5 February 2025

![Coffee Shop Sales Dashboard](assets/coffee-shop-dashboard.jpg)

> **The result:** a cleaned sales dataset and a one-page dashboard that makes revenue, product performance, weekly sales, category mix, payment mix, and customer ratings easy to scan.

## At a glance

| Revenue | Valid sales | Avg. order value | Avg. rating |
| :---: | :---: | :---: | :---: |
| **$166.75** | **23** | **$7.25** | **4.1 / 5** |

*The source contains 24 order rows. The zero-quantity order is excluded from sales count and average order value.*

## What the data says

| Best performer | Category leader | Payment mix | Weekly high |
| --- | --- | --- | --- |
| Latte — **$36.50** | Pastry — **$68.50** | Cash — **$99.50** (about 60%) | **$51.75** in the first week |
| Lowest: Iced Tea — $11.75 | Hot Drinks — $67.00; Cold Drinks — $31.25 | Card — $67.25 (about 40%) | Later weeks: $22.50–$35.75; final week is incomplete |

## Dashboard

The Excel dashboard pairs four headline metrics with visual comparisons:

- **Product revenue:** ranked horizontal bars
- **Weekly revenue:** line chart with weeks counted from 5 January
- **Category revenue:** columns for Hot Drinks, Pastry, and Cold Drinks
- **Payment mix:** doughnut chart for Cash and Card

The headline figures and charts are formula-driven. A separate `Calc` worksheet holds chart totals; refresh pivot tables in Excel after changing the source data.

<details>
<summary>Explore the workbook screenshots</summary>

**Order data**

![Coffee shop order data](assets/coffee-shop-data.jpg)

**Chart calculation tables**

![Dashboard calculation tables](assets/coffee-shop-calculations.jpg)

</details>

## Data quality: issues fixed

| Issue | Fix |
| --- | --- |
| Date stored as text | Converted it to a real date. |
| Payment method used both “card” and “Card” | Standardized to “Card.” |
| Order 1019 had zero quantity | Flagged it and excluded it from the order count, average order value, and minimum sale. |
| Two ratings were zero | Treated them as unrated; excluded them from the average rating. |
| Outlier check referenced category text | Rebuilt it on order total sales using the 1.5 × IQR rule; one $20 Cookie order is flagged. |
| Minimum sale included the zero-quantity order | Recalculated as **$1.50**. |
| Product chart counted orders instead of revenue | Changed the chart and pivot table to sum sales. |
| Pivot source included the total row | Restricted it to order rows only. |

## Important context

This is a small sample covering about one month, so the results are observations—not established trends. Prices vary for the same product, one Latte is classified under Cold Drinks, and order 1019 may be a cancellation. Confirm these details and collect more months of data before making stock or staffing decisions.

## Get the workbook

[Download the Excel workbook](./coffee_shop_dashboard.xlsx)

*Workbook worksheets include `Dashboard`, `data`, `Calc`, and supporting pivot tables.*
