# AgentForge — Product Spec, Architecture & Build Plan

## 1. Product Overview

**AgentForge** is an **Autonomous Enterprise Support Triage & Action Workbench** built around modern enterprise agentic patterns and integrated with **Salesforce CRM**.

### The Problem
Enterprise B2B support teams handle high volumes of complex cases—billing disputes, goodwill credit requests, SLA breach escalations, and account entitlement queries. Support engineers spend significant time manually:
- Looking up customer tiers and SLA entitlements in Salesforce CRM
- Reading internal policy documentation to verify refund or escalation rules
- Drafting policy-compliant replies and updating CRM records

Generic LLM chatbots fail in this environment because they hallucinate policies, cannot safely mutate CRM records without deterministic guardrails, lack real-time visibility into their reasoning, and cannot prove reliability before customer deployment.

### The Solution
AgentForge treats the LLM as one component inside a deterministic, auditable software system:
- **Trust Layer (PII Protection):** Redacts sensitive customer details (emails, phone numbers, account IDs) before sending context to an external LLM.
- **Topic-Routed Reasoning Loop:** Classifies each ticket into a defined Topic, retrieves relevant internal policy excerpts with citations (RAG), and invokes deterministic tools.
- **Hybrid Guardrails & Human-in-the-Loop (HITL):** Hard business rules (such as credit thresholds) live in deterministic code, not prompts. Low-risk actions within policy can auto-approve; higher-risk actions pause in `AWAITING_APPROVAL` for a human operator.
- **Real-Time Observability:** Streams each reasoning step live to a React + TypeScript Operator Console via Server-Sent Events (SSE).
- **Real Salesforce Integration:** Syncs `Account` and `Case` records with a Salesforce Developer Edition org, executes approved updates via Salesforce APIs and custom **Apex** (`@InvocableMethod` + `@RestResource`), and includes a native **Agentforce** counterpart using the same Apex action.
- **Automated Evaluation Suite:** Runs golden test scenarios and adversarial prompt-injection tests to measure topic accuracy, tool selection, citation grounding, and guardrail compliance.

---

## 2. Scope: MVP vs. Optional Extensions

### MVP (Core Deliverable)
1. **Stateful Case Workflow & Database:** Relational schema for accounts, cases, agent runs, tool call traces, and approval decisions with an explicit state machine.
2. **Deterministic Business Tools:** Policy-checked functions for account/SLA lookup, credit eligibility calculation, and response drafting.
3. **Agent Orchestrator & Trust Layer:** PII redaction, topic classification, policy RAG with citations, tool-calling loop with step limits, and deterministic approval gates.
4. **GraphQL API + SSE Streaming:** Strawberry GraphQL schema for nested case/trace queries and approval mutations, plus SSE for live step-by-step reasoning traces.
5. **Operator Console (React + TypeScript):** Case queue, live reasoning timeline, citation viewer, and one-click Approve/Reject workflow.
6. **Automated Evaluation & Security Harness:** Curated golden dataset (including prompt-injection cases) scoring accuracy and guardrail pass rates, viewable in the UI.
7. **Salesforce CRM, Apex & Agentforce Layer:** OAuth 2.0 integration with a Salesforce Developer Edition org, custom Apex class with unit tests, and a matching native Agentforce agent.
8. **Containerised Deployment & CI:** Dockerfiles, automated tests in GitHub Actions, and a live hosted demo.

### Optional Post-MVP Extensions
- Event-driven ingestion via Salesforce Platform Events / webhooks
- Multi-model comparison toggle for latency and evaluation benchmarks
- Role-Based Access Control (Analyst vs. Manager approval tiers)

---

## 3. System Architecture

```text
+-------------------------------------------------------------------+
|               Operator Console (React + TypeScript)               |
|  - Case Queue & Approval Flow    - Live Reasoning Trace (SSE)     |
|  - GraphQL Queries/Mutations     - Eval Dashboard                 |
+----------------------+-----------------------+--------------------+
                       | GraphQL (HTTP)        | SSE (Live Stream)
                       v                       v
+-------------------------------------------------------------------+
|              AgentForge Backend (Python + FastAPI)                |
|  +-----------------------+    +--------------------------------+  |
|  | Strawberry GraphQL    |    | Agent Orchestrator (ReAct)     |  |
|  | + REST/SSE Endpoints  |    | - Trust Layer (PII Redaction)  |  |
|  +-----------+-----------+    | - Topic Router & Policy RAG    |  |
|              |                | - Deterministic Guardrails     |  |
|              v                | - Tool Registry & Eval Runner  |  |
|  +-----------------------+    +---------------+----------------+  |
|  | SQL Database          |                    |                   |
|  | (SQLite -> Postgres)  |                    | OAuth 2.0 / HTTPS |
|  +-----------------------+                    v                   |
+---------------------------------------+---------------------------+
                                        |
                                        v
+-------------------------------------------------------------------+
|             Salesforce Developer Edition Org (Cloud)              |
|  - Standard Objects: Account, Contact, Case                       |
|  - Salesforce REST & GraphQL APIs                                 |
|  - Custom Apex (@InvocableMethod + @RestResource + Unit Tests)    |
|  - Native Agentforce Agent using the same Apex Action             |
+-------------------------------------------------------------------+
```

### Technology Stack
| Layer | Technology | Role |
|---|---|---|
| Backend API & Orchestration | Python 3.14, FastAPI, Pydantic Settings | Async API, agent loop, deterministic tools, SSE streaming |
| GraphQL | Strawberry GraphQL | Typed queries for nested cases/traces and approval mutations |
| Database | SQLAlchemy, SQLite (local dev) -> PostgreSQL | Persistent case state, audit logs, approval history, eval runs |
| LLM | Google Gemini API (`google-genai`) | Structured tool calling behind a swappable provider interface |
| Frontend | React, TypeScript, Vite | Operator console, live SSE trace viewer, HITL approval UI |
| Salesforce Platform | Salesforce Developer Org, REST/GraphQL APIs, Apex, Agentforce | Live CRM integration, invocable Apex logic, native Agentforce comparison |
| Testing & Quality | Pytest, Vitest, Apex Unit Tests, Ruff, GitHub Actions | Unit, integration, guardrail, and LLM regression evaluation |

---

## 4. Phased Build Roadmap

| Phase | Focus | Key Deliverable |
|---|---|---|
| **Phase 0** | Foundations & Domain Design | Monorepo structure, typed config, case workflow state machine, health API & initial tests |
| **Phase 1** | Database & Deterministic Tools | Relational models, seed data, deterministic credit/SLA tools, unit & API tests |
| **Phase 2** | Agent Core & Trust Layer | PII redaction, policy RAG with citations, Gemini tool-calling loop, HITL guardrail gate |
| **Phase 3** | GraphQL & Real-Time Streaming | Strawberry GraphQL schema (`/graphql`) and live SSE reasoning trace stream |
| **Phase 4** | React + TypeScript Console | Typed Operator Console with case queue, live SSE timeline, and Approve/Reject actions |
| **Phase 5** | Automated Evals & Security | Golden test suite, prompt-injection tests, regression runner & Eval Dashboard |
| **Phase 6** | Salesforce, Apex & Agentforce | OAuth 2.0 CRM sync, custom Apex `@InvocableMethod` + tests, native Agentforce agent |
| **Phase 7** | Deployment & Polish | Dockerfiles, CI pipeline, live demo deployment, and complete documentation |

---

## 5. Repository Structure

```text
agent-forge/
├── backend/       # FastAPI, Strawberry GraphQL, SQLAlchemy, Agent Orchestrator, Pytest
├── frontend/      # React + TypeScript Operator Console (Phase 4)
├── salesforce/    # Salesforce DX metadata, Apex classes & unit tests (Phase 6)
├── docs/          # Architecture spec, roadmap, and engineering decision log
├── .env.example   # Safe environment variable template (no secrets)
└── README.md      # Project overview and quickstart
```
