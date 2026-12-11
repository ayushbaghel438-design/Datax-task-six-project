# Datax-task-seven-project
# Task 6: Sales Trend Analysis Using Aggregations

## Objective
Analyze monthly revenue and order volume from an `online_sales` table using SQL aggregation functions and time-based grouping.

## Tool Used
SQL Server (SSMS) - T-SQL

## Dataset
`online_sales.csv` - synthetic data, Jan 2023 to Dec 2024:
- 7,943 rows, 4,979 unique orders (one order can have multiple line items)
- 79 NULL `amount` values, kept on purpose to demonstrate NULL handling
- Columns: `order_id`, `order_date`, `amount`, `product_id`

## Files
| File | Description |
|---|---|
| `Task6_SSMS_Full_Script.sql` | SQL script: creates DB + table + data and runs all analysis queries (SSMS) |
| `online_sales.csv` | Dataset |
| `results.md` | Results table of every query |
| `interview_answers.md` | Answers to the 7 interview questions |
| `screenshots/` | SSMS output screenshots |

## Approach
1. **Data check**: row count, unique orders, NULL amounts, date range.
2. **Monthly revenue and volume**: `SUM(ISNULL(amount,0))` and `COUNT(DISTINCT order_id)` with `GROUP BY YEAR(order_date), MONTH(order_date)` and `ORDER BY`.
3. **Average order value** per month.
4. **Month-over-month growth** using `LAG()`.
5. **Top 3 months** by revenue using `TOP 3` + `ORDER BY ... DESC`.
6. **Specific period** (Jan-Jun 2024) using a `WHERE` date range.
7. **Yearly summary** and top products.

## Key Results
| Metric | Value |
|---|---|
| Revenue 2023 | 3,743,521.46 (2,303 orders) |
| Revenue 2024 | 4,279,647.69 (2,676 orders) |
| Year-over-year revenue growth | about +14.3% |
| Top month | Dec 2024: 604,105.17 (364 orders) |
| 2nd / 3rd | Nov 2024: 526,366.86 / Dec 2023: 506,332.33 |

### Insights
- Strong seasonality: November and December are the peak months in both years.
- February is the weakest month in both years.
- Average order value is stable (about 1,450 to 1,840), so revenue growth is driven by the number of orders, not bigger baskets.

## Screenshots
**Data check and monthly revenue**
![](screenshots/01_data_check_and_monthly_revenue.png)

**Monthly revenue and order volume**
![](screenshots/02_monthly_revenue_order_volume.png)

**MoM growth and Top 3 months**
![](screenshots/03_mom_growth_and_top3_months.png)

**Jan-Jun 2024, yearly summary and top products**
![](screenshots/04_jan_jun_2024_yearly_and_top_products.png)

## How to run
1. Open `Task6_SSMS_Full_Script.sql` in SSMS and press F5 (creates `SalesDB` and loads data).
2. Select any query below the verification step and press F5.
