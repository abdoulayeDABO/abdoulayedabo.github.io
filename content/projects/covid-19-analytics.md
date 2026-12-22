---
title: "Analyse des données COVID-19"
description: "Un pipeline analytique simple et moderne : DuckDB pour stocker, dbt pour transformer et Metabase pour visualiser les données COVID-19."
project: "covid-19-analytics"
github: "https://github.com/abdoulayeDABO/covid-19-data-analytics"
---

## Comment ça marche

1. **Données** : le fichier `full_grouped.csv` regroupe les cas quotidiens par pays et par État du 22 janvier au 27 juillet 2020 : cas confirmés, décès, guérisons, cas actifs, nouveaux cas et région OMS.
2. **Stockage** : **DuckDB** sert d'entrepôt de données. C'est une base analytique rapide qui tient dans un simple fichier, sans serveur à installer.
3. **Transformations avec dbt** : le seed brut est nettoyé (`stg_full_grouped`), puis organisé en modèle en étoile :
   - `dim_date` : la dimension calendaire ;
   - `dim_location` : les pays et régions OMS ;
   - `fct_covid_daily_by_country` : les faits quotidiens par pays.
4. **Qualité** : des tests dbt vérifient que les clés ne sont pas vides et restent uniques (`dbt test`).
5. **Visualisation** : **Metabase** se connecte à DuckDB et affiche les tableaux de bord.

## Lancer le projet

```bash
dbt deps          # installe les dépendances dbt
dbt build         # crée les tables et exécute les tests
docker compose up -d
```

Metabase est alors disponible sur `http://localhost:3000` : il suffit d'ajouter DuckDB avec le fichier `/data/analytics.duckdb` et le schéma `main`.

## Ce que j'ai appris

Construire un entrepôt analytique de bout en bout avec des outils légers : DuckDB pour le stockage, dbt pour organiser les transformations en couches (seed → staging → marts) et tester les données, et Metabase pour la restitution.

**Stack :** dbt, DuckDB, Metabase, Data Engineering.
