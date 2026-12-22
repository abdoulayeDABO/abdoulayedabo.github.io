---
title: "Pipeline de détection de fraude en temps réel"
description: "Une chaîne de traitement qui analyse des transactions bancaires au fil de l'eau, repère les fraudes et alerte automatiquement."
project: "fraud-detection-pipeline"
github: "https://github.com/abdoulayeDABO/realtime-fraud-detection-pipeline"
---

## Comment ça marche

1. Un **producer** envoie les transactions dans un bus de messages **Kafka**, à raison de **5 transactions par seconde** par défaut.
2. **Spark Structured Streaming** lit ces transactions, applique un modèle **XGBoost** entraîné sur des données historiques et publie le résultat (fraude ou non, avec un score).
3. Un premier service enregistre les résultats dans **PostgreSQL** ; un second envoie un e-mail dès qu'une fraude est détectée, avec un délai minimum entre deux alertes.
4. **Grafana** interroge PostgreSQL et affiche un tableau de bord mis à jour toutes les **5 secondes** : volume, fraudes, taux de fraude, montants et dernières transactions suspectes.

Le tout démarre d'une seule commande avec **Docker Compose**, avec Kafka UI et Spark UI pour suivre le fonctionnement.

## Résultats

- **AUC-PR 0,907** et **AUC-ROC 0,984** : le modèle sépare très bien les fraudes du reste.
- **Précision 0,952** (peu de fausses alertes) et **rappel 0,840** (la majorité des fraudes sont détectées).
- Débit de **5 transactions par seconde** et tableau de bord rafraîchi toutes les 5 s.
- L'expérimentation (exploration, déséquilibre des classes, comparaison de modèles) a été menée dans un notebook Colab.

## Limites

- Un seul broker et une seule partition Kafka : parfait pour une démo, pas pour la production.
- Les identifiants PostgreSQL et Grafana sont ceux de développement.
- Le modèle est fixe : pas de réentraînement automatique ni de suivi de dérive.
- Les consommateurs n'ont pas encore de tests automatisés.

**Stack :** Kafka, Spark Streaming, XGBoost, PostgreSQL, Grafana, Docker Compose.
