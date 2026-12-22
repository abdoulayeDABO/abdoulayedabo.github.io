---
title: "Real-Time Fraud Detection Pipeline"
description: "A processing chain that analyzes banking transactions on the fly, spots fraud and alerts automatically."
project: "fraud-detection-pipeline"
github: "https://github.com/abdoulayeDABO/realtime-fraud-detection-pipeline"
---

## How it works

1. A **producer** publishes transactions to a **Kafka** message bus at **5 transactions per second** by default.
2. **Spark Structured Streaming** reads those transactions, applies a trained **XGBoost** model and publishes the result (fraud or not, with a score).
3. One service stores results in **PostgreSQL**; another sends an email as soon as fraud is detected, with a minimum interval between alerts.
4. **Grafana** queries PostgreSQL and shows a dashboard refreshed every **5 seconds**: volume, frauds, fraud rate, amounts and latest suspicious transactions.

Everything starts with a single **Docker Compose** command, with Kafka UI and Spark UI to follow what is happening.

## Results

- **AUC-PR 0.907** and **ROC-AUC 0.984**: the model separates fraud from normal transactions very well.
- **Precision 0.952** (few false alerts) and **recall 0.840** (most frauds are caught).
- Throughput of **5 transactions per second** and a dashboard refreshed every 5 s.
- Experimentation (EDA, class imbalance, model comparison) was done in a Colab notebook.

## Limitations

- One Kafka broker and one partition: great for a demo, not for production.
- PostgreSQL and Grafana credentials are development values.
- The model is static: no automatic retraining or drift monitoring.
- Consumers do not have automated tests yet.

**Stack:** Kafka, Spark Streaming, XGBoost, PostgreSQL, Grafana, Docker Compose.
