# Employee Attrition and Performance Analysis

### TCS iON Industry Project | Microsoft Power BI

An interactive, six-page HR analytics dashboard developed using Microsoft Power BI to analyse employee attrition, workforce demographics, employee performance, job satisfaction, and retention-related patterns.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Dataset Information](#dataset-information)
4. [Tools and Technologies](#tools-and-technologies)
5. [Dashboard Overview](#dashboard-overview)
6. [Interactive Features](#interactive-dashboard-features)
7. [Key Analytical Findings](#key-analytical-findings)
8. [DAX Measures](#dax-measures)
9. [Testing and Validation](#testing-and-validation)
10. [Project Structure](#project-structure)
11. [Project Demonstration Video](#project-demonstration-video)
12. [How to Access the Project](#how-to-access-the-project)
13. [Project Deliverables](#project-deliverables)
14. [Conclusion](#conclusion)
15. [Author](#author)

---

## Project Overview

Employee attrition is an important challenge for organizations because employee turnover can affect workforce stability, productivity, recruitment costs, and long-term planning.

This project focuses on analysing employee attrition and performance indicators using the IBM HR Analytics Employee Attrition & Performance dataset.

The project transforms raw employee data into an interactive Power BI dashboard that helps explore workforce demographics, identify attrition patterns, examine job-related factors, and understand employee performance indicators.

| Project Detail | Information |
|---|---|
| Project Title | Employee Attrition and Performance Analysis |
| Dashboard Name | Workforce Lens |
| Project Provider | TCS iON |
| Project Type | Industry Project |
| Technology | Microsoft Power BI |
| Dataset | IBM HR Analytics Employee Attrition & Performance |
| Data Analysis | Power Query and DAX |
| Visualization | Interactive Power BI Dashboard |

---

## Project Objectives

- Analyse overall employee attrition and workforce distribution.
- Examine employee demographics such as age, gender, department, and marital status.
- Identify attrition patterns across departments, job roles, education fields, and tenure bands.
- Analyse job satisfaction, job involvement, performance ratings, and promotion history.
- Explore the relationship between monthly income, job level, and attrition.
- Develop an interactive dashboard with synchronized filters and page navigation.
- Present meaningful insights through KPIs, charts, and action-oriented recommendations.

---

## Dataset Information

The project uses the **IBM HR Analytics Employee Attrition & Performance** dataset.

| Dataset Detail | Information |
|---|---:|
| Total Records | 1,470 |
| Total Columns | 35 |
| Model Columns | 38 |
| Attrition - Yes | 237 |
| Attrition - No | 1,233 |
| Average Age | 36.92 |
| Average Monthly Income | 6,502.93 Dataset Units |
| Data Format | CSV |
| Data Source | Kaggle |

### Data Preparation

The dataset was reviewed and prepared before dashboard development.

Key activities included:

- Data inspection and validation.
- Checking missing values and duplicate records.
- Reviewing categorical and numerical columns.
- Validating Attrition column values.
- Creating age, tenure, income, and education bands for analysis.
- Creating calculated columns and measures using DAX.
- Reconciling department, role, and attrition counts against the workbook totals.

**Dataset Disclaimer:** This project uses the publicly available IBM HR Analytics sample dataset. It does not contain actual TCS employee records or confidential organizational data. Monthly income values are presented in the original dataset units; no currency denomination is assumed.

**Dataset Source:** [IBM HR Analytics Employee Attrition & Performance Dataset - Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

---

## Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated columns, measures, and KPIs |
| Microsoft Excel | Data inspection and validation |
| CSV | Dataset storage |
| GitHub | Project version control and documentation |
| Power BI Desktop | Opening and interacting with the PBIX workbook |

---

## Dashboard Overview

The project contains six interactive dashboard pages. Five pages form the reading sequence and share the same header, synchronized slicer strip, KPI row, and content grid. The sixth page is the record-level Employee Explorer appendix.

### 1. Executive Overview

Provides a high-level summary of the employee workforce and attrition situation.

**Key Performance Indicators:**
- Total Employees
- Attrition Rate
- Average Monthly Income
- Average Tenure

**Visualizations:**
- Headcount by Department
- Attrition Rate by Tenure Group
- Attrition Split (Leavers vs Stayers)
- Attrition Rate by Marital Status

**Dashboard Preview:**

![Executive Overview Dashboard](Screenshots/HR_Overview.png)

---

### 2. Demographics and Attrition

Focuses on employee demographics and attrition patterns across different workforce categories.

**Key Performance Indicators:**
- Attrition Rate
- Average Age
- Male Employees
- Female Employees

**Visualizations:**
- Attrition Rate by Age Group
- Attrition Rate by Gender
- Attrition Rate by Marital Status
- Attrition Rate by Education Level
- Attrition Rate by Education Field
- Attrition Rate by Department

**Dashboard Preview:**

![Demographics and Attrition Dashboard](Screenshots/Demographics_Attrition.png)

---

### 3. Performance Analysis

Examines employee performance and pay indicators associated with attrition.

**Key Performance Indicators:**
- Average Monthly Income
- Average Performance Rating
- Average Job Satisfaction
- Average Tenure

**Visualizations:**
- Average Monthly Income by Job Level
- Average Performance Rating by Department
- Attrition Rate by Job Satisfaction

**Dashboard Preview:**

![Performance and Retention Dashboard](Screenshots/Performance_Retention.png)

---

### 4. Attrition Drivers

Separates attrition rate from leaver volume so risk is not confused with headcount.

**Key Performance Indicators:**
- Attrition Count
- Active Employees
- Overtime Percentage
- Average Job Satisfaction

**Visualizations:**
- Attrition Rate by Job Role
- Attrition Rate by Overtime
- Attrition Rate by Age Group
- Headcount vs Attrition Rate Risk Map

---

### 5. Insights and Recommendations

Compresses the analysis into evidence panels and ordered actions for managers.

**Key Performance Indicators:**
- Attrition Rate
- Average Years Since Last Promotion
- Overtime Percentage
- Average Tenure

**Visualizations:**
- Attrition Rate by Job Satisfaction
- Attrition Rate by Job Level
- Attrition Rate by Income Band
- Attrition Rate by Job Involvement
- Findings Panel
- Recommendations Panel

---

### 6. Employee Details and Workforce Insights

Provides an employee-level appendix with its own local filters and a record table.

**Employee Details Include:**
- Employee Number
- Department
- Job Role
- Gender
- Age
- Monthly Income
- Years at Company
- Performance Rating
- Job Satisfaction
- Overtime
- Attrition Status

Users can sort and scroll the table, or filter it by Attrition status and Marital status.

**Dashboard Preview:**

![Employee Details and Workforce Insights Dashboard](Screenshots/Employee_Details.png)

---

## Interactive Dashboard Features

- **Synchronized Slicers:** Department, Job Role, Gender, and Overtime filters are synchronized across all six dashboard pages.
- **Cross-Filtering:** Selecting chart elements updates related visualizations.
- **Page Navigation:** Move between dashboard pages using the header navigation buttons.
- **Reset Filters:** Clear all four synchronized slicers in one click.
- **KPI Cards:** Display important workforce metrics.
- **Risk Map:** Compare headcount, attrition rate, and leaver volume in one view.
- **Record-Level Explorer:** Sort, scroll, and filter the eleven-column employee table.
- **Interactive Visualizations:** Explore employee data through charts, filters, and visual interactions.

---

## Key Analytical Findings

The analysis of the sample dataset highlights the following observations:

- The dataset contains 1,470 employee records.
- A total of 237 employees have an Attrition status of Yes.
- The overall attrition rate is approximately 16.12%.
- The Research & Development department contains 961 employees; Sales contains 446; Human Resources contains 63.
- Sales has the highest departmental attrition rate at 20.63%.
- Sales Representatives have the highest job-role rate at 39.76%.
- Employees working overtime leave at 30.53%, compared with 10.44% for those who do not.
- The 18-25 age band has the highest attrition rate at 35.77%.
- Single employees leave at 25.53%, compared with 12.48% for married employees and 10.09% for divorced employees.
- The lowest income band has an attrition rate of 29.27%, compared with 10.35% in the highest band.
- Average monthly income is approximately 6,502.93 dataset units.

These observations describe the sample dataset and should not be interpreted as findings about TCS or any other actual organization.

---

## DAX Measures

DAX measures were created to calculate important workforce metrics and analytical indicators.

Examples include:

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate
- Average Monthly Income
- Average Age
- Average Tenure
- Average Job Satisfaction
- Average Performance Rating
- Average Job Involvement
- Average Years Since Last Promotion
- Overtime Employees
- Overtime Percentage
- Male Employees
- Female Employees

These measures are used in KPI cards and visualizations throughout the dashboard.

---

## Testing and Validation

The completed Power BI dashboard was tested to verify its functionality and analytical outputs.

### Testing Summary

| Testing Detail | Result |
|---|---:|
| Total Test Cases | 503 |
| Passed Test Cases | 503 |
| Failed Test Cases | 0 |
| Defects Reported | 5 (all fixed, 0 open) |
| Overall Status | Passed |

Testing covered:

- Dashboard page navigation.
- KPI calculations and displayed values.
- Department-wise and role-wise employee counts.
- Slicer functionality and synchronized slicers.
- Chart interactions and cross-filtering.
- Reset filters.
- Employee-level table fields and sorting.
- Package integrity and PBIR schema validation.
- Dashboard reopening and validation in Power BI Desktop.

The unit test results, structural automation log, and defect log are included in the project deliverables.

---

## Project Structure

```text
Employee-Attrition-Performance-Analysis/
│
├── README.md
│
├── Dashboard/
│   └── TCS_Employee_Attrition_Performance_Analysis.pbix
│
├── Dataset/
│   └── IBM_HR_Analytics_Employee_Attrition_Performance.csv
│
├── Documentation/
│   ├── TCS_Employee_Attrition_Performance_Analysis_Project_Report.pdf
│   └── TCS_Employee_Attrition_Performance_Analysis_Project_Report.docx
│
├── Testing/
│   └── TCS_Employee_Attrition_Unit_Test_Results_and_Defect_Log.xlsx
│
├── Screenshots/
│   ├── HR_Overview.png
│   ├── Demographics_Attrition.png
│   ├── Performance_Retention.png
│   └── Employee_Details.png
│
└── Video/
    └── README.md
```

---

## Project Demonstration Video

The complete project demonstration is available in the Video folder.

The video demonstrates:

- Introduction to the project.
- Executive Overview dashboard.
- Demographics and Attrition analysis.
- Performance and Job Satisfaction analysis.
- Attrition Drivers and the risk map.
- Interactive slicers and dashboard navigation.
- Employee-level details and insights.

The recording link is maintained in [`Video/README.md`](Video/README.md).

---

## How to Access the Project

1. Clone or download this GitHub repository.
2. Open the `Dashboard` folder.
3. Download `TCS_Employee_Attrition_Performance_Analysis.pbix`.
4. Open the PBIX file using Microsoft Power BI Desktop.
5. Interact with the dashboard using slicers, charts, navigation, and reset controls.

**Note:** Microsoft Power BI Desktop is required to open and interact with the PBIX file.

---

## Project Deliverables

The project includes the following deliverables:

1. Power BI Dashboard (.pbix)
2. Project Report (PDF and DOCX)
3. Unit Test Results and Defect Log (Excel)
4. Dataset (CSV)
5. Dashboard Screenshots
6. Project Demonstration Video

---

## Conclusion

This project demonstrates the application of data analytics and business intelligence techniques to employee attrition and performance analysis.

By combining data preparation, DAX calculations, interactive visualizations, synchronized slicers, and page navigation, the dashboard provides a structured way to explore workforce patterns and employee-related indicators.

The project also provides practical experience in data cleaning, analytical thinking, dashboard development, testing, and presenting data-driven findings.

---

## Author

**Abhii**

Department of Information Technology

**Project Provider:** TCS iON

---

*This project was developed for academic and learning purposes using a publicly available sample HR analytics dataset.*
