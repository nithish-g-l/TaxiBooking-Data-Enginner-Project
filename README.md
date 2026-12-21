
# 🚕 Taxi Booking – Azure Databricks Data Engineering Project

## 📌 Project Overview

An end-to-end Azure Data Engineering project designed to process taxi booking data using both real-time streaming and batch processing.

The project leverages Azure Databricks, Azure Event Hubs and Azure Data Factory to build scalable, reusable and automated data pipelines following the Medallion Architecture.

## 🎯 Project Objectives

- Build an end-to-end cloud data engineering solution.
- Integrate batch and real-time streaming data.
- Implement incremental data processing using AUTO CDC.
- Maintain historical data using SCD Type 2.
- Develop reusable pipelines using Jinja templating.
- Design analytics-ready datasets using Star Schema.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data processing and transformation |
| Azure Data Factory | Batch data ingestion |
| Azure Event Hubs | Real-time data ingestion |
| ADLS Gen2 | Cloud data storage |
| Apache Spark | Distributed data processing |
| PySpark | Data transformation |
| SQL | Data querying and modelling |
| Lakeflow Pipelines (DLT) | Declarative data pipelines |
| AUTO CDC | Change Data Capture |
| Jinja | Dynamic pipeline generation |
| Unity Catalog | Data governance |
| GitHub | Version control |

## 🏗️ Project Architecture

```mermaid
flowchart TD
    A[Taxi Booking Web Application] --> B[Azure Event Hubs]
    C[GitHub Source Files] --> D[Azure Data Factory]
    D --> S[ADLS Gen2]
    B --> E[Bronze Layer]
    S --> E

    subgraph Azure Databricks
        E --> F[Silver Layer]
        F --> G[Gold Layer]
    end

    G --> H[Business Analytics]

    style E fill:#CD7F32,color:#fff
    style F fill:#C0C0C0,color:#000
    style G fill:#FFD700,color:#000
```

## 🔄 Data Ingestion

### Real-Time Streaming

- Capture taxi booking events from the web application.
- Stream events through Azure Event Hubs.
- Process incoming events using Spark Structured Streaming.

### Batch Processing

- Extract historical and reference datasets from GitHub.
- Ingest data using Azure Data Factory.
- Store source files in Azure Data Lake Storage.
- Process batch datasets using Azure Databricks.

## 🏛️ Medallion Architecture

### 🥉 Bronze Layer

- Raw data ingestion.
- Batch and streaming data integration.
- Preservation of source data.

### 🥈 Silver Layer

- Data cleansing and standardization.
- Data validation and transformation.
- Data enrichment.
- Incremental data processing.
- Change Data Capture.

### 🥇 Gold Layer

- Business-ready datasets.
- Fact and dimension tables.
- Star Schema modelling.
- Business aggregations and analytics.

## ⚡ Lakeflow Declarative Pipelines

Implemented Lakeflow Declarative Pipelines (formerly Delta Live Tables) to simplify data pipeline development and automate dependencies between datasets.

Key capabilities:

- Declarative pipeline development.
- Streaming tables.
- Incremental data processing.
- Automated dependency management.
- Batch and streaming transformations.

## 🔁 AUTO CDC

Implemented AUTO CDC to process changes in source data and maintain updated target datasets.

### SCD Type 1

- Updates existing records.
- Maintains the latest record values.
- Does not preserve historical versions.

### SCD Type 2

- Preserves historical record versions.
- Tracks changes over time.
- Maintains historical and current data.
- Supports historical analysis.

## 🧩 Jinja Templating

Implemented Jinja templating to generate dynamic and reusable data pipeline code.

Benefits:

- Reduced repetitive code.
- Parameterized pipeline generation.
- Improved code maintainability.
- Reusable transformation logic.
- Simplified development for multiple datasets.

## ⭐ Data Modelling

Implemented dimensional data modelling using Star Schema.

The analytical model organizes taxi ride transactions into fact tables and related descriptive attributes into dimension tables.

## 🔐 Data Governance

Utilized Unity Catalog for centralized data organization, metadata management and access control.

## 🚀 Getting Started

1. Configure an Azure subscription.
2. Create Azure Data Factory and Azure Event Hubs.
3. Configure Azure Data Lake Storage Gen2.
4. Set up an Azure Databricks workspace.
5. Import the project source code.
6. Configure storage and Event Hubs connections.
7. Configure pipeline parameters and Jinja templates.
8. Execute the Bronze, Silver and Gold pipelines.
9. Validate the analytical datasets.

Note: Store connection strings and credentials securely. Do not commit secrets to GitHub.

## 📚 Key Learnings

- Azure Cloud Data Engineering
- End-to-End ETL Pipeline Development
- Batch and Real-Time Stream Processing
- Apache Spark and PySpark
- Lakeflow Declarative Pipelines
- AUTO CDC
- SCD Type 1 and Type 2
- Jinja Templating
- Medallion Architecture
- Dimensional Data Modelling
- Data Governance

## 📈 Project Outcome

Successfully developed an end-to-end cloud data engineering solution that integrates batch and streaming data, processes incremental changes, maintains historical records and delivers structured, analytics-ready datasets.

## 👨‍💻 Author

**Nithish G L**

Python | SQL | PySpark | Azure | Databricks

GitHub: https://github.com/nithish-g-l

---

⭐ If you find this project useful, consider giving this repository a star!
