---
title: "Customer Churn Prediction with SHAP"
description: "Predict which customers will leave, understand why and estimate the gain of a retention campaign."
project: "churn-prediction"
github: "https://github.com/abdoulayeDABO/customer-churn-prediction"
---

## What the project does

1. **Predict**: a model trained on the Telco dataset estimates a customer's probability of cancelling their subscription.
2. **Decide**: instead of the usual 0.5 threshold, the cutoff is set to **0.36** based on campaign cost and retained customer value.
3. **Explain**: **SHAP** shows which features push risk up or down, for one customer or for the whole customer base.
4. **Act**: a **Gradio** app with three tabs scores a single customer, imports a customer CSV file and shows the model card.

## Results

- **ROC-AUC 0.839** and **PR-AUC 0.655** on the test set: the model separates at-risk customers well.
- A **0.36** decision threshold chosen to maximize economic gain.
- **+16,950 EUR** estimated net gain compared with taking no action.
- The code is organized for production: business logic in `src/`, **pytest** tests, Docker and dependencies managed with **uv**.

## What I learned

The notebook is for exploration, while the code that matters lives in `src/churn_pred/`. Tests cover the real pipeline, and the economic threshold forces you to connect model metrics to a concrete decision.

**Stack:** Scikit-learn, SHAP, Gradio, Docker, pytest, uv.
