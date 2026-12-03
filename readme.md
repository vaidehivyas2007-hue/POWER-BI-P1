<div align="center">

📂 **Project Link:** [https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view](https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view)

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=5B00A8&text=Accenture%20India&fontSize=62&fontColor=ffffff&fontAlignY=36&desc=HR%20%26%20Workforce%20Analytics%20Dashboard%20%E2%80%A2%20Power%20BI%20Project&descSize=20&descAlignY=58&animation=fadeIn" alt="Accenture India HR and Workforce Analytics Dashboard banner" width="100%">

### 🟣 Workforce Overview · Attrition & Retention · Compensation · Performance & Promotion

**Data Modeling · DAX Measures · Drill-Down · Slicers · Maps · Scorecards**

<br>

Created with 💜 by **✨ Vaidehi Vyas ✨**

<br>

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/Report_Pages-5-5B00A8?style=for-the-badge)
![Tables](https://img.shields.io/badge/Model_Tables-16-A100FF?style=for-the-badge)
![Visuals](https://img.shields.io/badge/Data_Visuals-56-460073?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Vaidehi_Vyas-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)

<br>

[![View Project File](https://img.shields.io/badge/📂_View_Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view?usp=sharing)

<br>

> 💬 *A company's health shows up when headcount, attrition, pay, and performance sit side by side on one screen.*

</div>

<br>

<div align="center">

### 🧭 Quick Navigation

[📌 Overview](#overview) · [✨ Features](#key-features) · [🧮 Data Model](#part-a--data-model--measures) · [📊 Dashboard Pages](#dashboard-pages) · [🎨 Theme](#part-e--theme-navigation--layout) · [💡 Insights](#results--insights) · [🐞 Quirks](#known-quirks--fixes) · [👩‍💻 Author](#author)

</div>

<br>

<div align="center">

| 📄 **5** | 🗂️ **16** | 🎛️ **16** | 📈 **56** | 🧮 **50** |
|:-:|:-:|:-:|:-:|:-:|
| Report pages | Model tables | Slicers | Data visuals | Measures used |

</div>

<br>

### ⚡ At a Glance

<div align="center">

| 👥 Total Employees | 🚪 Attrition Rate | 💰 Average Salary | 📈 Promotion Rate | ⭐ High Performers |
|:-:|:-:|:-:|:-:|:-:|
| **50,000**<br>48,006 active | **16.0%**<br>8,000 exits | **₹31.4 LPA**<br>median ₹31.3 LPA | **8.9%**<br>13,407 promotions | **4,284**<br>employees |

</div>

> [!NOTE]
> The figures above were recomputed from the data model with **no slicers applied**, using the same logic as the report's DAX measures. A few "vs PY" comparisons in the report are typed values, not live measures. See [Known Quirks & Fixes](#known-quirks--fixes).

---

## 📚 Table of Contents

<table>
<tr>
<td valign="top">

1. [📌 Overview](#overview)
2. [🎯 Problem Statement](#problem-statement)
3. [✨ Key Features](#key-features)
4. [🗂️ Project Structure](#project-structure)
5. [🔄 Project Workflow](#project-workflow)
6. [🧮 Part A — Data Model & Measures](#part-a--data-model--measures)
7. [📊 Dashboard Pages](#dashboard-pages)

</td>
<td valign="top">

8. [🎨 Part E — Theme, Navigation & Layout](#part-e--theme-navigation--layout)
9. [🛠️ Tech Stack](#tech-stack)
10. [💡 Results & Insights](#results--insights)
11. [🐞 Known Quirks & Fixes](#known-quirks--fixes)
12. [🚀 Advantages](#advantages)
13. [📜 License](#license)
14. [👩‍💻 Author](#author)
15. [🙏 Acknowledgements](#acknowledgements)

</td>
</tr>
</table>

---

## 📌 Overview

**Accenture India – HR & Workforce Analytics Dashboard** is a hands-on **Microsoft Power BI** report (`P4_Accenture_india.pbix`) built around one idea: HR data becomes useful when **headcount, attrition, compensation, and performance can be read together and filtered with one click**.

Across five report pages, the file turns a star-schema HR model of **50,000 employees** into KPI cards, drill-down charts, location maps, and department scorecards.

> [!TIP]
> New here? Start with **Executive Summary** for the headline numbers, then use the left navigation rail to open **Workforce Overview**, **Attrition & Retention**, **Compensation Analytics**, and **Performance & Promotion**.

### 🎯 This project is designed to

| | Goal |
|:-:|------|
| 🧱 | Model HR data as a **star schema** with 7 dimension tables, 7 fact tables, and 2 helper tables |
| 👥 | Show **headcount** by department, business unit, city, and gender, with active employees and average tenure |
| 🚪 | Track **attrition and retention** against the previous year, by department, age group, gender, and location |
| 💰 | Analyse **compensation** by salary band, department, job level, city, and gender, including the pay gap |
| ⭐ | Measure **performance, promotions, and training completion** down to department and team level |
| 🩺 | Rank departments with a single **Health Score** built from attrition, rating, promotion, and training |
| 🔍 | Provide **drill-down** from Year to Quarter to Month, and from Business Unit to Department to Team |
| 🗺️ | Map **employees, attrition, salary, and high performers** across 12 Indian cities |
| 🎨 | Apply a consistent **Accenture purple** look with a left navigation rail on every page |

---

## 🎯 Problem Statement

> **Objective:** Given an organisation's employees, departments, locations, salaries, performance reviews, promotions, training records, recruitment pipeline, and exits, use Power BI to model the data, measure workforce health, and present the findings on an interactive, multi-page dashboard.

The raw data looks like everyday HR records: who works where, who left and why, who got promoted, and how pay compares across groups. The task is to let Power BI turn those records into answers for HR leaders.

<div align="center">

| 🟣 Page | Type | What it holds |
|:--------|:----:|:--------------|
| `Workforce overview` | Dashboard | 5 KPI cards, 7 slicers, 3 charts, a map, and a business unit summary table |
| `ATTRITION & RETENTION` | Dashboard | 4 KPI cards with vs-PY deltas, 5 slicers, 5 charts, a map, and a detail table |
| `COMPENSATION ANALYTICS` | Dashboard | 5 KPI cards, 4 slicers, 6 charts, a map, a summary table, and a Key Insights box |
| `PERFORMANCE & PROMOTION` | Dashboard | 4 KPI cards, 4 charts, a map, and a department-to-team talent scorecard |
| `EXECUTIVE SUMMARY` | Dashboard | 5 KPI cards, a lifecycle funnel, treemap, scatter, map, and a department health scorecard |

</div>

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📑 **Five Themed Pages** | Workforce, Attrition, Compensation, Performance, and Executive Summary, each with its own header banner |
| 🧭 **Left Navigation Rail** | Five icon buttons switch between the pages from anywhere in the report |
| 🔢 **Live KPI Cards** | Headcount, attrition, retention, salary, promotion, rating, and training cards update with every filter |
| 📅 **Vs Previous Year** | Attrition cards show the prior-year value and a ▲ / ▼ delta, coloured red or green |
| 🔍 **Drill-Down** | Trends drill Year › Quarter › Month; scorecards drill Business Unit › Department › Team |
| 🎚️ **Slicers** | Fiscal Year, Fiscal Quarter, Department, Business Unit, City, Job Level, and Gender |
| 🧹 **Clear Filters Button** | A reset image button sits on the filtered pages |
| 🗺️ **Maps** | Every page has a map: headcount, attrition, salary, and high performers by city |
| 🩺 **Department Health Score** | One score from 0 to 100 blends attrition, rating, promotion rate, and training completion |
| 🪜 **Lifecycle Funnel** | Applied › Interviewed › Offered › Joined › Retained |
| 💡 **Insight Text** | Key findings are written on the Compensation Analytics page |
| 🖼️ **Branded Look** | Accenture logo, purple header bars, and an icon set for each KPI |

---

## 🗂️ Project Structure

```
accenture-india-hr-dashboard/
│
├── 📊 P4_Accenture_india.pbix        Main Power BI report (5 pages)
│   ├── 👥 Workforce overview         Headcount KPIs, department chart, map, BU summary
│   ├── 🚪 Attrition & Retention      Exit KPIs, age / gender / location views, treemap
│   ├── 💰 Compensation Analytics     Payroll KPIs, salary bands, scatter, gender pay
│   ├── ⭐ Performance & Promotion    Ratings, promotions, training, talent scorecard
│   ├── 🧾 Executive Summary          Funnel, cost treemap, health scorecard
│   └── 🧮 Data model                 16 tables, 16 relationships, 89 measures
│
└── 📝 README.md                      Project documentation
```

---

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[📥 HR source data] --> B[🧹 Power Query: load and clean tables]
    B --> C[🧱 Star-schema data model: 16 tables]
    C --> D[🧮 DAX measures: 89 measures]
    D --> E[👥 Workforce Overview]
    D --> F[🚪 Attrition & Retention]
    D --> G[💰 Compensation Analytics]
    D --> H[⭐ Performance & Promotion]
    E --> I[🧾 Executive Summary]
    F --> I
    G --> I
    H --> I
    I --> J[💡 Insights & Recommendations]

    style A fill:#EFE0FF,stroke:#5B00A8,color:#460073
    style B fill:#EFE0FF,stroke:#5B00A8,color:#460073
    style C fill:#7500C0,stroke:#460073,color:#FFFFFF
    style D fill:#7500C0,stroke:#460073,color:#FFFFFF
    style E fill:#5B00A8,stroke:#460073,color:#FFFFFF
    style F fill:#5B00A8,stroke:#460073,color:#FFFFFF
    style G fill:#5B00A8,stroke:#460073,color:#FFFFFF
    style H fill:#5B00A8,stroke:#460073,color:#FFFFFF
    style I fill:#A100FF,stroke:#460073,color:#FFFFFF
    style J fill:#D7263D,stroke:#9C0F25,color:#FFFFFF
```

---

## 🧮 Part A — Data Model & Measures

The model is a **star schema**: fact tables hold the events (exits, promotions, reviews, training, candidates) and dimension tables describe who, where, what, and when.

### 📋 Tables

| Type | Table | Used for |
|:----:|-------|----------|
| 🟣 Dimension | `DimEmployee` | 50,000 employees: Gender, Department, Location, Job Level |
| 🟣 Dimension | `DimEmployeeExtra` | Employee to Team link and Business Unit |
| 🟣 Dimension | `DimDepartment` | 15 departments grouped into 3 business units |
| 🟣 Dimension | `DimLocation` | 12 cities with latitude and longitude for the maps |
| 🟣 Dimension | `DimJobLevel` | 10 levels, from Intern to Partner |
| 🟣 Dimension | `DimTeam` | 31 teams, each linked to a department |
| 🟣 Dimension | `DimDate (1)` | Calendar and fiscal dates; also holds most measures |
| 🔷 Fact | `FactWorkforce` | Current salary, tenure, experience, age group, salary band, active flag |
| 🔷 Fact | `FactAttrition` | 8,000 exits with reason and exit date |
| 🔷 Fact | `FactCompensation` | Base salary, bonus, and variable pay |
| 🔷 Fact | `FactPerformance` | 150,000 review rows: rating, promoted flag, high performer flag |
| 🔷 Fact | `FactPromotion` | 13,407 promotions with date |
| 🔷 Fact | `FactTraining` | 250,000 training records with course category and status |
| 🔷 Fact | `FactRecruitment` | 500,000 candidate rows across five hiring stages |
| ⚙️ Helper | `Measure` | Measure home table (22 measures) |
| ⚙️ Helper | `ScatterData` | Pre-built points for the Salary vs Experience scatter |

> [!NOTE]
> The model has **16 relationships**, of which 15 are active. The inactive link (`FactPromotion` → `DimEmployee`) is switched on inside the `Promotions` measure with `USERELATIONSHIP`. Three auto-created date tables also exist in the file but are not used by any visual.

<details>
<summary><b>🧮 Click to expand — Measures used by the visuals</b></summary>

<br>

| Group | Measures |
|-------|----------|
| 👥 **Headcount** | `Total Employees`, `Total Employees Text`, `Total Employees Full`, `Active Employees`, `Active Employees Text`, `Gender Ratio`, `% of Total`, `New Hires` |
| 🚪 **Attrition** | `Attrition Count`, `Attrition Rate %`, `Attr Rate`, `Avg Exit Tenure`, `Card Total Attritions`, `Card Attr Rate`, `Card Retention`, `Card Exit Tenure` |
| 📅 **Vs Previous Year** | `PY Text Attritions`, `PY Text Rate`, `PY Text Retention`, `PY Text Tenure`, `Delta Attritions`, `Delta Rate`, `Delta Retention`, `Delta Tenure`, `Color Bad Up`, `vs PY Attr Rate pp` |
| 💰 **Compensation** | `Avg Salary (LPA)`, `Avg Experience`, `Avg Tenure`, `Workforce Cost Cr` |
| ⭐ **Performance & Promotion** | `Avg Performance Rating`, `Avg Rating Card`, `Employees Reviewed`, `High Performers`, `High Performers Card`, `Promotions`, `Promotion Rate %`, `Promotion Rate Card` |
| 🎓 **Training** | `Training Records`, `Training Completion %`, `Training Completion Card` |
| 🪜 **Recruitment** | `Candidates` |
| 🩺 **Scorecard** | `Health Score` |
| 🧾 **Executive card helpers** | `Emp PY Text`, `Emp Delta`, `Sal PY Text`, `Sal Delta`, `HP PY Text`, `HP Delta`, `Promo PY Text`, `Promo Delta` |

#### 🩺 How the Health Score works

```
Health Score = 100 × (
      0.30 × (1 − MIN(Attrition Rate, 30%) ÷ 30%)     ← lower attrition is better
    + 0.25 × (Avg Performance Rating ÷ 5)
    + 0.20 × MIN(Promotion Rate ÷ 15%, 1)
    + 0.25 × Training Completion %
)
```

> [!NOTE]
> The model defines **89 measures** in total. Only 50 of them feed a visual; the rest are helpers such as `Hire to Retain %`, `Stage Conv %`, `High Performer %`, and four `Insight` text measures. Ten empty placeholder measures (`Measure`, `Measure 2` to `Measure 10`) are also present.

</details>

---

## 📊 Dashboard Pages

> 👇 Each page below is collapsible — click a title to open it.

<details>
<summary><b>👥 Page 1 — Workforce Overview</b> &nbsp;·&nbsp; <i>who works here, and where?</i></summary>

<br>

A **2000 × 1200** canvas with a purple header and left navigation rail.

#### 🔢 KPI Cards

| KPI | Measure |
|-----|---------|
| Total Employees | `Total Employees Text` |
| Active Employees | `Active Employees Text` |
| Attrition Rate | `Attrition Rate %` |
| Avg Tenure | `Avg Tenure` |
| Gender Ratio | `Gender Ratio` |

#### 📈 Charts & Table

| Visual | Fields | Type |
|--------|--------|:----:|
| Employee Distribution by Department | `DepartmentName` × `Total Employees` | Clustered column |
| Employee Distribution by Location | `CityLabel` × `Total Employees`, `Attrition Rate %` | Map |
| Workforce Composition | `Gender` × `Total Employees` | Donut |
| Hiring Trend | Fiscal Year › Quarter › Month × `New Hires` | Line (drill-down) |
| Workforce Summary by Business Unit and Department | Business Unit › Department × `Total Employees`, `% of Total`, `Attrition Rate %`, `Avg Salary (LPA)`, `Avg Experience` | Matrix (drill-down) |

#### 🎚️ Slicers

`Fiscal Year` · `Fiscal Quarter` · `Department` · `Business Unit` · `City` · `Job Level` · `Gender`

#### 🧱 Page Layout

```
┌────────┬──────────────────────────────────────────────────────────┐
│        │            Workforce Overview header banner              │
│  NAV   ├──────────────────────────────────────────────────────────┤
│  RAIL  │ Year │ Qtr │ Dept │ Business Unit │ City │ Level │ Gender │
│        ├────────┬─────────┬──────────┬─────────┬──────────────────┤
│ 5 page │ Total  │ Active  │ Attrition│ Avg     │ Gender           │
│ links  │ Emp.   │ Emp.    │ Rate     │ Tenure  │ Ratio            │
│        ├────────┴─────────┴──┬───────┴─────────┴──┬───────────────┤
│        │ Employees by        │ Employees by       │ Workforce     │
│        │ department         │ location (map)     │ composition   │
│        │                    │                    │ (donut)       │
│        ├─────────────────────┴────────────────────┼───────────────┤
│        │ Business Unit › Department summary       │ Hiring trend  │
│        │ (matrix, drill-down)                     │ (drill-down)  │
└────────┴──────────────────────────────────────────┴───────────────┘
```

</details>

<details>
<summary><b>🚪 Page 2 — Attrition & Retention</b> &nbsp;·&nbsp; <i>who is leaving, and what does it tell us?</i></summary>

<br>

A **2000 × 1500** page. It is also a **drill-through target**: right-click a value tied to `vs PY Attr Rate pp` on another page to land here.

#### 🔢 KPI Cards

Each card shows the current value, a **vs PY** line, and a ▲ / ▼ delta coloured by `Color Bad Up`.

| Card | Measure |
|------|---------|
| TOTAL ATTRITIONS | `Card Total Attritions` |
| ATTRITION RATE | `Card Attr Rate` |
| RETENTION RATE | `Card Retention` |
| AVG EXIT TENURE | `Card Exit Tenure` |

#### 📈 Charts & Table

| Visual | Fields | Type |
|--------|--------|:----:|
| Attrition by Department | `DepartmentName` × `Attrition Count` | Clustered bar |
| Attrition by Age Group | `Age Group` × `Attrition Count` | Column |
| Attrition Trend | Fiscal Quarter › Month × `Attrition Count` | Line (drill-down) |
| Attrition by Gender | `Gender` × `Attrition Count` | Donut |
| Attrition by Location | `CityLabel` × `Attrition Count`, `Attr Rate` | Map |
| Attrition Detail by Department | Department × `Attrition Count`, `Attr Rate`, `Avg Exit Tenure`, `Delta Rate` | Table |
| High-Risk Employee Segment Analysis | `DepartmentName` × `Attrition Count` | Treemap |

#### 🎚️ Slicers

`Fiscal Year` · `Department` · `City` · `Job Level` · `Gender`

</details>

<details>
<summary><b>💰 Page 3 — Compensation Analytics</b> &nbsp;·&nbsp; <i>how is pay spread across the company?</i></summary>

<br>

A **2000 × 1500** page with a **Key Insights** box on the right.

#### 🔢 KPI Cards

| Card | Source |
|------|--------|
| TOTAL PAYROLL | `CurrentSalary`, `Bonus`, `VariablePay` |
| AVERAGE SALARY (LPA) | `Avg Salary (LPA)` |
| HIGHEST SALARY (LPA) | Maximum of `CurrentSalary` |
| MEDIAN SALARY (LPA) | Median of `CurrentSalary` |
| EMPLOYEES COVERED | `Total Employees`, `Active Employees` |

#### 📈 Charts & Table

| Visual | Fields | Type |
|--------|--------|:----:|
| Salary Distribution (LPA) | `Salary Band` × `Total Employees` | Clustered column |
| Average Salary by Department (LPA) | `DepartmentName` × `Avg Salary (LPA)` | Clustered bar |
| Average Salary by Job Level (LPA) | `JobLevel` × `Avg Salary (LPA)` | Column |
| Salary vs Experience | `Years of Experience` × `Salary (LPA)`, sized by `Employees`, split by `Performance Rating` | Scatter |
| Average Salary by city | `City` × `Avg Salary (LPA)` | Map |
| Salary by Gender (LPA) | `Gender` × `Avg Salary (LPA)` | Donut |
| Compensation Summary by Department and Job Level | Department, Job Level × `Total Employees`, salary statistics | Table |

#### 🎚️ Slicers

`Department` · `Job Level` · `Gender` · `City`

#### 💡 Insights written on the page

| 💜 Insight |
|-----------|
| Average salary is **₹31.4 LPA** across **50,000** employees |
| **Kolkata** has the highest average salary at **₹31.9 LPA** |
| **Strategy** has the highest average salary at **₹31.9 LPA** |
| The gender pay gap (Male vs Female) is **0.44%** |

</details>

<details>
<summary><b>⭐ Page 4 — Performance & Promotion</b> &nbsp;·&nbsp; <i>who is performing, growing, and learning?</i></summary>

<br>

A **2000 × 1500** page with four KPI cards. This page has **no slicers**; its visuals respond to cross-filtering from each other.

#### 🔢 KPI Cards

| Card | Measure |
|------|---------|
| Average Rating | `Avg Rating Card` (shown as `x.x / 5`) |
| Promotion Rate | `Promotion Rate Card` |
| High Performers | `High Performers Card` |
| Training Completion | `Training Completion Card` |

#### 📈 Charts & Scorecard

| Visual | Fields | Type |
|--------|--------|:----:|
| Performance Rating Distribution | `PerformanceRating` × `Employees Reviewed` | Clustered column |
| Promotions by Department | `DepartmentName` × `Promotions` | Clustered bar |
| Training Completion Analysis | `Status` × `Training Records` | Donut |
| Performance by Location (High Performers) | `City` × `High Performers` | Map |
| Promotion Trend | `Promo Month` × `Promotions` | Line |
| Talent Scorecard | Department › Team × `Employees Reviewed`, `Avg Performance Rating`, `Promotions`, `Promotion Rate %`, `Training Completion %`, `High Performers` | Matrix (drill-down) |

> [!NOTE]
> A **high performer** is an employee whose `HighPerformerFlag` adds up to **2 or more** across their review rows.

</details>

<details>
<summary><b>🧾 Page 5 — Executive Summary</b> &nbsp;·&nbsp; <i>how healthy is the workforce at a glance?</i></summary>

<br>

A **2020 × 1500** page that pulls the headline from every other page.

#### 🔢 KPI Cards

| Card | Measure |
|------|---------|
| TOTAL EMPLOYEES | `Total Employees Full` |
| ATTRITION RATE | `Card Attr Rate` |
| AVERAGE SALARY (LPA) | `Avg Salary (LPA)` |
| PROMOTION RATE | `Promotion Rate Card` |
| HIGH PERFORMERS | `High Performers Card` |

#### 📈 Charts & Scorecard

| Visual | Fields | Type |
|--------|--------|:----:|
| Employee Lifecycle Funnel | `Stage` × `Candidates` | Funnel |
| Workforce Cost by Department (₹ Cr) | `DepartmentName` × `Workforce Cost Cr` | Treemap |
| Attrition % vs Average Salary (LPA) | Department × `Avg Salary (LPA)`, `Attrition Rate %` | Scatter |
| Performance by Location (High Performers) | `City` × `High Performers` | Map |
| Department Health Scorecard | Department × `Attrition Rate %`, `Avg Salary (LPA)`, `Avg Performance Rating`, `Promotion Rate %`, `Training Completion %`, `Health Score` | Table |

#### 🧱 Page Layout

```
┌────────┬──────────────────────────────────────────────────────────┐
│        │              Executive HR Summary header                 │
│  NAV   ├──────────┬───────────┬───────────┬──────────┬────────────┤
│  RAIL  │ Total    │ Attrition │ Average   │ Promotion│ High       │
│        │ Employees│ Rate      │ Salary    │ Rate     │ Performers │
│ 5 page ├──────────┴──┬────────┴─────┬─────┴──────────┴────────────┤
│ links  │ Employee    │ Workforce    │ Attrition % vs              │
│        │ lifecycle   │ cost by dept │ average salary              │
│        │ funnel      │ (treemap)    │ (scatter)                   │
│        ├─────────────┴──────┬───────┴─────────────────────────────┤
│        │ Performance by     │ Department Health Scorecard         │
│        │ location (map)     │ (table with Health Score)           │
└────────┴────────────────────┴─────────────────────────────────────┘
```

</details>

---

## 🎨 Part E — Theme, Navigation & Layout

<div align="center">

![5B00A8](https://img.shields.io/badge/-%235B00A8-5B00A8?style=for-the-badge)
![A100FF](https://img.shields.io/badge/-%23A100FF-A100FF?style=for-the-badge)
![7500C0](https://img.shields.io/badge/-%237500C0-7500C0?style=for-the-badge)
![B455AA](https://img.shields.io/badge/-%23B455AA-B455AA?style=for-the-badge)
![DCAFFF](https://img.shields.io/badge/-%23DCAFFF-DCAFFF?style=for-the-badge)
![460073](https://img.shields.io/badge/-%23460073-460073?style=for-the-badge)

</div>

| Setting | Value |
|---------|-------|
| 🎨 Base theme | Fluent 2 (`Fluent2-CY26SU10`) |
| 🟣 Custom theme | `Accenture Purple`, a saved JSON theme file |
| 🔮 Data colours | `#5B00A8`, `#A100FF`, `#7500C0`, `#B455AA`, `#DCAFFF`, `#460073` |
| 🖋️ Text and background | Foreground `#1A1A2E` on `#FFFFFF`; table accent `#460073` |
| 🔴 / 🟢 Delta colours | `#D7263D` when a rise is bad, `#2E9E4F` when it is good |
| 📐 Page sizes | 2000 × 1200 (Workforce) · 2000 × 1500 (Attrition, Compensation, Performance) · 2020 × 1500 (Executive) |
| 🧭 Navigation | Left rail with five icon buttons and a *Clear Filters* image button |
| 🖼️ Assets | Accenture logo (SVG), *Shape the Future with Confidence* banners, KPI and navigation icons |

---

## 🛠️ Tech Stack

<div align="center">

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-5B00A8?style=flat-square)
![Star Schema](https://img.shields.io/badge/Data_Model-Star_Schema-7500C0?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-Accenture_Purple-A100FF?style=flat-square)

</div>

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Report and dashboard authoring |
| **Data Modeling** | Star schema with dimensions, facts, and helper tables |
| **DAX** | Measures for headcount, attrition, vs-PY deltas, salary, promotion, training, funnel, and Health Score |
| **Visuals** | Card, Slicer, Clustered column / bar, Column, Line, Donut, Treemap, Scatter, Funnel, Map, Table, Matrix, Action button, Text box |
| **Interactions** | Drill-down, drill-through, cross-filtering, page navigation |

---

## 💡 Results & Insights

*(Figures are recomputed from the data model with no filters applied. The first four match the insight text written on the Compensation page.)*

| | Insight |
|:-:|---------|
| 👥 | The company has **50,000 employees**, of whom **48,006** are active, across **15 departments**, **3 business units**, and **12 cities** |
| 💰 | Average salary is **₹31.4 LPA**; **Kolkata** (₹31.9 LPA) and **Strategy** (₹31.9 LPA) pay the most on average |
| ⚖️ | The gender pay gap is small at **0.44%**, and the workforce is about **61% male and 39% female** |
| 🚪 | **8,000 employees have left**, an attrition rate of **16.0%** and a retention rate of **84.0%**, with an average exit tenure of about **10.2 years** |
| 🎂 | The **36–45** age group accounts for the most exits, at **3,245** of the 8,000 |
| 🏙️ | **Bengaluru** records the most exits (**721**), and **Finance** has the highest department attrition rate (**16.8%**) |
| ⭐ | The average performance rating is **3.6 / 5**, and **4,284** employees qualify as high performers |
| 📈 | **13,407 promotions** give a promotion rate of **8.9%**, and training completion stands at **92.0%** |
| 💵 | Total workforce cost (base, bonus, and variable pay) is about **₹16,530 Cr** |
| 🪜 | Of **274,824** applications, **39,906** candidates joined and **25,121** were retained |

> [!TIP]
> Pick a Fiscal Year and Department on the Workforce page, then switch pages to see how the same slice looks for attrition, pay, and performance.

---

## 🐞 Known Quirks & Fixes

> [!WARNING]
> A few spots in the report behave unexpectedly. They are documented here as fixes or learning exercises.

<details>
<summary><b>🔧 Click to expand the full list (10 items)</b></summary>

<br>

| Area | Item | Issue | Suggested Fix |
|------|------|-------|---------------|
| Executive cards | `Emp Delta`, `Sal Delta`, `HP Delta`, `Promo Delta` | The ▲ 11.7%, ▲ 12.5%, ▲ 13.5%, and ▲ 1.0 pp values are typed text | Build real prior-year measures with `DATEADD`, as the Attrition page does |
| Executive cards | `Emp PY Text`, `Sal PY Text`, `HP PY Text`, `Promo PY Text` | "vs PY" is the current value divided by a fixed number (for example 1.1167), not actual prior-year data | Replace the divisions with measures that read last year's value |
| Insight text | Compensation page | The four Key Insights lines are typed text, so they do not update with slicers | Replace them with measure-driven text such as `Top City` and `Top Department` |
| Page subtitle | Workforce overview and Performance pages | Both show the Attrition page subtitle, *Attrition & Retention Analysis* | Retype each subtitle to match its page |
| Page name | `"PERFORMANCE & PROMOTION` | The page name starts with a stray quotation mark | Rename the page |
| Chart title | Compensation map | The map plots salary by **city** but is titled *Average Salary by Department (LPA)*, the same as the bar chart | Rename it *Average Salary by City (LPA)* |
| Page sizes | Canvas | Pages use 2000 × 1200, 2000 × 1500, and 2020 × 1500 | Resize all pages to the same canvas |
| Data model | Measure home | Measures are spread over `Measure`, `DimDate (1)`, `FactPromotion`, and `DimEmployee`, and ten empty placeholder measures remain | Move all measures to the `Measure` table and delete the placeholders |
| Data model | Duplicate columns and tables | `DimDate (1)` holds both `FiscalYear` and `Fiscal Year` (and the quarter and month equivalents); `DimLocation` has `Lon` and `Long`; three unused auto date tables exist | Keep one column of each pair and remove the unused tables |
| Page order | Saved page | The report was saved on **Performance & Promotion**, so it opens there | Select **Workforce overview** and save again |

</details>

---

## 🚀 Advantages

<div align="center">

| 🔗 End-to-End | ⚡ Interactive | 🩺 Single Health Score | 🧭 Easy Navigation |
|:-:|:-:|:-:|:-:|
| Source tables to star schema to dashboard | Slicers, drill-down, drill-through, and a Clear Filters button | One score ranks every department | A left rail links all five pages |

| 🗺️ Location Aware | 📅 Vs Previous Year | 🧮 Reusable Logic | 🧱 Extensible |
|:-:|:-:|:-:|:-:|
| Maps for headcount, attrition, salary, and performers | Attrition cards compare with last year | Measures live in the model, so every page shares one definition | Easy to add engagement, diversity, or forecasting pages |

</div>

---

## 📜 License

This project is licensed under the **MIT License**.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👩‍💻 Author

<div align="center">

### **Vaidehi Vyas**

*Power BI & Data Analytics Learner · India* 🇮🇳

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/)
[![Project File](https://img.shields.io/badge/Project_File-Google_Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view?usp=sharing)

**Skills:** Power BI · Data Modeling · DAX · Dashboards · Slicers · HR Analytics

</div>

---

## 🙏 Acknowledgements

- [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official reference
- [DAX Guide](https://dax.guide/) — Function reference
- [SQLBI](https://www.sqlbi.com/) — Data modeling and DAX tutorials
- [Accenture](https://www.accenture.com/in-en) — Brand inspiration for the purple look
- [Stack Overflow](https://stackoverflow.com/) — Problem-solving support

<br>

<div align="center">

### ⭐ Thank you for visiting! ⭐

*Made with 💜 by **Vaidehi Vyas** — If this project helped you, consider giving it a star*

*Last updated: 3 December 2026*

<img src="https://capsule-render.vercel.app/api?type=waving&height=140&color=5B00A8&section=footer" alt="footer wave" width="100%">

</div>

---

<div align="center">

📂 **Project Link:** [https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view](https://drive.google.com/file/d/142uGsZU-UNl0lrJe-FRoX9pRvi-4LtgP/view)

</div>
