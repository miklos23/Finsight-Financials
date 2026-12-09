# Finsight-Financial Performance Dashboard
Power BI | Business Intelligence | Financial Analytics
## Project Overview
This project analyses the financial performance of FinSight Distribution & Consumer Products Ltd., a fictional Nigerian FMCG distribution business operating across multiple commercial locations.
The project uses a supplied financial transaction workbook covering 1 January 2024 to 31 December 2025. The objective is to build a Power BI financial reporting solution that explains why revenue growth has not translated into comparable profit growth.
The analysis focuses on the monthly Profit and Loss (P&L) statement, year-over-year and month-over-month performance, expense drivers, and branch- and department-level cost analysis.
## Central business question: Revenue has increased significantly from 2024 to 2025. Why hasn't profit increased at the same rate?

## Project Objectives
•	Build an interactive monthly Profit and Loss statement.
•	Compare financial performance across 2024 and 2025.
•	Identify the expense categories contributing to margin pressure.
•	Evaluate branch-level and department-level financial performance.
•	Provide evidence-based recommendations for executive management.
## Tools and Technologies
•	Power Query: Data profiling, cleaning, and transformation
•	Power BI: Data modelling, reporting, and dashboard development
•	DAX: Financial measures and time intelligence
•	GitHub: Project versioning and portfolio documentation
### Dataset Structure

| Table | Description |
|---|---|
| FactFinancialTransactions | Contains financial transaction records and monetary values. |
| ChartOfAccounts_PL | Defines account classifications and Profit & Loss reporting structure. |
| DimAccount | Provides general ledger account details. |
| DimDepartment | Contains departmental information. |
| DimBranch | Provides branch and geographical details. |
| DimCostCentre | Contains cost centre classifications and responsibilities. |
| DataDictionary | Documents dataset fields and their business meanings. |
## Data Preparation & Cleaning
Data preparation involves reviewing and transforming the raw financial dataset to ensure consistency, accuracy, and readiness for analysis.
Key preparation activities include:

- Inspecting the dataset for missing values, duplicate records, and inconsistencies.
- Reviewing blank entries in key categorical fields, particularly DepartmentID and CostCentreID.
- Ensuring appropriate data types for dates, financial values, and categorical variables.
- Validating transaction records and checking relationships between the fact and dimension tables.
- Preparing the dataset for financial calculations, reporting, and visualization.
**Tools Used:** Power Query.
  ## Data Modelling
  The project adopts a **Star Schema architecture** in Power BI to establish a structured and efficient data model for financial analysis.
The model consists of a central fact table, FactFinancialTransactions, connected to four dimension tables:

- **FactFinancialTransactions:** Stores financial transaction records and monetary values.
- **ChartsofAccount-PL:** Provides account classifications and Profit & Loss reporting details.
- **Department:** Contains departmental information for cost attribution.
- **Branch:** Provides geographical and branch-level information.
- **CostCentre:** Classifies operational and administrative cost centres.
- **Date:** Calendar for time intelligence

  
