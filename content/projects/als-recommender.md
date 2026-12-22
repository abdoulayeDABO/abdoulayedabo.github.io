---
title: "Système de recommandation de films (ALS)"
description: "Un système qui recommande des films à un utilisateur à partir de ses goûts et de ceux d'utilisateurs similaires."
project: "als-recommender"
github: "https://github.com/abdoulayeDABO/movielens-als-recommender"
---

## Le problème

Avec des milliers de films disponibles, il est difficile de choisir. L'objectif est de prédire les films qu'un utilisateur aimerait mais n'a pas encore notés, puis de lui proposer les meilleurs.

## Comment ça marche

1. **Données** : le jeu MovieLens `ml-latest-small` contient 100 836 notes données par 610 utilisateurs sur 9 742 films.
2. **Filtrage collaboratif** : on imagine un grand tableau utilisateurs × films, avec des cases vides. L'algorithme **ALS** apprend à remplir ces cases en représentant chaque utilisateur et chaque film par quelques critères cachés (les « facteurs latents »).
3. **Entraînement** : les données sont séparées en 80 % pour l'apprentissage et 20 % pour le test. Une validation croisée 3-fold cherche les meilleurs réglages (`rank` et `regParam`).
4. **Suivi** : chaque expérience est enregistrée dans **MLflow** pour comparer les modèles et conserver la meilleure version.
5. **Mise à disposition** : les facteurs appris sont exportés en NumPy et servis par une **API REST** dans Docker, sans avoir besoin de Spark au moment de la requête.

## Résultats

| Version | RMSE d'entraînement | RMSE de test |
|---|---|---|
| Réglage de base | 0,577 | 0,886 |
| Après validation croisée | 0,718 | **0,882** |

Le RMSE mesure l'écart moyen entre la note prédite et la vraie note : plus il est bas, mieux c'est. La validation croisée améliore peu le score, mais elle réduit fortement le **surapprentissage** : l'écart entre entraînement et test passe de 0,31 à 0,16.

## Limites

- Le RMSE mesure la qualité des notes prédites, pas directement la pertinence de l'ordre des films recommandés.
- Un utilisateur inconnu du modèle (cold start) reçoit une réponse de secours.
- Les films déjà notés ne sont pas encore exclus des recommandations.

**Stack :** PySpark, MLlib, MLflow, NumPy, Pandas, Docker, API REST.
