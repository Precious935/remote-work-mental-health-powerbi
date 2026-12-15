# Impact of Remote Work on Mental Health & Productivity (Power BI Analysis)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

## Project Overview
This project analyzes workforce survey data covering **5,000 global employees** across **Remote, Hybrid, and Onsite** work models to evaluate how modern work arrangements impact stress levels, mental health conditions, and workplace productivity. Completed as **Week 1** of my Data Analytics Internship at **Amdor Analytics**.

---

## Dashboard Preview

### Page 1: Workforce Well-Being & Productivity Overview
![Dashboard Page 1]([images/dashboard_page1.png](https://github.com/Precious935/remote-work-mental-health-powerbi/blob/main/Page%201.png))

### Page 2: Role-Based Burnout & Support Insights
![Dashboard Page 2](images/dashboard_page2.png)

---

## Problem Statement
Organizations adopting flexible work models often lack visibility into hidden employee burnout, declining productivity, and underutilized mental health resources. Additionally, the raw dataset contained text-encoded missing entries (`"None"` stored as text rather than `null` values) that risked distorting categorical health reporting if left uncleaned.

---

## Data Preparation & Modeling (Power Query & DAX)
* **Data Cleaning (Power Query):** Replaced text `"None"` values with true `null` entries, standardized categorical labels across work locations, industries, and job roles, and validated data types across all 5,000 records.
* **Core DAX Measures:**
  * `Total Employees = COUNTROWS('Remote_Work_Data')`
  * `Mental Health Prevalence % = DIVIDE(CALCULATE([Total Employees], 'Remote_Work_Data'[Mental_Health_Condition] <> BLANK()), [Total Employees], 0)`
  * `Productivity Drop % = DIVIDE(CALCULATE([Total Employees], 'Remote_Work_Data'[Productivity_Change] = "Decrease"), [Total Employees], 0)`
  * `High Stress % = DIVIDE(CALCULATE([Total Employees], 'Remote_Work_Data'[Stress_Level] = "High"), [Total Employees], 0)`

---

## Key Insights Achieved
* **High Mental Health Prevalence:** **76.1%** of surveyed employees reported experiencing a mental health condition (including anxiety, depression, or burnout), underscoring the need for proactive workplace wellness programs.
* **Hybrid Productivity Bottlenecks:** **Hybrid** employees experienced the steepest productivity decline (**35.8%** reporting decreased output), pointing to context-switching friction between home and office environments.
* **Role-Specific Burnout:** **Data Scientists** recorded the highest burnout incidence (**32.3%**) across all surveyed job roles.

---

## Strategic Recommendations
1. **Optimize Hybrid Workflows:** Establish structured collaboration norms and meeting-free focus days to reduce context-switching fatigue among hybrid teams.
2. **Targeted Burnout Prevention:** Implement workload audits and sprint pacing for high-burnout technical roles such as Data Scientists and Software Engineers.
3. **Expand EAP & Mental Health Access:** Actively promote Employee Assistance Programs (EAPs) and normalize mental health check-ins across all work locations.

---

## Repository Contents
* `dataset/` — Raw workforce survey dataset (`5,000` records).
* `powerbi/` — Interactive `.pbix` Power BI report file.
* `images/` — High-resolution dashboard screenshots.
