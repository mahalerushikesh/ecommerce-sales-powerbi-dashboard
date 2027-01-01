
# 🛍️ E-Commerce Sales Analytics Dashboard

A 7-page interactive Power BI report that explores sales, products, advertising, customers, regions and deliveries for a cosmetics brand.

## 📌 Short Description / Purpose

This dashboard turns cosmetic e-commerce order and advertising data into interactive visuals. It is a **practice project built on a simulated client dataset**, covering orders from June 2022 to June 2026.

## 🛠️ Tech Stack

- 📊 **Power BI Desktop:** report design and visuals
- 📂 **Power Query:** data cleaning and transformation
- 🧠 **DAX:** measures and calculated columns
- 📝 **Data Modeling:** orders and products linked by Product ID
- 📁 **File Format:** `.pbix` for the report and `.png` for previews

## 🗂️ Data Source

Simulated data from a client assessment exercise, in two CSV files:

- **Customer orders:** order, customer, location, payment, delivery and return details
- **Products and ads:** brand, category, pricing, ad platform, budget and campaign results

## ✨ Features / Highlights

### Business Problem
Order and advertising data in raw files makes it hard to see how sales, products, regions and deliveries are performing.

### Goal of the Dashboard
To bring these areas into one report that users can filter and explore.

### Walkthrough of Key Visuals

| Page | What it shows |
|---|---|
| Executive Summary | Total order value, orders, customers, average order value, yearly comparison and target gauge |
| Sales Performance | Sales breakdown, monthly trend, and value by category and brand |
| Product Performance | Category treemap, monthly brand ranking and value by product |
| Advertising | Ad spend and order value by platform, plus campaign funnel |
| Customer | Payment methods, customer segments and key influencers of high-value orders |
| Regional | State map and a state-by-category matrix |
| Order & Delivery | Order, payment and delivery details, with a monthly trend |

**Filters and navigation:** slicers and page navigation buttons.

### Business Impact & Insights
- **Sales teams** can compare categories, brands and months.
- **Marketing teams** can review spend and campaign activity by platform.
- **Operations teams** can check payment and delivery status.

### ⚠️ Data Limitations
- Total order value includes cancelled and returned orders.
- Some product names differ between the two files for the same Product ID.
- Some order totals do not match their price, quantity and charges.
- These issues mean the results should not be used for real business decisions.

## 🖼️ Screenshots / Demos

### Executive Summary
![Executive Summary](screenshots/01_executive_summary.png.png)

### Sales Performance
![Sales Performance](screenshots/02_sales_performance.png.png)

### Product Performance
![Product Performance](screenshots/03_product_performance.png.png)

### Advertising
![Advertising](screenshots/04_advertising.png.png)

### Customer
![Customer](screenshots/05_customer.png.png)

### Regional
![Regional](screenshots/06_regional.png.png)

### Order & Delivery
![Order and Delivery](screenshots/07_order_and_delivery.png.png)

### Order & Delivery
![Order and Delivery](screenshots/07_order_and_delivery.png)
