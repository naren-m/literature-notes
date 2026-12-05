---
title: "sin cos tan"
date: 2026-12-05
type: research
category: "Research/Mathematics"
tags: ["mathematics", "trigonometry", "unit-circle"]
status: draft
source: "Research capture from a Claude session, learned 2026-08-17; inbox issue naren-m/literature-notes#32"
related: ["[[Pythagorean Theorem]]", "[[Bhuja koti karani nyayam]]", "[[Ramanujan's 1/π series, Level 0]]"]
---

# sin cos tan

Lean a 1 m ladder on a wall at angle θ: sin θ is how high it reaches, cos θ is how far the foot sticks out. The unit circle is every position of the ladder's tip.

**Source:** [chat](https://claude.ai/chat/41660b59-08ba-481d-a830-78a56f23ed4b) + interactive unit-circle HTML · **Learned:** 2026-08-17 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    O(("origin")) -->|"ladder, length 1, angle θ"| P(("tip = (cos θ, sin θ)"))
    O -->|"cos θ = how far out"| X(("(cos θ, 0)"))
    X -->|"sin θ = how high"| P
```

## The problem (design brief)

SOHCAHTOA works only up to 90°. There is no "opposite side" for 150°. Need a definition that works for every angle.

## How it's built

1. **Naive:** triangle ratios → **breaks:** past 90° → **fix:** put a point on a radius-1 circle; cos θ = x, sin θ = y. *(forced: hypotenuse = 1, so ratio = length)*
2. tan θ = y/x = slope of the radius. Undefined at 90° (x = 0). Also the length cut on the vertical tangent line at (1, 0), hence the name.
3. Signs are free: cos < 0 in quadrant II because x < 0 there.
4. sin²θ + cos²θ = 1 is just the circle x² + y² = 1.

## Watch-outs

- The point is (cos θ, sin θ), not (sin, cos). x first.
- Coordinates and "walking one unit" didn't click. The ladder did.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Pythagorean Theorem]] · [[Bhuja koti karani nyayam]] · [[Ramanujan's 1/π series, Level 0]]
