# ClipKart Sales Dashboard

An interactive Power BI dashboard that turns raw ClipKart sales data into a one-page performance report for FY 2027. It shows total revenue, orders and average order value, and breaks revenue down by category, product and city.

![ClipKart Dashboard](dashboard.png)

## Overview

The dashboard helps answer questions like:

- How much revenue did ClipKart make, and from how many orders?
- Which product categories bring in the most revenue?
- Which products and cities perform best?
- How does revenue change with price?

## Dataset

- **Source:** ClipKart sales data [add where it came from, e.g. provided with the course]
- **Size:** about 1,000 orders
- **Fields used:** revenue, price, quantity, category, product and city

## Tools Used

| Category | Tools |
|---|---|
| Visualization | Power BI Desktop |
| Calculations | DAX |

## Dashboard Contents

**KPI cards**
- Total Revenue
- Total Orders
- Sum of Quantity
- Average Order Value
- Top Product Revenue

**Charts**
- **Category vs Revenue:** bar chart comparing revenue across categories
- **Top Revenue Products:** table of the best-selling products by revenue
- **Top Performing Cities:** bar chart of revenue by city
- **Revenue by Category:** donut chart showing each category's share
- **Price vs Revenue:** line chart showing how revenue changes with price

## Key Insights

- Total revenue was about **6.16M** from roughly **1K orders** and **2K units sold**, with an average order value of about **6.16K**
- **Chennai** is the top-performing city by revenue, and **Bangalore** is the lowest of the five cities
- Revenue is split almost evenly across **Clothing, Electronics and Groceries** (about 32% to 34% each)
- **Phone** is the top product by revenue, at about **838K**

## Project Structure

```
clipkart-sales-dashboard/
|-- proj_1.pbix       # Power BI dashboard file
|-- dashboard.png     # screenshot of the dashboard
|-- data/             # source data
|-- README.md
```

## How to Open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only)
2. Download `proj_1.pbix` from this repository
3. Open it in Power BI Desktop to explore the dashboard

## Acknowledgements

- Built while learning from CodeWithHarry's Data Analytics course

## Author

**Manishka Roul**
B.Tech IT student | Aspiring Data Analyst
[LinkedIn](https://www.linkedin.com/) | [GitHub](https://github.com/)
