# Olist E-Commerce Analytics (Alteryx + Tableau)

BI project on the Olist Brazilian e-commerce dataset: joining nine relational tables in Alteryx, engineering delivery and revenue metrics, and visualising sales and delivery performance in Tableau.

**[Live dashboard on Tableau Public](https://public.tableau.com/views/olist-ecommerce-analytics_17894741849530/Dashboard1)**

![E-commerce dashboard](Screenshots/dashboard.png)

## Overview

Business questions covered: how revenue moves over time, which states and product categories drive it, how customers pay, and how reliably orders arrive on time.

## Data

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce): nine related CSVs (customers, orders, order items, payments, reviews, products, sellers, geolocation, category name translation).

The raw CSVs are not stored in the repo. Download them and place them in a local `Datasets/` folder.

## Data preparation (Alteryx)

- Joined the nine tables into a single analysis dataset
- Filtered to delivered orders with a real delivery date
- Engineered `delivery_days`, a `late_flag` (delivered after the estimate), an on-time flag, and `delivery_band` (0–3, 4–7, 8–14, 15+ days)
- Translated category names to English, with an `unknown` fallback
- Exported `items_clean.csv` and `orders_clean.csv`

![Alteryx workflow](Screenshots/alteryx_flow.png)

## Dashboard (Tableau)

| View | Shows |
|---|---|
| Revenue trend | Revenue over time |
| By state | Revenue by state with a choropleth map |
| Top categories | Top 10 product categories by revenue |
| Payment mix | Share of each payment type |
| Delivery performance | On-time vs. late and delivery time bands |
| Order breakdown | Revenue split per order |

## Files

| File | Description |
|---|---|
| `olist-ecommerce.yxmd` | Alteryx workflow |
| `olist-ecommerce.twb` | Tableau workbook |
| `olist-ecommerce-analytics.twbx` | Packaged workbook with data bundled (opens directly in Tableau) |
| `Screenshots/` | Dashboard and workflow images |

## Tech

Alteryx Designer · Tableau
