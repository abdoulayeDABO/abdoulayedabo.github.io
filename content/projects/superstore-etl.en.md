---
title: "Superstore ETL to PostgreSQL"
description: "A pipeline that cleans Superstore sales and loads them into PostgreSQL, plus a Streamlit dashboard to explore them."
project: "superstore-etl"
github: "https://github.com/abdoulayeDABO/superstore-etl-postgres"
---

## How it works

The **ETL** (*Extract, Transform, Load*) pipeline has three steps:

1. **Extract**: reads `Sample - Superstore.csv` with pandas (`latin-1` encoding, postal codes kept as text to preserve leading zeros).
2. **Transform**: columns renamed to `snake_case`, dates converted, duplicates removed and rows with missing critical values dropped.
3. **Load**: the `orders` table is truncated and reloaded in a single transaction. Re-running the pipeline therefore never creates duplicates.

A **Streamlit** dashboard then queries PostgreSQL and shows six KPIs (orders, sales, profit, customers, average basket, margin), a monthly trend and a breakdown by region and product.

## Results

- **9,994 rows** read from the CSV.
- **1 row** removed during cleaning.
- **9,993 rows** loaded into PostgreSQL, i.e. **99.99%** of the data.
- **Idempotent** pipeline: re-running produces exactly the same result.

## What I learned

Designing a clean ETL with separate steps, making it idempotent, managing secrets through environment variables, writing SQL aggregation queries and building a data app with Streamlit. Next steps: star schema, sidebar filters and unit tests.

**Stack:** Python, pandas, PostgreSQL, SQLAlchemy, Streamlit, Docker.
