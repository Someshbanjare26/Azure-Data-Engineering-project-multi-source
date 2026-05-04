# Azure Data Engineering Pipeline – Retail Analytics

An end-to-end Azure Data Engineering project built on Microsoft Azure using the **Medallion Architecture**.  
This project simulates a retail analytics use case where data is collected from multiple sources, processed through layered transformations, and converted into business-ready datasets for reporting and insights.

The pipeline covers the full data engineering workflow — from ingestion and storage to transformation and visualization.

> **Note:** This project was built while learning Azure Data Engineering concepts and implementing them practically through a guided project. The focus was understanding architecture, orchestration, and end-to-end data flow.

---

## Project Objective

The objective of this project is to design a scalable analytics pipeline that:

- Ingests raw retail data from multiple sources
- Stores source-level raw data for traceability
- Cleans and transforms the data into structured datasets
- Creates business-oriented aggregated datasets
- Serves analytics-ready data to Power BI dashboards

---

## Architecture Overview

The project follows the **Medallion Architecture**, which organizes data into three logical layers:

### Bronze Layer — Raw Data
Stores raw source data exactly as received.

### Silver Layer — Cleaned Data
Stores validated, cleaned, and transformed data.

### Gold Layer — Business Data
Stores analytics-ready aggregated datasets for reporting and business consumption.

---

## End-to-End Data Flow

```text
Source Systems
   ├── Azure SQL Database
   └── API Source
            ↓
Azure Data Factory (ADF)
            ↓
ADLS Gen2 — Bronze Layer
            ↓
Azure Databricks (PySpark)
            ↓
ADLS Gen2 — Silver Layer
            ↓
Business Aggregation
            ↓
ADLS Gen2 — Gold Layer
            ↓
Power BI Dashboard

Technologies Used
Service	Purpose
Azure SQL Database	Structured source data
API Source	External data ingestion
Azure Data Factory (ADF)	Data orchestration and ingestion
Azure Data Lake Storage Gen2 (ADLS Gen2)	Data lake storage
Azure Databricks	Data processing
PySpark	Data transformation
Power BI	Reporting and dashboard visualization
Project Workflow
1. Infrastructure Setup

The following Azure services were provisioned to create the pipeline foundation:

Azure SQL Database
Azure Data Lake Storage Gen2
Azure Data Factory
Azure Databricks

These services collectively handle storage, orchestration, transformation, and reporting.

2. Data Ingestion — Bronze Layer

Azure Data Factory (ADF) is used to ingest data from:

Azure SQL Database
API-based external source

The ingested data is stored in the Bronze layer of ADLS Gen2 without any transformation.

Purpose
Preserve raw source-level data
Maintain auditability
Enable reproducibility
3. Data Transformation — Silver Layer

Using Azure Databricks with PySpark, the Bronze layer data is processed and transformed.

Typical transformations
Handling missing values
Schema standardization
Data validation
Data cleansing
Column formatting

The processed output is stored in the Silver layer.

4. Business Aggregation — Gold Layer

The Silver layer is further transformed into business-ready datasets.

Examples of business transformations
Sales aggregation
Transaction summaries
KPI-oriented reporting tables
Analytical datasets for dashboarding

The final curated data is stored in the Gold layer.

5. Visualization

The Gold layer is connected to Power BI to create interactive dashboards.

Dashboard Highlights
Sales performance analysis
Transaction trends
Business KPIs
Retail analytics insights
Why Medallion Architecture?

Using Medallion Architecture provides:

Better separation of concerns
Cleaner transformation workflow
Improved scalability
Easier debugging
Better maintainability
Reliable analytics-ready outputs
