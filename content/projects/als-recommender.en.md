---
title: "Movie Recommendation System (ALS)"
description: "A system that recommends movies to a user based on their tastes and those of similar users."
project: "als-recommender"
github: "https://github.com/abdoulayeDABO/movielens-als-recommender"
---

## The problem

With thousands of movies available, choosing is hard. The goal is to predict movies a user would enjoy but has not rated yet, then recommend the best ones.

## How it works

1. **Data**: the MovieLens `ml-latest-small` dataset contains 100,836 ratings from 610 users on 9,742 movies.
2. **Collaborative filtering**: imagine a large user × movie table with empty cells. The **ALS** algorithm fills those cells by describing each user and each movie with a few hidden criteria (latent factors).
3. **Training**: data is split 80% for training and 20% for testing. A 3-fold cross-validation searches for the best settings (`rank` and `regParam`).
4. **Tracking**: every experiment is logged in **MLflow** to compare models and keep the best version.
5. **Serving**: learned factors are exported to NumPy and served by a **REST API** in Docker, with no need for Spark at request time.

## Results

| Version | Training RMSE | Test RMSE |
|---|---|---|
| Baseline | 0.577 | 0.886 |
| After cross-validation | 0.718 | **0.882** |

RMSE measures the average gap between predicted and actual ratings: lower is better. Cross-validation barely improves the score, but it strongly reduces **overfitting**: the train/test gap drops from 0.31 to 0.16.

## Limitations

- RMSE measures rating prediction quality, not directly how relevant the ranking of recommended movies is.
- An unseen user (cold start) receives a fallback response.
- Movies already rated are not yet excluded from recommendations.

**Stack:** PySpark, MLlib, MLflow, NumPy, Pandas, Docker, REST API.
