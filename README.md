# Executive Summary & Profitability Analytics Dashboard

[![Tools](https://img.shields.io/badge/Tools-Microsoft%20Excel%20%7C%20Power%20BI-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](#technical-stack--methodology)
[![Domain](https://img.shields.io/badge/Domain-Sales%20%26%20Profitability%20Analytics-1E293B?style=for-the-badge)](#executive-summary--business-problem)
[![Focus](https://img.shields.io/badge/Focus-BI%20Reporting%20%26%20KPI%20Tracking-0D9488?style=for-the-badge)](#key-performance-indicators-kpis)

An interactive **Sales & Profitability Business Intelligence Dashboard** designed to empower executive leadership with real-time visibility into revenue performance, gross profit margins, regional distribution, and category mix. Built with an **Executive Slate UI** to eliminate visual clutter and accelerate stakeholder decision-making[cite: 1].

![Executive Summary & Profitability Dashboard](./Dashboard.png)

---

## Executive Summary & Business Problem
Stakeholders across global sales operations often struggle with fragmented spreadsheets that obscure profitability drivers and seasonal trends. This project solves that challenge by consolidating **20K orders** and **200K units sold** across **5 international markets** and **5 product categories** into a single, self-service executive view—enabling leadership to instantly track **₹ 50.65M in revenue** against **₹ 35.46M in COGS**[cite: 1].

---

## Key Performance Indicators (KPIs)
| Metric | Value | Business Context |
| :--- | :--- | :--- |
| **Total Revenue** | ₹ 50.65M | Gross top-line sales across all 5 global markets[cite: 1] |
| **Total Gross Profit** | ₹ 15.19M | Net contribution after direct cost of goods sold[cite: 1] |
| **Gross Margin %** | 30% | Overall profitability efficiency benchmark[cite: 1] |
| **Total Units Sold** | 200K | Total sales volume across all product categories[cite: 1] |
| **Total Orders** | 20K | Completed transaction count[cite: 1] |
| **Total COGS** | ₹ 35.46M | Direct production and fulfillment costs[cite: 1] |

---

## Key Business Insights & Recommendations
* **Top-Performing Market:** **Australia** leads total revenue at **₹ 10.34M**, narrowly ahead of the **UK (₹ 10.19M)** and **Germany (₹ 10.18M)**, with the **USA (₹ 10.05M)** and **India (₹ 9.89M)** rounding out the top five. *Recommendation: Analyze Australia's pricing and promotion mix to replicate best practices in India and the USA.*[cite: 1]
* **Revenue Stability vs. H1 Peak:** Monthly sales peaked in **January (₹ 5.43M)** and **March (₹ 5.41M)** before normalizing around **₹ 3.32M–₹ 3.58M** throughout H2 (Jul–Dec). *Recommendation: Audit H1 promotional campaigns and introduce targeted Q3/Q4 incentives to smooth seasonal dips.*[cite: 1]
* **Balanced Portfolio Risk:** Product categories are remarkably well-diversified—**Electronics (21%)** leads slightly over **Clothing, Furniture, and Stationery (20% each)** and **Food (19%)**. *Recommendation: Expand cross-selling bundles between Electronics and higher-margin accessories to lift overall gross margin beyond 30%.*[cite: 1]
* **Even Regional Footprint:** Geographical revenue is evenly split across **East, North, South, and West (25% each)**, demonstrating strong market penetration with low single-region dependency[cite: 1].

---

## Dashboard Features & UX Design
* **Dynamic Top-Performer Highlighting:** Automatically isolates and colors the highest-revenue country (**Australia**) in Burnished Amber without hardcoding, using dynamic `MAX()` helper series and 100% series overlap.
* **Self-Service Slicers:** Interactive filtering across **Category**, **Country**, and **Quarter (Q1–Q4)** for instant ad-hoc variance analysis[cite: 1].
* **Drill-Down Navigation Buttons:** Dedicated **Show Pivot** and **Show Data** action toggles allow technical and financial reviewers to transition smoothly from high-level visuals to underlying data tables[cite: 1].
* **Recruiter-Grade Visual Hierarchy:** Designed with the **60-30-10 color rule** using an **Executive Slate** palette (Cool Light Slate canvas, Pure White cards, Deep Slate Navy primary anchors, Muted Teal profit indicators, and Burnished Amber accents) for effortless readability.

---

## Technical Stack & Methodology
* **Tools:** Microsoft Excel (2013) *(update if uploading a `.pbix` Power BI file)*
* **Core Skills Applied:**
  * **Data Aggregation & Modeling:** PivotTables, PivotCharts, and dynamic Slicers
  * **Advanced Excel Charting:** Helper-column logic (`=IF(B2=MAX($B$2:$B$6), B2, NA())`), 100% series overlap, and dual-series layering
  * **Error Suppression & Clean Formatting:** Custom number formatting (`#,##0;-#,##0;"";""`) to hide `#N/A` baseline labels without breaking chart series behavior
  * **Executive Reporting & Storytelling:** KPI card layout, clean typography, and visual clutter reduction

---

## How to Use This Project
1. Download the `.xlsx` (or `.pbix`) workbook from this repository.
2. Open the file in Microsoft Excel (enable content/macros if prompted).
3. Use the **Category**, **Country**, and **Quarter** slicers on the right panel to slice data dynamically[cite: 1].
4. Click **Show Pivot** or **Show Data** in the header to audit the underlying PivotTables and raw dataset[cite: 1].

---

## Keywords & Focus Areas
`Data Analytics` · `Business Analytics` · `Business Intelligence` · `Sales Dashboard` · `Profitability Analysis` · `Executive Reporting` · `KPI Tracking` · `Data Visualization` · `Financial Analysis` · `Microsoft Excel` · `PivotTables` · `Dashboard Design` · `Variance Analysis` · `Stakeholder Reporting` · `Data Storytelling`

---

## Connect With Me
**Data With Shantanu** — *Empowering Businesses with Data Insights*  
If you found this project helpful or would like to discuss Data Analytics / Business Analytics opportunities, feel free to connect on [LinkedIn](https://www.linkedin.com/in/data-with-shantanu/) or star ⭐ this repository!
