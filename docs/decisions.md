# AgentForge — Engineering Decisions & Trade-offs

This log tracks the key architectural and technology decisions made throughout the project, along with alternatives considered and their trade-offs.

| Technology | What was built | Why it was chosen | Alternatives considered | Trade-offs |
|---|---|---|---|---|
| **Git & Monorepo Layout** | Single repository separating `backend/`, `frontend/`, `salesforce/`, and `docs/` with `.gitignore` and `.env.example` | Keeps Python backend, React/TypeScript UI, and Salesforce Apex metadata versioned together for atomic changes | Multi-repo (one repository per service/platform) | Simpler local workflow and cohesive history for a small team; larger organisations may split repositories for independent permissions and CI/CD pipelines |
| **FastAPI + Pydantic Settings** | Typed REST backend foundation with validated startup configuration | *(To be completed in Phase 0)* | Flask, Django, Express.js | *(To be completed in Phase 0)* |
