# Younes Belarbi

**Applied Agentic AI · IT Operations & Automation · Product Engineering**

I build **governed, production-minded AI systems and operational tooling** that sit cleanly inside real workflows—combining **Python**, **MCP**, **n8n**, **PowerShell**, **TypeScript/React**, and **SQLite** with strict human-in-the-loop controls.

My focus is simple: use AI where it genuinely saves time (triage, synthesis, adaptation, structured extraction) while keeping deterministic code, clear data provenance, and human approval in charge of every critical decision.

---

### Selected Operational Impact

- **ITSM Triage Acceleration (Major Enterprise Account):** Built a local `Python + SQLite FTS5 + BM25` diagnostic engine indexing **360+ runbooks** with one-click ServiceNow prefilling, cutting incident qualification from **7–15 min down to ~3 min** across **150+ enterprise apps** and **16,000+ users**.
- **Distributed Delivery Automation (UK Software Studio, NDA):** Automated cross-timezone engineering and support workflows (`n8n`, webhooks, structured prompts, Obsidian SOPs) for **20+ contributors** across EMEA, North America, and APAC, reducing delivery cycles from **2 weeks down to 3–5 days**.

---

### Featured Public Projects

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| **[support-workflow-studio](https://github.com/Younsko/support-workflow-studio)** | Governed Agentic AI & ITSM | Connects Jira and ServiceNow REST APIs (read-only), deterministic quality gate, **24 unit tests**, and explicit human approval before publication. |
| **[mijoté](https://github.com/Younsko/mijote)** ([Live Demo](https://younsko.github.io/mijote/)) | Local-First AI Product & UX | Interactive 3D-clay kitchen & recipe assistant (`React 19`, `TypeScript`, `SQLite`, `Open Food Facts` API, optional server-side `Gemini` OCR/recipes) with strict provenance tracking and zero silent overwrites. |
| **[supportops-lab](https://github.com/Younsko/supportops-lab)** | IT Ops & Infrastructure Lab | Reproducible Windows / Active Directory / GLPI engineering lab with idempotent PowerShell scripts (`Pester` tests) and Python CSV/JSON audits for orphaned accounts and license discrepancies. |
| **[Minarah-Companion](https://github.com/Younsko/Minarah-Companion)** | Local-First Web App (PWA) | Offline-capable `TypeScript` companion with structured local persistence and clean, calm UI. |
| **[RUpload](https://github.com/Younsko/RUpload)** & **[DofusJob](https://github.com/Younsko/DofusJob)** | Open-Source Tooling & Algorithms | `TypeScript` bulk publishing CLI/tooling and `JavaScript` graph-based route planner with Leaflet & `Vitest` test suite. |

---

### How I Build with AI in Production

- **Deterministic core first:** Business rules, unit conversions, permissions, and state transitions live in tested code—not inside fragile prompts.
- **Human-in-the-loop by default:** OCR imports, ticket drafts, and catalog matches always go through an explicit validation step before mutating state.
- **Verified vs. estimated data:** Never invent brands, allergens, prices, or confidence—surface uncertainty clearly and separate confirmed facts from AI suggestions.
- **Zero secrets in the browser:** LLM and catalog integrations run behind a server proxy with graceful local fallbacks.

---

### Core Stack

- **AI & Agentic Workflows:** `MCP` · `Antigravity` · `Claude Code` · `Codex` · `Gemini API` · `n8n` · `Structured Outputs`
- **Backend, Ops & Scripting:** `Python` · `PowerShell (Pester)` · `Node.js` · `SQLite (FTS5 / WAL)` · `REST APIs` · `Docker`
- **Enterprise Platforms:** `ServiceNow` · `Jira` · `M365 / Entra ID` · `Active Directory` · `GLPI`
- **Frontend & Product:** `TypeScript` · `React` · `Vite` · `Tailwind CSS` · `Vitest` · `Playwright`
