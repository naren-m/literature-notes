---
title: "Deadlock"
date: 2026-12-05
type: research
category: "Research/Operating Systems"
tags: ["operating-systems", "concurrency", "deadlock"]
status: draft
source: "Research capture from a Claude session, learned 2025-12-15; inbox issue naren-m/literature-notes#37"
related: []
---

# Deadlock

Deadlock needs all four Coffman conditions at once. Remove any one and it can't happen.

**Source:** [ByteByteGo: What is a deadlock?](https://bytebytego.com/guides/what-is-a-deadlock/) · [chat](https://claude.ai/chat/be721a33-bebc-4dec-88d7-d7912741c289) · **Learned:** 2025-12-15 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    A[Process A] -->|holds| R1[(Resource 1)]
    A -.->|waits for| R2[(Resource 2)]
    B[Process B] -->|holds| R2
    B -.->|waits for| R1
```

## The problem (design brief)

Resources are finite. Two writers on one thing → corruption. So we add locks. Locks can wait on each other forever.

## Primitives (Coffman conditions)

| # | Condition | Picture |
|---|---|---|
| 1 | Mutual exclusion | single-lane bridge |
| 2 | Hold and wait | holding one, grabbing for another |
| 3 | No preemption | no one can take it from you |
| 4 | Circular wait | A → B → C → A |

## How it's built (fixes)

| Strategy | Breaks |
|---|---|
| Global lock order (always 1 before 2) | circular wait |
| Timeouts, give up and retry | hold and wait |
| Banker's algorithm: grant only if the state stays safe | avoids unsafe states |
| Detect, pick a victim, roll it back, release its locks | recovery |

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02
