# 🏥 Healthcare Workforce Trends - Employment Analytics Dashboard (1990–2025)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Business Problem Statement](#2-business-problem-statement)
3. [Dashboard Architecture & Core Modules](#3-dashboard-architecture--core-modules)
4. [Data Architecture, ETL & Pre-processing (Excel & SQL)](#4-data-architecture-etl--pre-processing-excel--sql)
5. [Key Insights & Strategic Recommendations](#5-key-insights--strategic-recommendations)
6. [Business Impact & Value Added](#6-business-impact--value-added)
7. [Project Demo & Visuals](#7-project-demo--visuals)
8. [Contact & Professional Profiles](#8-contact--professional-profiles)

---

## 1. Project Overview

This repository features an interactive, executive-ready **Healthcare Workforce Analytics Dashboard** built in **Tableau** using **Current Employment Statistics (CES)** covering **432 monthly observations from January 1990 to December 2025**. The solution transforms raw, multi-sector employment records into clear strategic insights—tracking 36-year workforce growth, Year-over-Year (YoY) dynamics, and the structural shock and recovery triggered by COVID-19 across six healthcare sectors.

<p align="center">
  <img src="Screenshots/Overview.png" width="100%" />
</p>

---

## 2. Business Problem Statement

Analyzing multi-decade healthcare labor markets introduces several data and analytical challenges that raw spreadsheets fail to address:
* **Double-Counting Risk (Hierarchical Overlap):** Under NAICS 621, *Ambulatory Care* is an aggregate parent category containing *Physician Offices*, *Outpatient Care*, and *Home Health*. Summing all sectors inflates workforce totals.
* **Wide-Format Raw Data Limitations:** Multi-column historical tables (`healthcare_employment_1990_2025`) are difficult to slice dynamically across sectors and time horizons in BI tools.
* **Shock Normalization:** Comparing absolute job counts masks how differently small and large sectors experienced and recovered from the April 2020 pandemic drop.
* **Inconsistent Reporting Periods:** Stakeholders need flexible start/end year filtering without breaking baseline indexing (`Start Year = 100` and `Feb 2020 = 100`).

---

## 3. Dashboard Architecture & Core Modules

The dashboard is designed around clean executive storytelling, organized into three cohesive analytical views:

* **Healthcare Workforce at a Glance (KPI Banner):** Dynamic headline metrics driven by `Healthcare Sector`, `Start Year`, and `End Year` parameters—displaying Hospital Employment (`5.72M`, `▲ 2.5% vs. Dec 2024`), Hospital Growth (`+66.7%`, `+2.29M since Jan 1990`), Hospital YoY Jobs Added (`+137.4K`), Selected Sector (`9.12M` for Ambulatory Care, `▲ 1.9% vs. Dec 2024`), and Monthly Observations (`432 / 432`).
* **Long-Term Trends & COVID-19 Recovery:** Dual line-chart analysis featuring:
  * *Indexed Employment Growth by Sector* (`Jan of Start Year = 100; 200 = doubled`) to compare 36-year expansion velocity on a common scale.
  * *COVID-19 Disruption & Recovery* (`Feb 2020 = 100` dashed baseline; Jun 2019 – Dec 2022) isolating the exact pandemic trough and recovery trajectory.
* **Sectors & Annual Change:** Comparative breakdown highlighting total growth by sector over the selected period (grouped cleanly into *Industries* vs. *Within Ambulatory*), paired with a Year-over-Year annual change bar chart and a concise *Key Findings* summary card.

<p align="center">
  <img src="Screenshots/Sectors.png" width="100%" />
</p>

---

## 4. Data Architecture, ETL & Pre-processing (Excel & SQL)

Before visualizing in Tableau, the raw data underwent a structured **Extract, Transform, Load (ETL)** and pre-processing pipeline using **Microsoft Excel** and **SQL**:

### 1. Extraction & Data Profiling
* Extracted embedded Tableau `.hyper` data extracts into flat Excel workbooks (`healthcare_employment_1990_2025.xlsx` and `healthcare_sectors_long.xlsx`) to establish a transparent, auditable data layer.
* Audited **432 monthly time-series records** (Jan 1990 – Dec 2025) to verify continuity, check for missing months/NULLs, validate numeric scales (thousands vs. millions), and standardize date formats (`YYYY-MM-DD`).

### 2. Pre-processing & Transformation (Excel)
* **Unpivoting / Normalization:** Restructured the wide-format sector table into a normalized long-format analytical table (`healthcare_sectors_long.xlsx`) containing `Date`, `Sector`, `Parent_Category`, and `Employment_Count`—enabling dynamic filtering and clean Tableau axis mapping.
* **Hierarchy Flagging:** Added explicit classification tags distinguishing *Main Industries* (`Hospital`, `Nursing Care`, `Ambulatory Care`) from *Subsectors Within Ambulatory* (`Home Health`, `Outpatient Care`, `Physician Offices`) to prevent aggregation errors.
* **Data Quality Checks:** Standardized column naming conventions, trimmed trailing whitespace, verified unit consistency, and removed duplicate entries.

### 3. Analytical Transformation (SQL)
* **Baseline Indexing Calculations:** Structured SQL logic using window functions (`FIRST_VALUE()` and conditional baselines) to compute:
  * Long-term growth index: `(Employment / Baseline_Start_Year) * 100`
  * COVID-19 shock index: `(Employment / Feb_2020_Value) * 100`
* **Year-over-Year (YoY) Metrics:** Engineered `LAG(..., 12)` calculations to derive absolute job additions and percentage YoY variance per sector.
* **Validation Views:** Cross-checked aggregated Excel figures against SQL queries to guarantee 100% reconciliation prior to loading into `Healthcare.twbx`.

### 4. Tech Stack
* **Microsoft Excel:** Data profiling, unpivoting, hierarchy mapping, cleaning, and intermediate QA.
* **SQL:** Window functions, YoY lag transformations, indexed normalization, and reconciliation checks.
* **Tableau Desktop (`.twbx`):** Interactive parameters, calculated fields, dynamic KPI cards, and visual storytelling.
* **Git & GitHub:** Version control, asset hosting, and technical documentation.

---

## 5. Key Insights & Strategic Recommendations

* **Home Health Leads Long-Term Expansion:** From Jan 1990 to Dec 2025, **Home Health** surged by **+598.6%** (~599% rounded), outpacing **Outpatient Care (+290%)**, **Ambulatory Care (+228%)**, **Physician Offices (+149%)**, **Nursing Care (+91%)**, and **Hospitals (+66.7%, growing from 3.43M to 5.72M)**.
* **Sharpest Pandemic Shock & Fastest Rebound:** In **April 2020**, *Ambulatory Care* dropped to **83.0%** of its February 2020 baseline while *Hospitals* remained far more resilient at **97.6%**. Most outpatient/ambulatory sectors rebounded above the 100.0 baseline by 2021–2022.
* **Structural Deficit in Nursing Care:** Unlike other sectors, *Nursing Care* declined persistently after 2020 and remained below ~91% of its pre-pandemic baseline through late 2022—indicating long-term staffing and retention challenges that warrant targeted workforce policies.
* **Avoid Sector Summation:** Because *Ambulatory Care (NAICS 621)* encompasses three listed subsectors, stakeholders should strictly **compare** rather than **sum** these values in executive reporting.

<p align="center">
  <img src="Screenshots/COVID-19 disruption.png" width="100%" />
</p>

---

## 6. Business Impact & Value Added

* **Eliminated Aggregation Errors:** Built explicit NAICS 621 hierarchy safeguards directly into the data model and UI annotations.
* **Rapid Crisis Benchmarking:** Enabled executives to instantly evaluate sector resilience relative to pre-pandemic baselines without manual spreadsheet recalculations.
* **Flexible Multi-Decade Exploration:** Parameterized start/end years allow HR planners and policy analysts to isolate any economic cycle between 1990 and 2025.

---

## 7. Project Demo & Visuals

The complete packaged Tableau workbook (`Healthcare.twbx`), cleaned datasets (`Data Sources/`), and full-resolution dashboard captures (`Screenshots/`) are available in this repository.

---

## 8. Contact & Professional Profiles

For any questions, feedback, or potential collaborations, feel free to reach out:

* **LinkedIn:** [Mohamed Mamdouh](https://www.linkedin.com/in/mohammed-mamdouh-986976224/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3Bw8Bevy2FQteW8N5sYLZZeg%3D%3D)
* **GitHub:** [Mohammed Mamdouh](https://github.com/Mamdo0uh)
