# Sales Analysis with SQL & Power BI

## Project Setup

This project uses **SQL Server (SQL Express)** and **Power BI
Desktop**.\
We will work with both **Data Warehouse (DW)** data and **Lightweight
(LT)** data.

-   Obtain and restore the AdventureWorks data following instructions
    from [Microsoft
    Docs](https://docs.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms).\
-   Compare DW and LT data to understand differences between structured
    and unstructured data.\
-   Update the Data Warehouse using this [SQL update
    script](https://github.com/techtalkcorner/SampleDemoFiles/blob/master/Database/AdventureWorks/Update_AdventureWorksDW_Data.sql).

------------------------------------------------------------------------

## Business Request & User Stories

The project begins with a **business request** that highlights key
requirements.\
You should review the request document and **user stories** to
understand:\
- The business problems we aim to solve with data analysis.\
- The expected outcomes that define success.

------------------------------------------------------------------------

## Data Cleaning with T-SQL

We will prepare the dataset using **T-SQL** by:\
- Differentiating **FACT** tables and **DIMENSION** tables.\
- Identifying relevant tables based on the business request.\
- Selecting and transforming required columns using:\
- Column renaming\
- Column concatenation\
- SQL comments and formatting\
- WHERE clause\
- ORDER BY clause\
- LEFT JOIN\
- CASE() function\
- ISNULL() function

------------------------------------------------------------------------

## Dashboard Development in Power BI

Once data preparation is complete, we build a **Power BI dashboard**
with the following steps:

1.  Load cleaned SQL data.\
2.  Organize and prepare tables.\
3.  Connect tables for data modeling.\
4.  Import **Fact_Budget** table.\
5.  Create **calculation measures**.\
6.  Design dashboard with:
    -   Pie Charts\
    -   Line Charts\
    -   Bar Charts\
    -   Map Visuals\
    -   Top 10 Ranking Charts\
    -   Gradient Bar Charts\
    -   Customer Detail Pages\
    -   Pivot Tables\
7.  Use **custom visuals** for enhanced insights.

------------------------------------------------------------------------

## Deliverables

-   SQL scripts for data cleaning.\
-   A Power BI dashboard highlighting key sales trends and insights.
