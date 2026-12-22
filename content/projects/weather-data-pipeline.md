---
title: "Pipeline météo orchestré avec Airflow"
description: "Un pipeline automatisé chaque jour qui récupère la météo de Dakar, la résume et l'enregistre dans PostgreSQL."
project: "weather-data-pipeline"
github: "https://github.com/abdoulayeDABO/weather-data-pipeline-airflow"
---

## Comment ça marche

Le DAG (le scénario planifié d'Airflow) s'appelle `weather_etl` et enchaîne trois tâches :

1. **Extract** : appel à l'API gratuite **Open-Meteo** pour récupérer 24 valeurs horaires de quatre variables : température, humidité, précipitations et vitesse du vent.
2. **Transform** : nettoyage des valeurs manquantes et calcul d'un résumé quotidien (température moyenne, humidité moyenne, précipitations totales, vent maximal).
3. **Load** : enregistrement dans la table `weather_daily` de PostgreSQL. Le chargement utilise un `INSERT ... ON CONFLICT DO UPDATE` : relancer le pipeline le même jour met à jour la ligne au lieu de créer un doublon.

Le DAG tourne une fois par jour (`@daily`), avec 2 tentatives en cas d'échec. Un tableau de bord **Streamlit** lit ensuite la table et affiche les indicateurs clés (température, humidité, pluie, vent), leur évolution d'un jour à l'autre et des graphiques par variable.

## Résultats

- **96 mesures horaires** (4 variables × 24 heures) résumées en une ligne par jour.
- Chargement **idempotent** : aucune donnée dupliquée, même en cas de relance.
- Interface Airflow sur `localhost:8080` et tableau de bord Streamlit sur `localhost:8501`.

## Pistes d'amélioration

- Stocker les données horaires dans une table dédiée.
- Ajouter des tests unitaires pour l'étape de transformation.

**Stack :** Airflow, PostgreSQL, Docker Compose, Python, API REST.
