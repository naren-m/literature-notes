---
title: "Ramanujan's 1/π series, Level 0"
date: 2026-12-05
type: research
category: "Research/Mathematics"
tags: ["mathematics", "pi", "ramanujan", "series", "calculus"]
status: draft
source: "Research capture from a Claude session, learned 2026-09-20; inbox issue naren-m/literature-notes#31"
related: ["[[sin cos tan]]", "[[Pythagorean Theorem]]"]
---

# Ramanujan's 1/π series, Level 0

Measure a quarter circle twice, once by geometry (π/2) and once by calculus; expand the integrand; π falls out as a series. Ramanujan's is the same machine at a special point.

**Source:** [chat](https://claude.ai/chat/9a0bbe05-0896-4c08-b3d6-5708eff493c9) · **Learned:** 2026-09-20 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    G["Geometry: quarter arc = π/2"] --> EQ["π/2 = ∫₀¹ dx/√(1−x²)"]
    C["Calculus: arc length of y=√(1−x²)"] --> EQ
    EQ --> B["Binomial series of (1−x²)^(−1/2)"]
    B --> S["π = 2 Σ C(2n,n) / (4ⁿ(2n+1))<br/>slow: error ~ 1/√N"]
    S --> K["Generalize: elliptic integral K(k)"]
    K --> R["Ramanujan: evaluate at a singular modulus (N=58)<br/>8 digits per term"]
```

## The formula (corrected)

1/π = (2√2/9801) Σ (4n)! (1103 + 26390n) / ((n!)⁴ 396⁴ⁿ). The poster version was missing the (1103 + 26390n) term.

## Level 0, step by step

1. π = circumference / diameter, constant for all circles (Euclid, similarity). Radian = arc length on the unit circle, so a quarter turn = π/2. *(fact)*
2. Same arc by calculus: ds = dx/√(1−x²), so π/2 = ∫₀¹ dx/√(1−x²). Two routes, one length; they must agree. *(forced)*
3. Generalized binomial theorem: 1/√(1−x²) = Σ C(2n,n)/4ⁿ · x²ⁿ. All coefficients positive.
4. Integrate term by term (monotone convergence): π = 2 Σ C(2n,n) / (4ⁿ(2n+1)).
5. Check: 2.000, 2.333, 2.483, 2.573, 2.633… Crawls. Error ~ 1/√N.

## How Ramanujan's version is built

- Circle → ellipse-like curve: K(k) = (π/2)·₂F₁(½,½;1;k²). Same binomial machinery at a general k.
- Legendre's relation EK' + E'K − KK' = π/2 is what makes π come out exactly.
- At singular moduli (K'/K = √N), complex multiplication makes everything algebraic.
- Two pieces (K and its derivative) → the linear term (1103 + 26390n).
- (4n)!/(n!)⁴ comes from Ramanujan's signature-4 theory, ₂F₁(¼,¾;1;z).
- 396 and 9801 = 99² come from N = 58.

## Watch-outs

- "First principles" here bottoms out in modular forms and class field theory. Full rigor: Borwein brothers, 1987.

## Open questions

- [ ] Work the N = 58 modular equation numerically and watch 396, 9801, 1103, 26390 fall out.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[sin cos tan]] · [[Pythagorean Theorem]]
