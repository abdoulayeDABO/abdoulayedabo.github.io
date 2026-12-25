---
title: "Segmentation de polypes colorectaux (U-Net vs ResNet34-UNet++)"
description: "Comparaison d'un U-Net entraîné de zéro et d'un ResNet34-UNet++ pré-entraîné sur ImageNet pour segmenter les polypes sur des images de coloscopie."
project: "polyp-segmentation"
github: "https://github.com/abdoulayeDABO/unet-vs-resunetpp-polyp-segmentation"
---

![Interface de la démo Gradio : image de coloscopie originale, prédiction superposée et métriques Dice / IoU.](/img/projects/polyp-segmentation.png)

*Démo interactive Hugging Face Spaces — comparaison entre l'image originale, le masque prédit superposé et les scores Dice / IoU.*

## Le problème

Un polype est une excroissance sur la paroi du côlon qui peut évoluer vers un cancer. En coloscopie, bien délimiter ces lésions sur l'image aide le médecin à les caractériser. L'objectif est de prédire, pour chaque pixel d'une image, s'il appartient à un polype (1) ou au fond (0).

> Projet à but éducatif et de recherche uniquement. Non validé cliniquement, il ne doit pas être utilisé pour diagnostiquer ou dépister des patients.

## Comment ça marche

1. **Données** : le jeu **Kvasir-SEG** contient 1 000 images de coloscopie annotées, séparées en 700 images d'entraînement, 150 de validation et 150 de test.
2. **Modèles** : deux approches sont comparées sur la même tâche :
   - un **U-Net** classique entraîné *from scratch* ;
   - un **ResNet34-UNet++** dont l'encodeur est pré-entraîné sur **ImageNet**.
3. **Entraînement** : images redimensionnées en 128 × 128, normalisées avec les statistiques ImageNet, augmentations (retournements horizontal et vertical, rotation jusqu'à 20°, luminosité, contraste, saturation), loss **BCE + Dice**, optimiseur **AdamW** et early stopping (patience 20 époques).
4. **Évaluation** : score **Dice** et **IoU** sur les 150 images de test.
5. **Mise à disposition** : le modèle est publié sur le **Hugging Face Hub** et utilisable depuis une démo **Gradio** en ligne.

## Résultats

Scores **Dice** sur les 150 images de test de Kvasir-SEG :

| Images d'entraînement | ResNet34-UNet++ (ImageNet) | U-Net (from scratch) |
|---|---|---|
| 70 images (10 %) | **0,807** | 0,614 |
| 350 images (50 %) | **0,866** | 0,768 |
| 700 images (100 %) | **0,856** *(modèle publié)* | 0,817 |

Le pré-entraînement ImageNet apporte un net avantage dès 70 images d'entraînement. Attention : les deux modèles diffèrent à la fois par leur architecture et par leur pré-entraînement, donc l'écart ne peut pas être attribué uniquement à l'architecture.

## Limites

- Une seule seed aléatoire : les résultats n'ont pas été moyennés sur plusieurs entraînements.
- Aucun test sur d'autres jeux de données ou d'autres hôpitaux : la généralisation reste inconnue.
- La résolution de 128 px peut masquer les petits polypes et les contours fins.
- Ce projet ne remplace pas une validation clinique.

## Liens

- **Démo interactive** : [huggingface.co/spaces/layeda/polyp-segmentation](https://huggingface.co/spaces/layeda/polyp-segmentation)
- **Modèle pré-entraîné** : [huggingface.co/layeda/resunetpp-polyp](https://huggingface.co/layeda/resunetpp-polyp)
- **Notebook d'entraînement** : [Kaggle](https://www.kaggle.com/code/abdoulayeda/unet-vs-resunetpp-image-segmentation)

**Stack :** PyTorch, Segmentation Models PyTorch, U-Net, ResNet34-UNet++, Gradio, Hugging Face.
