# Supermart Grocery Sales — Retail Analytics Report (2015–2018)

An end-to-end retail sales analysis and interactive Excel reporting suite built on **9,994 grocery orders** across **24 cities in Tamil Nadu, India** (2015–2018).

\---

## Executive Summary

Across four years of operations, Supermart generated **₹14,956,982** in total sales and **₹3,747,121** in total profit (**25.1% overall margin**), with annual revenue growing **67.3%** from 2015 to 2018.

|Year|Orders|Total Sales (₹)|Total Profit (₹)|Margin %|YoY Sales Growth|
|-|:-:|:-:|:-:|:-:|:-:|
|**2015**|1,993|₹2,975,599|₹752,529|25.3%|—|
|**2016**|2,102|₹3,131,959|₹797,193|25.5%|+5.3%|
|**2017**|2,587|₹3,871,912|₹953,216|24.6%|+23.6%|
|**2018**|3,312|₹4,977,512|₹1,244,183|25.0%|+28.6%|
|**Total**|**9,994**|**₹14,956,982**|**₹3,747,121**|**25.1%**|**+67.3% (2015–2018)**|

\---

## Repository Structure

```text
├── Supermart Grocery Sales - Retail Analytics Dataset\_2.csv   # Raw transactional dataset (9,994 rows)
├── supermart\_sales\_analysis\_report-v2.xlsx                    # 7-tab interactive Excel report \& dashboard
└── README.md                                                  # Project documentation
```

\---

## Excel Workbook Overview (`supermart\_sales\_analysis\_report-v2.xlsx`)

The Excel workbook is fully formula-driven and organized into **7 linked tabs**:

1. **`Executive\_Summary`** — Print-ready one-page summary featuring headline KPIs, annual performance, key drivers, audit flags, and recommended actions.
2. **`Executive\_Dashboard`** — 6 live KPI cards, annual/regional/category breakdown tables, and 3 embedded charts (*Annual Sales vs. Profit*, *Sales by Category*, and *Monthly Seasonality*).
3. **`Monthly\_Trend`** — 12-month seasonality rollup with color-scale formatting, a full 48-month timeline (Jan 2015 – Dec 2018), and a 48-month sales trajectory chart.
4. **`SubCategory\_Analysis`** — All 23 sub-categories ranked by revenue with conditional formatting highlighting high-margin (≥ 25.5%) and lower-margin (< 24.5%) lines.
5. **`City\_and\_Customers`** — All 24 Tamil Nadu cities ranked by sales alongside the Top 15 customers.
6. **`Data\_Quality\_Notes`** — Audit log covering completeness, date standardization (`YYYY-MM-DD`), regional anomalies, and discount-margin validation.
7. **`Raw\_Data`** — All 9,994 cleaned records with live `Margin %` formulas powering every dashboard table and chart.

\---

## Key Insights \& Data Audit Findings

* **Accelerating Volume Growth:** Order volume climbed from 1,993 in 2015 to 3,312 in 2018, while average order value (AOV) held steady around **₹1,497** and margins remained tightly banded between **24.6% and 25.5%**.
* **Strong Q3/Q4 Seasonality:** **November (₹2,193,924)**, **December (₹2,088,076)**, and **September (₹2,064,266)** generated **₹6,346,266 (42.4% of 4-year sales)**, while January (₹577,972) and February (₹456,102) were the slowest months.
* **Category \& Sub-Category Performance:** All 7 categories contribute between **13.6% and 15.2%** of revenue, led by **Eggs, Meat \& Fish** (₹2,267,401 sales) and **Snacks** (₹568,179 profit; 25.4% margin). **Oil \& Masala** trails on both sales (₹2,038,442) and margin (24.4%). At the sub-category level, **Health Drinks** (₹1,051,439) and **Soft Drinks** (₹1,033,874) lead, while **Rice** (₹498,323) is lowest.
* **Regional Concentration \& Tagging Anomaly:** **West** (32.1%) and **East** (28.4%) account for **60.5%** of revenue. *Audit flag:* `Region = North` appears on only **1 order** (`OD1`, Vellore, ₹1,254), whereas the other 434 Vellore orders are tagged across West, East, Central, and South.
* **Discount vs. Margin Check:** Discounts average **22.7%** (10%–35% range) with near-zero correlation to per-order profit margin (`r = 0.008`), suggesting `Profit` in the POS export should be verified for whether it is recorded net of discounts.

\---

## Recommended Actions

1. **Pre-Position Inventory for Peak Months:** Align working capital and stock replenishment for high-turn sub-categories (*Health Drinks*, *Soft Drinks*, *Cookies*, *Breads \& Buns*) ahead of September, November, and December; run targeted promotions in January–February.
2. **Optimize Oil \& Masala Margins:** Review supplier costs and discounting in *Spices* (23.8% margin) and *Masalas* (24.2%)—lifting *Oil \& Masala* to the 25.1% store average would add \~**₹12,800** in profit on the same sales base.
3. **Clean Regional Master Data:** Reclassify order `OD1` (Vellore) out of `North` and enforce consistent city-to-region validation in the POS export.

\---

## Tools \& Skills Demonstrated

* **Microsoft Excel:** Dynamic formulas (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`), conditional formatting, data validation, and embedded charts.
* **Data Cleaning \& Auditing:** Date standardization, anomaly detection, and correlation checks.
* **Business Intelligence:** Executive storytelling, seasonality analysis, and margin optimization.

