---
title: "Assistant RAG juridique"
description: "Keba, un assistant qui répond aux questions de droit sénégalais et OHADA à partir des textes de loi, avec ses sources."
project: "keba"
github: "https://github.com/abdoulayeDABO/keba"
---

## Comment ça marche

Le projet utilise une approche **RAG** (*Retrieval-Augmented Generation*) : au lieu de laisser l'IA répondre de mémoire, on lui fournit d'abord les passages de loi pertinents.

1. **Découpage** : les textes juridiques sont découpés article par article — 6 codes, 3 257 morceaux et 3 231 articles.
2. **Recherche** : quand un utilisateur pose une question, deux méthodes cherchent les passages utiles : une recherche par mots-clés (**BM25**) et une recherche par sens (**embeddings MiniLM**). Les deux classements sont fusionnés avec **RRF** pour ne garder que le plus pertinent.
3. **Réponse** : le modèle de langage rédige la réponse à partir de ces passages et ajoute des citations `[n]`. Si aucune source ne convient, l'assistant refuse de répondre.
4. **Interface** : un backend **FastAPI** (réponses en streaming) et un frontend **Next.js 15**, déployés avec **Docker Compose** et **Traefik**.

## Résultats

L'évaluation a été faite sur 100 questions juridiques synthétiques :

- **Hit@5 de 86,7 %** : dans 86,7 % des cas, le bon article est dans les 5 premiers résultats.
- **MRR de 0,671** et **NDCG@5 de 0,715** pour mesurer la qualité du classement.
- Tests **Pytest**, qualité de code avec **Ruff** et **Mypy**, licence MIT.

## Limite

Le gain apporté par la recherche hybride par rapport à une seule méthode n'a pas été testé statistiquement.

**Stack :** Python, FastAPI, Next.js, LangChain, Chroma, BM25, Docker, Traefik.
