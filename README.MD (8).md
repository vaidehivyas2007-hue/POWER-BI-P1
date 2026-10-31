<div align="center">

# 📊 Superstore Sales Dashboard

### Power BI Main Project

**Power Query · Data Modeling · DAX · Interactive Dashboard · Slicers**

Created by **✨ Vaidehi Vyas ✨**

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Dashboard](https://img.shields.io/badge/Dashboard-2_Pages-2563EB?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Analysis-KPI_Cards_%7C_Slicers_%7C_Bar_Charts-7C3AED?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Vaidehi_Vyas-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)

*💬 Thousands of order rows only become a business story once they are cleaned, summarized, and put on one screen.*

</div>

<br>

<div align="center">

| 📄 2 | 🧾 3,239 | 💰 $14,96,802.59 | 💹 $1,78,567.48 | 📈 3 |
|:-:|:-:|:-:|:-:|:-:|
| **Report pages** | **Orders** | **Total sales** | **Total profit** | **Dashboard charts** |

</div>

### ⚡ At a Glance

| 🏆 Top Region (Sales) | 💹 Top Region (Profit) | 🛒 Top Category | 🪑 Top Sub-Category | 🏷️ Avg Discount |
|:-:|:-:|:-:|:-:|:-:|
| **West**<br>30.4% | **West**<br>$65,703.50 | **Technology**<br>$5,02,958.50 | **Chairs**<br>$2,15,908.29 | **15.7%**<br>per line item |

> [!NOTE]
> All figures in this README reflect the **dashboard as saved**, which has a page-level filter on **Ship Mode = Second Class + Standard Class** (6,526 of 8,211 rows). See [Known Quirks & Fixes](#known-quirks--fixes).

---

## Table of Contents

1. [📌 Overview](#overview)
2. [🎯 Problem Statement](#problem-statement)
3. [✨ Key Features](#key-features)
4. [🗂️ Project Structure](#project-structure)
5. [🔄 Project Workflow](#project-workflow)
6. [🧹 Part A — Data Preparation in Power Query](#part-a--data-preparation-in-power-query)
7. [🧮 Part B — Data Model & DAX](#part-b--data-model--dax)
8. [📊 Part C — Page 1: Dashboard (KPIs, Charts & Slicers)](#part-c--page-1-dashboard-kpis-charts--slicers)
9. [📋 Part D — Page 2: ORDER Details](#part-d--page-2-order-details)
10. [🎨 Part E — Theme & Layout](#part-e--theme--layout)
11. [🛠️ Tech Stack](#tech-stack)
12. [💡 Results & Insights](#results--insights)
13. [🐞 Known Quirks & Fixes](#known-quirks--fixes)
14. [🚀 Advantages](#advantages)
15. [📜 License](#license)
16. [👩‍💻 Author](#author)
17. [🙏 Acknowledgements](#acknowledgements)
18. [🖼️ Dashboard Preview & Project Link](#dashboard-preview--project-link)

---

## Overview

**Superstore Sales Dashboard** is a hands-on **Microsoft Power BI** report (`p1.pbix`) built around one idea: a cleaned sales table becomes useful once it can **summarize itself, show where the money and profit come from, and let a viewer filter it with one click**. Across two report pages, the file takes the well-known *Sample - Superstore* dataset (8,211 order lines after cleaning, January 2014 – December 2017) and turns it into KPI cards, bar charts, Category and Region slicers, and a detailed order table.

> [!TIP]
> New here? Start with **Page 1** for the big picture, then open the **ORDER Details** page to see the rows behind the numbers.

This project is designed to:

- Load the raw **Sample - Superstore** CSV with **Power Query** and clean it into one model table with 19 columns
- Show four **KPI cards**: Sales, Profit, Total Quantity, and Average Discount
- Compare **Profit by Region**, **Total Sales by Category**, and the **Top 5 Sub-Categories by Sales**
- Add interactive **Category** and **Region** slicers so any viewer can filter the page in one click
- Write a reusable **DAX measure** (`Total Sales`)
- Provide a full-page **Detailed Order Report** table for drill-down
- Apply a custom **Frontier** theme with a clean cream-and-red colour scheme

---

## Problem Statement

> **Objective:** Given a retail order list — customers, segments, regions, states, products, categories, sales, quantities, discounts, and profits — use Power BI's built-in tools to clean the data, analyze sales and profit performance, and present the findings on an interactive dashboard.

The raw data looks like everyday business records: who bought what, where, at what discount, and how much money it made or lost. The task is to let Power BI do the analysis.

| Page | Type | Description |
|------|------|-------------|
| `Page 1` | Dashboard | 4 KPI cards, 3 bar charts, 2 slicers, and a title banner |
| `ORDER Details` | Table report | Full-page *Detailed Order Report* with 10 columns |

---

## Key Features

| Feature | Description |
|---------|-------------|
| 📑 **Two Themed Pages** | One page for the summary, one for the detail |
| 🔢 **Live KPI Cards** | Sales, Profit, Total Quantity, and Average Discount update with every filter |
| 📈 **Three Bar Charts** | Profit by Region, Total Sales by Category, and Top 5 Sub-Categories |
| 🎚️ **Two Slicers** | Category and Region slicers cross-filter every visual on the page |
| 🏅 **Top N Filter** | The sub-category chart keeps only the **top 5 by Sales** automatically |
| 🚚 **Page-Level Filter** | Ship Mode is limited to *Second Class* and *Standard Class* |
| 🧮 **DAX Measure** | `Total Sales = SUM('Sample - Superstore'[Sales])` |
| 🖼️ **Custom Theme** | Fluent 2 base theme with the *Frontier* custom theme and a `#F5F5F5` page background |

---

## Project Structure

```
superstore-sales-dashboard/
│
├── p1.pbix                         Main Power BI report (2 pages)
│   ├── Page 1                      KPI cards, 3 charts, 2 slicers, title
│   ├── ORDER Details               Detailed Order Report table
│   └── Data model                  Sample - Superstore (8,211 rows, 19 columns)
│
├── images/
│   └── dashboard.png               Dashboard screenshot
│
└── README.md                       Project documentation
```

---

## Project Workflow

```mermaid
flowchart TD
    A[Sample - Superstore.csv] --> B[Power Query: promote headers, set types]
    B --> C[Remove Row ID + Country columns]
    C --> D[Filter out Home Office segment]
    D --> E[Split Order ID into 3 columns]
    E --> F[Data model: Sample - Superstore]
    F --> G[DAX measure: Total Sales]
    F --> H[Page 1: KPI cards + 3 charts + 2 slicers]
    F --> I[ORDER Details: Detailed Order Report]
    G --> H
    H --> J[Insights & Recommendations]
    I --> J
```

---

## Part A — Data Preparation in Power Query

The source is a **21-column CSV** loaded with `Csv.Document` and transformed with six steps.

| Step | Power Query action | Result |
|:----:|--------------------|--------|
| 1 | Promote headers | First row becomes column names |
| 2 | Change column type | Dates → `date`, Sales / Discount / Profit → `number`, Quantity / Postal Code → whole number |
| 3 | Remove columns | `Row ID` and `Country` dropped (19 columns left) |
| 4 | Filter rows | `Segment <> "Home Office"` — only **Consumer** and **Corporate** remain |
| 5 | Split column by `-` | `Order ID` becomes `Order ID.1`, `Order ID.2`, `Order ID.3` |
| 6 | Change column type | `Order ID.1` → text, `.2` and `.3` → whole number |

### Data Overview

After cleaning, the `Sample - Superstore` table holds **8,211 rows** dated **3 January 2014 – 30 December 2017**.

| Field | Type | Example |
|-------|------|---------|
| Order ID.1 / .2 / .3 | Text / Int / Int | CA / 2016 / 121755 |
| Order Date, Ship Date | Date | 2016-01-16, 2016-01-20 |
| Ship Mode | Text | Second Class |
| Customer ID, Customer Name | Text | EH-13945, Eric Hoffmann |
| Segment | Text | Consumer |
| City, State, Postal Code | Text / Text / Int | Los Angeles, California, 90049 |
| Region | Text | West |
| Product ID, Category, Sub-Category, Product Name | Text | TEC-AC-10003027, Technology, Accessories |
| Sales | Decimal | 90.57 |
| Quantity | Whole number | 3 |
| Discount | Decimal | 0.0 |
| Profit | Decimal | 11.7741 |

The full table covers **645 customers**, **1,833 products**, **3 categories** (Technology, Furniture, Office Supplies), **4 regions** (West, East, Central, South), **48 states**, and **502 cities**.

---

## Part B — Data Model & DAX

The model contains **one fact table** (`Sample - Superstore`) plus Power BI's automatic date tables, so no manual relationships are needed.

### DAX Measure

```dax
Total Sales = SUM('Sample - Superstore'[Sales])
```

### Aggregations Used by the Visuals

| Visual | Field | Aggregation |
|--------|-------|-------------|
| Sales card | `Sales` | Sum |
| Profit card | `Profit` | Sum |
| Total Quantity card | `Quantity` | Sum |
| Average discount card | `Discount` | Average |

---

## Part C — Page 1: Dashboard (KPIs, Charts & Slicers)

The first page uses a **1920 × 1080** canvas titled **SUPERSTORE SALES DASHBOARD**.

### KPI Cards

| KPI | Aggregation | Value |
|-----|-------------|------:|
| Sales | Sum of `Sales` | **$14,96,802.59** |
| Profit | Sum of `Profit` | **$1,78,567.48** |
| Total Quantity | Sum of `Quantity` | **24,936** |
| Average discount | Average of `Discount` | **15.7%** |

### Charts

| Chart | Fields | Type |
|-------|--------|------|
| Profit by Region | `Region` × Sum of `Profit` | Clustered bar |
| Total Sales by Category | `Category` × Sum of `Sales` | Clustered bar |
| Top 5 Sub-Categories | `Sub-Category` × Sum of `Sales` (Top N = 5) | Clustered bar |

### Interactive Slicers

| Slicer | Field | Style |
|--------|-------|-------|
| Category | `Category` | Basic list |
| Region | `Region` | Basic list |

### Page Layout

```
┌──────────────────────────────────────────────────────────────┐
│               SUPERSTORE SALES DASHBOARD  (banner)           │
├────────────┬────────────┬─────────────┬──────────────────────┤
│   Sales    │   Profit   │ Total Qty   │   Average discount   │
├────────────┴────────────┴─────────────┼──────────┬───────────┤
│        Profit by Region (bar)         │ Category │  Region   │
│                                       │  slicer  │  slicer   │
├───────────────────────────┬───────────┴──────────┴───────────┤
│ Total Sales by Category   │   Top 5 Sub-Categories (bar)     │
└───────────────────────────┴──────────────────────────────────┘
```

### 📶 Sales Share by Region at a Glance

```
West     ██████████████████████████████  30.4%
East     █████████████████████████████   29.0%
Central  ███████████████████████         23.3%
South    █████████████████               17.2%
```

### 🛍️ Sales by Category

```
Technology       █████████████████████████████████  33.6%
Furniture        █████████████████████████████████  33.6%
Office Supplies  ████████████████████████████████   32.8%
```

---

## Part D — Page 2: ORDER Details

The **ORDER Details** page is one full-screen table titled **Detailed Order Report**, designed for drill-down once the summary page raises a question.

| Column | Aggregation |
|--------|-------------|
| Order ID.1 | — |
| Segment | — |
| Region | — |
| Category | — |
| Sub-Category | — |
| Product Name | — |
| Sales | Sum |
| Quantity | Sum |
| Discount | Sum |
| Profit | Sum |

---

## Part E — Theme & Layout

| Setting | Value |
|---------|-------|
| Base theme | Fluent 2 (`Fluent2-CY26SU10`) |
| Custom theme | **Frontier** |
| Page size | 1920 × 1080, *Fit to page* |
| Page background | `#F5F5F5` |
| Banner / card colour | `#F9F7F2` (cream) |
| Accent colour | `#CC0000` (red) on charts and slicers |
| Title font | Segoe (Bold), 42 pt |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report and dashboard authoring |
| **Power Query (M)** | CSV import, type changes, column removal, row filtering, column splitting |
| **DAX** | `SUM` measure for Total Sales |
| **Visuals** | Card, Clustered bar chart, Slicer, Table, Text box |
| **Themes** | Fluent 2 base + Frontier custom theme |

---

## Results & Insights

*(Figures follow the dashboard as saved — Second Class + Standard Class shipments.)*

- 💰 **$14,96,802.59** total sales and **$1,78,567.48** total profit across **3,239 orders**, at an overall margin of **11.9%**
- 🌍 **West** leads on both sales (**$4,55,549.77**, 30.4%) and profit (**$65,703.50**); **East** follows with **$4,34,798.10** in sales and **$50,111.87** in profit
- ⚠️ **Central** converts sales to profit worst: **$3,48,622.32** in sales but only **$25,166.19** profit — a **7.2%** margin, against 14.4% in West and 14.6% in South
- 🛒 The three categories sell almost equally — **Technology** $5,02,958.50, **Furniture** $5,02,247.97, **Office Supplies** $4,91,596.12 — but profit is very uneven
- 🪑 **Furniture** earns just **$11,026.21** profit on its sales, a **2.2%** margin, versus **17.9%** for Technology and **15.8%** for Office Supplies
- 🏅 The **Top 5 sub-categories** by sales are **Chairs** ($2,15,908.29), **Phones** ($2,09,326.92), **Storage** ($1,52,371.90), **Tables** ($1,43,704.63), and **Binders** ($1,39,393.84)
- 👥 **Consumer** brings in **$9,41,636.02** (62.9% of sales) and **Corporate** **$5,55,166.57** (37.1%)
- 🏷️ The average discount is **15.7%**, which helps explain the thin margins in Furniture and Central

---

## Known Quirks & Fixes

> [!WARNING]
> A few spots in the report behave unexpectedly. They are documented here as fixes or learning exercises.

| Area | Item | Issue | Suggested Fix |
|------|------|-------|---------------|
| Power Query | `Source` step | The CSV path is hard-coded to a local folder (`C:\Users\rahul\Downloads\archive (7)\...`), so a refresh fails on any other computer | Use a **Parameter** or move the CSV next to the `.pbix` and update the path |
| Power Query | `Filtered rows` | The **Home Office** segment is removed, so totals are not for the full Superstore dataset | Document the filter, or restore the rows if all segments are needed |
| Page filters | Ship Mode | Both pages filter to **Second Class + Standard Class**, so **First Class** and **Same Day** orders (1,685 rows) are hidden | Add a visible Ship Mode slicer, or remove the page filter to see all $18,67,547.71 in sales |
| Data model | `Order ID` | Splitting `Order ID` into three columns means there is no single unique order key for counting orders | Add a calculated column that joins the three parts back together |
| DAX | `Total Sales` | The measure is defined but the Sales card uses an implicit sum instead | Drag `Total Sales` onto the card so the measure is actually used |
| Page 2 | `Discount` column | The table sums `Discount`, which is not meaningful (a discount rate should be averaged) | Change the `Discount` aggregation to **Average** |
| Page 1 | Page name | The first page is still called **Page 1** | Rename it to something like *Sales Dashboard* |

---

## Advantages

| Advantage | Detail |
|-----------|--------|
| 🔗 **End-to-End Workflow** | Goes from raw CSV to cleaned model to dashboard to detail table |
| ⚡ **Interactive** | Category and Region slicers cross-filter every visual in one click |
| 🧮 **Reusable Logic** | Measures and cleaning steps live in the model, not in individual visuals |
| 🔍 **Drill-Down Ready** | The ORDER Details page shows the exact rows behind any number |
| 🌱 **Beginner Friendly** | A single fact table keeps the model easy to understand |
| 🚫 **No Code Required to Use** | Viewers only click slicers; no formulas needed |
| 🧱 **Extensible** | Easy to add Date slicers, time-intelligence measures, maps, or a Customer page |

---

## License

This project is licensed under the **MIT License**.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## Author

**Vaidehi Vyas**
Power BI & Data Analytics Learner · India

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/)

**Skills:** Power BI · Power Query · DAX · Dashboards · Slicers · Data Cleaning

---

## Acknowledgements

- [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference
- [DAX Guide](https://dax.guide/) — Function reference
- [Kaggle](https://www.kaggle.com/) — Sample - Superstore dataset source
- [SQLBI](https://www.sqlbi.com/) — Data modeling and DAX tutorials
- [Stack Overflow](https://stackoverflow.com/) — Problem-solving support

---

## Dashboard Preview & Project Link

### 🖼️ Screenshot

<div align="center">

![Superstore Sales Dashboard](images/dashboard.png)

*Superstore Sales Dashboard — Page 1 in Power BI Desktop, built by **Vaidehi Vyas***

</div>

### 🔗 Project File

[![Open in Google Drive](https://img.shields.io/badge/Google_Drive-Open_Project-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1ZnMUzXn9Kv6vUmVgBfzzbFdYdpghoWsg/view?usp=sharing)

👉 **Project link:** https://drive.google.com/file/d/1ZnMUzXn9Kv6vUmVgBfzzbFdYdpghoWsg/view?usp=sharing

---

<div align="center">

### ⭐ Thank you for visiting! ⭐

*Made with ❤️ by **Vaidehi Vyas** — If this project helped you, consider giving it a star — Last updated: 30 October 2026*

</div>
