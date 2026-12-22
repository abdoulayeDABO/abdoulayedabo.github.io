---
title: "ETL Superstore vers PostgreSQL"
description: "Un pipeline qui nettoie des ventes Superstore et les charge dans PostgreSQL, puis un tableau de bord Streamlit pour les explorer."
project: "superstore-etl"
github: "https://github.com/abdoulayeDABO/superstore-etl-postgres"
---

## Comment ça marche

Le pipeline **ETL** (*Extract, Transform, Load*) comporte trois étapes :

1. **Extract** : lecture du fichier `Sample - Superstore.csv` avec pandas (encodage `latin-1`, codes postaux conservés en texte pour garder les zéros au début).
2. **Transform** : colonnes renommées en `snake_case`, dates converties, doublons supprimés et lignes sans valeur critique retirées.
3. **Load** : la table `orders` est vidée puis rechargée en une seule transaction. Relancer le pipeline ne crée donc jamais de doublon.

Un tableau de bord **Streamlit** interroge ensuite PostgreSQL et présente six indicateurs clés (commandes, ventes, profit, clients, panier moyen, marge), une tendance mensuelle et une analyse par région et par produit.

## Résultats

- **9 994 lignes** lues dans le CSV.
- **1 ligne** supprimée pendant le nettoyage.
- **9 993 lignes** chargées dans PostgreSQL, soit **99,99 %** des données.
- Pipeline **idempotent** : relancer produit exactement le même résultat.

## Ce que j'ai appris

Concevoir un ETL clair avec des étapes séparées, le rendre idempotent, gérer les secrets par variables d'environnement, écrire des requêtes SQL d'agrégation et construire une application de données avec Streamlit. Prochaines pistes : schéma en étoile, filtres dans la barre latérale et tests unitaires.

**Stack :** Python, pandas, PostgreSQL, SQLAlchemy, Streamlit, Docker.
