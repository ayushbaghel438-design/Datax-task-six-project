# Interview Questions - Answers

1. **Group by month and year?** Extract both parts and put both in GROUP BY: `GROUP BY YEAR(order_date), MONTH(order_date)` (MySQL/SQL Server), `EXTRACT(YEAR/MONTH FROM order_date)` (PostgreSQL), `strftime('%Y-%m', order_date)` (SQLite). Grouping by month alone would merge Jan 2023 with Jan 2024.
2. **COUNT(*) vs COUNT(DISTINCT col)?** `COUNT(*)` counts all rows (NULLs included). `COUNT(DISTINCT order_id)` counts unique non-NULL values - needed here since one order can have multiple line-item rows (7,943 rows vs 4,979 orders).
3. **Monthly revenue?** `SUM(amount)` grouped by year and month.
4. **Aggregate functions?** Functions that collapse many rows into one value: SUM, AVG, COUNT, MIN, MAX (also STDDEV, GROUP_CONCAT/STRING_AGG).
5. **NULLs in aggregates?** SUM/AVG/MIN/MAX/COUNT(col) ignore NULLs; COUNT(*) does not. Use `COALESCE(amount,0)` (or ISNULL in SQL Server) when NULL should count as 0. Note AVG ignores NULLs, so it differs from SUM/COUNT(*).
6. **ORDER BY vs GROUP BY?** GROUP BY forms groups for aggregation; ORDER BY sorts the final result. Neither replaces the other.
7. **Top 3 months by sales?** GROUP BY month, `ORDER BY SUM(amount) DESC`, then `LIMIT 3` (MySQL/PostgreSQL/SQLite) or `TOP 3` (SQL Server).
