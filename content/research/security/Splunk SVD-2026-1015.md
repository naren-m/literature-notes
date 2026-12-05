---
title: "Splunk SVD-2026-1015"
date: 2026-12-05
type: research
category: "Research/Security"
tags: ["security", "cve", "nodejs", "splunk", "parsing"]
status: draft
source: "Research capture from a Claude session, learned 2026-11-09; inbox issue naren-m/literature-notes#27"
related: ["[[Security Vulnerabilities]]"]
---

# Splunk SVD-2026-1015

Four CVEs, two bugs: a decoder that obeys untrusted input, and a checker and a doer that read the same string differently.

**Source:** [Splunk SVD-2026-1015](https://advisory.splunk.com/advisories/SVD-2026-1015), [Node.js Oct 2026 security releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases), [chat](https://claude.ai/chat/51b3d08f-91f5-4b2b-86b9-d3e75300bcac) · **Learned:** 2026-11-09 · **Mode:** chat (first principles)

## The picture

```mermaid
flowchart LR
    A[Attacker input] --> B{Bug class}
    B -->|1. decoder obeys input| C["Brotli OOB write<br/>CVE-2026-111497 → RCE"]
    B -->|2. checker ≠ doer| D["DNS NUL truncation<br/>CVE-2026-105482"]
    B -->|2. checker ≠ doer| E["TLS: fullwidth digits<br/>CVE-2026-105483"]
    B -->|2. checker ≠ doer| F["TLS: non-canonical IPv4<br/>CVE-2026-106069"]
```

## The problem (design brief)

Splunk bundles Node.js. Node shipped four CVEs in Oct 2026. The advisory doesn't explain the bugs; the Node release notes do.

## Primitives

| # | Primitive | Fact or convention | Concrete picture |
|---|---|---|---|
| 1 | Compressed data is instructions, not data ("copy 50 bytes from 2,000 back") | fact | the decoder runs a tiny program the sender wrote |
| 2 | C strings end at the first `\0`; JS strings store their length | fact | `attacker.example\0.trusted.corp` is two hostnames |
| 3 | TLS cert check must first decide: IP or name? | convention (spec) | IP → IP SANs; name → DNS SANs |
| 4 | One IPv4 address has many spellings (`0177.0.0.1`, `0x7f.0.0.1`, `2130706433`, `127.1`) | convention (BSD `inet_aton`) | strict parser says "not IP", loose parser connects |

## The four CVEs

1. **Brotli OOB write (CVE-2026-111497).** Decoder misses one length check → writes past its buffer → heap corruption → RCE. Runs *before* auth, because the body must be decoded first. CISA KEV, 27 Oct 2026. Bug is in Google's C Brotli, so Bun, Python, Envoy/Istio, .NET patched too. Fixed upstream Feb 2026, in Node Oct 2026: an 8-month supply-chain gap.
2. **DNS NUL (CVE-2026-105482).** JS `.endsWith('.trusted.corp')` passes; c-ares resolves `attacker.example`. Breaks SSRF allowlists. Fix: reject hostnames with `\0`.
3. **TLS fullwidth digits (CVE-2026-105483).** `１２７.０.０.１` looks like a name to the verifier; the network layer connects to the IP. Wrong SAN list checked.
4. **TLS non-canonical IPv4 (CVE-2026-106069).** Same gap, different spelling trick.

3 and 4 are MITM / identity bypass, not RCE.

## RCE (follow-up)

Remote Code Execution: someone on the network makes your process run their code, with its permissions.
- Remote: sending a request is enough. Code: anything, not one narrow capability. Execution: inside your process.
- Memory bug → RCE: overwrite a return address or function pointer with attacker-chosen bytes; the program jumps there.
- Ranking: DoS < info disclosure < auth bypass/MITM < privilege escalation < **RCE**. Unauthenticated RCE is the top.

## Where it shows up in my systems

- Splunk Enterprise 10.0 is in scope; 9.4 and 10.2+ are not. Check the image tag the SOK custom resources pin.
- Visual Exporter is vulnerable in all versions; upgrading Enterprise doesn't fix it. Disable or remove.
- In a pod, RCE means the service-account token and mounted Secrets.

## Key terms

- **SAN:** Subject Alternative Name, the list of names/IPs a cert is valid for.
- **SSRF:** making a server fetch a URL the attacker chose.
- **KEV:** CISA's Known Exploited Vulnerabilities catalog.

## Review

- [ ] Review 1: 2026-11-21
- [ ] Review 2: 2026-12-02


[[Security Vulnerabilities]]
