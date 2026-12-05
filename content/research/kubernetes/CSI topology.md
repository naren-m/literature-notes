---
title: "CSI topology"
date: 2026-12-05
type: research
category: "Research/Kubernetes"
tags: ["kubernetes", "csi", "storage", "scheduling"]
status: draft
source: "Research capture from a Claude session, learned 2026-10-09; inbox issue naren-m/literature-notes#28"
related: ["[[kubernetes]]"]
---

# CSI topology

Storage lives somewhere. Topology tells Kubernetes where, so a pod lands on a node that can reach its volume.

**Source:** [chat](https://claude.ai/chat/af08be10-14dd-4f8a-9e87-5e157884eb5d) (voice) · **Learned:** 2026-10-09 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart TB
    subgraph R1[Rack 1]
      N1[node-a] --- S1[(storage array 1)]
    end
    subgraph R2[Rack 2]
      N2[node-b] --- S2[(storage array 2)]
    end
    subgraph R3[Rack 3]
      N3[node-c] --- S3[(storage array 3)]
    end
    V["PV labelled topology: rack-2"] -.-> S2
    P[pod using PV] -->|scheduler| N2
```

## The problem (design brief)

A disk in zone A (or rack 1) can't attach to a pod scheduled in zone B (or rack 3). The scheduler needs to know where storage can be reached.

## Primitives

| # | Primitive | Fact or convention | Concrete picture |
|---|---|---|---|
| 1 | Storage is reachable only from some nodes | fact | a rack's array is wired only to that rack's servers |
| 2 | CSI = the standard plug for storage vendors into K8s | convention | a driver interface |
| 3 | Topology = labels for location (zone, region, rack) | convention | a label on each node and volume |

## How it's built

1. **Naive:** schedule the pod anywhere → **breaks:** volume can't attach → **fix:** the driver labels each volume with its topology; the scheduler places pods only on matching nodes. *(forced)*
2. **Naive:** create the volume first → **breaks:** it may land where the pod can't go → **fix:** delay binding until the pod's node is chosen. *(chosen)*

## Key terms

- **Zone:** an isolated cloud location in a region, own power and network (`us-west-1a`).
- **Rack:** a physical server rack; nodes in it share power and a switch, so they fail together.

## Where it shows up in my systems

- On-prem, no cloud: three racks, each with its own local array. The CSI driver tags a volume with a rack key; Kubernetes schedules its pods only into that rack.

## Open questions

- [ ] Asked for a diagram during voice; never got one. Draw the delayed-binding flow end to end.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[kubernetes]]
