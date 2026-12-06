<div align="center">

# Younes Belarbi

**Applied Agentic AI · Forward-Deployed Systems · Enterprise IT Operations**

Building governed, production-minded automation that sits cleanly inside real operational workflows, combining **Python**, **MCP**, **n8n**, **PowerShell**, and **human-in-the-loop controls**.

<p>
  <a href="https://younsport.netlify.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-younsport.netlify.app-1E293B?style=flat-square&logo=netlify&logoColor=white"></a>
  <a href="#featured-systems"><img alt="Featured Systems" src="https://img.shields.io/badge/Focus-Governed_Agentic_AI-4F46E5?style=flat-square"></a>
  <a href="#selected-operational-impact"><img alt="Operational Impact" src="https://img.shields.io/badge/ITSM_&_Ops-Production_Impact-059669?style=flat-square"></a>
  <a href="#currently-deepening-fde--systems-track"><img alt="FDE Track" src="https://img.shields.io/badge/Track-Forward_Deployed_AI-D97706?style=flat-square"></a>
</p>

</div>

---

## Selected Operational Impact

| Initiative | Context | Architecture & Tooling | Measured Result |
| :--- | :--- | :--- | :--- |
| **ITSM Triage Acceleration** | Major Enterprise Account (`16,000+` users, `150+` apps) | Local `Python + SQLite FTS5 + BM25` diagnostic engine indexing `360+` runbooks with one-click ServiceNow prefilling | Incident qualification reduced from **7 to 15 min down to ~3 min** |
| **Distributed Delivery Automation** | UK Software Studio (NDA, `20+` contributors across EMEA, NA, APAC) | Cross-timezone `n8n` workflows, webhooks, structured prompts, and Obsidian SOPs | Delivery cycles cut from **2 months down to 3 to 5 days** (AI + lead dev) |

---

## Featured Systems

### 1. [support-workflow-studio](https://github.com/Younsko/support-workflow-studio) · Governed Agentic ITSM & Support Runtime
An open-source studio (`Python / FastAPI` + `React / TypeScript`) for designing, running, and auditing support automation workflows from ticket intake to human-approved publication.

- **Bounded Visual Canvas & Versioning:** Configurable nodes, immutable workflow version binding, local idempotency keys, and persisted stage timing.
- **Multi-Lane Support Orchestration:** N1 to N3+ triage, specialist investigation lanes, an architect/critic revision loop with a deterministic quality gate (`score >= 9/10`), and independent verification backed by evidence.
- **Pluggable Models & Knowledge:** Works in deterministic offline Demo mode, local `Ollama`, or `OpenAI / Anthropic` compatible APIs; connects read-only Jira/ServiceNow REST APIs and scope-limited Confluence/local runbooks with explicit consent.
- **Enterprise Governance:** Workspace-scoped `SQLite` / `PostgreSQL` persistence, `HMAC`-pseudonymous approval audit logs, Docker Compose self-hosted setup, and strict separation between draft generation and external Jira publication.

### 2. [supportops-lab](https://github.com/Younsko/supportops-lab) · Reproducible Windows, AD & GLPI Engineering Lab
Hands-on IT Operations engineering lab built for reliable N1/N2 infrastructure automation.

- **Idempotent PowerShell Automation:** Tested with `Pester` to standardize recurring Windows and Active Directory operations without side effects.
- **Automated Audits:** `Python` CSV/JSON audit pipelines detecting orphaned accounts and SaaS license discrepancies before they turn into security or FinOps issues.

---

## Architecture & AI Governance Principles

```mermaid
flowchart LR
    T[Incoming Ticket] --> D[Deterministic Triage & Rules]
    D --> K[Permission-Aware Knowledge Search]
    K --> A[Agentic Draft + Evidence]
    A --> V{Quality Gate & Independent Check}
    V -- Revise --> A
    V -- Pass --> H[Human Approval]
    H --> P[Explicit Write to Jira / ServiceNow]
```

- **80% Deterministic, 20% Agentic:** Permissions, state transitions, routing rules, and data validation live in tested code rather than fragile prompts.
- **Human-in-the-Loop on Every Write:** Drafts, ticket updates, and external publications require explicit human approval; uncertain write outcomes are never retried blindly.
- **Evidence Over Guesswork:** Every AI proposal cites its source; missing context, low confidence, and operational limits are surfaced clearly.
- **Zero Shadow IT:** Scoped tokens, server-side secret isolation, PII discipline, and measurable ROI/MTTR/FCR before scaling.

---

## Currently Deepening (FDE & Systems Track)

| Pillar | Building & Practicing |
| :--- | :--- |
| **Durable Execution & Cloud** | Async `Python` (`FastAPI` + `Pydantic`), `Temporal` workflows (retries, idempotence), `PostgreSQL + pgvector`, `Docker`, CI/CD (`GitHub Actions`), `Azure` |
| **Raw Agentic Engineering** | Custom agent loops without magic abstractions, `LangGraph`, `Permission-Aware RAG (RBAC)`, custom `MCP` servers, streaming + HITL interfaces |
| **Evals & Agentic Security** | Golden datasets, `Evaluation-Driven Development (EDD)` in CI, `OpenTelemetry` tracing, indirect prompt-injection defense, immutable audit logs |

---

## Core Stack

<p>
  <strong>Agentic AI & Orchestration</strong><br/>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-111827?style=flat-square">
  <img alt="Antigravity" src="https://img.shields.io/badge/Antigravity-4F46E5?style=flat-square">
  <img alt="Claude Code" src="https://img.shields.io/badge/Claude_Code-D97706?style=flat-square">
  <img alt="Codex" src="https://img.shields.io/badge/Codex-059669?style=flat-square">
  <img alt="n8n" src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white">
</p>

<p>
  <strong>Backend, Data & Testing</strong><br/>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="SQLite FTS5" src="https://img.shields.io/badge/SQLite_FTS5_&_BM25-003B57?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="REST APIs" src="https://img.shields.io/badge/REST_APIs-1E293B?style=flat-square">
  <img alt="Pytest & Vitest" src="https://img.shields.io/badge/Pytest_&_Vitest-6E9F18?style=flat-square">
</p>

<p>
  <strong>IT Operations & Enterprise</strong><br/>
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell_&_Pester-5391FE?style=flat-square">
  <img alt="ServiceNow" src="https://img.shields.io/badge/ServiceNow-81B5A1?style=flat-square">
  <img alt="Jira" src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white">
  <img alt="M365 / Entra ID" src="https://img.shields.io/badge/M365_&_Entra_ID-0078D4?style=flat-square">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="TypeScript / React" src="https://img.shields.io/badge/TypeScript_&_React-3178C6?style=flat-square&logo=typescript&logoColor=white">
</p>
