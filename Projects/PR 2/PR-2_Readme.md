# 📊 PR. 2 Analyzer: Sales Analysis Dashboard

An Excel project that analyses **200 sales orders** from **April 2024 to April 2025** using formulas, pivot tables, what-if analysis, statistics and a dashboard.

## 🎯 Key Figures

| 💰 Total Sales | 📈 Total Profit | 🧮 Profit Margin | 📦 Units Sold |
|:---:|:---:|:---:|:---:|
| ₹1,95,218 | ₹68,287 | 35.0% | 1,999 |

## 🖥️ Dashboard
Monthly profit trend, category share of sales, and sales against profit by category.

![Dashboard](Screenshot3.png)

## 🗂️ Dataset
Customer, region, category, sales, quantity, discount, date and profit. Includes a `NOW()` timestamp, `RANK()` and 🟩 highlighting of the top 10 orders by sales.

![Dataset](Screenshot1.png)

## 📉 Linear Regression: Profit vs Sales
**Profit = 0.3509 × Sales − 1.0316**, with R² = 0.598. Sales explains about 59.8% of the variation in profit.

![Linear_Regression](Screenshot5.png)

## 🔼 Monthly Sales Growth
Month-on-month change in sales, marked with up and down arrows. April 2025 is a partial month.

![Sales_Growth](Screenshot2.png)

## 🧾 Descriptive Statistics
Mean, median, spread and shape of Sales and Profit.


## 🏆 High-Value Customers
Uses `SUMIF`, `LARGE`, `INDEX` and `MATCH` to list the top 10 customers.

![High_value_Customers](Screenshot4.png)

## 🔮 What-If Analysis
Scenario Manager shows total profit falling from ₹68,287 at 0% to ₹54,630 at 20%. The model reduces total profit by the discount percentage.


## 📑 Workbook Sheets

| Sheet | Purpose |
|---|---|
| 🖥️ Dashboard | KPI cards and charts |
| 🗂️ Dataset | Source data |
| 🔼 Sales Growth | Monthly growth |
| 📉 Sales vs Profit | Regression and scatter chart |
| 🌍 Sales Analysis | Pivot table of sales by region and category |
| 🧾 Descriptive Analysis | Summary statistics |
| 🏆 High Value Cust. | Top customers |
| 🔮 Scenario Summary | Discount scenarios |
| 📝 Instructions | Project tasks |

## 🛠️ Excel Skills Used
✅ Conditional formatting ✅ Pivot tables and charts ✅ Scenario Manager ✅ Analysis ToolPak ✅ Lookup formulas ✅ Dashboard design

## 🚀 How to Use
1. Open `PR-2.xlsx` in Microsoft Excel.
2. Go to the **Dashboard** sheet.
3. After changing data, choose **Data → Refresh All** to update the pivot tables.
