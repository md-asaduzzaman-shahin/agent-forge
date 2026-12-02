# AgentForge

**Autonomous Enterprise Support Triage & Action Workbench** — an AI-powered support operations platform integrated with **Salesforce CRM** and designed around enterprise agentic architecture (topic routing, policy-grounded RAG, PII redaction, deterministic guardrails, human-in-the-loop approvals, and automated evaluations).

> **Project Status:** Active development — currently in **Phase 0 (Foundations & Domain Design)**.

## What It Does
1. **Ingests B2B support cases** (synced with Salesforce CRM) and masks sensitive PII before any LLM call.
2. **Triages and reasons step-by-step** using internal policy documents (RAG with citations) and deterministic business tools.
3. **Enforces deterministic guardrails**—auto-approving low-risk actions within policy thresholds and pausing high-risk or high-value actions (e.g., goodwill credits >= $50) for **human-in-the-loop approval**.
4. **Streams live reasoning traces** via Server-Sent Events (SSE) to a React + TypeScript Operator Console powered by GraphQL.
5. **Executes approved actions back into Salesforce** via REST/GraphQL APIs and custom **Apex**, alongside an automated evaluation suite for accuracy and prompt-injection resilience.

## Tech Stack
- **Backend:** Python, FastAPI, Strawberry GraphQL, SQLAlchemy (SQLite -> PostgreSQL), SSE
- **AI / Agents:** Google Gemini API (tool calling, structured outputs), RAG, PII redaction, automated eval harness
- **Frontend:** React, TypeScript, Vite *(Phase 4)*
- **Salesforce:** Salesforce Developer Edition Org, OAuth 2.0, REST/GraphQL APIs, Apex (`@InvocableMethod` / `@RestResource`), Agentforce *(Phase 6)*

## Repository Layout
- `backend/` — FastAPI service, GraphQL API, agent orchestrator, and tests
- `frontend/` — React + TypeScript Operator Console *(coming in Phase 4)*
- `salesforce/` — Salesforce DX source, Apex classes, and Apex unit tests *(coming in Phase 6)*
- `docs/` — Detailed [Product Spec, Architecture & Build Plan](docs/project-plan.md) and [Engineering Decisions & Trade-offs](docs/decisions.md)

## Local Setup (Phase 0)
```powershell
Copy-Item .env.example .env
cd backend
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[dev]"
```

## Documentation
- [Detailed Product Plan & Phased Roadmap](docs/project-plan.md)
- [Engineering Decisions & Trade-offs](docs/decisions.md)
