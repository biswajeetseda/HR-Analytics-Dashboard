# 📊 HR Analytics Dashboard — Power BI

> Transforming raw HR data into actionable workforce intelligence through multi-page interactive reporting.

---

## 🗂️ Project Overview

This is a complete **HR Analytics Dashboard** built in **Power BI**, designed to support HR decision-making around employee attrition, compensation benchmarking, workforce demographics, and retention strategy.

The dashboard is structured as a **4-page analytical reporting system** with dynamic KPIs, DAX-powered measures, and executive-level storytelling — built on the IBM HR Analytics Employee Attrition & Performance Dataset.

---

## 🎯 Key Objectives

- Identify attrition hotspots by department, job level, age, and tenure
- Quantify the impact of overtime on employee turnover
- Benchmark salary distribution across job roles and levels
- Profile workforce demographics to surface retention risk patterns
- Deliver an executive-ready, interactive HR reporting system

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development & visualization |
| DAX | KPI measures and calculated columns |
| CSV Dataset | Raw HR data source |
| Power Query | Data cleaning & transformation |

---

## 📁 Dataset

**Source:** IBM HR Analytics Employee Attrition & Performance Dataset (publicly available)  
**Usage:** Educational, analytical, and portfolio development purposes only  
**Records:** 1,470 employee records across 3 departments  

---

## 📐 Dashboard Pages

---

### 1. 🏢 Executive Summary — HR Analytics Command Center

> High-level snapshot for management and leadership teams.

**KPIs tracked:**

| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Attrition Rate | 16.12% |
| Employees Left | 237 |
| Avg Monthly Salary | ₹6,502.93 |

**Visualizations included:**
- Attrition by Department (bar chart)
- Overtime vs Attrition (donut chart)
- Current Attrition Risk gauge (0–30% scale)
- Interactive slicers: Department / Attrition / Gender

**Key Insights:**
- **Research & Development** had the highest absolute attrition with **133 employees** leaving, followed by Sales (92) and Human Resources (12)
- **46.41%** of employees who left were working overtime — a near-even split that signals overtime as a significant attrition driver
- The current attrition risk gauge reads **16.12%**, sitting in the moderate-risk zone on a 0–30% scale

---

### 2. 📉 Attrition Analysis

> Deep-dive into turnover behavior across job levels, age groups, and tenure.

**Visualizations included:**
- Attrition by Job Level (horizontal bar)
- Attrition by Age (histogram)
- Attrition Trend by Tenure (histogram)

**Key Insights:**
- **Job Level 1 employees account for 143 exits** — by far the largest group, nearly 3x that of Level 2 (52) and 4.5x Level 3 (32). Levels 4 and 5 had negligible attrition (5 each), confirming that **entry-level roles are the primary retention crisis**
- **Peak attrition age is 28–32**, with the single highest exit count at age 28 (18 employees). Attrition drops sharply after 35, suggesting early-career employees are the most flight-prone
- **Attrition is heavily front-loaded by tenure** — the largest spikes occur at 0–2 years at the company, with a sharp drop after Year 5. Early onboarding and engagement are critical intervention windows

---

### 3. 💰 Salary Intelligence

> Compensation benchmarking across roles, departments, and job levels.

**Visualizations included:**
- Salary by Job Role (horizontal bar)
- Avg Monthly Salary by Department (bar chart)
- Salary by Job Level (column chart)

**Key Insights:**
- **Managers earn the highest avg monthly salary** (~17K), followed closely by Research Directors (~16K). Sales Representatives earn the least (~2.8K) — revealing a steep role-based salary gap
- **Salary scales linearly with job level**: Level 1 averages ₹2.8K, Level 2 ₹5.5K, Level 3 ₹9.8K, Level 4 ₹15.5K, and Level 5 ₹19.2K — a near 7x difference between entry and top level
- **Sales and HR departments** show comparable and slightly higher average salaries than R&D, despite R&D having the most attrition — suggesting compensation alone doesn't explain R&D turnover

---

### 4. 👥 Employee Demographics

> Workforce composition analysis across gender, age, education, and marital status.

**Visualizations included:**
- Gender Distribution (donut chart)
- Age Distribution (histogram)
- Employees by Education Field (donut chart)
- Attrition by Marital Status (bar chart)

**Key Insights:**
- **Gender split is exactly 50/50** — 1K male and 1K female employees (out of 1,470 total), indicating a well-balanced workforce with no gender skew
- **Workforce is most concentrated between ages 28–38**, peaking around 33–34 — a mid-career core that is relatively stable
- **Single employees have the highest attrition (~120 exits)**, nearly 1.5x that of married employees (~85) and 4x divorced employees (~33). Marital status is a meaningful demographic signal for retention risk
- **Education fields are evenly distributed** across Life Sciences, Medical, Marketing, Technical Degree, Human Resources, and Other (each ~16.67%)

---

## 🔄 Project Workflow

```
Raw CSV Data
    ↓
Data Cleaning & Transformation (Power Query)
    ↓
KPI Measure Creation (DAX)
    ↓
Dashboard Layout Planning (4-page structure)
    ↓
Visualization Development
    ↓
HR Insight Generation
    ↓
Formatting & Optimization
    ↓
Business-Oriented Reporting
```

---

## 📸 Dashboard Screenshots

### Executive Summary
![Executive Summary](screenshots/executive_summary.png)

### Attrition Analysis
![Attrition Analysis](screenshots/attrition_analysis.png)

### Salary Intelligence
![Salary Intelligence](screenshots/salary_intelligence.png)

### Employee Demographics
![Employee Demographics](screenshots/employee_demographics.png)

---

## 💡 Business Recommendations (from Analysis)

1. **Prioritize Level 1 retention programs** — 143 exits from entry-level roles signals a broken early-career experience
2. **Address overtime culture** — 46% of attrition cases involve overtime workers; workload management needs structural attention
3. **Intervene in Year 0–2** — tenure data confirms the first two years are the highest-risk attrition window
4. **Target single employees aged 25–32** — the demographic overlap of youth + single status + entry-level creates the highest-risk attrition profile
5. **R&D-specific investigation needed** — highest attrition despite competitive salaries suggests non-compensation drivers (culture, growth, management)

---

## 📂 Repository Structure

```
HR-Analytics-Dashboard/
│
├── HR_KPI_Dashboard.pbix        # Power BI dashboard file
├── README.md                    # Project documentation
│
└── screenshots/
    ├── executive_summary.png
    ├── attrition_analysis.png
    ├── salary_intelligence.png
    └── employee_demographics.png
```

---

## 👤 Author

**Biswajeet Seda**  
Aspiring HR Analytics & Data Analytics Professional  
MBA (Human Resources & Marketing) | Utkal University, Bhubaneswar

---

## ⚠️ Disclaimer

The dataset used is the publicly available **IBM HR Analytics Employee Attrition & Performance Dataset**, used strictly for educational and portfolio purposes. No proprietary or personal data is included.
