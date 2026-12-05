---
title: "Transformer attention"
date: 2026-12-05
type: research
category: "Research/LLM"
tags: ["llm", "transformers", "attention", "machine-learning"]
status: draft
source: "Research capture from a Claude session, learned 2025-12-11; inbox issue naren-m/literature-notes#38"
related: ["[[Transformers]]", "[[Tokens, embeddings, vectors, matrices]]"]
---

# Transformer attention

Attention is a fuzzy database lookup: each word's query is scored against every word's key, and the values are blended by those scores.

**Source:** [chat](https://claude.ai/chat/7dc8e973-4f58-4dbb-820b-97bd495eea2c) · **Learned:** 2025-12-11 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart TB
    T["'The cat sat'"] --> TOK[tokenizer] --> EMB[embedding lookup] --> POS["+ position encoding"]
    POS --> BLK["Transformer block × N:<br/>multi-head attention → add & norm → FFN → add & norm"]
    BLK --> HEAD["linear → vocab"] --> SM[softmax] --> P["'mat' p=0.23"]
```

## The problem (design brief)

Build a function: text in, sensible next word out. RNNs read one word at a time: slow, and early words fade.

## How it's built

1. Words → vectors (a learned lookup table, like `HashMap<String, float[]>`). *(forced: math needs numbers)*
2. Add position: "cat ate fish" ≠ "fish ate cat", and the model sees all words at once. *(forced)*
3. Attention: each word makes Q (what I look for), K (what I contain), V (what I give), via learned W_Q, W_K, W_V.
4. Scores = QKᵀ / √d_k → softmax → weights × V. "cat" ends up blended with "sat" and "mat".
5. Multi-head: several attention patterns in parallel, concatenated, projected back.
6. Block = attention + feed-forward, each with a residual (`x + layer(x)`) and layer norm. Stack 12–96.

`Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V`

## Watch-outs

- RNN = single-threaded loop. Transformer = fully connected graph query in one step.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Transformers]] · [[Tokens, embeddings, vectors, matrices]]
