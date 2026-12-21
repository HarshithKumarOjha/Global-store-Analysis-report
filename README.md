<div align="center">

# Global Superstore Sales Analysis

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Rows](https://img.shields.io/badge/Rows-51%2C290-blue?style=for-the-badge)
![Years](https://img.shields.io/badge/Years-2011--2014-orange?style=for-the-badge)
![Dashboards](https://img.shields.io/badge/Dashboards-2-purple?style=for-the-badge)

| Total Sales | Total Profit | Profit Margin | Avg Ship Days |
|:---:|:---:|:---:|:---:|
| **$12.64M** | **$1.47M** | **11.6%** | **3.97** |

</div>

An Excel project that analyzes the **Global Superstore** dataset (orders from 2011–2014) using PivotTables, PivotCharts, KPI cards and slicers. You get two interactive dashboards: one for sales performance and one for sales and shipping.

## Workbook Structure

| # | Sheet | Purpose |
|---|-------|---------|
| 1 | `Global_Superstore2` | Cleaned raw dataset (51,290 order lines) |
| 2 | `Analysis` | PivotTables that feed Dashboard 1 |
| 3 | `Dashboard` | Sales Performance Dashboard |
| 4 | `Analysis_2` | Extended PivotTables, including shipping, priority and market |
| 5 | `Dashboard_2` | Sales & Shipping Dashboard |

---

## 1. Global_Superstore2 (Data)

This sheet has 51,290 rows and 27 columns.

| Group | Columns |
|-------|---------|
| Order | Row ID, Order ID, Order Date, Ship Date, Ship Mode, Order Priority |
| Customer | Customer ID, Customer Name, Segment |
| Geography | City, State, Country, Postal Code, Market, Region |
| Product | Product ID, Category, Sub-Category, Product Name |
| Metrics | Sales, Quantity, Discount, Profit, Shipping Cost |
| **Derived columns** | **Order Year**, **Order Month**, **Profit Margin** (= Profit / Sales) |

Data preparation steps:
- Converted the date columns to Excel dates
- Added the Year, Month and Profit Margin helper columns
- Added a Shipping Days field (Ship Date − Order Date), which is used in Analysis_2

---

## 2. Analysis

| PivotTable | Rows | Values |
|------------|------|--------|
| `PT_Category` | Category | Sum of Sales, Sum of Profit |
| `PT_Region` | Region | Sum of Sales |
| `PT_Year` | Order Year | Sum of Sales |
| `PT_SubCat` | Sub-Category | Sum of Profit |
| `PT_ShipMode` | Ship Mode | Average of Shipping Cost |
| `PT_KPI` | — | Total Sales, Total Profit |

## 3. Dashboard — Sales Performance

- **KPI cards:** Total Sales, Total Profit, Profit Margin, Total Unique Orders
- **Charts:**
  - Sales by Category (column chart)
  - Sales Over Time by Order Year (line chart)
  - Profit by Sub-Category (bar chart)
  - Sales by Region (column chart)
- **Slicers:** Region, Segment, Order Year

---

## 4. Analysis_2

| PivotTable | Rows | Values |
|------------|------|--------|
| `P2_Category` | Category | Sum of Sales, Sum of Profit |
| `P2_Region` | Region | Sum of Sales |
| `P2_Year` | Order Year | Sum of Sales |
| `P2_SubCat` | Sub-Category | Sum of Profit |
| `P2_ShipMode` | Ship Mode | Avg Shipping Cost, Avg Shipping Days |
| `P2_Priority` | Order Priority | Avg Shipping Days, Sum of Sales |
| `P2_Market` | Market | Sum of Sales, Sum of Profit |

## 5. Dashboard_2 — Sales & Shipping

- **KPI cards:** Total Sales, Total Profit, Profit Margin, Total Unique Orders, Avg Shipping Days
- **Charts:**
  - Sales by Category
  - Sales Trend by Order Year
  - Profit by Sub-Category
  - Sales by Region
  - Avg Shipping Days by Ship Mode
  - Sales by Market
- **Slicers:** Region, Segment, Order Year, Market, Ship Mode

---

## Visual Insights

<p align="center"><img src="images/category.png" width="49%"> <img src="images/share.png" width="40%"></p>
<p align="center"><img src="images/trend.png" width="49%"> <img src="images/market.png" width="49%"></p>
<p align="center"><img src="images/shipping.png" width="60%"></p>

> Tip: add screenshots of your dashboards as `images/dashboard1.png` and `images/dashboard2.png`, then uncomment the lines below.
<!-- ![Dashboard 1](images/dashboard1.png) -->
<!-- ![Dashboard 2](images/dashboard2.png) -->

## Key Insights (Full Dataset, Unfiltered)

| Metric | Value |
|--------|-------|
| Total Sales | **$12.64M** |
| Total Profit | **$1.47M** |
| Profit Margin | **~11.6%** |
| Avg Shipping Days | **~3.97** |

- **Technology** is the top category, with $4.74M in sales and $664K in profit. Furniture has high sales ($4.11M) but the lowest profit ($285K).
- Sales grew every year: **$2.26M (2011) → $4.30M (2014)**, which is about 90% growth.
- **APAC** ($3.59M) and **EU** ($2.94M) are the largest markets. **Canada** is the smallest.
- **Copiers** are the most profitable sub-category ($259K).
- **Same Day** shipping averages about 0 days and **Standard Class** about 5 days. Critical orders ship fastest (about 1.8 days).

## Tools Used

- Microsoft Excel: PivotTables, PivotCharts, Slicers, formulas

## How to Use

1. Download `Book.xlsx` and open it in Excel 2016 or later.
2. Go to `Dashboard` or `Dashboard_2`.
3. Use the slicers to filter. Every KPI and chart updates automatically.

## Dataset

Global Superstore dataset, a public retail sample dataset that is widely used for BI practice.
