---
title: "Sync vs async replication"
date: 2026-12-05
type: research
category: "Research/Distributed Systems"
tags: ["distributed-systems", "replication", "databases", "ddia"]
status: draft
source: "Research capture from a Claude session, learned 2026-10-01; inbox issue naren-m/literature-notes#30"
related: ["[[DesigningDistributedSystems]]"]
---

# Sync vs async replication

Does the leader wait for a follower before saying 'success'? Waiting buys durability and costs latency and availability.

**Source:** Designing Data-Intensive Applications (Kleppmann), quiz · [chat](https://claude.ai/chat/8d40b3d3-8e3f-4c86-9b99-6e345f3b575c) (voice) · **Learned:** 2026-10-01 · **Mode:** chat (first principles)

## The picture

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F as Follower
    Note over C,F: Synchronous
    C->>L: write
    L->>F: replicate
    F-->>L: ack
    L-->>C: success
    Note over C,F: Asynchronous
    C->>L: write
    L-->>C: success
    L->>F: replicate (later)
```

## The trade-off

- **Synchronous:** leader waits for at least one follower's ack. Gain: the write survives if the leader dies. Lose: latency; a slow or down follower blocks writes.
- **Asynchronous:** leader acks immediately, replicates in the background. Gain: fast, available. Lose: recent writes vanish if the leader fails before followers catch up.

## Watch-outs

- Not the same as hot vs cold standby. That is about failover readiness, not when the write is confirmed.

## Grill scorecard

- 🔴 Sync vs async replication: I answered "hot and cold standby", then "I don't know".
- ⚪ Key-range vs hash partitioning: asked, not answered (voice cut out).

## Open questions

- [ ] Answer it: what goes wrong with key-range partitioning, and how hash partitioning fixes it.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[DesigningDistributedSystems]]
