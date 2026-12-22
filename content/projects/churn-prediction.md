---
title: "Prédiction du churn client expliquée par SHAP"
description: "Prédire quels clients vont partir, comprendre pourquoi et estimer le gain d'une campagne de rétention."
project: "churn-prediction"
github: "https://github.com/abdoulayeDABO/customer-churn-prediction"
---

## Ce que fait le projet

1. **Prédire** : un modèle entraîné sur le dataset Telco estime la probabilité qu'un client résilie son abonnement.
2. **Décider** : au lieu du seuil classique de 0,5, le seuil est fixé à **0,36** selon le coût de l'action et la valeur du client retenu.
3. **Expliquer** : **SHAP** montre quelles variables font monter ou baisser le risque, pour un client précis ou pour l'ensemble de la base.
4. **Passer à l'action** : une application **Gradio** en trois onglets permet de scorer un client, d'importer un fichier CSV de clients et de consulter la fiche du modèle.

## Résultats

- **ROC-AUC 0,839** et **PR-AUC 0,655** sur le jeu de test : le modèle distingue bien les clients à risque.
- Seuil de décision de **0,36**, choisi pour maximiser le gain économique.
- **+16 950 €** de gain net estimé par rapport à l'absence d'action.
- Le code est organisé pour la production : logique métier dans `src/`, tests **pytest**, Docker et dépendances gérées avec **uv**.

## Ce que j'ai appris

Le notebook sert à explorer, mais le code qui compte est rangé dans `src/churn_pred/`. Les tests vérifient le vrai pipeline, et le seuil économique oblige à relier la métrique du modèle à une décision concrète.

**Stack :** Scikit-learn, SHAP, Gradio, Docker, pytest, uv.
