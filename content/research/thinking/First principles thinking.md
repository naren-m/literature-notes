---
title: "First principles thinking"
date: 2026-12-05
type: research
category: "Research/Thinking"
tags: ["thinking", "first-principles", "reasoning"]
status: draft
source: "Research capture from a Claude session, learned 2026-03-06; inbox issue naren-m/literature-notes#43"
related: ["[[Sutra]]", "[[Naren]]", "[[How I learn]]"]
---

# First principles thinking

Strip assumptions until only facts that can't be reduced remain, then reason up. The opposite of reasoning by analogy.

**Source:** [chat 1](https://claude.ai/chat/44c2b4cf-047d-41fe-a870-e0c877b15464) · [chat 2: does the viral prompt work?](https://claude.ai/chat/38f4f257-396b-4af7-820f-1b7c3fb63f2d) · **Learned:** 2026-03-06 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    P[problem] --> A["list assumptions"]
    A --> F["keep only what must be true"]
    F --> B["rebuild a solution from those"]
    P -.->|"by analogy: 'how it's always done'"| X["convention-bound answer"]
```

## Primitives

| # | Primitive | Fact or convention |
|---|---|---|
| 1 | Aristotle: a first principle can't be deduced from anything else | definition |
| 2 | Most daily decisions use analogy, and that's fine | observation |

## Example

- Batteries at ~$600/kWh. Raw materials (cobalt, nickel, lithium, carbon) at ~$80/kWh. The gap was supply chain and manufacturing, not physics.

## Does a "first principles" prompt help? (chat 2)

- Step-back prompting (reduce to core principles before reasoning) measurably helps: Google DeepMind, ICLR 2024.
- Persona prompts ("you are a first-principles strategist") don't reliably improve accuracy (Wharton study; a 162-persona study).
- The viral Musk/Grok template is a fan creation, not official.
- Proposed: a light always-on default (flag assumptions vs facts, label confidence) + a full version as an on-demand skill for big decisions.

## Watch-outs

- Effortful. Worth it for novel problems or when conventional answers look wrong.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Sutra]] · [[Naren]] · [[How I learn]]
