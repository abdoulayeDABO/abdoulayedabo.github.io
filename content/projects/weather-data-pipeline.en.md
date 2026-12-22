---
title: "Weather Data Pipeline with Airflow"
description: "An automated daily pipeline that fetches Dakar's weather, summarizes it and stores it in PostgreSQL."
project: "weather-data-pipeline"
github: "https://github.com/abdoulayeDABO/weather-data-pipeline-airflow"
---

## How it works

The DAG (Airflow's scheduled scenario) is called `weather_etl` and chains three tasks:

1. **Extract**: calls the free **Open-Meteo** API to fetch 24 hourly values for four variables: temperature, humidity, precipitation and wind speed.
2. **Transform**: cleans missing values and computes a daily summary (average temperature, average humidity, total precipitation, maximum wind).
3. **Load**: writes to the `weather_daily` table in PostgreSQL. Loading uses `INSERT ... ON CONFLICT DO UPDATE`: re-running the pipeline on the same day updates the row instead of creating a duplicate.

The DAG runs once a day (`@daily`) with 2 retries on failure. A **Streamlit** dashboard then reads the table and displays key metrics (temperature, humidity, rain, wind), their day-over-day change and charts per variable.

## Results

- **96 hourly measurements** (4 variables × 24 hours) summarized into one row per day.
- **Idempotent** loading: no duplicate data, even when re-run.
- Airflow UI on `localhost:8080` and Streamlit dashboard on `localhost:8501`.

## Possible improvements

- Store hourly data in a dedicated table.
- Add unit tests for the transform step.

**Stack:** Airflow, PostgreSQL, Docker Compose, Python, REST API.
