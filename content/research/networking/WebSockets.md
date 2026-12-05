---
title: "WebSockets"
date: 2026-12-05
type: research
category: "Research/Networking"
tags: ["networking", "websockets", "http", "tcp"]
status: draft
source: "Research capture from a Claude session, learned 2026-03-06; inbox issue naren-m/literature-notes#34"
related: ["[[systemdesign inbox]]"]
---

# WebSockets

HTTP only lets the client speak first. WebSockets borrow one HTTP request to say 'switch protocols', then keep the raw full-duplex TCP connection.

**Source:** [chat](https://claude.ai/chat/f59ad94b-50e1-4d1d-b0ea-7c4d9b5e4241) · **Learned:** 2026-03-06 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart TB
    IP["IP: packets, unreliable"] --> TCP["TCP: reliable ordered full-duplex byte stream<br/>(3-way handshake)"]
    TCP --> HTTP["HTTP: request → response, client always first"]
    HTTP -->|"Upgrade: websocket → 101 Switching Protocols"| WS["WebSocket frames: either side, any time"]
```

## The problem (design brief)

The server has news; the client hasn't asked. HTTP can't push.

## How it's built

1. **Naive:** polling → **breaks:** wasted requests, lag. Long-polling, SSE: workarounds, each with trade-offs.
2. **Fix:** open with an HTTP request carrying `Upgrade: websocket` and `Sec-WebSocket-Key`. Server answers `101 Switching Protocols` with `Sec-WebSocket-Accept` = SHA-1(key + a fixed GUID), base64. *(chosen: proves the server understood the upgrade)*
3. After 101, HTTP is gone. Same TCP connection, now framed messages both ways.
4. Frame: FIN bit, opcode (text, binary, ping, pong, close), mask bit, variable-length payload length. Client → server frames must be masked. *(chosen)*

## Many clients, one port

- A TCP connection is a 4-tuple: client IP, client port, server IP, server port. Same server port, different tuple per client.

## Where it shows up in my systems

- Same shape as streaming `kubectl logs -f` or cluster-health updates in Nexus Dashboard.

## Open questions

- [ ] Horizontal scaling: how does a broadcast reach clients connected to different replicas?

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[systemdesign inbox]]
