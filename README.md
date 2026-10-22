# 📊 Sales Analysis Dashboard | Power BI

> An interactive, single-page Power BI dashboard analyzing retail sales performance, profit margins, and customer purchasing behaviors across different product categories and payment modes.

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=flat&logo=powerbi)
![DAX](https://img.shields.io/badge/DAX-Data_Modeling-blue?style=flat)
![ETL](https://img.shields.io/badge/Power_Query-ETL-green?style=flat)

---

## 📌 Project Overview

This project provides a comprehensive view of a retail store's sales performance for the first quarter (Q1). The dashboard is designed for stakeholders to easily filter by quarter, track overall business health, and drill down into specific sub-categories, payment methods, and monthly trends.

The goal was to transform raw transactional data into a visually appealing, decision-ready dashboard that highlights both top-performing products and areas of potential loss.

---

## 📊 Key Metrics (KPIs)

- **Total Sales Amount:** 161K
- **Total Profit:** 26K
- **Total Quantity Sold:** 2008

---

## 💡 Key Business Insights (The "So What?")

- **🖨️ Top Revenue & Profit Drivers**: **Bookcases** (28K) and **Printers** (25K) generate the highest sales amount. However, **Printers** are the most profitable sub-category (4.9K), followed by Phones (3.8K). 
- **👗 Clothing vs. Electronics**: While clothing items like **Sarees** generate decent revenue (14K), their profit margins are relatively low (2.2K) compared to electronics.
- **💳 Payment Mode Dominance**: A single payment mode accounts for a massive **58% of total transactions** (35.64K), indicating a strong customer preference for this specific payment method (likely COD or a specific card type).
- **📉 Customer Profitability Risks**: The "Profit by Customer Name" chart reveals that a few specific customers are actually generating a **negative profit** (indicated by the bars dropping below the zero line). This is a critical finding for pricing or discount strategies.
- **📅 Monthly Sales Trends**: Sales saw a noticeable dip in **February** (512 units) compared to January (745 units) and March (751 units), indicating a potential post-holiday slowdown.

---

## 🖼️ Dashboard Preview

*The dashboard features Quarter filters (Q1-Q4) for dynamic time-series analysis.*

![Sales Dashboard](dashboard.png)

---

## 🛠️ Tech Stack & Methodology

| **Category** | **Tools & Techniques** |
| :--- | :--- |
| **Data Visualization** | Power BI Desktop (Custom UI Theme, Donut Charts, Bar/Line Charts) |
| **Data Transformation** | Power Query (Cleansing, Data Type Formatting) |
| **Calculations** | DAX (Custom Measures for Aggregations, Profit Margins) |
| **UI/UX Design** | Built with a custom pink/purple theme, interactive slicers, and clear KPI cards. |

**Methodology:**
1. **Data Ingestion & Cleaning**: Loaded the sales dataset (Orders and Details tables) into Power BI and used Power Query to ensure clean data types and handle missing values.
2. **Data Modeling**: Established a relationship between the `Orders` and `Details` tables to enable cross-filtering.
3. **DAX Measures**: Created dynamic aggregations (`Sum of Amount`, `Sum of Profit`, `Sum of Quantity`) to feed the KPI cards and visualizations.
4. **Visual Design**: Selected appropriate chart types for each data type (Line chart for time-series, Donut charts for proportions, and Bar charts for categorical comparisons).

---

## 📂 Repository Structure

```plaintext
SALES_ANALYSIS/
│
├── README.md
├── Sales-Dashboard-shop.pbix    ← Main Power BI file
├── Orders.csv                   ← Orders dataset
├── Details.csv                  ← Order details dataset
└── dashboard.png                ← Dashboard Screenshot
