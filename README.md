# Purchase Analytics Lakehouse on Databricks

> Purchase analytics lakehouse on Databricks: S3 ingestion, Medallion layers, KPI-ready Gold tables and a Genie space replacing static Excel reporting.

![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?logo=amazons3&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1)

## 1. Problem Statement

A manufacturing enterprise tracked purchasing through static, Excel-driven reports, which were slow to refresh and hard to explore. This proof of concept covered a three-domain lakehouse (Sales, Production, Purchase). I owned the **Purchase** domain: building a governed pipeline from raw files to KPI-ready tables and letting users ask purchase questions in natural language.

## 2. Architecture

```mermaid
flowchart LR
    A[AWS S3<br/>purchase datasets] --> B[(Bronze<br/>raw ingestion)]
    B -->|cleanse, standardize| C[(Silver)]
    C -->|KPI modeling| D[(Gold<br/>KPI-ready)]
    D --> E[Genie Space<br/>natural-language Q&A]
```

Add your own diagram image here if you prefer: `architecture/architecture-diagram.png`

## 3. Tech Stack

| Area | Tools |
|---|---|
| Platform | Databricks, Delta Lake |
| Languages | Python, PySpark, SQL |
| Source | AWS S3 |
| AI/BI | Genie Space |

## 4. Approach

**Bronze**
- Purchase datasets ingested from AWS S3 into Delta tables

**Silver**
- Cleansing and standardization (data types, naming, null handling)
- Data quality checks

**Gold**
- KPI-ready datasets (for example spend, supplier performance, order status; adapt to your synthetic data)

**Consumption**
- Genie space configured on the curated Gold data
- Users ask purchase questions in plain English instead of requesting new Excel reports

## 5. Results

- End-to-end Medallion pipeline for the Purchase domain, from S3 to Gold
- KPI-ready Gold tables replacing static, Excel-driven reporting
- Genie space answering purchase-related questions in natural language
- _Add specifics, such as the number of KPIs, tables or sample questions answered_

## 6. How to Run

1. Clone the repo: `git clone https://github.com/prithiba-A/purchase-analytics-lakehouse.git`
2. Upload the synthetic files from `data/sample/` to an S3 bucket (or a Unity Catalog volume).
3. Import `notebooks/` into your Databricks workspace.
4. Run in order:
   - `01_bronze_ingestion`
   - `02_silver_transformations`
   - `03_gold_kpis`
5. Create the Genie space using `genie/space_instructions.md`.

## 7. Screenshots

| Gold KPI tables | Genie question and answer |
|---|---|
| ![gold](docs/screenshots/gold.png) | ![genie](docs/screenshots/genie.png) |

## Disclaimer

This project is a synthetic-data recreation of a proof of concept. No client data, names or proprietary logic are included.
