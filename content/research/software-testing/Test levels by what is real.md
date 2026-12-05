---
title: "Test levels by what is real"
date: 2026-12-05
type: research
category: "Research/Software Testing"
tags: ["testing", "software-engineering"]
status: draft
source: "Research capture from a Claude session, learned 2026-10-26; inbox issue naren-m/literature-notes#29"
related: ["[[Testing Pyramid]]", "[[Testing Principles]]"]
---

# Test levels by what is real

Test levels differ by how much of the system is real. More real = more realistic, slower, flakier.

**Source:** [chat](https://claude.ai/chat/0277ae9f-8f95-4cd8-a106-53fb31d746af) · **Learned:** 2026-10-26 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart TB
    E2E["E2E: whole deployed system, like a user"] --> I["Integration: my code + real DB / queue / service"]
    I --> M["Module: whole package via public API, outside faked"]
    M --> U["Unit: one function, everything else mocked"]
```

## Levels

| Level | What's real | Example |
|---|---|---|
| Unit | one function/class | `parse_verse_id("1.2.3")` returns the right tuple |
| Module (component) | a whole module, outside systems faked | retrieval module end to end with an in-memory index |
| Integration | separate real parts together | Flask endpoint writes to a real Postgres container |
| E2E | the deployed system | user flow through the UI |

## Watch-outs

- "Module test" isn't standardized; some teams mean unit test.
- Test pyramid: many unit, fewer module/integration, few E2E.
- Integration tests catch wiring: config, schema, auth, serialization, network.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Testing Pyramid]] · [[Testing Principles]]
