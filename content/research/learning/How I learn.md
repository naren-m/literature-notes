---
title: "How I learn"
date: 2026-12-05
type: research
category: "Research/Learning"
tags: ["learning", "ai-workflow", "claude", "retro", "teachme"]
status: draft
source: "Research capture from a Claude session, learned 2026-11-18; inbox issue naren-m/literature-notes#26"
related: ["[[Naren]]", "[[First principles thinking]]", "[[Persistent LLM wikis make synthesis compounding]]"]
---

# How I learn

I learn when I rebuild an idea myself, from a picture, as its inventor, and get tested on it. Reading a good explanation is not learning.

**Source:** retro over ~40 of my Claude chats, using [Matt Pocock's /retro skill](https://github.com/mattpocock/skills/blob/main/skills/engineering/retro/SKILL.md) · **Learned:** 2026-11-18 · **Mode:** chat

## The picture

```mermaid
flowchart LR
    S[Link / error / concept] --> H["/help-me-understand<br/>one pass"]
    H -->|want to own it| T["/teachme<br/>inventor's seat + picture first"]
    T --> G["grill round<br/>tree: green / amber / red"]
    G --> SL["/save-learning"]
    SL --> I[inbox issue]
    I --> C[daily compile → notes]
    G -.->|amber / red branches| R[review in 3 days, 2 weeks]
    R -.-> G
```

## The problem (design brief)

I ask for "first principles" all the time. 10+ chats: deadlocks, transformers, post-quantum crypto, WebSockets, trig, vectors, Ramanujan's 1/π series, Splunk CVEs.
The explanations were good. Very little stuck. Only 1 of 15 learning chats tested me, and no topic came back for review.

## What works for me

| # | Finding | Evidence |
|---|---|---|
| 1 | Concrete picture first. Formula last. | Trig: unit circle failed, 1 m ladder on a wall worked. RAG: code failed, filing cabinet worked. Vectors: "yes and no" until the "cat" walkthrough. |
| 2 | Bottom-up, one layer at a time. | WebSockets: TCP → HTTP → WS → frames. Ramanujan: "go deeper on Level 0". |
| 3 | My own systems are the best hook. | WebSockets via kubectl log streaming. Embeddings turned into Ramayanam issues. |
| 4 | An undefined word stops me. | "What is a zone? a rack?" (CSI). "What is RCE?" (Splunk). |
| 5 | Visual. | Kept asking for mermaid, an HTML visual, "a diagram" even in voice mode. |
| 6 | "As if I'm defining it." | Ramanujan: explain it as if I'm the one defining the formula. |

I teach my daughter with Socratic questions, but I ask Claude for explanations. Questioning works. Use it on me too.

## What got in the way (by severity)

1. 🔴 **One-way explanations.** In the one quiz (DDIA replication), the full answer came right after my first "I don't know".
2. 🔴 **Abstraction first.** Needed 2–3 extra rounds every time.
3. 🟡 **No return trips.** Deadlocks, AES, PQ crypto, WebSockets: one chat each. No follow-up on the July 2025 DP plan.
4. 🟡 **Too much in one reply.** Multi-level answers in one go; I had to steer.
5. 🟡 **Jargon not defined** on first use.
6. ⚪ **Voice loses the picture.**
7. ⚪ **Confident errors.** Wrong guess about a function signature; made-up links.

## How it's built (the fixes)

1. **Naive:** ask for a first-principles explanation → **breaks:** I nod and forget → **fix:** a check question after every layer, and I answer first. *(forced)*
2. **Naive:** "I don't know" → answer → **breaks:** no retrieval → **fix:** hint ladder: reframe, then analogy, then partial answer, then the answer. *(chosen)*
3. **Naive:** define it, then explain → **breaks:** definition doesn't land → **fix:** inventor's seat: design brief, naive try, show where it breaks, name and notation last. *(chosen)*
4. **Naive:** a diagram when it helps → **breaks:** I'm visual every time → **fix:** picture first, one diagram that grows each layer. *(chosen)*
5. **Naive:** recall questions at the end → **breaks:** shallow → **fix:** grill round (adapted from Pocock's /grill-me): topic as a tree, one question at a time, each branch walked down, vague answers rejected. *(chosen)*
6. **Naive:** learn once → **breaks:** it fades → **fix:** save to this inbox and review amber/red branches at 3 days and 2 weeks. *(forced)*

## The toolkit

- **/help-me-understand:** I bring a link, error or concept. One reply: one line + picture, the design brief, building blocks (fact / convention), how it was invented (forced / chosen), terms, what it means for my systems, one self-check.
- **/teachme:** a lesson, one layer per turn. Inventor's seat + picture first, check question after each layer, hint ladder, grill round, one-card summary, build-it exercise. `/teachme grill <topic>` = grill only.
- **/save-learning:** saves the session as an issue here.

## Key terms

- **Inventor's seat:** learn an idea by designing it yourself, from the problem it solves.
- **Forced vs chosen:** forced = the facts allow nothing else. Chosen = a convention; another choice would have worked.
- **Fact vs convention:** same split for the building blocks.
- **Hint ladder:** reframe → analogy → partial answer → full answer.
- **Grill:** a relentless interview, one question at a time, until each branch is solid or the gap is named.

## Watch-outs

- A clear explanation feels like understanding. It isn't, until I can produce the answer myself.
- Forced analogies are worse than none. Use my systems only when the match is faithful.

## Open questions

- [ ] Chats inside Claude Projects (Sanskrit expert, Ramayanam, AI Engineer path) weren't covered. Run the same retro inside them.

## Build-it exercise

- [ ] Run `/teachme Raft consensus` end to end, grill included, then `/save-learning`.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Naren]] · [[First principles thinking]] · [[Persistent LLM wikis make synthesis compounding]]
