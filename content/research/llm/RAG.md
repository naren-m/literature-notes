---
title: "RAG"
date: 2026-12-05
type: research
category: "Research/LLM"
tags: ["llm", "rag", "retrieval"]
status: draft
source: "Research capture from a Claude session, learned 2025-06-20; inbox issue naren-m/literature-notes#42"
related: ["[[Persistent LLM wikis make synthesis compounding]]", "[[Embeddings API vs prompt improver]]"]
---

# RAG

Retrieval-augmented generation: find the relevant documents first, then have the model answer from them. A librarian with a filing cabinet.

**Source:** [chat](https://claude.ai/chat/b121eb9a-18a4-4306-96fb-fff8570d7017) · **Learned:** 2025-06-20 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    Q["Tell me about dogs"] --> F["Find matching docs<br/>(filing cabinet)"]
    F --> D["'Dogs are loyal pets that need daily walks'"]
    D --> M["Question + docs → LLM (Ollama)"]
    M --> A["Answer grounded in the docs"]
```

## How it's built

1. **Naive:** ask the model → **breaks:** it knows only its training data, like a student with one textbook.
2. **Fix:** store your documents, find the best matches for each question, send question + matches to the model. *(chosen)*

## Watch-outs

- The code-first explanation didn't land. The filing-cabinet analogy did.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Persistent LLM wikis make synthesis compounding]] · [[Embeddings API vs prompt improver]]
