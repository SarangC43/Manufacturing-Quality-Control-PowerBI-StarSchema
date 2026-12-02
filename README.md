# Manufacturing Quality Control & Defect Root-Cause Data Model (Power BI | Six Sigma DMAIC)

## Executive Overview
An end-to-end Business Intelligence and Quality Analytics solution built in **Power BI** to analyze **1,000 manufacturing quality inspection records** across **100 unique SKUs** (`Jan 2024 – Jun 2024`). Designed using **Six Sigma (DMAIC)** and **Pareto (80/20)** frameworks to isolate high-cost failure modes, inspection bottlenecks, and critical severity losses totaling **₹5,07,627.15**.

![Dashboard Overview](Quality_Control_Star_Schema.png)

---

## Data Architecture & ETL Pipeline
Instead of relying on a flat file, the dataset was normalized into a **3-table relational Star Schema** to optimize query performance and enable unbroken time-intelligence calculations:

* **`Fact_Defects` (1,000 rows):** Core transactional defect log cleaned in **Power Query (ETL)** with US-to-Indian locale date standardization (`MM/DD/YYYY` $\rightarrow$ `DD-MM-YYYY`).
* **`Dim_Product` (100 rows):** Master product lookup mapping SKU IDs into **Electronics (`1–33`)**, **Mechanical Components (`34–66`)**, and **Hydraulics (`67–100`)**.
* **`Dim_Date` (182 rows):** Dynamic DAX corporate calendar (`CALENDAR` + `ADDCOLUMNS`) with numeric sorting keys (`Month_No`, `Day_Of_Week`) for chronological trend reporting.
* **Relationships:** Strict `1:*` (One-to-Many) **Single-direction** cross-filtering from Dimension tables to `Fact_Defects`.

![Star Schema Data Model](Quality_Control_Star_Schema.png)

---

## Core DAX Measures (`_Measures` Folder)
```dax
Total Repair Cost = SUM(Fact_Defects[repair_cost])
Total Defects = COUNTROWS(Fact_Defects)
Avg Repair Cost = DIVIDE([Total Repair Cost], [Total Defects], 0)
Critical Defect Cost = CALCULATE([Total Repair Cost], Fact_Defects[severity] = "Critical")
Critical Cost % = DIVIDE([Critical Defect Cost], [Total Repair Cost], 0)
Prev Month Repair Cost = CALCULATE([Total Repair Cost], PREVIOUSMONTH(Dim_Date[Date]))
MoM Cost Variance % = VAR PrevCost = [Prev Month Repair Cost] RETURN DIVIDE([Total Repair Cost] - PrevCost, PrevCost, 0)

Key Analytical Findings & DMAIC Recommendations
Inspection Method Bottleneck (70.6% of Financial Loss): Manual Testing (₹1,85,178) and Visual Inspection (₹1,73,413) drive 70.6% of total repair costs compared to Automated Testing (₹1,49,036)—justifying targeted investment in inline automated sensors.

Category & Failure Mode Breakdown: Hydraulics incurred the highest category loss (₹1,76,849 | 346 defects), while Structural defects (₹1,76,924) represent the primary failure mechanism across the shop floor.

Critical Severity Exposure: 333 Critical defects (33.3%) generated ₹1,68,455.25 in direct rework/scrap cost at an overall average of ₹507.63 per defect.

Pareto (80/20) SKU Focus: Product #81 (Hydraulics — ₹11,741) and Product #10 (Electronics — ₹10,085) rank as the highest-loss SKUs requiring immediate root-cause corrective action.

Tools & Methodologies
BI & Modeling: Power BI Desktop, Power Query (M / ETL), DAX, Star Schema Data Modeling

Operations & Quality: Six Sigma (DMAIC), Pareto (80/20) Analysis, Root-Cause Analysis (RCA)
