# 🏭 Manufacturing Production & Quality Analytics Pipeline

An end-to-end data engineering and analytics project built on **Databricks** using **PySpark**, **Delta Lake**, **Lakeflow Spark Declarative Pipelines (SDP)**, **Databricks Workflows**, and **Databricks AI/BI Dashboards**.

## 📌 Project Overview
Manufacturing operations generate data across multiple disconnected systems—machine master logs, production runs, quality inspections, and downtime events. Raw operational files often contain duplicate keys, invalid timestamps, negative quantities, and mismatched inspection totals that make manual reporting unreliable.

This project implements an automated **Medallion Architecture (Bronze → Silver → Gold)** pipeline that ingests raw CSV files via Auto Loader, applies data quality validation with automated quarantine/rejection routing, builds aggregated analytical models, and delivers self-service executive dashboards.

---

## 🏗️ Solution Architecture

<img width="596" height="534" alt="image" src="https://github.com/user-attachments/assets/e6ce1cb9-3114-4e3d-bf79-d17f125dcb84" />

---

## 🛠️ Tech Stack
* **Platform:** Databricks (Unity Catalog)
* **Data Processing:** PySpark
* **Pipeline Framework:** Lakeflow Spark Declarative Pipelines (`@dp.table`, `@dp.materialized_view`)
* **Storage Format:** Delta Lake
* **Ingestion:** Databricks Auto Loader (`cloudFiles`)
* **Orchestration:** Databricks Workflows (Scheduled Multi-Task Job)
* **Visualization:** Databricks AI/BI Dashboard

---

## 📂 Data Model & Layers

### 1. Source Datasets
Located in `/Volumes/manufacturing/manufacturing_schema/landing/`:
* `machines.csv` – Machine master metadata, factory details, production lines, and ideal hourly capacity.
* `production.csv` – Shift-level production runs, planned/run/downtime minutes, and actual vs. ideal output.
* `quality_inspections.csv` – Inspection counts, defective vs. good units, and defect categories.
* `machine_downtime.csv` – Downtime events, durations, root causes, and maintenance flags.

### 2. Bronze Layer (Raw Ingestion)
* Ingests all four CSV files incrementally using **Auto Loader (`cloudFiles`)** with schema inference disabled to preserve raw string fidelity.
* Appends audit metadata columns: `ingestion_timestamp` and `source_file_name`.

### 3. Silver Layer (Cleansing, Validation & Quarantine)
* **Standardization:** Trims whitespace, normalizes text casing (Title Case for names/categories, UPPERCASE for shift codes), casts dates/timestamps/numeric types, and converts maintenance flags to strict Booleans.
* **Data Quality Rules:** Enforces non-null primary/foreign keys, duplicate key detection via Window functions, chronological timestamp checks (`end > start`), non-negative durations/units, and inspection reconciliation (`inspected_units == defective_units + good_units`).
* **Split Routing:** Separates clean records into `silver_*` tables and routes invalid records into `silver_*_rejected` tables with detailed `validation_reason` strings and `rejected_timestamp` for reconciliation (`Bronze = Valid + Rejected`).

### 4. Gold Layer (Business Aggregations)
* `gold_daily_production`: Daily factory and product-level output, run minutes, and `output_vs_ideal_percentage`.
* `gold_machine_performance`: Machine and production-line efficiency metrics (`machine_performance_percentage`) and downtime totals.
* `gold_quality_analysis`: Product and defect-type aggregations with `defect_rate_percentage`.
* `gold_downtime_analysis`: Downtime duration and event frequency grouped by machine, production line, root cause, and maintenance requirement.

---

## 📊 AI/BI Dashboard Highlights
The 3-page interactive dashboard answers key operational questions:
1. **Production Overview:** Total units produced, ideal units, output vs. ideal %, total runs, and daily/factory/category trends.
   <img width="1140" height="574" alt="image" src="https://github.com/user-attachments/assets/44fd8a07-52fc-4774-8d26-b937835f5bf0" />

2. **Machine Performance:** Active machine count, run vs. downtime minutes, machine efficiency %, and production line bottlenecks.
   <img width="1140" height="581" alt="image" src="https://github.com/user-attachments/assets/6c7dd149-b403-48d6-908f-2a28cadc3197" />

3. **Quality & Downtime:** Inspected vs. defective units, overall defect rate %, top defect categories, and primary downtime drivers.
    <img width="1145" height="552" alt="image" src="https://github.com/user-attachments/assets/9fac6ffc-4154-43bd-a463-a5fbcf677ff7" />


---

