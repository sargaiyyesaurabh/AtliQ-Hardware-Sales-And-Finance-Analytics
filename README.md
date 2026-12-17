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

## 💡 Key Business Insights
* **Explosive Top-Line Growth:** Total Net Sales surged by **204.5%** from **$196.7M in FY 2020** to **$598.9M in FY 2021**, driven heavily by the Peripherals & Accessories (P&A) division ($338.4M) and rapid growth in the PC division.
* **Top Regional Market:** **India** emerged as the largest revenue-generating market at **$161.3M** in FY 2021, though it recorded a lower Gross Margin % due to high-volume, competitive pricing.
* **Target Shortfalls:** Overall FY 2021 sales missed the global target by **9.2% (~$54.9M)**, with the USA experiencing the largest absolute shortfall, while markets like France, the UK, South Korea, and Italy exceeded their targets.
* **Seasonality Trends:** Sales consistently peaked between **October and December** (Q1/Q2 of AtliQ's fiscal year), aligning with major festive and holiday shopping seasons.


---

## 📂 Reports Generated
### 1. **Customer Performance Report:** Evaluates customer-wise Net Sales across FY 2019, FY 2020, and FY 2021 along with YoY growth (`21 vs 20 %`), highlighting top accounts like **Amazon ($82.1M)**, **AtliQ Exclusive ($61.1M)**, and **Atliq e Store ($53.0M)**, filterable by **Region, Market, and Division**.
<img width="710" height="893" alt="Customer Performance_1" src="https://github.com/user-attachments/assets/c3a9394e-bbf3-413d-b3ea-fc9e2f3fd7a0" />
<img width="782" height="707" alt="Customer Performance_2" src="https://github.com/user-attachments/assets/6e2a1429-a417-4e97-957c-3d0b64fc6807" />


2. **Market Performance vs Target:** Compares actual Net Sales against budgeted sales targets across markets to track target achievement and variances.
 <img width="875" height="772" alt="Market Performance" src="https://github.com/user-attachments/assets/0089eda5-1715-4cc5-a3c3-d8850e1c678a" />


3. **P & L Year (P&L Statement by Fiscal Year):** Summarizes annual Net Sales, COGS, Gross Margin, and GM% across fiscal years.
<img width="1015" height="532" alt="P L By Fiscal Year" src="https://github.com/user-attachments/assets/9426f323-e552-4cf1-b3bd-f5979bfd3077" />


4. **P & L Months (P&L Statement by Fiscal Months & Quarters):** Tracks monthly and quarterly financial performance from September to August, stacked by Fiscal Year (FY 2019, FY 2020, etc.) with interactive filters for **Market, Region, Division, Customer, and FY**.
<img width="1157" height="1035" alt="P L Months" src="https://github.com/user-attachments/assets/41a268ce-935a-4742-a765-5870aac75a07" />

---

## 🚀 How to Use This Repository
1. Download the `.xlsx` workbook or `.pdf` report exports from this repository.
2. Open the Excel file and ensure **Data Connections / Power Pivot** are enabled to interact with the Pivot Tables and slicers.
3. Use the **Fiscal Year, Market, and Division slicers** to filter metrics dynamically.


