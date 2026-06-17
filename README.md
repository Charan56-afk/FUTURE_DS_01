# Future Interns — Data Science & Analytics (Task 1)

## Business Sales Performance Analytics

A client-ready Excel dashboard analyzing business sales data to surface revenue trends, top-selling products, high-value categories, and regional performance — built for the Future Interns Data Science & Analytics internship.

### 📁 What's in this repo

| File | Description |
|------|-------------|
| `Business_Sales_Performance_Dashboard.xlsx` | Full interactive dashboard: raw transaction data, product/sub-category summary tables, KPI cards, charts, and written insights |

### 🛠️ Tools Used

- **Microsoft Excel** (formula-driven model: SUMIFS, COUNTIFS, LARGE, INDEX/MATCH)
- **Python** (pandas, openpyxl) to construct and format the workbook

### 📊 Dataset

The dashboard runs on a sales transaction dataset structured like the classic Superstore dataset — Order ID, Order Date, Region, Category, Sub-Category, Product Name, Quantity, Discount, Sales, and Profit — covering roughly 3,200 orders across two years (2024–2025). All KPIs, tables, and charts are formula-driven, so dropping in a different sales export on the Raw Data tab automatically recalculates the entire dashboard.

### What the Dashboard Covers

- **KPI summary** — total revenue, total profit, profit margin, order count, average order value
- **Revenue & profit by region** — Central, East, South, West
- **Revenue & profit by category** — Technology, Office Supplies, Furniture
- **Monthly revenue trend** — Jan 2024 through Dec 2025
- **Top 10 products by revenue**
- **Highest-margin sub-categories**

### 🔍 Key Insights & Recommendations

**Regional concentration:** West (34%) and East (28%) generate ~63% of total revenue, while South (17%) lags furthest behind — a regional growth push (local promotions, expanded outreach) is recommended for South and Central.

**Category mix vs. margin trade-off:** Technology drives ~73% of revenue but converts at a mid-tier 15.7% margin, while Office Supplies contributes only ~7% of revenue yet earns the highest margin (21.7%) — bundling high-margin Office Supplies items with Technology orders could lift blended profitability.

**Product concentration risk:** Two SKUs (Office Copier Pro and Compact Copier) account for roughly 39% of total revenue — diversifying promotional spend toward the next tier of products would reduce dependency risk.

**Seasonality:** Revenue builds through each year and peaks Oct–Dec before cooling in Jan–Feb — inventory and marketing budget should be aligned with this cycle.

**Margin review:** Furniture and related sub-categories (Bookcases, Tables, Chairs) post the lowest margins despite healthy revenue, suggesting discounting practices on these lines are worth a closer look.

### 💡 Skills Demonstrated

- Data cleaning and structuring
- Business-focused KPI analysis
- Trend and regional performance analysis
- Dynamic formula-driven reporting
- Dashboard design
- Insight generation and storytelling

---

**Submitted as part of the Future Interns Data Science & Analytics internship program.**
