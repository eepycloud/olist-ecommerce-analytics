[olist-ecommerce-README.md](https://github.com/user-attachments/files/32240308/olist-ecommerce-README.md)
# Olist E-Commerce Analytics (Alteryx + Tableau)

Business intelligence project on the Olist Brazilian e-commerce dataset: joining nine source tables in Alteryx, engineering delivery and revenue metrics, and visualising sales and delivery performance in Tableau.

## Live dashboard
Interactive version on Tableau Public: https://public.tableau.com/views/olist-ecommerce-analytics_17894741849530/Dashboard1

## Overview
The goal was to answer business questions about revenue, product categories, payment behaviour, and delivery performance across Brazil, starting from raw relational tables.

## Data
Olist Brazilian E-Commerce Public Dataset (nine related CSV files: customers, orders, order items, payments, reviews, products, sellers, geolocation, and the category name translation).
Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
> The raw CSVs are not stored in this repo. Download them from the link above and place them in a local `Datasets/` folder.

## Data preparation (Alteryx)
- Joined the nine tables into a single analysis dataset.
- Filtered to delivered orders (`order_status` = delivered with a real delivery date).
- Engineered `delivery_days` (purchase to delivery), a `late_flag` (delivered later than estimated), an on time flag, and a `delivery_band` (0 to 3, 4 to 7, 8 to 14, 15+ days).
- Translated product category names to English, with an "unknown" fallback for missing ones.
- Exported cleaned outputs (`items_clean.csv`, `orders_clean.csv`).

## Dashboard (Tableau)
- Revenue trend over time
- Revenue by state and a choropleth map
- Top 10 product categories
- Payment mix
- Delivery performance
- Order revenue breakdown

## Screenshots
![Alteryx workflow](Screenshots/alteryx_flow.png)
![E-commerce dashboard](Screenshots/dashboard.png)

## Tech stack
Alteryx Designer, Tableau

## Files
- `task 3.yxmd` Alteryx workflow
- `task 3.twb` Tableau workbook, and `olist-ecommerce-analytics.twbx` (packaged version that opens with the data bundled in)
- `Screenshots/` dashboard and workflow images
