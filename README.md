# Pizza Sales Analysis (SQLite + Power BI)

Analysis of 2015 pizza orders (21,350 orders, $817.9K revenue) using SQL and an interactive Power BI dashboard.

## Dashboard

**Page 1: Home Report**

![Home Report](images/dashboard_1.png)

**Page 2: Best and Worst Sellers**

![Best and Worst Sellers](images/dashboard_2.png)

## Tools
SQLite, SQL (JOINs, subqueries, window functions), Power BI, DAX

## Dataset
4 tables: `orders`, `order_details`, `pizzas`, `pizza_types`

## What I did
- Wrote 13 SQL queries covering total orders, revenue, highest-priced pizza, popular sizes, top pizzas, category sales, hourly demand, daily average, revenue share, cumulative revenue and top 3 pizzas per category
- Built a 2-page Power BI dashboard with KPIs, daily and monthly trends, category and size splits, and best and worst sellers, with category and month filters

## Key insights
- Classic category contributes 27% of revenue
- Thai Chicken Pizza is the top revenue pizza ($43.4K)
- Classic Deluxe Pizza is the most ordered pizza
- Orders peak at 12-1 PM and 5-7 PM

## Files
- `pizza_sales_csv/`: source CSV files (orders, order_details, pizzas, pizza_types)
- `pizza_sales_queries.sql`: all 13 SQL queries
- `Pizza-Sales-Data-Analysis-Using-SQLite.pptx`: SQL analysis presentation
- `Pizzasales_Dashboard.pbix`: Power BI dashboard file
- `Pizzasales_Dashboard.pdf`: Power BI dashboard report
- `images/`: dashboard screenshots
