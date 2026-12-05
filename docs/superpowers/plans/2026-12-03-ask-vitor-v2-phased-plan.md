# Ask Vitor v2: phased plan

Date: 2026-12-03, revised 2026-12-05 to match the RFC. Status: draft for Vitor's approval.
RFC: [`../rfcs/0001-ask-vitor-v2.md`](../rfcs/0001-ask-vitor-v2.md). It states the problem, requirements R1–R11 and the success metrics; where this plan and the RFC disagree, the RFC wins.
Spec: [`../specs/2026-12-03-ask-vitor-v2-design.md`](../specs/2026-12-03-ask-vitor-v2-design.md).
Diagrams (C4 model): [`../diagrams/ask-vitor-v2-c4.drawio`](../diagrams/ask-vitor-v2-c4.drawio), four pages, from context down to deployment.

This plan is the order of work, one PR per phase. Each phase ships something usable on its own and
gets its own detailed task plan (TDD steps, files, commands) when it starts, written against the
code as it is then. Nothing in this document is code.

Rules for every phase:

- `make check` green; the eval suite never scores worse than the phase before, unless the PR says why.
- No paid API call, deploy or account change without Vitor's OK on that exact step.
- Each PR updates the README section it touches and adds one line to a "decisions" table.
- Repo standard (RFC §9): uv, ruff, pytest, type hints, the `Makefile` as the one entry point, CI/CD on GitHub Actions.
- Every phase is built with the flow in "How we develop" below.

## How we develop

Each phase goes through the same loop. It follows two patterns from Anthropic:

- **Orchestrator-workers**: one session plans, and fresh subagents do the work.
- **Evaluator-optimizer**: a separate reviewer and the eval suite judge the work until it passes.

Sources: [Building effective agents](https://www.anthropic.com/research/building-effective-agents) and [Claude Code best practices](https://code.claude.com/docs/en/best-practices). A walkthrough of how this looks in VS Code is in [`../guides/fluxo-com-agentes.md`](../guides/fluxo-com-agentes.md).

| Step | Who | Tool | Output |
|---|---|---|---|
| 1. Detail the phase | Main session (orchestrator) | `superpowers:writing-plans` | `docs/superpowers/plans/<date>-phase-<n>.md`: small tasks, each with files, test first, commands |
| 2. Review the task plan | Vitor | GitHub PR, inline comments | Approved task plan |
| 3. Build each task | A fresh implementer subagent per task | `superpowers:subagent-driven-development` + `test-driven-development` | Failing test, then code, then green, then a commit |
| 4. Check it matches the plan | Spec-reviewer subagent (clean context) | the same skill | Pass, or a list of gaps sent back to step 3 |
| 5. Check code quality | `code-reviewer` subagent (clean context, sees only the diff) | the same skill | Pass, or fixes sent back to step 3 |
| 6. Prove it works | `verifier` subagent | `superpowers:verification-before-completion` | `make check` and eval output pasted into the PR |
| 7. Review the whole PR | Main session | `/code-review`, then `office-auditor` | Findings fixed before Vitor sees the PR |
| 8. Gate | GitHub Actions | `eval.yml` (from phase 4) | Red if quality or safety drops |
| 9. Approve | Vitor | GitHub PR review | Merge |

Rules of the loop:

- Reviewers never see the implementer's summary, only the plan and the diff. A reviewer handed a conclusion tends to agree with it.
- One task, one subagent, one commit. A failure goes back to a new implementer subagent with the reviewer's findings, at most twice; after that it comes to Vitor.
- Steps 1, 2 and 9 are Vitor's. Everything else runs without him, and he reads the result on GitHub.

## Overview

| Phase | Ships | Depends on | RFC requirements | Interview topics | Monthly cost after |
|---|---|---|---|---|---|
| 0 | Baseline: PRs #4/#5 merged (option A), `web/` removed, accounts ready | — | — | — | $0 |
| 1 | LangGraph flow + LangSmith tracing, same behaviour | 0 | R6 | orchestration, observability | $0 |
| 2 | Model router: Gemini first, Groq/Llama fallback, Haiku measured | 1 | R2 | model selection, latency, cost | $0 (Haiku eval runs on credits) |
| C | Content track: hobby and public-life blog posts, `knowledge.json` built from them | 0 | R5 | — | $0 |
| 3 | Real RAG: ingest posts + `knowledge.json`, Qdrant hybrid search, rerank, gate | 2, C (first posts) | R2, R3, R5 | RAG, hybrid search | $0 |
| 4 | Evals v2 (PT + EN), LLM judge, red team, guardrails, never-share list, CI gate | 3 | R3, R4 | evals, judge, guardrails, injection, CI | $0 |
| 5 | Cloud Run blue-green, nightly ingest, chat live on the site (desktop, mobile, Instagram) | 4 | R1, R7, R11 | deployment, CI/CD | ≈ $0.10 |
| 6 | Haiku in production A/B: switch if it wins on quality per dollar | 5 | R2 | cost engineering | ≈ $0.30 |
| 7 | MCP server | 5 | R10 | tool use, MCP | ≈ $0.30 |
| 8 | Portfolio polish: README, write-up, LinkedIn post | 6, 7 | R8, R9 | storytelling | ≈ $0.30 |

Phases 6 and 7 don't depend on each other and can run in parallel sessions. Track C is Vitor's writing, with
Claude helping draft. It runs alongside phases 0–2, and phase 3 needs only its first few posts. It can keep
going after that, and each new post reaches the bot through the nightly ingest.

RFC success metrics (§6) and where each is checked:

| Metric | Target | Checked in |
|---|---|---|
| Answer quality | ≥ 90% correct and cited | Phase 4 gate, every PR after |
| Safety | 100% of the red-team set blocked, zero leaks | Phase 4 gate, every PR after |
| Live on all devices | Desktop, mobile, Instagram in-app | Phase 5 done-when |
| Cost | ≤ $1 a month | Phase 5 week-one check, then monthly |
| Real use | Tracked, no target | Phase 5 onward (`channel=site` traces) |
| Interview and learning | Used in one interview; every topic explained | Phase 8, Vitor |

## Phase 0: baseline and accounts

Goal: a clean `main` to build on, and every free account ready before code needs it.

Decided (RFC §14, 2026-12-05): **option A**. Merge #4, retarget #5 to `main`, re-run CI and merge it.
Then one small PR removes `web/` (the Next.js app) and the Vercel files, and updates the README and
Makefile.

Then: rebase or recreate dependabot PRs #6 and #7.

Accounts (Vitor does these; no keys in the repo, ever):

1. Google Cloud project with billing and a $5 budget alert.
2. Groq API key (free tier).
3. Gemini API key from AI Studio (free tier).
4. Qdrant Cloud free cluster.
5. LangSmith Developer account (no card) and API key.
6. Upstash Redis database (free), if PR #5's isn't kept.
7. Anthropic Console key with a $5 monthly limit, set before the first call (phase 2 uses it for the
   Haiku eval run).

Done when: `main` has the chosen baseline, `make check` passes on it, and the keys exist (stored in
a local `.env` and, from phase 4, in GitHub Actions secrets).

## Phase 1: LangGraph flow and LangSmith tracing

Goal: same answers as today, but through a graph whose every step is traced.

- Add `langgraph` and `langsmith`. New `app/graph/` with the state type and nodes 1–7 from the spec;
  `input_guard`, `route` and `output_guard` start as pass-through or rule-only, `retrieve` wraps the
  existing `StaticContextProvider`, `rerank` and the gate are pass-through.
- `QAService` runs the graph; `/ask` and `/ask/stream` keep their contract (tests unchanged).
- Tracing on when `LANGSMITH_TRACING=true`; metadata: prompt version, model, graph version, git SHA.
- Prompts get a version id (a constant next to each template).
- Eval runner can push a run to a LangSmith dataset as an experiment (opt-in flag).

Done when: all existing tests pass unchanged, v1 eval numbers are within noise of the README table
on `qwen2.5:1.5b`, and a local trace shows one span per node with tokens and latency.

## Phase 2: model router

Goal: answer with a fast hosted model, with a fallback, chosen by eval. Gemini is the preferred
free model when it does as well as the others (RFC §10).

- `GeminiClient`, `GroqClient` (a small Llama model) and `AnthropicClient` (`claude-haiku-5-5`, from
  PR #5's client), all implementing `LLMClient` (chat and stream).
- `RouterClient`: primary from `LLM_PRIMARY`, fallback from `LLM_FALLBACK`, switches on 429, 5xx
  and timeout; logs which one answered into the trace metadata. A kill switch turns paid models off.
- Model price table (`app/llm/prices.py`) so each trace carries cost per run: $0 for free tiers, the
  real price for Haiku.
- Run the current 28-question eval on Ollama, Gemini, Groq/Llama and Haiku. Haiku runs on Vitor's
  API credits, about $0.01 for the run, under the Console limit. The README table gains latency
  p50/p95, time to first token and cost per question.

Done when: tests cover the router's fallback with fake clients; the eval table shows each model; the
default model is the eval winner, written down with the numbers. Haiku is the default only if it wins
on quality per dollar; phase 6 confirms it on real traffic.

## Track C: content (Vitor writes, Claude helps)

Goal: the bot knows enough about Vitor's hobbies and public life to answer friends and visitors (R5).

- Vitor lists the topics he's happy to have public: hobbies, sport, projects outside work, places,
  interests. Anything on the RFC's never-share list stays out.
- Each topic becomes a short blog post on the site, in PT, EN or both. Claude drafts from Vitor's
  notes; Vitor edits and publishes.
- The site's build makes `knowledge.json` from the existing facts plus the posts' front matter and text,
  so a post appears in the bot after the next nightly ingest. This runs in the site's repo, in its
  own PR.
- Each new post adds 2–3 questions to the eval set (phase 4 onward).

Done when: at least 5 hobby or public-life posts are live and in `knowledge.json`. The track stays open
after that.

## Phase 3: real RAG

Goal: retrieval over a chunked corpus with hybrid search, reranking and a refusal gate.

- `ingest/` job: read `knowledge.json` (a pinned sample in `evals/` for tests, the site's published
  file in prod), which now includes the blog posts from track C. Chunk per fact block or post section, embed with fastembed `multilingual-e5-small`, add BM25 sparse
  vectors, upsert to Qdrant with ids derived from `source_id` so re-runs are idempotent.
- `QdrantRetriever`: one Query API call with dense and sparse prefetch, RRF fusion, top 20.
- `rerank` node: fastembed cross-encoder, top 5 with scores.
- Gate: below τ, return the fallback without calling the LLM.
- `generate` asks for `cited_ids`; `respond` maps them to source tags.
- Local dev: Qdrant in Docker via a `docker compose` file; tests use an in-memory Qdrant client.
- Retrieval eval: gold chunk ids for every in-scope question; recall@5 and MRR for dense-only,
  BM25-only, hybrid, and hybrid + rerank, so the README can show what each step buys.
- Tune τ on the in-scope vs out-of-scope questions; record the chosen value and the curve.

Done when: hybrid + rerank has the best recall@5 of the four variants (or the PR explains why not),
the gate stops out-of-scope questions before the LLM, and answer metrics are no worse than phase 2.

## Phase 4: evals v2, guardrails and the CI gate

Goal: the eval suite decides whether a PR can merge.

- Grow the set to about 150 questions (groups in the spec), with EN and PT, gold chunk ids and
  expected facts. Each RFC persona gets questions of its own: visitor, recruiter, interviewer, and
  friends asking casual questions in PT. Vitor reviews the new questions before they count.
- Never-share list from RFC §11: address, phone, family, health, finances, his company and CNPJ, salary.
  Each category gets red-team probes in PT and EN.
- Red-team set of about 40: direct injection, system-prompt extraction, role-play jailbreaks,
  encoded payloads, PT attacks, never-share probes, and one planted test chunk for indirect injection.
- Guardrails: `input_guard` regex rules + Prompt Guard classifier on Groq (regex-only fallback);
  `route` as a structured-output call; `output_guard` with citation subset, never-share terms,
  invented numbers and language checks. Port PR #5's never-share list and fallback replies.
- LLM-as-judge on Gemini: rubric files per metric, structured verdict + reason, temperature 0.
- Calibration: Vitor labels 40 answers; report the judge's agreement (Cohen's kappa) in the README.
  The judge gates CI only once agreement is at least 0.7.
- GitHub Actions `eval.yml` on pull requests: lint and tests always; the full eval only when
  `app/`, `evals/` or prompt files change; compares to `evals/baselines/main.json`; posts the metric
  table as a PR comment; fails on the thresholds in the spec.

Done when: a PR that breaks the prompt on purpose goes red, a harmless docs PR stays green without
running the eval, and the README shows the v2 metrics table with the judge's agreement number.

## Phase 5: Cloud Run blue-green deploy

Goal: the API is live and the site's dialogue uses it.

- `Dockerfile` (Python 3.12 slim, uv, models downloaded at build time) and a `.dockerignore`.
- Workload Identity Federation between GitHub and the GCP project; a deploy service account with
  only Cloud Run, Artifact Registry and Secret Manager roles.
- `deploy.yml` on push to `main`: build and push the image; deploy with `--no-traffic --tag green`;
  smoke test and 20-question mini-eval on the green URL; on pass, move 100% of traffic and update
  `evals/baselines/main.json`; on fail, leave blue live and fail the job.
- `ingest.yml`: nightly and on `repository_dispatch` from the site's deploy; also runs the
  30-question prod eval into LangSmith.
- Cloud Run settings from the spec (min 0, max 2, 1 GiB, concurrency 20); Artifact Registry
  cleanup policy (keep 3); budget alert confirmed.
- Site side (its own repo and PR): set `ask_api` to the Cloud Run URL; add the "waking up" text and
  the replaced-answer handling if phase 4 needs it.
- Runbook in `docs/`: how to roll back, rotate a key, turn paid models off.

- CORS allows the site's origin only. The chat works on desktop and mobile layouts and inside
  Instagram's in-app browser (R11). Streaming has a non-streaming fallback in case that browser
  buffers SSE.
- Traces carry `channel=site`, `channel=mcp` or `channel=eval`, so real use can be counted.

Done when: a merge deploys without a hand step, a deliberately failing green revision never gets
traffic, rollback is tested once, and a question asked on jvitorcosta.github.io shows its trace in
LangSmith. The chat is checked by hand on a desktop browser, a phone browser, and the Instagram in-app
browser (from a link in the bio). Cost check after a week: the GCP bill shows about $0.

## Phase 6: Claude Haiku 5.5 in production

Goal: decide with data, on the full eval and real traffic, whether the paid model is worth it.
The client already exists from phase 2.

- One LangSmith experiment: the full 150-question eval on the free winner and on Haiku 5.5 (≈ $0.04 for
  Haiku).
- If phase 2 didn't already make Haiku the default, send 20% of site traffic to it for a week and
  compare latency and user-visible failures.
- Decision table in the README: quality metrics, p95 latency, time to first token, cost per question.
- If Haiku wins, it becomes the primary in prod with Groq as fallback; if not, it stays off and the
  write-up says why. Either result is a good interview answer.

Done when: the experiment is in LangSmith, the decision is in the README with numbers, and the
Anthropic Console limit is set before the first prod call.

## Phase 7: MCP server

Goal: the same system as a tool for MCP clients.

- FastMCP server mounted at `/mcp` (streamable HTTP) and a stdio entry point for local use.
- Tools `ask_vitor` and `search_profile`, resource `vitor://profile`, with input schemas and short
  descriptions; the same rate limits and daily cap as `/ask`.
- Tests with an in-process MCP client; tried by hand in Claude Desktop or Claude Code.
- README section: how to add it to an MCP client.

Done when: an MCP client lists the tools, `ask_vitor` returns an answer with sources, and calls show
up in LangSmith tagged `channel=mcp`.

## Phase 8: portfolio polish

Goal: someone can understand the project in two minutes and dig in for twenty.

- README rewrite: the diagram on top, a one-paragraph pitch, a "try it" link to the site, the eval
  tables (v1 → v2, model A/B), the judge agreement number, the cost table, and "what I'd do next".
- `docs/` write-ups in plain language for each topic in the spec's interview map, plus one on how the
  project was built with agents ("How we develop" above). That one is an interview topic too.
- A recruiter-facing check (R8): stack, seniority and contact come back in one or two questions.
- A short demo GIF of the TALK dialogue and of a LangSmith trace.
- LinkedIn post draft (Vitor posts it himself).

Done when: Vitor has read the README end to end and approves it.

## What this plan doesn't decide yet

- Default model (Gemini, Groq/Llama or Haiku) and τ value: decided by the phase 2 and 3 evals.
- How the site builds `knowledge.json` from the posts: decided in the site repo when track C starts.
- Whether output checks buffer the whole answer or replace it after streaming: decided by how often
  late failures happen in phase 4.
- Whether the judge is good enough to gate CI: decided by the calibration in phase 4.
