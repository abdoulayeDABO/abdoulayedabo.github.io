---
title: "NYC Taxi Lakehouse"
description: "A complete data pipeline on AWS that cleans and organizes 48.7 million New York taxi trips for analysis."
project: "nyc-taxi-lakehouse"
github: "https://github.com/abdoulayeDABO/nyc-taxi-lakehouse"
---

## How it works

Data goes through three layers, called the **medallion architecture**:

1. **Bronze**: raw monthly NYC TLC files are copied to **Amazon S3** in Parquet format.
2. **Silver**: **PySpark / AWS Glue** jobs clean the data, reject invalid rows and run quality checks. Results stay in S3, partitioned by year and month.
3. **Gold**: clean data is shaped into a **star schema** — one `fact_trips` fact table and 6 dimensions (time, location, payment, fare, etc.) — then catalogued in the **Glue Data Catalog**. It can be queried with SQL in **Amazon Athena** and explored in **QuickSight**.

Every month, **EventBridge Scheduler** triggers a **Step Functions** workflow that chains the three Glue jobs. A specific month can also be re-run (`--year`, `--month`) without creating duplicates: processing is **idempotent**.

## Results

- **48,722,602 raw trips** ingested into the Bronze layer.
- **44,169,909 trips** validated over the 12 months of 2025, meaning **90.66%** kept after cleaning.
- **0 discrepancy** between Silver and Gold.
- If a quality check fails, nothing is written to Gold and the pipeline stops with an error.

## What I learned

This project is the evolution of my first NYC taxi analysis done locally with Spark and Superset. Moving to AWS taught me idempotency, incremental runs, dimensional modelling and serverless orchestration. Next steps: Terraform, email alerts and PySpark unit tests.

**Stack:** AWS, S3, Glue, PySpark, Athena, QuickSight, Parquet, Step Functions.
