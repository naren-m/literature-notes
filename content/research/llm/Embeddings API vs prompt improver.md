---
title: "Embeddings API vs prompt improver"
date: 2026-12-05
type: research
category: "Research/LLM"
tags: ["llm", "embeddings", "retrieval", "ramayanam"]
status: draft
source: "Research capture from a Claude session, learned 2026-10-28; inbox issue naren-m/literature-notes#35"
related: ["[[RAG]]", "[[ramayanam]]", "[[Tokens, embeddings, vectors, matrices]]"]
---

# Embeddings API vs prompt improver

An embeddings API turns text into vectors so you can compare meaning. It doesn't rewrite prompts; use it to retrieve, route, dedupe and pick examples.

**Source:** [chat](https://claude.ai/chat/7a6609be-d922-41e6-aeab-dec6b57e9384) · Ramayanam issues #639–#642 · **Learned:** 2026-10-28 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    Q[question] --> EM["embed (bge-m3)"]
    EM --> R[retrieve verses]
    R --> G{grounding weak?}
    G -->|yes| W["retry wider retrieval (#640)"]
    G -->|no| A[answer]
    A --> CC["per-claim citation check (#641)"]
    FS["dynamic few-shot from graded answers (#642)"] --> A
    EV["grow golden eval set first (#639)"] -.gates.-> W
```

## Primitives

| # | Primitive | Fact or convention | Concrete picture |
|---|---|---|---|
| 1 | An embedding is a vector for a piece of text | fact | similar meaning → nearby vectors |
| 2 | A prompt improver rewrites the prompt text itself | fact | a different tool |
| 3 | Uses: retrieval, few-shot selection, routing, dedup | convention | |

## Where it shows up in my systems

- Ramayanam already uses bge-m3 embeddings and LLM query expansion. Dropped those ideas.
- Golden retrieval set: 19 queries, recall@5 = 0.37. Too small to measure; grow it first (#639).
- Reranking exists but is off (`GURU_RERANK` defaults false). Sweep it.
- Filed #639–#642, each behind a flag, default off.

## Watch-outs

- Read the code before proposing. Two of my first ideas were already built.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[RAG]] · [[ramayanam]] · [[Tokens, embeddings, vectors, matrices]]
