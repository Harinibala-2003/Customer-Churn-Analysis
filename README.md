# Customer Churn Analysis Using Microsoft Excel

**An End-to-End Customer Churn Analysis Project | Data Cleaning | Exploratory Analysis | PivotTables | Interactive Dashboard | Business Insights**

## 1. Project Overview

Customer churn is an important business metric that helps organizations understand how many customers discontinue their services.

This project focuses on analyzing customer churn data using Microsoft Excel. The objective is to clean and organize customer data, explore churn patterns across different customer segments, build an interactive dashboard, and present meaningful analytical findings.

The project follows a structured Excel-based workflow, starting with raw data preparation and ending with business insights and recommendations.

## 2. Project Objectives

The main objectives of this project are:

- Clean and prepare raw customer data for analysis.
- Identify and remove duplicate records.
- Handle missing values and improve data consistency.
- Create calculated columns for customer segmentation.
- Analyze customer churn across different demographic and service categories.
- Calculate important customer churn KPIs.
- Build PivotTables and PivotCharts for analysis.
- Develop an interactive dashboard using Excel slicers.
- Generate key insights and business recommendations.

## 3. Tools and Technologies

| Tool / Feature | Purpose |
|---|---|
| Microsoft Excel | Data analysis and visualization |
| Excel Formulas | Data transformation and calculated columns |
| Excel Tables | Structured data management |
| PivotTables | Aggregation and analysis |
| PivotCharts | Visual representation of findings |
| Slicers | Interactive dashboard filtering |
| Conditional Formatting | Visual data presentation |

## 4. Dataset Information

The project dataset contains customer information, service details, subscription information, payment methods, and churn status.

### Dataset Summary

| Description | Details |
|---|---:|
| Raw Records | 50,050 |
| Cleaned Records | 50,000 |
| Original Columns | 23 |
| Final Columns | 27 |
| Duplicate Records Removed | 50 |
| Missing Values After Cleaning | 0 |

### Important Dataset Fields

The dataset includes:

- Customer_ID
- Gender
- Age
- Senior_Citizen
- Marital_Status
- Dependents
- Tenure_Months
- Contract_Type
- Internet_Service
- Phone_Service
- Multiple_Lines
- Payment_Method
- Paperless_Billing
- Online_Security
- Tech_Support
- Streaming_TV
- Streaming_Movies
- Monthly_Charges
- Total_Charges
- Join_Date
- Last_Interaction_Date
- Churn
- Churn_Reason

Four additional calculated columns were created during the analysis.

## 5. Data Cleaning and Preparation

Data cleaning was performed in Microsoft Excel to improve the quality and consistency of the dataset.

### Step 1: Raw Data Inspection
- Imported and inspected the original customer dataset.
- Reviewed column names and data structure.
- Identified missing values and duplicate records.

### Step 2: Duplicate Record Handling
- Identified duplicate records.
- Removed 50 duplicate rows.
- Retained 50,000 cleaned customer records.

### Step 3: Missing Value Handling
- Checked columns containing missing values.
- Applied missing-value handling during data preparation.
- Verified that the cleaned dataset contained no remaining missing values.

### Step 4: Text Standardization
- Standardized inconsistent text entries.
- Applied text-cleaning operations where required.
- Checked categorical values for consistency.

### Step 5: Data Formatting
- Applied appropriate date formats.
- Applied appropriate number formats.
- Reviewed the consistency of the cleaned data.

### Step 6: Final Data Quality Validation
- Verified the final record count.
- Checked duplicate records.
- Checked missing values.
- Confirmed the cleaned dataset contained 50,000 records.

A separate **Cleaning_Log** worksheet was maintained to document the data preparation activities.

## 6. Feature Engineering and Calculated Columns

Four additional columns were created to support customer segmentation and churn analysis.

| Calculated Column | Purpose |
|---|---|
| Age_Group | Classifies customers by age |
| Tenure_Group | Groups customers based on relationship duration |
| Annual_Charges | Calculates annualized monthly charges |
| Churn_Flag | Converts churn status into a numeric indicator |

### Excel Formulas Used

**1. Age_Group**

`=IF(C2<30,"Young",IF(C2<50,"Adult","Senior"))`

Classification:
- Young: Below 30
- Adult: 30–49
- Senior: 50 and above

**2. Tenure_Group**

`=IF(G2<=12,"New Customer",IF(G2<=36,"Regular Customer","Loyal Customer"))`

Classification:
- New Customer: 0–12 months
- Regular Customer: 13–36 months
- Loyal Customer: Above 36 months

**3. Annual_Charges**

`=R2*12`

Calculates annualized charges using monthly charges multiplied by 12.

**4. Churn_Flag**

`=IF(V2="Yes",1,0)`

Classification:
- 1 = Churned
- 0 = Active

## 7. Exploratory Data Analysis Using PivotTables

Eight PivotTable analyses were created to explore customer churn across different categories.

| No. | Analysis | Purpose |
|---:|---|---|
| 1 | Churn Analysis by Gender | Compare churn across gender groups |
| 2 | Churn Analysis by Contract Type | Examine churn across subscription contracts |
| 3 | Churn Analysis by Age Group | Explore churn across customer age segments |
| 4 | Churn Analysis by Tenure Group | Understand churn across customer tenure |
| 5 | Churn Analysis by Internet Service | Compare churn by internet service type |
| 6 | Churn Analysis by Payment Method | Examine churn across payment categories |
| 7 | Churn Analysis by Senior Citizen | Compare churn by senior citizen status |
| 8 | Overall Churn Summary | Summarize overall customer churn |

These analyses use customer counts and churn percentages to compare the different customer segments.

## 8. Interactive Excel Dashboard

An interactive dashboard was developed to present the major churn metrics and analytical findings in a visual format.

### Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Customers | 50,000 |
| Churned Customers | 10,038 |
| Active Customers | 39,962 |
| Overall Churn Rate | 20.08% |

### Dashboard Visualizations

The dashboard contains seven PivotCharts:

1. Churn Rate by Gender
2. Churn Rate by Contract Type
3. Churn Rate by Age Group
4. Churn Rate by Tenure Group
5. Churn Rate by Internet Service
6. Churn Rate by Payment Method
7. Churn Rate by Senior Citizen

### Interactive Slicers

Three slicers were added:

- Gender
- Contract Type
- Internet Service

The slicers are connected to the PivotTables used in the dashboard, allowing users to filter and explore the visualizations interactively.

## 9. Key Insights

The following findings are based on the completed analysis.

### Overall Customer Churn
- Total customers analyzed: 50,000.
- Customers who churned: 10,038.
- Active customers: 39,962.
- Overall churn rate: 20.08%.

### Gender Analysis
- Female customers: 20,000.
- Female customers churned: 4,997.
- Female churn rate: 19.99%.
- Male customers: 25,003.
- Male customers churned: 5,041.
- Male churn rate: 20.16%.

The churn rates across the two gender groups are relatively close.

### Customer Segmentation
The analysis explores differences in churn across:
- Age groups
- Contract types
- Tenure groups
- Internet service categories
- Payment methods
- Senior citizen status

These comparisons help identify customer segments that may require further retention analysis.

### Churn Reasons
The dataset includes the following churn reasons:
- Network Reliability
- Moved
- Poor Support
- Competitor
- Price Too High
- Other

These categories provide additional context for understanding recorded customer churn reasons.

## 10. Deep Analysis and Business Recommendations

The Deep_Analysis worksheet provides additional interpretation of the churn findings and their potential business implications.

The analysis can support business teams in considering:

- Customer retention strategies.
- Service quality improvements.
- Contract-specific retention initiatives.
- Better customer support experiences.
- Payment experience improvements.
- Targeted customer engagement.

These are potential business actions derived from the analytical categories, not measured outcomes of implemented retention campaigns.

## 11. Excel Workbook Structure

The workbook contains eight worksheets.

| Worksheet | Description |
|---|---|
| Raw_Data | Original customer dataset |
| Cleaned_Data | Prepared and validated customer data |
| Cleaning_Log | Documentation of data cleaning activities |
| Pivot_Table | Eight PivotTable analyses |
| Dashboard | Interactive churn dashboard |
| Key_Insights | Summary of important analytical findings |
| Deep_Analysis | Detailed analysis and business implications |
| Supporting_Data | Reference information, definitions, and dataset statistics |

## 12. Skills Demonstrated

Through this project, I demonstrated practical skills in:

- Data Cleaning and Preparation
- Data Quality Validation
- Excel Formulas and Logical Functions
- Feature Engineering
- Customer Segmentation
- Exploratory Data Analysis
- PivotTable Creation
- PivotChart Development
- Interactive Dashboard Design
- Slicer Integration
- KPI Analysis
- Business Insight Generation
- Analytical Documentation

## 13. Project Limitations

- The analysis is based on the available dataset and its recorded customer attributes.
- The project identifies churn patterns and associations; it does not establish causal relationships.
- No predictive machine learning model or churn forecasting system was developed in this Excel project.
- Business recommendations are analytical suggestions and have not been validated through implemented retention campaigns.

## 14. Project Outcome

This project demonstrates an end-to-end customer churn analysis workflow using Microsoft Excel.

It brings together data preparation, feature engineering, customer segmentation, PivotTable analysis, interactive dashboard development, and business insight documentation in a single structured workbook.

The final deliverable is an Excel-based analytical solution designed to help users explore customer churn patterns and understand the factors associated with customer attrition.

## 15. Author

**Harinibala P**

B.Tech – Artificial Intelligence and Data Science

**Project:** Customer Churn Analysis Using Microsoft Excel

---

*Thank you for exploring this project. Feedback and suggestions are welcome.*
