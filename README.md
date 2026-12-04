# Retail Sales Performance Dashboard (Power BI)

A three-page Power BI report analysing **12,000 retail orders (January 2024 to December 2025)**. It answers three business questions: how the business is performing, where it actually makes money, and what gets returned and why customers are unhappy.

**Tools:** Power BI Desktop (DAX, Power Query) · **Dataset:** public retail orders dataset, https://github.com/diyadevaraj/retail-sales-powerbi-dashboard?utm_source=chatgpt.com

---

## Dashboard preview

### 1. Sales Overview
![Sales Overview](images/dashboard-1-sales-overview.png)

### 2. Profitability and Discounts
![Profitability and Discounts](images/dashboard-2-profitability-discounts.png)

### 3. Returns and Customer Experience
![Returns and Customer Experience](images/dashboard-3-returns-customer-experience.png)

A PDF export of all pages is in [`powerbi/Retail_Sales_Dashboard.pdf`](powerbi/Retail_Sales_Dashboard.pdf).

---

## Headline numbers

| Metric | Value |
|---|---|
| Total sales | $1.98M |
| Total profit | $614K |
| Profit margin | 31.0% |
| Orders | 12,000 |
| Average order value | $165.32 |
| Customers | 2,130 |
| Return rate | 8.4% (1,004 orders) |
| Revenue lost to returns | about $170K |
| Average customer rating | 4.19 / 5 |

---

## Questions and findings

### Page 1: How is the business doing overall?

- **Sales grew 18.1% in 2025** ($1.07M, up from $0.91M in 2024). Profit grew by a similar 18.2%.
- **Electronics brings 45% of all sales** ($900K of $1.98M). The next largest categories, Clothing ($307K) and Home & Kitchen ($290K), are far smaller.
- **November and December are the peak season.** The two months together make up 27% of all sales across the two years.
- **Three regions bring 81% of sales:** North America ($614K), Europe ($515K) and Asia ($470K).
- **Mobile app (42%) and website (40%) dominate**, with physical stores at 19%.
- The best-selling product is the **Tablet** ($267K), followed by the Webcam ($216K).

### Page 2: Where do we actually make money, and do discounts help?

- **Electronics sells the most but earns the least per dollar.** Its profit margin is **17.9%**, compared with 50.8% for Beauty and 46.9% for Clothing.
- **Margin falls steadily as discounts rise:** 34.2% with no discount, 27.7% at 10%, 17.2% at 20% and just **7.2% at 30%**.
- **Bigger discounts do not lead to bigger orders.** The average quantity per order stays at about 1.6 at every discount level.
- **All 44 loss-making orders were 30%-discounted Electronics orders.** No other category or discount level produced a loss.
- The Tablet is the top profit earner ($47K) but at only an 18% margin. The Dress earns nearly as much ($41K) at a 47% margin.
- About 45% of orders carry some discount, and the average discount is 4.9%.

### Page 3: What gets returned, and does delivery speed hurt satisfaction?

- **Clothing has a 19.0% return rate**, about double the next category (Sports, 9.6%). The most-returned products are the Jacket (22.6%), T-Shirt (20.4%) and Dress (19.4%).
- **Online orders are returned more often than in-store ones:** website 9.4% and mobile app 8.9%, against 5.3% for physical stores.
- **Ratings fall as delivery takes longer.** The average rating is about 4.2 to 4.3 for deliveries up to 5 days, then drops to 4.06 at 7 days, 3.90 at 8 days and 3.64 at 10 days. The 10 to 11 day figures rest on small samples (100 and 33 rated orders).

---

## What the data suggests

These are questions the findings raise, not proven causes:

1. **Review discounting on Electronics.** The 30% discount level gives a 7% margin and every loss-making order, with no gain in order size.
2. **Look into why Clothing is returned so often**, for example sizing, quality or product descriptions, since it is the most profitable category after Beauty.
3. **Keep deliveries within about a week.** Satisfaction starts to slip after that.
4. **Prepare for the November and December peak**, which brings over a quarter of sales in two months.

---

## Data and method

- **Source:** [DATASET NAME AND LINK HERE]. 12,000 rows, 19 columns, covering orders, customers, products, discounts, delivery and returns.
- **Data quality checks (Power Query):** checked for duplicate orders (none). 164 blank customer ages and 2,185 blank customer ratings were **left blank rather than filled in**, so averages use only the orders that were actually rated.
- **Data types** were set in Power Query (for example `order_date` as Date).
- **Calculated columns:** Month Start, Year and Discount Label (sorted by discount percentage).
- **Measures (DAX):**

```
Total Sales      = SUM(Sales[total_amount])
Total Profit     = SUM(Sales[profit])
Orders           = COUNTROWS(Sales)
Avg Order Value  = DIVIDE([Total Sales], [Orders])
Profit Margin %  = DIVIDE([Total Profit], [Total Sales])
Avg Discount %   = AVERAGE(Sales[discount_pct]) / 100
Returned Orders  = CALCULATE(COUNTROWS(Sales), Sales[returned] = "Yes")
Return Rate      = DIVIDE([Returned Orders], [Orders])
Revenue Lost     = CALCULATE([Total Sales], Sales[returned] = "Yes")
Avg Rating       = AVERAGE(Sales[customer_rating])
```

- **Design:** 1280 × 720 canvas on a 12-column grid, with the same header, slicers (year, region, category) and KPI row on every page, and a consistent colour theme.

---

## Limitations

- The analysis covers one dataset over two years, so it cannot show longer trends.
- The data has profit but no separate cost breakdown, so margin differences between categories cannot be explained further.
- Links between delivery time, returns and ratings are patterns in the data, not proof of cause.
- Rating averages exclude the 18% of orders with no rating.

---

## Repository contents

| Path | Description |
|---|---|
| `powerbi/Retail_Sales_Dashboard.pbix` | Power BI Desktop file (open to explore and edit) |
| `powerbi/Retail_Sales_Dashboard.pdf` | PDF export of all pages |
| `data/retail_sales_dataset.csv` | Dataset (include only if its licence allows redistribution) |
| `images/` | Dashboard screenshots used in this README |

To explore the report, download the `.pbix` file and open it in the free [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

---

## Credit

Dataset: https://github.com/diyadevaraj/retail-sales-powerbi-dashboard?utm_source=chatgpt.com. 
The dashboard design, DAX measures and written analysis are my own.

## About me

Zorkpo Longlife Barididum · Data Analyst · Linkedin.com/in/longlife-zorkpo-a7b7a931b· zorkpolonglife58@gmail.com

