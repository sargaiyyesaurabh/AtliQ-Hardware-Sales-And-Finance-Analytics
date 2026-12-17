# AtliQ Hardware — Sales & Finance Analytics 

## 📌 Project Overview
**AtliQ Hardware** is a global consumer electronics company manufacturing and selling PCs, laptops, mice, printers, and peripherals across multiple international markets. This end-to-end Business Intelligence project leverages **Microsoft Excel (Power Query, Power Pivot, DAX, and Pivot Tables)** to analyze over 1.5 million sales and finance records from FY 2019 to FY 2021.

The primary goal is to replace static spreadsheets with automated, dynamic reports that track **Net Sales, Gross Margin (GM%), and Target Performance** across customers, products, and regions.

---

## 🎯 Business Objectives
1. **Customer & Market Sales Analytics:** Evaluate customer revenue growth across fiscal years and measure regional performance against sales targets to optimize discount strategies and expansion plans.
2. **Financial Performance (P&L) Reporting:** Build comprehensive Profit & Loss (P&L) statements broken down by **Fiscal Year, Month, Quarter, and Market** to monitor cost efficiency and profitability.
3. **Executive Decision Support:** Design user-empathetic, formatted reports that allow leadership to quickly identify top/bottom-performing products and underperforming markets.

---

## 🛠️ Tech Stack & Skills Applied
* **Microsoft Excel:** Core reporting interface, conditional formatting, custom number formatting (values scaled to millions), and cell styling.
* **Power Query (ETL):** Data extraction, cleaning, handling missing values/duplicates, standardizing text/dates, and building a custom **Fiscal Date Table** (AtliQ's fiscal year runs from **September to August**).
* **Power Pivot & Data Modeling:** Designed a **Star Schema** connecting fact tables (`fact_sales_monthly`, `fact_forecast_monthly`) with dimension tables (`dim_customer`, `dim_product`, `dim_market`, `dim_date`).
* **DAX (Data Analysis Expressions):** Created calculated columns and custom measures for `Net Sales`, `COGS`, `Gross Margin`, `GM %`, `YoY Growth %`, and `Target Variance`.
* **Pivot Tables:** Built dynamic, multi-dimensional financial and sales matrices with interactive slicers.

---

## 📂 Reports Generated
1. **Customer Performance Report:** Tracks Net Sales across FY 2019, FY 2020, and FY 2021 alongside Year-over-Year (YoY) growth for key accounts (e.g., Amazon, Flipkart, Newegg).
2. **Market Performance vs. Target Report:** Compares actual Net Sales against budgeted targets by country/market, highlighting percentage variances.
3. **P&L Statement by Fiscal Year:** Summarizes Gross Sales, Pre-Invoice Deductions, Net Sales, COGS, Gross Margin, and GM% across fiscal years.
4. **P&L Statement by Months & Quarters:** Tracks monthly and quarterly seasonality (incorporating AtliQ's Sep–Aug fiscal calendar).
5. **P&L Statement by Markets:** Evaluates regional profitability and margin variations across global sub-zones.

---

## 💡 Key Business Insights
* **Explosive Top-Line Growth:** Total Net Sales surged by **304.5%** from **$196.7M in FY 2020** to **$598.9M in FY 2021**, driven heavily by the Peripherals & Accessories (P&A) division ($338.4M) and rapid growth in the PC division.
* **Top Regional Market:** **India** emerged as the largest revenue-generating market at **$161.3M** in FY 2021, though it recorded a lower Gross Margin % due to high-volume, competitive pricing.
* **Target Shortfalls:** Overall FY 2021 sales missed the global target by **9.2% (~$54.9M)**, with the USA experiencing the largest absolute shortfall, while markets like France, the UK, South Korea, and Italy exceeded their targets.
* **Seasonality Trends:** Sales consistently peaked between **October and December** (Q1/Q2 of AtliQ's fiscal year), aligning with major festive and holiday shopping seasons.

---

## 🚀 How to Use This Repository
1. Download the `.xlsx` workbook or `.pdf` report exports from this repository.
2. Open the Excel file and ensure **Data Connections / Power Pivot** are enabled to interact with the Pivot Tables and slicers.
3. Use the **Fiscal Year, Market, and Division slicers** to filter metrics dynamically.


