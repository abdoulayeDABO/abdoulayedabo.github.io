---
title: "NYC Taxi Lakehouse"
description: "Un pipeline de données complet sur AWS qui nettoie et organise 48,7 millions de trajets de taxis new-yorkais pour l'analyse."
project: "nyc-taxi-lakehouse"
github: "https://github.com/abdoulayeDABO/nyc-taxi-lakehouse"
---

## Comment ça marche

Les données passent par trois couches, appelées **architecture médaillon** :

1. **Bronze** : les fichiers mensuels bruts du NYC TLC sont copiés dans **Amazon S3** au format Parquet.
2. **Silver** : des jobs **PySpark / AWS Glue** nettoient les données, suppriment les lignes invalides et vérifient leur qualité. Les résultats restent dans S3, rangés par année et par mois.
3. **Gold** : les données propres sont organisées en **modèle en étoile** — une table de faits `fact_trips` et 6 dimensions (temps, lieu, paiement, tarif, etc.) — puis cataloguées dans le **Glue Data Catalog**. Elles deviennent interrogeables en SQL avec **Amazon Athena** et visualisables dans **QuickSight**.

Chaque mois, **EventBridge Scheduler** lance un workflow **Step Functions** qui enchaîne les trois jobs Glue. On peut aussi relancer un mois précis (`--year`, `--month`) sans créer de doublon : le traitement est **idempotent**.

## Résultats

- **48 722 602 trajets** bruts ingérés dans la couche Bronze.
- **44 169 909 trajets** validés sur les 12 mois de 2025, soit **90,66 %** conservés après nettoyage.
- **0 écart** entre les couches Silver et Gold.
- Si un contrôle qualité échoue, rien n'est écrit dans Gold et le pipeline s'arrête en erreur.

## Ce que j'ai appris

Ce projet est l'évolution de ma première analyse des taxis NYC réalisée en local avec Spark et Superset. Passer à AWS m'a fait travailler l'idempotence, les exécutions incrémentales, la modélisation dimensionnelle et l'orchestration serverless. Prochaines étapes : Terraform, alertes e-mail et tests unitaires PySpark.

**Stack :** AWS, S3, Glue, PySpark, Athena, QuickSight, Parquet, Step Functions.
