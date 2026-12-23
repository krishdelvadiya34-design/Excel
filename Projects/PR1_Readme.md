# PR. 1: Fundamental Booster (Excel)

An Excel practice project that applies core formulas and functions to student, sales and employee data.

**File:** `PR-1.xlsx`

## Objectives

- Classify student grades using `IF` formulas.
- Count students above a score threshold using `COUNTIF` / `COUNTIFS`.
- Find product values in sales data using `VLOOKUP`.
- Fetch employee salaries using `XLOOKUP`.
- Format and analyse employee joining dates.
- Extract top performers using `FILTER`.

## Workbook Structure

| Sheet | Contents |
|---|---|
| Instructions | Topics, tasks and deliverable |
| Students Data | 20 students' marks and enrollment dates, plus a 10-row name table |
| Sales Data | 20 sales records with product, region, salesperson, amount and date |
| Employees Data | 20 employees with department, salary, joining date and date of birth |

## What Each Sheet Does

### Students Data

| Task | Functions |
|---|---|
| Grade from the average of Math, Science and English: A (above 80), B (above 60 to 80), C (33 to 60), D (below 33) | Nested `IF`, `AVERAGE` |
| Flag students above 80 in both Math and Science | `IF`, `AND` |
| Days from enrollment to today | `DAYS`, `TODAY` |
| Count students above 60 per subject, and above 50 in Math | `COUNTIFS`, `COUNTIF` |
| Average of scores above 60 per subject | `AVERAGEIF` |
| List A-grade students | `FILTER` |
| List people with a Personality Grade above 80 | `FILTER` |
| Find a name by ID | `VLOOKUP` |
| Extract a first name and change letter case | `LEFT`, `FIND`, `LOWER`, `UPPER` |

### Sales Data

**Discount slabs**

| Amount | Discount |
|---|---|
| Below 5,000 | 0% |
| 5,000 to below 10,000 | 5% |
| 10,000 to below 20,000 | 10% |
| 20,000 to below 40,000 | 15% |
| 40,000 and above | 20% |

- **Final Amount:** amount minus discount.
- **Eligibility:** the product is a Laptop, or the amount is above 40,000 (`IF`, `OR`).
- **Rounding:** `ROUND` to a whole number, `CEILING` and `FLOOR` to multiples of 5.
- **North region total:** `SUMIF`.
- **Lookups:** `VLOOKUP` for a Laptop's final amount, `XLOOKUP` for a salesperson's final amount, `XMATCH` for a product's position.
- **Dynamic range:** `OFFSET` returns the first 5 rows and columns of records.

### Employees Data

| Task | Functions |
|---|---|
| Format joining date as `DD-MMM-YYYY` | `TEXT` |
| Age and years of service (difference between calendar years) | `YEAR`, `TODAY`, `DAYS` |
| Experience level: Junior (under 2 years), Mid (2 to 5), Senior (over 5) | `IF`, `AND` |
| Salary of Employee 7 | `XLOOKUP` |
| First 5 employees' salaries | `INDIRECT` |

## Screen Shots

![Student Table](Screenshot1.png)

![Sales Table](Screenshot2.png)

![Employees Table](Screenshot3.png)

## Requirements

Microsoft Excel 365 or Excel 2021 or later, for `XLOOKUP`, `XMATCH` and `FILTER`.

## How to Use

1. Open `PR-1.xlsx` in Excel.
2. Read the **Instructions** sheet.
3. Open each data sheet and select a cell to see its formula.
4. Change the input values to see the results update.

## Notes

- Results that use `TODAY()` change with the current date.
- Age and years of service ignore the month and day, so they can be one year higher than the completed years.
