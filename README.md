<div align="center">

# 🌍 Global Superstore — Sales Analytics & Dashboard

**SQL-powered sales analysis and a zero-dependency interactive HTML dashboard, built with Python, pandas and SQLite.**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-in--memory-003B57?logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/Dashboard-HTML%20%2B%20SVG-E34F26?logo=html5&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-Dashboard-217346?logo=microsoft-excel&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## ✨ Highlights

| 💰 Total Sales | 📈 Total Profit | 🧾 Unique Orders | 🌐 Coverage |
|:---:|:---:|:---:|:---:|
| **$12.64M** | **$1.47M** | **25,035** | **147 countries · 7 markets** |

> Dataset spans **2011 – 2014** with **51,290** order line records.

- 🔎 **7 SQL exercises** – filtering, sorting, `GROUP BY` and `HAVING` aggregations
- 📊 **Interactive dashboard** – KPIs, monthly trend, region, category and top-product charts
- 🎛️ **Live filters** – Region, Category and Customer Segment update every metric instantly
- 📦 **Self-contained** – the dashboard is a single HTML file; no server, no JS libraries

---

## 📁 Project Structure

```text
.
├── Global_Superstore2.csv   # Raw dataset (cp1252 encoded)
├── analysis.py              # SQL exercises run against an in-memory SQLite DB
├── dashboard.py             # Generates the interactive dashboard
├── dashboard.html           # Generated output – open in any browser
├── assets/                  # Screenshots used in this README
└── README.md
```

---

## 🚀 Quick Start

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd <your-repo-folder>

# 2. Install the only dependency
pip install pandas

# 3. Run the SQL analysis
python analysis.py

# 4. Build the dashboard, then open dashboard.html in your browser
python dashboard.py
```

---

## 🧠 SQL Analysis (`analysis.py`)

The CSV is loaded with pandas into an **in-memory SQLite** table named `sales`, then each query result is printed as a table.

| # | Exercise | SQL concepts |
|---|---|---|
| 1 | First 10 profitable sales | `WHERE`, `LIMIT` |
| 2 | 10 most loss-making sales | `ORDER BY ... ASC` |
| 3 | Categories with total profit > 10,000 | `GROUP BY`, `HAVING SUM()` |
| 4 | Sales with discounts above 20% | `WHERE` on numeric field |
| 5 | Products with negative total profit | `HAVING SUM() < 0` |
| 6 | Regions with sales above 100,000 | `SUM()` aggregation |
| 7 | Categories with average profit > 100 | `HAVING AVG()` |

<details>
<summary><b>Example query</b></summary>

```sql
SELECT Category, SUM(Profit) AS TotalProfit
FROM sales
GROUP BY Category
HAVING SUM(Profit) > 10000
ORDER BY TotalProfit DESC;
```

| Category | Total Profit |
|---|---:|
| Technology | 663,778.73 |
| Office Supplies | 518,473.83 |
| Furniture | 285,204.72 |

</details>

---

## 📊 Interactive Dashboard (`dashboard.py`)

`dashboard.py` aggregates the data with pandas, embeds it as JSON and writes a polished, responsive **`dashboard.html`**.

**What's inside**

- 🧮 **KPI cards** – Total sales, Total profit, Unique orders, Records
- 📈 **Monthly sales** – SVG trend line
- 🗺️ **Sales by region** – ranked bars
- 🗂️ **Profit by category** – ranked bars
- 🏆 **Top 10 products by profit**
- 🎛️ **Filters** – Region · Category · Customer Segment

---

## 🖼️ Visual Insights

### 📊 Sales Performance Dashboard (Excel)
KPI cards, Sales by Category, Sales over Time and an Order Year slicer.

![Sales Performance Dashboard](assets/dashboard.png)

<table>
<tr>
<td width="50%" align="center"><b>🗂️ Profit by Sub-Category</b><br><img src="assets/profit_by_subcategory.png" alt="Profit by Sub-Category"></td>
<td width="50%" align="center"><b>🗺️ Sales by Region</b><br><img src="assets/sales_by_region.png" alt="Sales by Region"></td>
</tr>
</table>

### 🌐 Market Performance
<p align="center"><img src="assets/market_performance.png" alt="Market Performance" width="70%"></p>

<details>
<summary><b>🔧 Behind the dashboard – PivotTables & chart data</b></summary>

**PivotTable analysis** (Category, Region, Year, Sub-Category, Shipping, Order Priority)

![PivotTable Analysis](assets/pivot_analysis.png)

**Chart data** (auto-calculated, follows slicers)

![Chart Data](assets/chart_data.png)

</details>

**Key takeaways**

- 💻 **Technology** leads with $4.74M sales and $664K profit
- 🪑 **Tables** is the only loss-making sub-category; **Copiers** and **Phones** are the most profitable
- 🌏 **APAC** ($3.59M) and **EU** ($2.94M) are the largest markets; **Canada** is the smallest
- 📍 **Central** is the top region by sales

---

## 🗃️ Dataset

**Global Superstore** – retail orders across worldwide markets. Key columns:

`Order ID` · `Order Date` · `Ship Mode` · `Customer Name` · `Segment` · `Country` · `Market` · `Region` · `Category` · `Sub-Category` · `Product Name` · `Sales` · `Quantity` · `Discount` · `Profit` · `Shipping Cost` · `Order Priority`

> ⚠️ The file is **cp1252** encoded – always read it with `encoding="cp1252"`.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python** | Scripting |
| **pandas** | Loading, cleaning, aggregation |
| **SQLite** (`sqlite3`) | SQL queries on an in-memory DB |
| **HTML / CSS / SVG / JS** | Dependency-free interactive dashboard |
| **Microsoft Excel** | PivotTables, PivotCharts, slicers |

---

## 🔮 Roadmap

- [ ] Year-over-year growth & profit margin KPIs
- [ ] Market / country drill-down map
- [ ] Shipping-mode and discount impact analysis
- [ ] Export filtered views to CSV

---

<div align="center">

**Made with ❤️ by Harshit Kumar**

⭐ If you found this useful, consider giving the repo a star!

</div>
