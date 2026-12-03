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

Ask Vitor began as a way to learn LLM engineering by building something real, not as a product need. The method is project-based learning: you learn by building, not only by reading. The project follows the full lifecycle of a work project at a company:

- theory
- design
- implementation
- evaluation
- production infrastructure

The modern RAG architecture that AI Engineer roles ask for today runs through all of it.

The thing being built is a chatbot that answers questions about Vitor. It is embedded first in his site, jvitorcosta.github.io, which also serves as his blog. v1 proved the idea works locally, with a small local model and a static context, but nobody can reach it and it does not use real retrieval.

## 2. Problem statement

Visitors to Vitor's site have no quick way to ask about him: his career, his public projects, his hobbies. Today the answers are spread across pages or missing, and nothing answers in a conversation. Vitor also lacks a project that shows end to end the skills an AI Engineer is hired for, from RAG and evals through safety to production.

Ask Vitor v2 addresses both. It is an assistant that knows Vitor's public side well and gives clear, short answers that stay in scope. It runs safely in production on his site and is built the way a company project would be.

## 3. Users and personas

| Persona | Wants | Status |
|---|---|---|
| **Site visitor** (anyone who reads the site or blog) | To ask about Vitor and get a clear, short answer that stays in scope | Confirmed |
| **Vitor, as a learner** | One project that covers the full AI Engineer lifecycle, learned by building | Confirmed |
| **Recruiter or hiring manager** | To check his fit for a role quickly: stack, seniority, availability | Confirmed |
| **Technical interviewer reading the repo** | To see design decisions, evals and trade-offs, and how he works with AI | Confirmed |
| **MCP client or agent** | To query Vitor's profile as a tool | Confirmed |
| **Friends coming from Instagram** | Casual questions about hobbies and what he's up to, mostly in Portuguese, on a phone, inside Instagram's in-app browser | Confirmed |

## 4. Why now

Two reasons, both active now (Vitor, 2026-12-03):

- **Job search.** Vitor is applying for AI Engineer roles. Interviewers there ask about RAG, evals, guardrails and production LLM systems, and a live project he can point to and talk through is worth more than a list of courses.
- **Study plan.** The project is the hands-on side of his LLM study plan, so each phase gives him practice in a topic he is studying.

What this means for the plan: each phase should leave something he can show and talk about in an interview. A good working version on the site sooner beats a perfect one later.

## 5. Requirements

HashiCorp's rule applies: no priority labels, because everything listed here is required for this phase. Whatever is not required goes to Non-goals.

⏳ Q5. Requirements in user terms, with no technology named.

| # | Requirement | Persona | Source |
|---|---|---|---|
| R1 | Anyone on the site can open the chat and ask a question about Vitor, with no sign-in | Site visitor | Vitor, 2026-12-03 |
| R2 | Answers are clear and short, and stay inside the scope list below | Site visitor | Vitor, 2026-12-03 |
| R3 | Out-of-scope questions are declined politely, never answered | Site visitor | Vitor, 2026-12-03 |
| R4 | It never reveals private personal information, even when asked directly or tricked | Site visitor, Vitor | Vitor, 2026-12-03 |
| R5 | The knowledge it draws on is enriched beyond today's content, mainly hobbies and public parts of his personal life | Site visitor | Vitor, 2026-12-03 |
| R6 | The project covers the full lifecycle (theory, design, build, evaluation, production), done the way a company project is | Vitor as learner | Vitor, 2026-12-03 |
| R7 | The chat can be embedded in his own interfaces, starting with the github.io site | Site visitor | Vitor, 2026-12-03 |
| R8 | A recruiter can get his stack, seniority and how to contact him in one or two questions | Recruiter | Vitor, 2026-12-03 (persona); wording by Claude, to confirm |
| R9 | The repo explains its design decisions, eval results and trade-offs so a reader can follow them without running anything | Interviewer | Vitor, 2026-12-03 (persona); wording by Claude, to confirm |
| R10 | Agents can query the same knowledge through MCP, under the same scope and safety rules as the chat | MCP client | Vitor, 2026-12-03 |
| R11 | The chat works on a phone inside Instagram's in-app browser, and answers in the language of the question (PT or EN) | Friends via Instagram | Vitor, 2026-12-03 (persona); wording by Claude, to confirm |

**In scope** (Vitor, 2026-12-03):

- Professional career
- Public GitHub projects
- Hobbies
- Parts of his personal life he has made public
- Blog posts

**Never shared**: anything personal that isn't public. ⏳ Q10 will name the categories.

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
- Plan impact of R5: the phased plan has no content work yet. Enriching the knowledge base (hobbies, public personal life) and deciding where it lives (the site's `knowledge.json`, the blog, or both) needs a phase or a step of its own.

## 14. Decision record

| Date | Decision | By |
|---|---|---|
| 2026-12-03 | Adopt this PRD+RFC format as the reference | Vitor |
