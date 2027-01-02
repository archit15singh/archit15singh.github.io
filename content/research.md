---
title: "Research"
description: "Four research programs: memory for AI agents, reliable agent systems, AI × security, and AI-native software engineering."
url: "/research/"
showToc: true
comments: false
hideMeta: true
tts: false
disableShare: true
ShowPostNavLinks: false
---

My work is organized around four questions: how agents remember, how they execute reliably, how they interact with security boundaries, and how they change software engineering. These links connect the articles to related code and talks.

For implementation details and repository links, see [Projects](/projects/).

## 1 · Memory for AI agents

Lorevell (formerly Memori), local knowledge, retrieval, continuity and evaluation.

- [Forging AI’s lasting memory](/posts/2024-01-01-ai-memory/)
- [Memori architecture](/posts/2026-03-24-memori-architecture/)
- [Memori recursive design](/posts/2026-04-10-memori-recursive-design/)
- Talk: [Memory is the Agent](/speaking/)
- Artifact: [Lorevell (formerly Memori)](/projects/#lorevell)
- Artifact: [Chronicle](/projects/#also-original)

## 2 · Reliable agent systems

[Afterclick](/projects/#afterclick) tests recovery after a booking timeout. [ProofBench](/projects/#proofbench) tests repair after verifier feedback. [ADL](/open-source/) tracks what happens after a maintainer reviews a patch.

Luffy, tool design, control planes, observability, failure modes.

- [Designing CLI tools for AI agents](/posts/2026-02-28-designing-cli-tools-for-ai-agents/)
- [Hard constraints belong in code](/posts/2026-03-23-hard-constraints-belong-in-code/)
- [Building Luffy](/posts/2026-07-31-luffy-pr-review-agent/)
- Artifact: [Luffy](/projects/#luffy)
- Artifact: [Idea Generator](/projects/#also-original)

## 3 · AI × security

Agent attacks, fraud, identity, social engineering, behavioral security.

The investigations below (status as of January 3, 2027) address execution behavior, false positives and argument handling in security tools. They sit alongside my writing on the browser’s role in granting access to data and devices.

- [The Browser Is the New Operating System](/posts/2026-10-07-the-browser-is-the-new-operating-system/) examines the browser as the capability broker for identity, data, devices, and isolation.
- [Open PR · Potential Proxy Execution Via SetupUGC](https://github.com/SigmaHQ/sigma/issues/6153) ([rule](https://github.com/SigmaHQ/sigma/pull/6152)). `setupugc.exe` as a signed LOLBin on Windows 10/11 and Server 2025.
- [Closed without merge · Exclude Kea DHCP from CAP_NET_RAW](https://github.com/elastic/detection-rules/pull/6468). The building block was firing on a legitimate `/usr/sbin/kea-dhcp4`.
- [Closed without merge · AWS discard_regex values with spaces](https://github.com/wazuh/wazuh/pull/37849). Unquoted Security Hub values split as extra arguments.

## 4 · AI-native software engineering

Coding agents, architecture, productivity, staff+ engineering, evaluation.

- [The AI-augmented developer playbook](/posts/2026-01-26-ai-augmented-developer-playbook/)
- [The Staff+ operating model](/posts/2026-08-30-the-staff-plus-operating-model/)
- Artifact: [Free Model Eval](/projects/#also-original)
- Artifact: [Sim Bangalore](/projects/#also-original)
