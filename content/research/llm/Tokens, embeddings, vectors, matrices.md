---
title: "Tokens, embeddings, vectors, matrices"
date: 2026-12-05
type: research
category: "Research/LLM"
tags: ["llm", "embeddings", "linear-algebra", "tokens"]
status: draft
source: "Research capture from a Claude session, learned 2026-05-14; inbox issue naren-m/literature-notes#33"
related: ["[[Transformers]]", "[[Transformer attention]]", "[[Embeddings API vs prompt improver]]"]
---

# Tokens, embeddings, vectors, matrices

A token is an integer. Its embedding is a row of a learned matrix. Matrices transform the vector; the unembedding turns it back into scores for the next token.

**Source:** [chat](https://claude.ai/chat/c57db461-65d1-43d5-9fd0-0211a295440a) · **Learned:** 2026-05-14 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    T["'cat'"] --> ID["token id 4891<br/>(an integer)"]
    ID -->|"row 4891 of E (50,000 × 768)"| V["768-number vector"]
    V -->|"× W (768 × 768), many layers"| V2["contextual vector"]
    V2 -->|"× U (768 × 50,000)"| L["50,000 logits"]
    L -->|softmax| N["next token: 'sat'"]
```

## Primitives

| # | Primitive | Fact or convention | Concrete picture |
|---|---|---|---|
| 1 | Vector = ordered list of numbers; dimension = its length | fact | (3, 4): an arrow, length 5 |
| 2 | Matrix = grid; read as a transformation or a table of relationships | fact | `[[2,0],[0,1]]` stretches x by 2 |
| 3 | Av = w: a matrix acts on a vector | fact | input → machine → output |
| 4 | Embedding values are learned, not hand-made | convention (training) | random start, tuned by backprop |

## How it's built

1. Text → token ids (integers). A token alone has no geometry; it's a pointer.
2. Lookup: row of the embedding matrix → a vector. Now it has direction and neighbours ("king" near "queen").
3. Transformer layers multiply by learned weight matrices. Stack a sentence's vectors → a tokens × 768 matrix.
4. Unembedding (768 × vocab) → logits → softmax → next token.

## Watch-outs

- A matrix has no single direction. Its output direction depends on the input.
- It does have special directions: eigenvectors, scaled but not rotated.
- "768" = the length of each embedding vector.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Transformers]] · [[Transformer attention]] · [[Embeddings API vs prompt improver]]
