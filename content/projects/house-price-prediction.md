---
title: "Prédiction des prix immobiliers"
description: "Prédire le prix d'un logement en Californie avec un modèle Random Forest et une interface Streamlit."
project: "house-price-prediction"
github: "https://github.com/abdoulayeDABO/house_price_prediction"
---

## Comment ça marche

1. **Données** : le jeu California Housing (recensement de 1990) décrit chaque quartier avec 9 variables : longitude, latitude, âge des logements, nombre de pièces, nombre de chambres, population, ménages, revenu médian et proximité de l'océan. La cible est le prix médian des logements.
2. **Préparation** : les variables numériques sont normalisées avec `StandardScaler` et la variable catégorielle « proximité de l'océan » est encodée avec `OneHotEncoder`.
3. **Modèle** : un **Random Forest Regressor** apprend à prédire le prix. Le tout est assemblé dans un pipeline scikit-learn pour appliquer exactement les mêmes transformations à l'entraînement et en production.
4. **Interface** : une application **Streamlit** permet de saisir les caractéristiques d'un logement et d'obtenir une estimation.

## Lancer le projet

```bash
uv sync
uv run python train.py          # entraîne le modèle
uv run streamlit run app.py     # lance l'application
```

## Ce que j'ai appris

Construire un pipeline de régression complet et reproductible : préparation des données, séparation des traitements numériques et catégoriels, entraînement, puis mise à disposition dans une interface accessible.

**Stack :** Python, Scikit-learn, Machine Learning, Streamlit.
