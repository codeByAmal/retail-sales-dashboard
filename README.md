# Retail Sales Dashboard (2025)

An interactive three-page Power BI report analyzing 2025 sales performance, profitability, regional store metrics, and customer purchasing behavior across eight retail locations.

## 📊 Dashboard Preview

### 1. Executive Summary
![Executive Summary](images/executive_summary.png)

### 2. Store Performance
![Store Performance](images/store_performance.png)

### 3. Product & Customer Analysis
![Product & Customer](images/product_customer.png)

## 🎯 Key Metrics & Findings (Full Year 2025)
- **Total Revenue:** $300,175.85
- **Gross Profit:** $116,670.95
- **Profit Margin:** 38.87%
- **Total Orders:** 673
- **Average Order Value (AOV):** $446.03

## 🛠️ Data Model & Technical Highlights
- **Star Schema Architecture:** Fact table (`retail_sales`, 1,031 rows) linked via active one-to-many relationships to `stores` (8 locations) and `products` (15 SKUs).
- **DAX Measures:** Row-level revenue and cost calculations using `SUMX` and `RELATED`, `DISTINCTCOUNT` for unique orders, and safe division via `DIVIDE`.
- **Interactive UX:** Cross-page synced slicers for Region, Product Category, and Order Date, plus Top N filtering, hierarchical matrix drill-down, and conditional data bars.

## 📂 Repository Contents
- `Retail_Sales_Dashboard_2025.pbix` — Interactive Power BI Desktop report file
- `Retail_Sales_Dashboard_2025.pdf` — Static PDF export of all three dashboard pages
- `data/` — Raw CSV source tables (`retail_sales.csv`, `stores.csv`, `products.csv`)
- `images/` — Dashboard page screenshots
