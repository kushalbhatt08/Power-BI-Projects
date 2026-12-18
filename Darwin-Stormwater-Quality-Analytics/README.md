# 🌏 Darwin Stormwater Quality Monitoring & Environmental Insights Dashboard

An end-to-end Power BI analytics project built using real-world historical environmental monitoring data published by the **City of Darwin**. This project explores stormwater quality monitoring across Darwin, Northern Territory, through interactive dashboards, dimensional data modelling, DAX calculations, measurement analysis and monitoring coverage insights.

The project demonstrates practical skills in data preparation, data transformation, data modelling, analytical reporting and professional business intelligence development.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Section 1 — Data Preparation & Transformation](#section-1--data-preparation--transformation)
- [Section 2 — Creating the Data Model](#section-2--creating-the-data-model)
- [Section 3 — Data Analysis & DAX](#section-3--data-analysis--dax)
- [Section 4 — Visualising Data with Power BI](#section-4--visualising-data-with-power-bi)
- [Dashboard Pages](#-dashboard-pages)
- [Key Insights](#-key-insights)
- [Tools & Technologies](#-tools--technologies)
- [Project Structure](#-project-structure)
- [Data Source](#-data-source)

---

## 📊 Project Overview

| Metric | Value |
|---|---:|
| Total Monitoring Records | 476 |
| Monitoring Locations | 12 |
| Water Quality Parameters | 61 |
| Monitoring Period | July 2010 – March 2026 |
| Recorded Measurement Availability | 40.60% |
| Missing Measurement Entries | Approximately 15,000 |
| Sites Flagged for Coverage Review | 2 |

This project analyses historical stormwater monitoring records to explore sampling patterns, water quality measurements, site-level differences and data completeness across Darwin.

**Note:** The availability and missing-entry figures are based on the current Power BI calculations and depend on retaining missing measurement rows in the analytical model. Coverage review uses an illustrative threshold of fewer than 10 historical records, not an official monitoring standard.

---

## 🎯 Project Objectives

- Analyse historical stormwater monitoring activity across Darwin.
- Explore water quality parameter measurements and historical trends.
- Compare monitoring activity across different locations.
- Assess recorded measurement availability and missing data.
- Identify monitoring locations that may warrant further coverage review.
- Develop an interactive reporting solution to support environmental data analysis and investigation.

---

## Section 1 — Data Preparation & Transformation

The first phase focused on preparing the raw environmental monitoring dataset using **Power Query Editor**.

### What was done:

- Connected Power BI to the publicly available water quality monitoring dataset.
- Reviewed dataset structure, columns and data types.
- Cleaned and transformed the source data.
- Identified missing values and measurement availability.
- Restructured water quality measurements for analytical reporting.
- Prepared measurement attributes for site-level and parameter-level analysis.
- Created analytical fields to support measurement classification.
- Organised the data into structured tables for reporting.

### Data preparation considerations

Environmental monitoring datasets can contain missing values, non-numeric results and qualified measurements.

The project preserves the distinction between recorded results, missing measurements and valid numeric results to support more meaningful data quality analysis.

---

## Section 2 — Creating the Data Model

A structured dimensional data model was developed in Power BI Model View to support interactive reporting and analytical calculations.

### Data Model Components

- **FactWaterQuality** — Central fact table containing monitoring and measurement records.
- **DimSite** — Monitoring site information, including site identifiers and geographical attributes.
- **DimParameter** — Water quality parameter descriptions and identifiers.
- **DimDate** — Date attributes supporting historical and annual analysis.
- **Stg_WaterQuality** — Staging table containing the source measurement data.
- **Measure** — Dedicated table for organising DAX measures.

### Data Model Diagram

![Data Model](Images/Data_Model.png)

> A dimensional model connecting water quality measurements with site, parameter and date dimensions.

---

## Section 3 — Data Analysis & DAX

DAX (Data Analysis Expressions) was used to develop analytical measures and calculated fields for monitoring performance, measurement availability and historical trends.

### Key Analytical Measures

The project includes measures for:

- Total Monitoring Records
- Total Monitoring Sites
- Valid Measurement Count
- Average Measurement
- Latest Sample Date
- Recorded Measurement Count
- Total Measurement Rows
- Recorded Measurement Availability %
- Missing Measurement Count
- Sites Requiring Coverage Review
- Total Monitoring Records by Year

### DAX Concepts Applied

- `CALCULATE` — Modify filter context for analytical calculations.
- `COUNTROWS` — Count monitoring and measurement records.
- `DISTINCTCOUNT` — Calculate unique monitoring locations and parameters.
- `DIVIDE` — Perform safe percentage calculations.
- `FILTER` — Apply conditions to analytical calculations.
- `VALUES` — Evaluate distinct sites and parameters.
- `SUMX` — Perform row-level calculations.
- Time-based analysis using date dimensions.
- Conditional logic for measurement classification.

---

## Section 4 — Visualising Data with Power BI

The final phase focused on developing a professional, interactive, three-page Power BI dashboard.

### What was done:

- Designed three interactive report pages.
- Developed KPI cards for monitoring performance and data availability.
- Created historical monitoring trend visualisations.
- Built site-level monitoring comparisons.
- Developed water quality parameter analysis.
- Created a monitoring location map.
- Used a matrix heatmap to analyse measurement completeness.
- Applied conditional formatting to highlight differences in data availability.
- Developed site monitoring activity rankings.
- Created a scatter chart to compare sampling volume and measurement availability.
- Added slicers for parameter, monitoring site and year.
- Configured interactive filtering between report visuals.
- Applied consistent Northern Territory-inspired branding and professional formatting.

---

## 📊 Dashboard Pages

### 1. 🌏 Environmental Monitoring Overview

Provides an executive-level overview of Darwin's historical stormwater monitoring activity.

**Key components:**
- Total monitoring records.
- Total monitoring sites.
- Water quality parameters.
- Historical monitoring period.
- Annual monitoring records trend.
- Monitoring records by site.
- Geographic distribution of monitoring locations.
- Monitoring site coverage.
- Parameter availability by site.

![Dashboard Overview](Images/Dashboard_Overview.png)

### 2. 💧 Water Quality & Site Analysis

Explores historical water quality measurements and differences across monitoring locations.

**Key components:**
- Valid measurement count.
- Average measurement.
- Latest sample date.
- Monitoring site coverage.
- Water quality comparison by site.
- Parameter trends over time.
- Water quality measurement summary.
- Interactive parameter, site and year filters.

![Water Quality Analysis](Images/Water_Quality_Analysis.png)

### 3. 🔍 Monitoring Coverage & Investigation

Focuses on sampling completeness, monitoring activity and data quality insights.

**Key components:**
- Recorded measurement availability.
- Missing measurement count.
- Sites requiring coverage review.
- Monitoring activity ranking by site.
- Parameter data completeness heatmap.
- Site monitoring review prioritisation.
- Monitoring activity and data availability comparison.
- Interactive parameter, site and year filters.

![Monitoring Coverage](Images/Monitoring_Coverage.png)

---

## 🔎 Key Insights

The analysis highlights several findings from the historical monitoring dataset:

1. **Historical Monitoring Activity:** The highest annual monitoring record count occurred in 2020, with 57 records.
2. **Monitoring Site Coverage:** Historical sampling activity varies across the 12 monitoring locations.
3. **Coverage Review:** Rapid Creek Outfall and Sandy Creek have fewer than 10 historical records and are flagged for further review using an illustrative threshold.
4. **Measurement Availability:** Recorded measurement availability varies across different water quality parameters and monitoring locations.
5. **Data Completeness:** The analysis identifies missing measurement entries and provides a structured view of data completeness.
6. **Historical Trends:** Interactive reporting allows users to explore monitoring patterns across years, sites and parameters.

These findings describe the available historical dataset and should not be interpreted as regulatory compliance assessments, water safety determinations or evidence of pollution sources.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Power BI Desktop | Dashboard development and reporting |
| Power Query | Data connection, transformation and cleaning |
| DAX | Measures, KPIs and analytical calculations |
| Data Modelling | Dimensional modelling and relationships |
| Microsoft Bing Maps | Geographic visualisation |
| CSV Dataset | Historical environmental monitoring data |
| GitHub | Project documentation and version control |

---

## 📁 Project Structure

```text
Darwin-Stormwater-Quality-Analytics/
│
├── README.md
│
├── Darwin_Stormwater_Dashboard.pbix
│
└── Images/
    ├── Dashboard_Overview.png
    ├── Data_Model.png
    ├── Monitoring_Coverage.png
    └── Water_Quality_Analysis.png
```

---

## 📚 Data Source

**Dataset:** Water Quality Monitoring Register

**Publisher:** City of Darwin

**Source:** City of Darwin Data Insights Platform

The project uses publicly available historical environmental monitoring records covering July 2010 to March 2026.

---

## 🙌 Let's Connect & Collaborate

This project reflects my interest in using data analytics and business intelligence to solve real-world problems and support evidence-based decision-making.

I welcome feedback, suggestions and opportunities to collaborate on data analytics, Power BI and environmental data projects.

- Interested in the dashboard? Explore the project files.
- Have suggestions for improvement? Feel free to share your feedback.
- Want to collaborate? Let's connect!

**Portfolio:** https://kushalbhatt08.github.io/kushal-portfolio/

**LinkedIn:** https://www.linkedin.com/in/kushal-bhatt08/

---

### 🏷️ Tags

`Power BI` `Data Analytics` `Business Intelligence` `Environmental Analytics` `Water Quality` `DAX` `Power Query` `Data Visualisation` `Darwin` `Northern Territory` `Australia`
