---
title: "Legal RAG Assistant"
description: "Keba, an assistant that answers Senegalese and OHADA law questions from legal texts, with sources."
project: "keba"
github: "https://github.com/abdoulayeDABO/keba"
---

## How it works

The project uses a **RAG** (*Retrieval-Augmented Generation*) approach: instead of letting the AI answer from memory, it first retrieves the relevant legal passages.

1. **Chunking**: legal texts are split article by article — 6 legal codes, 3,257 chunks and 3,231 articles.
2. **Retrieval**: when a user asks a question, two methods look for useful passages: keyword search (**BM25**) and semantic search (**MiniLM embeddings**). Both rankings are fused with **RRF** to keep only the most relevant results.
3. **Answer**: the language model writes a response from those passages and adds citations `[n]`. If no source fits, the assistant refuses to answer.
4. **Interface**: a **FastAPI** backend (streaming responses) and a **Next.js 15** frontend, deployed with **Docker Compose** and **Traefik**.

## Results

Evaluation was run on 100 synthetic legal questions:

- **Hit@5 of 86.7%**: in 86.7% of cases, the right article is among the top 5 results.
- **MRR of 0.671** and **NDCG@5 of 0.715** to measure ranking quality.
- **Pytest** tests, code quality with **Ruff** and **Mypy**, MIT license.

## Limitation

The gain from hybrid retrieval compared with a single method has not been statistically tested.

**Stack:** Python, FastAPI, Next.js, LangChain, Chroma, BM25, Docker, Traefik.
