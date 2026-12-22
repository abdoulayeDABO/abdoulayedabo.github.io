---
title: "House Price Prediction"
description: "Predict California house prices with a Random Forest model and a Streamlit interface."
project: "house-price-prediction"
github: "https://github.com/abdoulayeDABO/house_price_prediction"
---

## How it works

1. **Data**: the California Housing dataset (1990 census) describes each block with 9 variables: longitude, latitude, housing age, number of rooms, number of bedrooms, population, households, median income and ocean proximity. The target is the median house value.
2. **Preparation**: numerical variables are standardized with `StandardScaler` and the categorical ocean-proximity variable is encoded with `OneHotEncoder`.
3. **Model**: a **Random Forest Regressor** learns to predict the price. Everything is wrapped in a scikit-learn pipeline so the same transformations are applied in training and production.
4. **Interface**: a **Streamlit** app lets you enter a home's characteristics and get an estimate.

## Running it

```bash
uv sync
uv run python train.py          # train the model
uv run streamlit run app.py     # start the app
```

## What I learned

Building a complete, reproducible regression pipeline: data preparation, separate handling of numerical and categorical features, training, and exposing the model in an accessible interface.

**Stack:** Python, Scikit-learn, Machine Learning, Streamlit.
