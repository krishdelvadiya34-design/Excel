# 📊 Sales Data Analysis & Dashboard

An interactive **Microsoft Excel Sales Dashboard** project built to analyze sales, profit, product performance, regions, and payment methods.

## 🎯 Project Overview

This project uses sales transaction data to explore business performance and present key information through PivotTables and charts. The workbook contains a raw sales dataset, a Pivot Table sheet for summarized analysis, and a Dashboard sheet with visualizations.

## 📁 Workbook Structure

| Sheet | Description |
|---|---|
| 📊 **Dashboard** | Visual overview of the sales data with five charts. |
| 🗃️ **Sales_Dataset** | Transaction-level dataset containing 1,000 sales records and calculated columns. |
| 📌 **Pivot Table** | Summarized sales and profit analysis by month, product category, region, and payment method. |

## 📌 Key Analysis

- 📅 **Monthly Profit Analysis** – Reviews profit across months in 2023 and 2024.
- 🛍️ **Sales by Product Category** – Compares total sales across Clothing, Electronics, Food, and Furniture.
- 📦 **Quantity Sold by Category** – Shows the quantity sold for each product category.
- 🌍 **Profit by Region** – Compares profit across East, North, South, and West.
- 💳 **Sales by Payment Method** – Reviews sales made through Bank Transfer, Cash, and Credit Card.

## 📈 Dashboard Preview

Add a screenshot of your Excel dashboard below.

![Sales Dashboard](Screenshot1.png)

## 🖼️ More Project Screenshots

Add screenshots of your dataset and analysis in the spaces below.

### 🗃️ Sales Dataset

![Sales Dataset](Screenshot2.png)

### 📌 Pivot Table Analysis

![Pivot Table](Screenshot3.png)

## 🧮 Calculated Columns & Excel Formulas

The dataset includes calculated fields for:

- **Region_and_Sales_Rep** – Combines the region and sales representative.
- **Total Cost** – Calculates quantity sold multiplied by unit cost.
- **Total Sales** – Calculates quantity sold multiplied by unit price.
- **Discount Eligibility** – Identifies whether a transaction belongs to the Electronics category.
- **Profit** – Calculates profit and applies the discount calculation when the eligibility condition is met.

Example formulas used in the dataset:

```excel
=E2*G2
=E2*H2
=IF(F2="Electronics","Eligibility","Ineligibility")
=IF(P2="Eligibility",(O2-N2)-(O2*J2),O2-N2)
```

## 🛠️ Tools & Features

- Microsoft Excel
- Excel formulas and functions (`IF`, multiplication, and text concatenation)
- PivotTables
- Excel charts and dashboard visualizations
- Sales and profit analysis
- Category, region, and payment-method comparisons

## 🚀 How to Use

1. Download the `sales_data.xlsx` workbook.
2. Open it in Microsoft Excel.
3. Visit the **Dashboard** sheet to view the charts.
4. Explore the **Pivot Table** sheet to review summarized results.
5. Visit **Sales_Dataset** to inspect the original records and calculated columns.
6. If you update the source data, refresh the PivotTables and check that their source range includes the updated records.

## 📂 Suggested Repository Structure

```text
Sales-Data-Analysis/
│
├── README.md
├── sales_data.xlsx
└── screenshots/
    ├── dashboard.png
    ├── sales-dataset.png
    ├── pivot-table.png
    ├── monthly-profit.png
    └── product-category.png
```

## 👨‍💻 Author

**Krish Delvadiya**

---

⭐ *Excel project for practicing data analysis, PivotTables, and dashboard creation.*
