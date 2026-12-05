---
title: "Precipitation"
date: 2026-12-05
type: research
category: "Research/Science"
tags: ["science", "weather", "physics"]
status: draft
source: "Research capture from a Claude session, learned 2026-02-07; inbox issue naren-m/literature-notes#36"
related: []
---

# Precipitation

Rain is a chain: evaporation, rising air cools by expanding, saturation, condensation on nuclei, and droplets growing ~1000× until gravity wins.

**Source:** [chat](https://claude.ai/chat/df022af5-8ab5-4573-8a5f-6582ca23c78b) · **Learned:** 2026-02-07 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    E["Evaporation<br/>fast molecules escape"] --> R["Moist air rises<br/>(lighter: H₂O 18 vs N₂ 28)"]
    R --> C["Expands → cools<br/>~9.8 °C/km"]
    C --> D["Dew point: saturated"]
    D --> N["Condenses on nuclei<br/>(dust, salt)"]
    N --> CL["Cloud droplets ~10 µm<br/>held up by updrafts"]
    CL --> G["Grow to 1–5 mm<br/>collision-coalescence"]
    G --> P[falls]
```

## Primitives

| # | Primitive | Fact or convention | Concrete picture |
|---|---|---|---|
| 1 | Molecules have a spread of energies (Maxwell–Boltzmann) | fact | the fastest ones escape the liquid |
| 2 | Water vapour is lighter than dry air | fact | moist air floats up |
| 3 | Expanding gas cools (1st law) | fact | ~9.8 °C per km, dry air |
| 4 | Air's vapour capacity drops ~exponentially with temperature (Clausius–Clapeyron) | fact | cool it enough → 100% RH |
| 5 | A droplet forms far more easily on a particle | fact | nuclei lower the surface-energy barrier |

## How it's built

1. Warm → evaporation. 2. Buoyant → rises. 3. Rises → expands → cools. 4. Cools to dew point → saturated. 5. Condenses on nuclei → cloud. 6. Droplets grow ~10 µm → 1–5 mm; bigger ones fall faster and sweep up smaller ones.

## Key terms

- **Dew point:** temperature where the air is saturated.
- **Condensation nuclei:** tiny particles droplets form on.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02
