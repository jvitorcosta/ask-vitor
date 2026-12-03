# RFC 0001: Ask Vitor v2

| | |
|---|---|
| Author | Vitor (filled with Claude, one question at a time) |
| Status | **Draft** (Draft → In review → Approved → Superseded) |
| Created | 2026-12-03 |
| Reviewers | Vitor |
| Related | [design spec](../specs/2026-12-03-ask-vitor-v2-design.md), [phased plan](../plans/2026-12-03-ask-vitor-v2-phased-plan.md), [diagram](../diagrams/ask-vitor-v2-architecture.drawio.png) |

## About this template

The structure combines two public formats:

- HashiCorp's **PRD → RFC** pair. The PRD defines the problem: who has it, why it matters, and what counts as solved. The RFC proposes a solution. Sources: [PRD template](https://www.hashicorp.com/how-hashicorp-works/articles/prd-template), [RFC template](https://www.hashicorp.com/how-hashicorp-works/articles/rfc-template), [writing practices](https://www.hashicorp.com/how-hashicorp-works/articles/writing-practices-and-culture).
- Google's **design doc** sections: context and scope, goals and non-goals, design, alternatives considered, cross-cutting concerns. Source: [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/).

For a one-person project, both live in one file: Part 1 is the PRD and Part 2 is the RFC. Two rules come from the sources:

- Write the problem before the solution.
- Write the summary last.

How we fill it: Claude asks one question at a time and Vitor answers. Each answer goes into its section. Sections marked `⏳ Q<n>` are still open. Sections marked `📝 draft from spec` hold text taken from the spec that Vitor still has to confirm or change. Once every section is filled, the phased plan is revised to match this RFC.

---

## Summary

⏳ Written last, in 3 to 5 sentences: the problem, the proposal and the expected outcome.

---

# Part 1: Problem (PRD)

## 1. Background

⏳ Q1. What is Ask Vitor today (v1), why did you build it, and what happened after it shipped?

## 2. Problem statement

⏳ Q2. Which problem, in one or two sentences, makes v1 not enough?

## 3. Users and personas

⏳ Q3. Who uses or reads this, and what does each of them want from it? Candidate personas:

- A recruiter or hiring manager on the site
- A technical interviewer who opens the repo
- An MCP client or agent
- Vitor, as a learner

## 4. Why now

⏳ Q4. Why work on this now rather than later? For example the job search, an interview timeline, or the learning plan.

## 5. Requirements

HashiCorp's rule applies: no priority labels, because everything listed here is required for this phase. Whatever is not required goes to Non-goals.

⏳ Q5. Requirements in user terms, with no technology named.

| # | Requirement | Persona | Source |
|---|---|---|---|
| R1 | | | |

## 6. Success metrics

⏳ Q6. How you'll know it worked, including at least one outcome beyond the product itself, such as an interview where you used it or a post that drew responses.

| Metric | Target | Measured by |
|---|---|---|
| | | |

## 7. Non-goals

⏳ Q7. What could reasonably be a goal but is deliberately left out. 📝 Draft from the spec, for you to confirm:

- Multi-user accounts or auth
- Fine-tuning a model
- A paid vector database or GPU hosting
- Over $5 a month in spend

---

# Part 2: Solution (RFC)

## 8. Context and scope

📝 Draft from the spec, for you to confirm. Today's system:

- A FastAPI service with a static context provider.
- Local Ollama `qwen2.5:1.5b`.
- A 28-question eval.

The v2 scope:

- Orchestration with LangGraph.
- Hosted models.
- Real RAG.
- Evals as a CI gate.
- Guardrails.
- A Cloud Run deploy.
- An MCP server.

Out of scope: the site's own repo, apart from the `ask_api` URL.

## 9. Proposed design

📝 Points to the spec instead of repeating it: [architecture](../specs/2026-12-03-ask-vitor-v2-design.md) and the [diagram](../diagrams/ask-vitor-v2-architecture.drawio.png).

⏳ Q8. After reading the diagram, what in the flow surprises you or seems unnecessary?

## 10. Alternatives considered

📝 Draft from the spec's decision log, for you to confirm or challenge:

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Hosting | Cloud Run | Vercel, Fly.io | Python size limit; free blue-green through revisions |
| Vector DB | Qdrant Cloud free | pgvector (Neon), Chroma | Native hybrid search and RRF; managed free tier |
| Orchestration | LangGraph | Plain Python, LlamaIndex | Explicit graph, LangSmith integration, interview value |
| First model | Groq / Gemini free | Haiku from day 1 | $0 until the evals justify paying |
| Judge | Gemini (another model family) | Same model as the generator | Avoids self-preference bias |

⏳ Q9. Is there an alternative you wanted to try that isn't in this table?

## 11. Cross-cutting concerns

| Concern | Status |
|---|---|
| Security (prompt injection, secrets, never-share list) | 📝 Spec "Guardrails" section |
| Privacy (which personal data the corpus holds) | ⏳ Q10 |
| Cost and limits | 📝 Spec cost table: about $0.10 to $0.30 a month, $5 hard cap |
| Observability | 📝 LangSmith traces, cost per run |
| Reliability (cold start, free-tier limits) | 📝 Router fallback, "waking up" text |
| Accessibility and language (EN/PT) | ⏳ Q11 |

## 12. Rollout and milestones

📝 The [phased plan](../plans/2026-12-03-ask-vitor-v2-phased-plan.md), phases 0–8. It is revised from this RFC once Part 1 is filled.

## 13. Open questions

- The PRs #4/#5 decision (spec "Open PRs" section, recommendation A).
- The Groq model and the τ value, both decided by evals.

## 14. Decision record

| Date | Decision | By |
|---|---|---|
| 2026-12-03 | Adopt this PRD+RFC format as the reference | Vitor |
