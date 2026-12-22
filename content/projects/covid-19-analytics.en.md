---
title: "COVID-19 Data Analytics"
description: "A simple, modern analytics pipeline: DuckDB to store, dbt to transform and Metabase to visualize COVID-19 data."
project: "covid-19-analytics"
github: "https://github.com/abdoulayeDABO/covid-19-data-analytics"
---

## How it works

1. **Data**: the `full_grouped.csv` file contains daily cases by country and state from 22 January to 27 July 2020: confirmed cases, deaths, recoveries, active cases, new cases and WHO region.
2. **Storage**: **DuckDB** acts as the data warehouse. It is a fast analytics database stored as a single file, with no server to install.
3. **dbt transformations**: the raw seed is cleaned (`stg_full_grouped`), then organized into a star schema:
   - `dim_date`: the calendar dimension;
   - `dim_location`: countries and WHO regions;
   - `fct_covid_daily_by_country`: daily facts by country.
4. **Quality**: dbt tests check that keys are not null and remain unique (`dbt test`).
5. **Visualization**: **Metabase** connects to DuckDB and displays the dashboards.

## Running it

```bash
dbt deps          # installs dbt dependencies
dbt build         # creates tables and runs tests
docker compose up -d
```

Metabase is then available at `http://localhost:3000`: just add DuckDB with the file `/data/analytics.duckdb` and schema `main`.

## What I learned

Building an end-to-end analytics warehouse with lightweight tools: DuckDB for storage, dbt to organize transformations in layers (seed → staging → marts) and test data, and Metabase for reporting.

**Stack:** dbt, DuckDB, Metabase, Data Engineering.
