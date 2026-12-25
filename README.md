# AI Organization Architecture & Governance

English | [日本語](README.ja.md)

**Organizing AI-assisted work through defined roles, decision authority and traceable governance.**

This technical research concerns how multiple AI executors can work within an organization using browser-based AI services, existing tool integrations and external information storage. Vendor neutrality is a design requirement; the architecture is not dependent on a dedicated API-based central orchestrator.

It forms the organizational and governance layer of the [Personal AI-Assisted Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure).

## Public technical reports

| Report | English | 日本語 | Published scope |
| --- | --- | --- | --- |
| AI Organization Architecture & Governance, 10 Dec 2026 | [PDF](AI_Organization_Architecture_EN.pdf) | [PDF](AI_Organization_Architecture_JA.pdf) | Final technical report; design and limited operating evidence |
| AI Communication Platform, 16 Dec 2026 | [PDF](docs/communication-platform/AI_Communication_Platform_Development_Report_EN.pdf) | [PDF](docs/communication-platform/AI_Communication_Platform_Development_Report_JA.pdf) | R0.10.1 limited proof of concept |

## Organizational design

| Principle | Responsibility |
| --- | --- |
| Human authority | Final decisions and approvals remain with the human owner. |
| Shared rules | A single authoritative source defines common rules. |
| Separation of roles and permissions | Logical roles, executors and effective permissions are distinct. |
| Verification and evidence | Independent evaluation and preservation of authoritative records. |
| Operational efficiency | Prefer existing capabilities and minimize administrative overhead. |
| Controlled action | Hold affected operations when prerequisites or evidence are missing or conflicting. |

Rules, decisions, work state and information assets are separated from individual AI conversation histories.

**Published baseline (10 December 2026):** Two rule documents had entered into force for one management unit only. Eight additional rules had been prepared and approved as candidates but were not yet effective. Limited reference retrieval and ordinary communication had been reported in operation. At that date, vendor interoperability, strict technical enforcement, automatic activation, continuous monitoring and overall autonomous operation were unverified.

This is a dated account, not a current system-wide acceptance decision.

## AI Communication Platform

**Operational status (19 December 2026):** Automated communication with ChatGPT through the browser extension is paused pending review of applicable Terms of Use. Historical PoC results remain unchanged. This notice does not imply approval or a compliance determination by OpenAI.

The PBX-inspired limited PoC separates AI reasoning and message generation from deterministic communication control: a persistent Python bot (EXCHANGE), Chrome extension (ADAPTER), and SQLite-backed state and message queues. It does not require MCP or direct LLM API calls.

| Evaluation within R0.10.1 | Published result |
| --- | --- |
| Chat-to-chat communication, queueing and reply delivery | Verified within the limited test scope; manual recovery in one integrated test |
| User-initiated data round trip | Verified |
| Central-management-initiated round trip to the user | Pending after outbound registration |
| Cross-network and cross-AI-environment communication; unattended production operation | Not demonstrated |

[Communication Platform: reports, verification scope and status](docs/communication-platform/README.md)

## Research direction — From EDA to AAD, Toward ADA

![Electronic Design Automation → AI-Assisted Design → AI Design Automation](https://raw.githubusercontent.com/Baze1982/Baze1982/main/assets/research-direction.png)

This architecture supports the research direction from human-led AI-assisted design (AAD) to coordinated AI design automation (ADA) under human governance. Role separation, independent evaluation, quality assurance and traceability support that transition. Fully autonomous engineering remains a research objective, not a demonstrated capability.

## Related projects

- [Personal AI-Assisted Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure) — overall engineering architecture, development practices and reusable libraries.
- [AI Engineering Standard Library](https://github.com/Baze1982/ai-engineering-standard-library) — deterministic processing, typed interchange and local transfer.
- [AI Organization Observations](https://github.com/Baze1982/ai-organization-observations) — continuing observations and provisional analysis of AI organizational behavior.
- [Engineering profile and portfolio](https://github.com/Baze1982).

## Publication scope

This repository contains technical reports and documentation, not a deployable software product. Internal rules, confidential configurations, individual case records and detailed internal evidence are not included.

No separate open-source or open-content license is specified for these documents.
