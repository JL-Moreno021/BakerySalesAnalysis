# Bakery Sales & Profitability Dashboard
![alt text](images/bakery_sales_profitability.png)

    An excel dashboard highlighting the sales and profitability performance of the bakery. The dashboard includes KPIs, sales timeline, and product profitability with year and season filtering.

## Deliverables
1. KPIs
    - Total Revenue
    - Net Profit
    - Average Order Value
    - Average Profit Margin

2. Combo chart
    - Total Orders
    - Net Profit

3. High-Margin Profit Products
    - Top 10

4. Net Profit Share by Category

## Key Actions

Function|Table|Row|Column|Value Agg.|Table Agg.
---|---|---|---|---|---
|Dashboard|KPIs|Year|Total Revenue Per Order<hr>Gross Profit<hr>Net Profit<hr>Profit Margin<hr>Average Order Value|Unit Price * Quantity<hr>Total Bill<hr>Profit<hr>Profit/Total Bill<hr>Gross Profit/Total Orders|SUM()<hr>SUM()<hr>SUM()<hr>AVG()<hr><br>
|Dashboard|Monthly Sales|Months|Total Orders<hr>Net Profit|Order ID<hr>Profit|COUNT()<hr>SUM()
|Dashboard|High-Margin Profit Products (Top 10)|Product|Profit|SUM()
|Filter| | | | |Year
|Filter| | | | |Season
