# Pizza sales | Revenue, demand and product mix

**PostgreSQL · Power BI** · January–December 2015

[View the two-page report](Vizualizations.pdf) · [Open the Power BI file](Vizualizations.pbix) · [Review the SQL results](SQL%20Queries%20and%20Results.md)

**Which pizza led sales?** The answer depends on the metric. Classic Deluxe sold the most pizzas (2,453), while Thai Chicken earned the most revenue (43,434.25) despite ranking fifth by quantity. I compared both measures so a manager could distinguish demand for ingredients from each product’s contribution to sales.

[![Power BI report showing order trends, category volume and revenue by pizza size](https://raw.githubusercontent.com/fardiiin/fardiiin.github.io/main/assets/02.jpg)](Vizualizations.pdf)

## Sales at a glance

| Metric | 2015 result | Calculation |
| --- | ---: | --- |
| Revenue | 817,860.05 | Sum of line totals |
| Orders | 21,350 | Distinct order IDs |
| Pizzas sold | 49,574 | Sum of quantities |
| Average order value | 38.31 | Revenue ÷ orders |
| Pizzas per order | 2.32 | Pizzas sold ÷ orders |

One order can span several rows, and one row can include multiple pizzas. Counting distinct orders keeps both averages meaningful.

## What the report shows

- **[Fridays led with 3,538 orders](Images_SQL/daily_trend.jpg).** July was the busiest month with [1,935 orders](Images_SQL/monthly_trend.jpg). I’d check the hourly pattern before changing shift coverage.
- **Large pizzas accounted for 45.89% of revenue.** The Classic category led unit sales with 14,888 pizzas. These figures give a starting point for planning dough and packaging needs.
- **Product rankings change with the measure.** Compare the [top five by quantity](Images_SQL/top5_q.jpg) with the [top five by revenue](Images_SQL/top5_rev.jpg). The dataset lacks ingredient costs, so neither ranking establishes profitability.

## Explore the analysis

1. Open the [PDF](Vizualizations.pdf) for the overview and product rankings, or use Power BI Desktop to explore the date, category and size filters in the [PBIX file](Vizualizations.pbix).
2. To reproduce the SQL results, import [pizza_sales.csv](pizza_sales.csv) into a fresh PostgreSQL table named `pizza_sales`. Use the CSV headers, with `order_date` as text, `quantity` as an integer and prices as `numeric`.
3. Run [code.sql](code.sql) once on that working copy. The script parses dates as `DD-MM-YYYY`, creates `order_date_f` and **drops the original date column**. Reimport the CSV before rerunning the full script.

The [source dataset](https://drive.google.com/drive/folders/17U0ah6Q4MJM_wIn_Xl4fHc-1fO6Q4s6z) was provided by [Data Tutorials](https://www.youtube.com/@datatutorials1).

---

[Fardin Islam Mahin](https://fardiiin.github.io/) · [More projects](https://fardiiin.github.io/#work)
