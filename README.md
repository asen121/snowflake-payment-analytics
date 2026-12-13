# Snowflake Payment Analytics

## Overview
A beginner-friendly data engineering project built using Snowflake to analyse payment transactions. The project demonstrates data loading, SQL transformations, data validation and analytical reporting.

## Tech Stack
- **Data Warehouse:** Snowflake
- **Query Language:** SQL
- **Data Source:** CSV
- **Version Control:** Git & GitHub

## Project Structure
```text
snowflake-payment-analytics/
├── 01_setup/
├── 02_staging/
├── 03_transformations/
├── 04_analytics/
└── README.md
```

## Data Pipeline
1. Create Snowflake database, schemas and tables.
2. Configure CSV file formats and internal stages.
3. Load payment data using `COPY INTO`.
4. Transform and validate payment records using SQL.
5. Analyse transactions and generate business insights.

## Key Analytics
- Successful payment volume and revenue.
- Failed transaction analysis by country.
- Daily transaction trends.
- Customer ranking by payment volume.

## Learning Objectives
- Understand Snowflake architecture and virtual warehouses.
- Practise data loading using stages and COPY INTO.
- Implement SQL-based ELT transformations.
- Work with CTEs, aggregations and window functions.
- Build analytical datasets for business reporting.

## Future Enhancements
- Automate ingestion using Snowpipe.
- Implement Streams and Tasks.
- Build fact and dimension tables.
- Integrate Power BI for visual analytics.

---
**Author:** Abhiroop Sen

*Personal Data Engineering Project*
