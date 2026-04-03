# dbt-data-transformation
DBT ETL transformation jobs — modular  models, testing, documentation for healthcare  and retail
# ⚙️ DBT Data Transformation Pipeline

## 📌 Project Overview
Modular DBT (Data Build Tool) transformation pipeline
built for healthcare and retail analytics on Snowflake.
Covers raw ingestion to clean, tested, and documented
data models ready for reporting.

## 🏗️ Architecture
Raw Data → Bronze Layer → Silver Layer (DBT models)
→ Gold Layer (Star Schema) → BI Reporting

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| DBT | Data Transformation & Modeling |
| Snowflake | Data Warehouse |
| Python | Pipeline Automation |
| SQL | Transformation Logic |
| Git | Version Control & CI/CD |
| AWS S3 | Source Data Storage |

## 📊 Key Features
- ✅ Modular DBT models — bronze, silver, gold layers
- ✅ Built-in DBT tests for data quality validation
- ✅ Auto-generated DBT documentation
- ✅ Reusable macros for common transformations
- ✅ CI/CD integrated with Git for deployment
- ✅ Supports healthcare and retail domains

## 📁 Project Structure

├── models/
│   ├── bronze/         # Raw source models
│   ├── silver/         # Cleaned & transformed
│   └── gold/           # Business-ready models
├── macros/             # Reusable DBT macros
├── tests/              # Data quality tests
├── seeds/              # Static reference data
├── dbt_project.yml     # DBT project config
└── README.md

## 🔑 Key Achievements
- Built **100+ business metrics** using DBT models
  on Snowflake
- Reduced data discrepancies by **20%** through
  robust DBT testing
- Enabled faster development with reusable macros
  and modular design

## 📬 Contact
**Awanish Kumar** — Senior Data Engineer
- 📧 awshi91@gmail.com
- 🔗 linkedin.com/in/awanish-kumar-4621a1a1
