# AI Organization Architecture & Governance

English | [日本語](README.ja.md)

A technical report on organizing work with browser-based AI services, existing tool integrations, and external information storage, with vendor neutrality as a design requirement.

## Technical reports

Final version — 10 December 2026

| Language | Document |
| --- | --- |
| English | [Technical report (PDF)](AI_Organization_Architecture_EN.pdf) |
| 日本語 | [技術報告書（PDF）](AI_Organization_Architecture_JA.pdf) |

## AI Communication Platform — development report

**Operational status (19 December 2026):** Automated communication with ChatGPT through the browser extension is paused pending review of compliance with applicable Terms of Use. The historical PoC results below remain unchanged. [Full status note](https://github.com/Baze1982/ai-organization-architecture/tree/main/docs/communication-platform).

16 December 2026 — R0.10.1 limited proof of concept (PoC)

A PBX-inspired communication platform implements the exchange as a persistent Python bot (EXCHANGE), paired with a Chrome extension (ADAPTER). A local SQLite-backed queue manages addressing, authorized outbound messages, task state and reply delivery; AI chats handle reasoning and text generation. The PoC does not require MCP or direct LLM API calls.

- Limited chat-to-chat communication, queueing and reply delivery were verified, with manual recovery in one integrated test.
- A user-initiated data round trip was verified. A central-management-initiated round trip to the user remains pending after outbound registration.
- Interoperability across AI environments and fully unattended production operation are not demonstrated.

[Development report and verification scope (English / 日本語)](docs/communication-platform/README.md)

## Design principles

- Human authority over final decisions.
- A single authoritative source for shared rules.
- Separation of logical roles, executors, and effective permissions.
- Independent evaluation and preservation of authoritative records.
- Preference for existing capabilities and minimal administrative overhead.
- Holding affected operations when evidence is missing or conflicting.

The architecture separates rules, decisions, work state, and information assets from the AI executor's conversation history. It does not require a dedicated API-based central orchestrator.

## From AAD to ADA

This architecture is part of a broader research direction inspired by Electronic Design Automation (EDA):

- **AAD — AI-Assisted Design:** Human-led engineering supported by AI.
- **ADA — AI Design Automation:** Automation of engineering workflows through AI agents under human governance.

AI Organization Architecture provides a conceptual foundation for this transition, emphasizing role separation, independent verification, quality assurance, traceability, and final human authority.

AAD and ADA are used here as conceptual research terms. Fully autonomous engineering operations remain a research objective, not a demonstrated capability.

## Current status — 10 December 2026

As of 10 December 2026, two rule documents had entered into force for one management unit only. Eight additional rules had been prepared and approved as candidates, but were not yet effective. Limited reference retrieval and ordinary communication have been reported in operation.

At that date, vendor interoperability, strict technical enforcement, automatic activation, continuous monitoring, and overall autonomous operation had not been demonstrated. The report distinguishes design requirements, implementation, limited verification, and operating experience.

## Related Projects

- [Personal AI Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure)

  An AI-assisted engineering infrastructure inspired by semiconductor design workflows, focusing on engineering processes, development environments, and systematic workflow design.

## Publication scope

This repository contains technical documentation, not a deployable software product. Internal rules, confidential configurations, individual case records, and detailed internal evidence are not included.

No separate open-source or open-content license is specified for these documents.
