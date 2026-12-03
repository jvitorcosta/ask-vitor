# Ask Vitor v2: phased plan

Date: 2026-12-03. Status: draft for Vitor's approval.
Spec: [`../specs/2026-12-03-ask-vitor-v2-design.md`](../specs/2026-12-03-ask-vitor-v2-design.md).
Diagram: [`../diagrams/ask-vitor-v2-architecture.drawio.png`](../diagrams/ask-vitor-v2-architecture.drawio.png).

This plan is the order of work, one PR per phase. Each phase ships something usable on its own and
gets its own detailed task plan (TDD steps, files, commands) when it starts, written against the
code as it is then. Nothing in this document is code.

Rules for every phase:

- `make check` green; the eval suite never scores worse than the phase before, unless the PR says why.
- No paid API call, deploy or account change without Vitor's OK on that exact step.
- Each PR updates the README section it touches and adds one line to a "decisions" table.

## Overview

| Phase | Ships | Depends on | Interview topics | Monthly cost after |
|---|---|---|---|---|
| 0 | Baseline: PRs #4/#5 decided, accounts ready | — | — | $0 |
| 1 | LangGraph flow + LangSmith tracing, same behaviour | 0 | orchestration, observability | $0 |
| 2 | Free models through a router (Groq, Gemini) | 1 | model selection, latency | $0 |
| 3 | Real RAG: ingest, Qdrant hybrid search, rerank, gate | 2 | RAG, hybrid search | $0 |
| 4 | Evals v2, LLM judge, red team, guardrails, CI gate | 3 | evals, judge, guardrails, injection, CI | $0 |
| 5 | Cloud Run blue-green deploy, nightly ingest, site goes live | 4 | deployment, CI/CD | ≈ $0.10 |
| 6 | Claude Haiku 5.5 A/B, switch if it wins | 5 | cost engineering, model selection | ≈ $0.30 |
| 7 | MCP server | 5 | tool use, MCP | ≈ $0.30 |
| 8 | Portfolio polish: README, write-up, LinkedIn post | 6, 7 | storytelling | ≈ $0.30 |

Phases 6 and 7 don't depend on each other and can run in parallel sessions.

## Phase 0: baseline and accounts

Goal: a clean `main` to build on, and every free account ready before code needs it.

Decision for Vitor (see the spec's "Open PRs" section):

- **A (recommended)**: merge #4; retarget #5 to `main`, re-run CI, merge it. Then one small PR removes
  `web/` (the Next.js app) and the Vercel files, and updates the README and Makefile.
- **B**: close #4 and #5 with a note; later phases port SSE (phase 1), the Anthropic client (phase 6),
  rate limits and guardrails (phase 4) and logging (phase 5) from those branches.

Then: rebase or recreate dependabot PRs #6 and #7.

Accounts (Vitor does these; no keys in the repo, ever):

1. Google Cloud project with billing and a $5 budget alert.
2. Groq API key (free tier).
3. Gemini API key from AI Studio (free tier).
4. Qdrant Cloud free cluster.
5. LangSmith Developer account (no card) and API key.
6. Upstash Redis database (free), if PR #5's isn't kept.
7. Anthropic Console key with a $5 monthly limit (needed only in phase 6).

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

## Phase 2: free models through a router

Goal: answer with a fast free hosted model, with a fallback, chosen by eval.

- `GroqClient` and `GeminiClient` implementing `LLMClient` (chat and stream).
- `RouterClient`: primary from `LLM_PRIMARY`, fallback from `LLM_FALLBACK`, switches on 429, 5xx
  and timeout; logs which one answered into the trace metadata.
- Model price table (`app/llm/prices.py`) so each trace carries cost per run, $0 for free tiers.
- Run the current 28-question eval on Ollama, Groq (two candidate models) and Gemini; README table
  gains latency p50/p95 and time to first token.

Done when: tests cover the router's fallback with fake clients; the eval table shows each model; the
default hosted model is the eval winner, written down with the numbers.

## Phase 3: real RAG

Goal: retrieval over a chunked corpus with hybrid search, reranking and a refusal gate.

- `ingest/` job: read `knowledge.json` (a pinned sample in `evals/` for tests, the site's published
  file in prod), chunk per fact block, embed with fastembed `multilingual-e5-small`, add BM25 sparse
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
  expected facts. Vitor reviews the new questions before they count.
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

Done when: a merge deploys without a hand step, a deliberately failing green revision never gets
traffic, rollback is tested once, and a question asked on jvitorcosta.github.io shows its trace in
LangSmith. Cost check after a week: the GCP bill shows about $0.

## Phase 6: Claude Haiku 5.5

Goal: decide with data whether the paid model is worth it.

- `AnthropicClient` for `claude-haiku-5-5` (from PR #5's client, updated for the current SDK and
  model), behind the router; the kill switch turns it off.
- One LangSmith experiment: the full eval on the Groq winner and on Haiku 5.5 (≈ $0.04 for Haiku).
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
- `docs/` write-ups in plain language for each topic in the spec's interview map.
- A short demo GIF of the TALK dialogue and of a LangSmith trace.
- LinkedIn post draft (Vitor posts it himself).

Done when: Vitor has read the README end to end and approves it.

## What this plan doesn't decide yet

- Exact Groq model and τ value: decided by the phase 2 and 3 evals.
- Whether output checks buffer the whole answer or replace it after streaming: decided by how often
  late failures happen in phase 4.
- Whether the judge is good enough to gate CI: decided by the calibration in phase 4.
