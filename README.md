# Retail Sales Dashboard (2025)

An interactive three-page Power BI report analyzing 2025 sales performance, profitability, regional store metrics, and customer purchasing behavior across eight retail locations (January 1 – December 20, 2025).

## 📊 Dashboard Preview

### 1. Executive Summary
![Executive Summary](images/executive_summary.png)

### 2. Store Performance
![Store Performance](images/store_performance.png)

### 3. Product & Customer
![Product & Customer](images/product_customer.png)

## 🎯 Headline KPIs (Full Year 2025)
- **Total Revenue:** $300,175.85 ($300.18K)
- **Gross Profit:** $116,670.95 ($116.67K)
- **Profit Margin:** 38.87%
- **Total Orders:** 673
- **Average Order Value (AOV):** $446.03

## 💡 Key Business Insights
- **Regional Performance:** The **West** region leads revenue at **$99,518.95** (38.28% margin), followed by **North** ($73,489.15), **East** ($69,098.14), and **South** ($58,069.61).
- **Top & Most Profitable Stores:** **Bayfront Plaza** generates the highest revenue (**$49,957.11**) and gross profit (**$19,318.71**), while **Liberty Square** achieves the highest profit margin (**41.01%**).
- **Seasonality:** Monthly revenue peaks in **May** and **March**, with a strong Q4 rebound across **November** and **December**.
- **Product & Category Mix:** **Furniture** accounts for more than half of all sales at **$153.41K (51.11%)**, followed by **Electronics** at **$90.06K (30.00%)**, **Accessories** at **$34.84K (11.61%)**, and **Home Office** at **$21.87K (7.29%)**. The **Loft Standing Desk** is the #1 revenue-generating SKU.
- **Customer & Payment Trends:** The **Consumer** segment drives the majority of revenue ahead of **Small Business** and **Corporate** buyers. **Card** is the preferred payment method (**$127.27K / 42.40%**), followed by **Online** (**24.27%**), **UPI** (**22.04%**), and **Cash** (**11.29%**).

## 🛠️ Data Model & Technical Highlights
- **Star Schema Architecture:** Fact table (`retail_sales`, 1,031 rows) linked via active one-to-many relationships to `stores` (8 locations) and `products` (15 SKUs).
- **DAX Measures:** Row-level revenue and cost calculations using `SUMX` and `RELATED`, `DISTINCTCOUNT` for unique orders, and safe division via `DIVIDE`.
- **Interactive UX:** Cross-page synced slicers for Region, Product Category, and Order Date, plus Top 5 product filtering, expandable Region-to-Store matrix hierarchy, and conditional data bars.

## 📂 Repository Contents
- `Retail_Sales_Dashboard_2025.pbix` — Interactive Power BI Desktop report file
- `Retail_Sales_Dashboard_2025.pdf` — Static PDF export of all three dashboard pages
- `data/` — Raw CSV source tables (`retail_sales.csv`, `stores.csv`, `products.csv`)
- `images/` — Dashboard page screenshots
