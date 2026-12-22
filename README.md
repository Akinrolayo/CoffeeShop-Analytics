# Coffee Shop Sales: From Data Cleaning to Dashboard

**Manny (Akinrolayo Faith Emmanuel)**

This project turns a small coffee shop sales sheet into a one-page Excel dashboard. It covers **5 January to 5 February 2025** and includes 24 order rows. After excluding the zero-quantity order, the shop recorded **23 sales totaling $166.75**.

## Dashboard preview

![Coffee Shop Sales Dashboard](assets/coffee-shop-dashboard.jpg)

The dashboard puts total revenue, valid orders, average order value, and average customer rating first, then compares product revenue and weekly sales. Its design uses a navy header, coffee-brown accents, and a light background.

## Key findings

| Question | Finding |
| --- | --- |
| How much did the shop sell? | **$166.75** across 23 sales; average order value **$7.25** |
| Which product earned the most? | **Latte: $36.50**, followed by Cookie at $26.50 |
| Which product earned the least? | **Iced Tea: $11.75** |
| Which category led? | **Pastry: $68.50**, just ahead of Hot Drinks at $67.00; Cold Drinks made $31.25 |
| How did customers pay? | Cash: 13 orders and $99.50 (about 60% of revenue); Card: 10 orders and $67.25 (about 40%) |
| How did sales move over time? | The first week was highest at **$51.75**. Later weeks ranged from $22.50 to $35.75; the final week is incomplete. |
| How satisfied were customers? | Average rating: **4.1 out of 5** across rated orders |

## Data cleaning and analysis

| Issue found | Treatment |
| --- | --- |
| One date was stored as text | Converted it to a real date so date formulas include it. |
| Payment method appeared as both “card” and “Card” | Standardized the value to “Card.” |
| Order 1019 had a quantity of zero | Flagged it and excluded it from order count, average order value, and minimum sale. |
| Two customer ratings were zero | Treated them as unrated and excluded them from the average rating. |
| Outlier formula checked category text and flagged the wrong rows | Rebuilt the check using each order’s total sales and the 1.5 × interquartile range rule. One $20 Cookie order is flagged. |
| Minimum sale included the zero-quantity order | Recalculated the minimum as **$1.50**. |
| “Product vs Total Sales” chart counted orders | Changed the chart and its pivot table to sum revenue. |
| Pivot source included the total row | Restricted the source range to order rows only. |

The `data` worksheet contains the order-level records and calculated sales fields. The `Calc` worksheet holds the totals used by the charts. The dashboard headline figures and charts are formula-driven; refresh pivot tables in Excel after changing the source data.

### Supporting workbook views

**Order data**

![Coffee shop order data](assets/coffee-shop-data.jpg)

**Chart calculation tables**

![Dashboard calculation tables](assets/coffee-shop-calculations.jpg)

## Dashboard design

- **Headline figures:** total revenue, valid order count, average order value, and average rating.
- **Product revenue:** sorted horizontal bars make products easy to compare.
- **Weekly revenue:** a line chart groups weeks from 5 January.
- **Category revenue:** columns compare Hot Drinks, Pastry, and Cold Drinks.
- **Payment mix:** a doughnut chart compares cash and card revenue.
- **Visual style:** navy header, coffee-brown accents, light background, and chart data labels.

## Limitations and next steps

- This is a small sample covering about one month; the results are observations, not established trends.
- Prices vary for the same product. Confirm whether this reflects sizes, discounts, or entry errors.
- One Latte is listed under Cold Drinks. Confirm whether it was an iced latte.
- Check whether order 1019 was a cancellation.
- Collect more months of data before making stock or staffing decisions.

## Workbook

[Download the Excel workbook](./cofee%20shop%20sales.xlsx)
