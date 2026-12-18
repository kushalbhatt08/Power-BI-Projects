# 🌏 Darwin Stormwater Quality Monitoring & Environmental Insights Dashboard

An end-to-end Power BI analytics project built using real-world historical environmental monitoring data published by the **City of Darwin**. This project explores stormwater quality monitoring across Darwin, Northern Territory, through interactive dashboards, data modelling, measurement analysis and monitoring coverage insights.

The project demonstrates practical skills in data preparation, dimensional modelling, DAX calculations, environmental data analysis and professional business intelligence reporting.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Section 1 — Data Preparation & Transformation](#section-1--data-preparation--transformation)
- [Section 2 — Creating the Data Model](#section-2--creating-the-data-model)
- [Section 3 — Data Analysis & DAX](#section-3--data-analysis--dax)
- [Section 4 — Visualising Data with Power BI](#section-4--visualising-data-with-power-bi)
- [Dashboard Pages](#-dashboard-pages)
- [Key Insights](#-key-insights)
- [Tools & Technologies](#-tools--technologies)
- [Project Structure](#-project-structure)
- [Data Source](#-data-source)
- [Let's Connect & Collaborate](#-lets-connect--collaborate)

---

## 📊 Project Overview

The objective of this project is to analyse historical stormwater quality monitoring records across Darwin, identify sampling patterns, compare water quality measurements and explore measurement completeness across monitoring locations.

### Project at a Glance

| Metric | Value |
|---|---:|
| Total Monitoring Records | 476 |
| Monitoring Locations | 12 |
| Water Quality Parameters | 61 |
| Monitoring Period | July 2010 – March 2026 |
| Recorded Measurement Availability | 40.60% |
| Missing Measurement Entries | Approximately 15K |
| Sites Flagged for Coverage Review | 2 |

The project follows four major phases of a practical data analytics workflow:

1. Data preparation and transformation.
2. Data modelling and relationships.
3. Data analysis and DAX calculations.
4. Interactive dashboard development and reporting.

---

## Section 1 — Data Preparation & Transformation

The first phase focused on preparing the historical water quality monitoring dataset for analysis using **Power Query Editor**.

### Data Preparation Objectives

- Connected to the historical water quality monitoring dataset.
- Reviewed source columns, data types and measurement fields.
- Prepared site and parameter information for analytical reporting.
- Structured date and monitoring information for historical analysis.
- Considered missing measurement values and result qualifiers.
- Prepared the dataset for Power BI data modelling and visualisation.

### Dataset Information

| Attribute | Description |
|---|---|
| Data Source | City of Darwin |
| Dataset | Water Quality Monitoring Register |
| Water Body | Stormwater |
| Geographic Coverage | Darwin, Northern Territory |
| Monitoring Records | 476 |
| Monitoring Locations | 12 |
| Water Quality Parameters | 61 |
| Date Range | July 2010 – March 2026 |

---

## Section 2 — Creating the Data Model

A dimensional data model was developed in Power BI Model View to organise monitoring records and support efficient filtering and analysis.

### Model Structure

The model contains the following tables:

- **FactWaterQuality** – Central fact table containing water quality monitoring measurements and result information.
- **DimSite** – Monitoring site information, including site codes and geographic coordinates.
- **DimParameter** – Water quality parameter information.
- **DimDate** – Date dimension supporting historical and year-based analysis.
- **Stg_WaterQuality** – Staging table containing source water quality data.
- **Measure** – Dedicated table for organising DAX measures.

### Data Relationships

The model uses one-to-many relationships between dimension tables and the central fact table.

| Table | Purpose |
|---|---|
| DimSite | Monitoring site information |
| DimParameter | Water quality parameter information |
| DimDate | Historical date analysis |
| FactWaterQuality | Monitoring measurement records |
| Stg_WaterQuality | Source data staging |
| Measure | DAX measure organisation |

### Data Model Diagram

![Power BI Data Model](Data_Model.png)

The dimensional structure supports analysis across monitoring locations, water quality parameters and historical sampling dates.

---

## Section 3 — Data Analysis & DAX

DAX (Data Analysis Expressions) was used to develop analytical measures for monitoring activity, measurement availability, site coverage and water quality analysis.

### Key Analytical Measures

The report includes calculations for:

- Total Monitoring Records
- Total Monitoring Sites
- Water Quality Parameters
- Valid Measurement Count
- Average Measurement
- Latest Sample Date
- Recorded Measurement Availability %
- Missing Measurement Count
- Sites Requiring Coverage Review
- Total Monitoring Records by Year
- Measurement Availability by Site and Parameter

### DAX Concepts Applied

- Aggregation and counting functions.
- `CALCULATE` for filter context modification.
- `DIVIDE` for percentage and ratio calculations.
- `COUNTROWS` for record counting.
- `DISTINCTCOUNT` for unique entity calculations.
- Date-based analysis.
- Site-level and parameter-level comparisons.
- Conditional formatting and analytical categorisation.

These calculations support interactive reporting and help users explore historical monitoring patterns and data completeness.

---

## Section 4 — Visualising Data with Power BI

The final phase focused on developing a professional, interactive, three-page Power BI dashboard.

### What Was Developed

- Designed three dedicated analytical report pages.
- Created KPI cards to highlight key monitoring indicators.
- Developed historical sampling trend visualisations.
- Built site-level monitoring comparisons.
- Integrated geographic monitoring site visualisation.
- Created parameter availability comparisons.
- Developed a measurement completeness matrix.
- Applied conditional formatting to highlight data availability.
- Built scatter and combo charts for monitoring investigation.
- Added interactive slicers for parameter, site and year selection.
- Applied consistent Northern Territory-inspired branding and formatting.

---

## 📈 Dashboard Pages

### 1. Environmental Monitoring Overview

Provides an executive-level overview of historical stormwater monitoring activity across Darwin.

**Key components:**

- Total monitoring records.
- Total monitoring locations.
- Number of water quality parameters.
- Historical monitoring period.
- Annual monitoring records trend.
- Monitoring records by site.
- Geographic distribution of monitoring locations.
- Monitoring site coverage.
- Parameter availability.

![Environmental Monitoring Overview](Dashboard_Overview.png)

---

### 2. Water Quality & Site Analysis

Focuses on historical water quality measurements, site-level comparisons and parameter trends.

**Key components:**

- Valid measurement count.
- Average measurement.
- Latest sample date.
- Monitoring site coverage distribution.
- Water quality comparison by site.
- Parameter trends over time.
- Water quality measurement summary table.
- Interactive parameter, site and year filters.

![Water Quality & Site Analysis](Water_Quality_Analysis.png)

---

### 3. Monitoring Coverage & Investigation

Focuses on measurement completeness, historical sampling activity and monitoring coverage review.

**Key components:**

- Recorded measurement availability.
- Missing measurement count.
- Sites requiring coverage review.
- Annual monitoring activity ranking.
- Parameter data completeness by site.
- Site monitoring review prioritisation.
- Monitoring activity and data availability comparison.
- Interactive parameter, site and year filters.

![Monitoring Coverage & Investigation](Monitoring_Coverage.png)

---

## 🔍 Key Insights

The dashboard supports several important areas of environmental monitoring analysis.

### 1. Historical Monitoring Activity

Explores changes in annual monitoring records between 2010 and 2026, helping identify variations in historical sampling activity.

### 2. Monitoring Site Distribution

Compares historical sampling records across 12 Darwin stormwater monitoring locations.

### 3. Water Quality Measurement Analysis

Enables comparisons of recorded water quality measurements across monitoring sites and parameters.

### 4. Measurement Data Completeness

Highlights differences in recorded measurement availability across monitoring locations and water quality parameters.

### 5. Monitoring Coverage Review

Identifies two locations with fewer than 10 historical records using an illustrative analytical threshold, highlighting locations for further monitoring coverage review.

**Important:** These findings describe the available historical dataset. The dashboard does not independently establish regulatory compliance, water safety or environmental risk.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and reporting |
| Power Query | Data preparation and transformation |
| DAX | Analytical calculations and KPI development |
| Data Modelling | Dimensional modelling and relationships |
| Microsoft Bing Maps | Geographic monitoring site visualisation |
| CSV Dataset | Historical environmental monitoring data |

---

## 📁 Project Structure

```text
Darwin-Stormwater-Quality-Analytics/
│
├── Darwin_Stormwater_Dashboard.pbix
├── README.md
│
├── Dashboard_Overview.png
├── Water_Quality_Analysis.png
├── Monitoring_Coverage.png
└── Data_Model.png
```

---

## 📚 Data Source

This project uses publicly available historical environmental monitoring information published by the **City of Darwin**.

**Source:** City of Darwin – Data Insights Platform

https://smart.darwin.nt.gov.au/pages/data/

The dataset contains historical stormwater quality monitoring records covering July 2010 to March 2026.

---

## 🙌 Let's Connect & Collaborate

Thank you for taking the time to explore this project!

This project demonstrates my interest in applying data analytics and business intelligence to real-world environmental monitoring challenges.

I welcome feedback, suggestions and opportunities to collaborate on data analytics and Power BI projects.

💬 **I'd love to hear from you:**

- Interested in Power BI and data analytics?
- Have suggestions for improving the dashboard?
- Want to collaborate on an environmental data project?

Feel free to connect with me.

**LinkedIn:** https://www.linkedin.com/in/kushal-bhatt08/

**Portfolio:** https://kushalbhatt08.github.io/kushal-portfolio/

---

*Turning real-world environmental data into meaningful analytical insights.* 🌏
