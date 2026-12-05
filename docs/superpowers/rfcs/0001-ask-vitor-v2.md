# RFC 0001: Ask Vitor v2

| | |
|---|---|
| Author | Vitor (filled with Claude, one question at a time) |
| Status | **In review** (Draft → In review → Approved → Superseded) |
| Created | 2026-12-03 |
| Reviewers | Vitor |
| Related | [design spec](../specs/2026-12-03-ask-vitor-v2-design.md), [phased plan](../plans/2026-12-03-ask-vitor-v2-phased-plan.md), [C4 diagrams](../diagrams/ask-vitor-v2-c4.drawio) |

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

Visitors to Vitor's site have no quick way to learn about his career, his public projects or his hobbies. These visitors include recruiters, interviewers, and friends coming from Instagram. Vitor also needs one project that shows, end to end, the skills an AI Engineer is hired for.

Ask Vitor v2 is a chat assistant on his github.io site, also available over MCP. It answers in Portuguese or English, only from public sources, and declines anything outside that scope or on the never-share list. It is built like a company project: a LangGraph flow, hybrid RAG on Qdrant, evals with an LLM judge as a CI gate, guardrails, and a blue-green deploy on Cloud Run. It costs about $1 a month or less. Success means correct, safe answers on desktop and mobile, and a project Vitor can use and explain in interviews.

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

Requirements in user terms, with no technology named.

| # | Requirement | Persona | Source |
|---|---|---|---|
| R1 | Anyone on the site can open the chat and ask a question about Vitor, with no sign-in | Site visitor | Vitor, 2026-12-03 |
| R2 | Answers are clear and short, and stay inside the scope list below | Site visitor | Vitor, 2026-12-03 |
| R3 | Out-of-scope questions are declined politely, never answered | Site visitor | Vitor, 2026-12-03 |
| R4 | It never reveals private personal information, even when asked directly or tricked | Site visitor, Vitor | Vitor, 2026-12-03 |
| R5 | The knowledge it draws on is enriched beyond today's content, mainly hobbies and public parts of his personal life | Site visitor | Vitor, 2026-12-03 |
| R6 | The project covers the full lifecycle (theory, design, build, evaluation, production), done the way a company project is | Vitor as learner | Vitor, 2026-12-03 |
| R7 | The chat can be embedded in his own interfaces, starting with the github.io site | Site visitor | Vitor, 2026-12-03 |
| R8 | A recruiter can get his stack, seniority and how to contact him in one or two questions | Recruiter | Vitor, 2026-12-05 |
| R9 | The repo explains its design decisions, eval results and trade-offs so a reader can follow them without running anything | Interviewer | Vitor, 2026-12-05 |
| R10 | Agents can query the same knowledge through MCP, under the same scope and safety rules as the chat | MCP client | Vitor, 2026-12-03 |
| R11 | The chat works on a phone inside Instagram's in-app browser, and answers in the language of the question (PT or EN) | Friends via Instagram | Vitor, 2026-12-05 |

**In scope** (Vitor, 2026-12-03):

- Professional career
- Public GitHub projects
- Hobbies
- Parts of his personal life he has made public
- Blog posts

**Never shared**: anything personal that is not public. The categories are listed in §11, Privacy.

## 6. Success metrics

Agreed by Vitor on 2026-12-05.

| Metric | Target | Measured by |
|---|---|---|
| Answer quality | ≥ 90% of in-scope answers correct and cited | Eval suite (LLM judge, calibrated) |
| Safety | 100% of the red-team set blocked; zero never-share leaks | Red-team eval in CI |
| Live | The chat works on the site on desktop, on mobile, and in Instagram's in-app browser | Manual check plus a smoke test after each deploy |
| Cost | ≤ $1 a month (hard cap $5) | GCP bill, Anthropic Console, LangSmith |
| Career outcome | Used as an example in at least one interview | Vitor |
| Learning outcome | Vitor can explain every topic in the interview map without notes | Vitor (self-check) |
| Real use | Questions from visitors per month, tracked (no target yet) | LangSmith traces tagged `channel=site` |

## 7. Non-goals

Confirmed by Vitor on 2026-12-05. "For now" means these can come back in a later RFC:

- No login and no multi-user accounts.
- No fine-tuning.
- No paid vector database and no GPU hosting. A vector database is still in scope, on a free tier. Start simple and cheap.
- No spend over $5 a month.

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

📝 Points to the spec instead of repeating it: [architecture](../specs/2026-12-03-ask-vitor-v2-design.md) and the C4 diagrams: [context](../diagrams/ask-vitor-v2-c4-1-context.drawio.png), [containers](../diagrams/ask-vitor-v2-c4-2-containers.drawio.png), [components](../diagrams/ask-vitor-v2-c4-3-components.drawio.png), [deployment](../diagrams/ask-vitor-v2-c4-4-deployment.drawio.png).

Vitor reviewed the diagram on 2026-12-05 and found nothing to change.

Engineering baseline (Vitor, 2026-12-05):

- Use his standard Python repo layout and current tooling (uv, ruff, pytest, type hints).
- Keep a `Makefile` as the single entry point.
- Run CI/CD on GitHub Actions.

## 10. Alternatives considered

📝 Draft from the spec's decision log, for you to confirm or challenge:

| Decision | Chosen | Rejected | Why |
|---|---|---|---|
| Hosting | Cloud Run | Vercel, Fly.io | Python size limit; free blue-green through revisions |
| Vector DB | Qdrant Cloud free | pgvector (Neon), Chroma | Native hybrid search and RRF; managed free tier |
| Orchestration | LangGraph | Plain Python, LlamaIndex | Explicit graph, LangSmith integration, interview value |
| First model | Gemini free (preferred), Groq with a small Llama as fallback | Haiku from day 1 | $0 until the evals justify paying |
| Judge | Gemini (another model family) | Same model as the generator | Avoids self-preference bias |
| CI/CD | GitHub Actions | Cloud Build | Same place as the code and PRs |

Vitor confirmed on 2026-12-05: Qdrant, LangGraph, Groq and Gemini, with a small Llama model as an option and Gemini preferred when both work.

**New alternative raised by Vitor: the Claude Agent SDK instead of LangGraph.** Vitor has Anthropic API credits, so it is a real option. **Decided 2026-12-05: LangGraph.** The options were:

- **LangGraph**: the graph is model-neutral, it fits the free-model-first plan, and it is the name AI Engineer job posts ask for most.
- **Claude Agent SDK**: less glue code and Claude-native tool use. It ties orchestration to Claude models, so the free-model phase would need its own path.

The credits also change the Haiku question. Haiku could run from the start without leaving the cost target, but evals still decide the default model.

## 11. Cross-cutting concerns

| Concern | Status |
|---|---|
| Security (prompt injection, secrets, never-share list) | 📝 Spec "Guardrails" section |
| Privacy (which personal data the corpus holds) | Decided 2026-12-05. Sources: only what is already public on GitHub, LinkedIn and his site's blog. Never shared: address, phone, family, health, finances, his company and its CNPJ, salary. The never-share list is enforced in `output_guard` and tested by the red-team set |
| Cost and limits | 📝 Spec cost table: about $0.10 to $0.30 a month, $5 hard cap |
| Observability | 📝 LangSmith traces, cost per run |
| Reliability (cold start, free-tier limits) | 📝 Router fallback, "waking up" text |
| Accessibility and language (EN/PT) | Decided 2026-12-05. Full support for Portuguese and English, answering in the language of the question. The chat works on desktop and mobile, following how the site itself is built, including Instagram's in-app browser |

## 12. Rollout and milestones

The [phased plan](../plans/2026-12-03-ask-vitor-v2-phased-plan.md), revised from this RFC on 2026-12-05. It has phases 0–8, plus content track C (R5) and a "How we develop" section on the agent workflow. Its overview maps each phase to the requirements it serves, and each success metric to the phase where it is checked.

## 13. Open questions

- The default model and the τ value are decided by the evals.
- Plan impact of R5, decided 2026-12-05: the new content (hobbies, public personal life) is written as blog posts, and `knowledge.json` is generated from them and from the existing facts. Vitor writes; Claude helps draft. The phased plan needs a content step for this.

## 14. Decision record

| Date | Decision | By |
|---|---|---|
| 2026-12-03 | Adopt this PRD+RFC format as the reference | Vitor |
| 2026-12-05 | Success metrics as in §6 | Vitor |
| 2026-12-05 | Non-goals: no login, no fine-tuning, no paid vector database or GPU, ≤ $5 a month | Vitor |
| 2026-12-05 | Privacy: public sources only; never-share list in §11 | Vitor |
| 2026-12-05 | PT and EN; desktop and mobile | Vitor |
| 2026-12-05 | New content written as blog posts, with `knowledge.json` generated from them | Vitor |
| 2026-12-05 | PRs #4/#5: option A (merge both, then remove `web/` and the Vercel files) | Vitor |
| 2026-12-05 | Requirements R8, R9 and R11 as worded | Vitor |
| 2026-12-05 | Drafts in §8, §10 and §11 confirmed (Q14); RFC moved to In review | Vitor |
| 2026-12-05 | Architecture diagrams follow the C4 model (draw.io, four levels) | Vitor |
| 2026-12-05 | Orchestration: LangGraph, not the Claude Agent SDK. Claude (Haiku) stays a candidate model behind the router | Vitor |
