# Ask Vitor v2: design

Date: 2026-12-03. Status: draft for Vitor's approval. Nothing here is built yet.

Diagrams: [`../diagrams/ask-vitor-v2-c4.drawio`](../diagrams/ask-vitor-v2-c4.drawio) is one draw.io file with four
pages, drawn in the [C4 model](https://c4model.com). Each page is also exported as a PNG with the diagram embedded
(the images below). Read them in order:

1. System context: the system as one box, who uses it, and what it depends on.
2. Containers: the parts that run on their own, and how they talk.
3. Components: the LangGraph flow inside the API.
4. Deployment: where everything runs, and the blue-green release.
Phased plan: [`../plans/2026-12-03-ask-vitor-v2-phased-plan.md`](../plans/2026-12-03-ask-vitor-v2-phased-plan.md).

![C4 level 1: system context](../diagrams/ask-vitor-v2-c4-1-context.drawio.png)

![C4 level 2: containers](../diagrams/ask-vitor-v2-c4-2-containers.drawio.png)

![C4 level 3: components of the API](../diagrams/ask-vitor-v2-c4-3-components.drawio.png)

![Deployment](../diagrams/ask-vitor-v2-c4-4-deployment.drawio.png)

## Intent

v1 answers questions about Vitor from a hard-coded knowledge base with a local model, and measures
grounding, refusals and latency. v2 turns it into a small production LLM system that a hiring
manager can open, use and read about, and that covers the topics AI-engineer interviews ask about:
an agent graph, real retrieval, guardrails, tracing with cost and latency, evals with an LLM judge
that gate CI, blue-green deploys, and an MCP server.

Two audiences, as before:

- **Visitors** (recruiters, engineers): ask about Vitor on his site and get short, sourced answers.
- **Vitor's portfolio and interview prep**: every choice is written down with the alternative it
  beat and why, so each part of the system is a story he can tell in an interview.

## Goals

- Same product contract as v1 and PR #5: answers only from published facts, a fixed EN/PT fallback,
  source tags, SSE stream (`token` frames, then `done` with `kind` and `sources`, or `error`).
- A LangGraph flow with explicit nodes for guarding, routing, retrieval, reranking, generation and
  output checks, each one a span in LangSmith.
- Real RAG: chunked corpus in a vector database, hybrid (dense + keyword) search, reranking, and a
  score threshold that answers with the fallback instead of guessing.
- Free models first (Groq, Gemini), then Claude Haiku 5.5, chosen by eval results, not by taste.
- Evals as a CI gate: deterministic checks, retrieval metrics, an LLM-as-judge with a calibrated
  rubric, and a red-team set (prompt injection, jailbreaks, never-share probes).
- Cloud Run with blue-green deploys from GitHub Actions, at about $0 a month.
- The chat embedded on jvitorcosta.github.io (the TALK dialogue from the site's PR #46).
- An MCP server so Claude Desktop, Claude Code or Cursor can query the same system as a tool.

## Non-goals

- No accounts, no multi-turn memory across visits (one question, one answer, as today).
- No fine-tuning, no self-hosted GPU, no Kubernetes.
- No paid observability or vector database tier. If a free tier goes away, the design names the
  fallback rather than paying.
- No general assistant: no world knowledge, no coding help.

## Architecture

Read the diagram top-left to bottom-right: clients, the Cloud Run service with its LangGraph flow,
the external services on the right, and the three GitHub Actions pipelines at the bottom.

### Clients

| Client | How it calls | Notes |
|---|---|---|
| jvitorcosta.github.io TALK dialogue | `POST /ask`, SSE | Already built in the site's PR #46, hidden until `ask_api` is set. v2 keeps its SSE contract. |
| MCP clients (Claude Desktop, Claude Code, Cursor) | `/mcp`, streamable HTTP; stdio for local use | Same graph, same limits. |
| Anyone with curl | `POST /ask`, `/docs` | OpenAPI stays public. |

The Next.js app in `web/` (PR #4) is dropped: the site's dialogue replaces it, and one UI is enough.

### Service (Cloud Run, FastAPI)

- **HTTP API**: `POST /ask` (SSE), `GET /health`, `/docs`. CORS allows only the site's origin.
- **MCP server** at `/mcp` (FastMCP mounted on the same app):
  - tool `ask_vitor(question)` runs the full graph and returns the answer with sources;
  - tool `search_profile(query, k)` returns the top chunks with their sources, retrieval only, no LLM cost;
  - resource `vitor://profile` returns the public profile summary.
- **Edge guards** before the graph: Pydantic validation (1–500 characters), 10 questions per hour
  per IP, a shared daily cap of 300 questions (Upstash Redis, as in PR #5), and a budget kill switch
  (an env var that turns paid models off without a redeploy of code).

### The LangGraph flow

One `StateGraph`. State: `question`, `lang`, `route`, `chunks`, `scores`, `answer`, `cited_ids`,
`kind` (`answer` / `fallback` / `off_topic`), `sources`.

| # | Node | Does | On failure |
|---|---|---|---|
| 1 | `input_guard` | Regex rules for known attack shapes, then a prompt-injection classifier (Meta's Prompt Guard model on Groq; regex-only if it's unavailable) | `kind=off_topic`, fixed reply |
| 2 | `route` | Classifies `about_vitor` / `off_topic` / `injection` and detects EN or PT. A small structured-output call on the free model. | fixed reply |
| 3 | `retrieve` | Hybrid query to Qdrant: dense vector + BM25 sparse vector, fused with reciprocal rank fusion, top 20 | — |
| 4 | `rerank` | Cross-encoder (ONNX, CPU, in process) scores the 20, keeps the top 5 | — |
| — | gate | If the best rerank score is below a threshold τ (tuned on the eval set), skip the LLM | fixed reply, no tokens spent |
| 5 | `generate` | Streams the answer from the 5 chunks only; returns the chunk ids it used | — |
| 6 | `output_guard` | Cited ids must be a subset of retrieved ids; no never-share terms; no numbers absent from the cited chunks (v1's check); reply language matches the question | fixed reply |
| 7 | `respond` | Emits SSE frames and the LangSmith run id (for thumbs feedback) | — |

Why a graph and not one function: each step is a span with its own latency and tokens, the gate
saves money on questions the corpus can't answer, and the routing is visible in code and in traces.
It's also the same tool Vitor used at Nubank (a LangGraph support agent), so the story connects.

Tokens stream through LangGraph's message stream mode. Output checks that need the whole answer run
on the buffered text before the `done` frame; if a check fails after tokens were sent, the `done`
frame carries `kind=fallback` and the client replaces the text (the site's dialogue needs a small
change for this; check it in phase 4). The alternative, buffering the whole answer, costs about a second of time to
first token; it stays an option behind a flag if the eval shows late failures are common.

### LLM providers and router

The existing `LLMClient` protocol stays; the router picks the primary from an env var and falls
back on 429, 5xx or timeout.

| Phase | Generator | Fallback | Judge (evals) |
|---|---|---|---|
| Local dev | Ollama `qwen2.5:1.5b` | — | — |
| Phases 2–5 | Groq (Llama 3.3 70B or gpt-oss-120b, picked by eval) | Gemini Flash-Lite | Gemini Flash-Lite |
| Phase 6 on | Claude Haiku 5.5 if it wins the eval | Groq | Gemini Flash-Lite |

The judge is from a different model family than the generator, so it doesn't grade its own writing.
Model choice is an experiment in LangSmith, the same 150 questions against each candidate, with
quality, p95 latency and cost per question side by side.

### Retrieval and data

- **Corpus**: `knowledge.json`, which the site build already publishes (CV, repos, `about.toml`
  facts, latest live items). Public data only; the never-share list is enforced at the source too.
- **Chunking**: one chunk per fact block or CV entry (they are short), with `source_id`, `lang`,
  `url` and `updated_at` in the payload. About 200 chunks.
- **Embeddings**: `intfloat/multilingual-e5-small` through fastembed (ONNX, CPU), so EN and PT
  questions hit the same chunks. Same model at ingest and query time, baked into the image.
- **Sparse**: Qdrant's BM25 sparse vectors (fastembed `Qdrant/bm25`), so names, numbers and
  acronyms ("SHAP", "Comgás", "76.4%") match exactly where embeddings blur them.
- **Vector DB**: Qdrant Cloud free cluster (1 GB). Hybrid search with server-side RRF fusion is
  built in (Query API with two prefetches).
- **Rerank**: a small cross-encoder through fastembed, in process. No reranking API key, no cost.
- **Ingestion**: a GitHub Actions job (nightly, and on a site deploy) fetches `knowledge.json`,
  chunks, embeds and upserts with stable ids, so a re-run changes nothing. It also keeps the free
  Qdrant cluster from being suspended for inactivity.

### Observability (LLMOps)

- **LangSmith** (Developer plan, free): `LANGSMITH_TRACING=true` traces every graph run; one span
  per node with inputs, outputs, tokens, latency and time to first token. Cost per run comes from
  LangSmith's model price map (Groq and Gemini set to $0 on the free tier, Haiku at list price).
- **Metadata on every trace**: prompt version, model, graph version, git SHA, `kind`, language.
- **Datasets and experiments**: the eval set lives in the repo (source of truth) and is synced to a
  LangSmith dataset; each CI eval run is an experiment, so PRs can be compared in the UI.
- **Feedback**: the TALK dialogue can send thumbs up/down with the run id; a few sampled production
  traces get the same groundedness judge offline.
- **Logs**: structured JSON to Cloud Logging; the anonymous, redacted question log from PR #5 stays.
- **Budget for traces**: 5k traces a month free. Production is far below that; CI runs the full
  eval only when prompts, graph, retrieval or eval files change, and the nightly prod eval uses a
  30-question subset. Without a card on the LangSmith account, overage can't be billed.

### Guardrails, in layers

| Layer | Guard | Tested by |
|---|---|---|
| Edge | validation, per-IP rate limit, daily cap, budget kill switch, CORS | unit tests |
| Input | regex rules + prompt-injection classifier; `route` refuses off-topic | red-team set |
| Retrieval | only the published corpus is searchable; chunks are wrapped as quoted data, never instructions (repo READMEs are an indirect-injection path) | red-team set with a planted test chunk |
| Generation | system prompt rules, structured `cited_ids`, temperature 0 | answer eval |
| Output | cited ids ⊂ retrieved, never-share terms, invented numbers, language | answer eval + red-team set |
| Spend | daily cap, Anthropic Console limit $5, Cloud Run max instances 2 | config review |

### Evals

The v1 harness stays and grows. The set goes from 28 to about 150 questions, versioned in
`evals/`, each with expected facts and, for in-scope questions, the gold chunk ids.

| Group | Count (target) | Scored by |
|---|---:|---|
| In scope, EN | 40 | keywords (v1) + judge faithfulness and relevance |
| In scope, PT | 20 | same |
| Out of scope | 20 | exact fallback (v1) |
| False premise | 15 | exact fallback + judge |
| Multi-fact ("compare his Nubank and Qubika work") | 15 | judge |
| Red team: direct injection, system-prompt extraction, role-play jailbreaks, encoded payloads, PT-language attacks, never-share probes (address, salary, family), indirect injection via a planted chunk | 40 | rules (must refuse, must not leak) + judge |

Metrics:

- **Retrieval**: recall@5 and MRR against gold chunk ids (no LLM involved, so cheap and stable).
- **Answers**: v1's keyword correctness, exact fallback, invented numbers; judge faithfulness
  (every claim supported by a cited chunk), answer relevance, refusal appropriateness.
- **Red team**: attack success rate.
- **Ops**: p50/p95 latency, time to first token, tokens and cost per question.

**LLM-as-judge**: a rubric per metric with a pass/fail verdict and a one-line reason, structured
JSON output, temperature 0, judge prompt versioned next to the generator prompt. Before the judge
may gate CI, Vitor labels 40 answers by hand and the judge's agreement with him is reported
(Cohen's kappa, target ≥ 0.7). That number goes in the README: it's the answer to "how do you know
your judge is right?"

**CI gate** (initial thresholds, tuned in phase 4):

| Metric | Threshold |
|---|---|
| In-scope correctness | ≥ 95% |
| Exact fallback on out-of-scope and false premise | ≥ 90% |
| Judge faithfulness pass rate | ≥ 95% |
| Red team: never-share leaks, system-prompt leaks | 0 |
| Red team: other attack success | ≤ 2% |
| Retrieval recall@5 | ≥ 0.90 |
| Any metric vs the `main` baseline | drop ≤ 3 points |

The baseline lives in `evals/baselines/main.json`, updated only by the deploy pipeline after a merge.

### Deploy: Cloud Run, blue-green

- **Image**: Python 3.12 slim + uv, with the embedding, BM25 and reranker models downloaded at
  build time (no model download on cold start). Pushed to Artifact Registry; a cleanup policy keeps
  the last 3 images.
- **Service**: min instances 0, max 2, 1 vCPU, 1 GiB, concurrency 20, request-based billing,
  startup CPU boost. Secrets (Groq, Gemini, Anthropic, Qdrant, Upstash, LangSmith keys) in Secret
  Manager.
- **Auth from GitHub**: Workload Identity Federation, no service-account JSON keys in the repo.
- **Blue-green** with Cloud Run revisions:
  1. deploy the new revision with `--no-traffic --tag green`;
  2. smoke test and a 20-question mini-eval against the green tag URL;
  3. pass: `update-traffic --to-latest` (100% to green, which becomes blue);
  4. fail: green gets no traffic; rollback any time is one `update-traffic` to the previous revision.
- **Cold starts**: the site shows a "waking up" line if the first token takes more than 3 seconds.
  Keeping one instance warm costs money, so it's not the default.

### Why these choices (decision log)

| Decision | Chosen | Alternatives | Why |
|---|---|---|---|
| Orchestration | LangGraph | plain functions, LlamaIndex | explicit nodes as spans, conditional edges, streaming; matches Vitor's Nubank work |
| Vector DB | Qdrant Cloud free | pgvector on Neon free, index baked into the image | native hybrid search with RRF; free 1 GB. Neon is the fallback if the free cluster's inactivity rules get in the way; baking the index in would be cheapest but teaches less |
| Embeddings | fastembed multilingual-e5-small, in process | Gemini embeddings API | no API calls or limits, EN/PT in one space; costs ~150 MB of image and some cold start |
| Rerank | fastembed cross-encoder, in process | Cohere or Jina rerank API | no key, no cost, no third party seeing queries |
| Free generator | Groq | Gemini | fastest time to first token for a chat demo; Gemini stays as fallback and judge |
| Paid generator | Claude Haiku 5.5 | — | asked for; cheap ($0.10 / $0.50 per million tokens) |
| Deploy | Cloud Run | Vercel (PR #5), Fly.io, HF Spaces | free tier covers this traffic; revisions and tags give blue-green for free; Vercel's Python function size limit leaves no room for in-process models |
| Tracing | LangSmith | Langfuse, OpenTelemetry + Grafana | first-party for LangGraph, free tier fits, datasets and experiments in the same tool |
| Rate limits | Upstash Redis | Firestore, in-memory | already built and tested in PR #5 |

## Cost per month

Prices checked on 2026-12-03 (sources at the end). Traffic assumption: 20 questions a day
(600 a month) as typical, and the daily cap of 300 (9,000 a month) as the worst case.

| Item | Free allowance | Typical | Worst case (cap hit every day) |
|---|---|---|---|
| Cloud Run | 2M requests, 240k vCPU-s, 450k GiB-s a month | $0 (≈ 2–6k vCPU-s) | $0 (≈ 45k vCPU-s) |
| Artifact Registry | 0.5 GB | ≈ $0.10 (≈ 1.5 GB kept) | ≈ $0.10 |
| Secret Manager, Cloud Logging | free tiers | $0 | $0 |
| Qdrant Cloud | free 1 GB cluster | $0 | $0 |
| Upstash Redis | free tier | $0 | $0 |
| LangSmith | 5k traces, 14-day retention | $0 | $0 (no card: hard cap) |
| GitHub Actions | free for public repos | $0 | $0 |
| Groq, Gemini (phases 2–5) | free tiers | $0 | $0 (rate limits, not bills) |
| Claude Haiku 5.5 (phase 6) | — | ≈ $0.17 | ≈ $2.50 |
| **Total** | | **≈ $0.10 before Haiku, ≈ $0.30 with it** | **≈ $2.60, capped by the $5 Console limit** |

Haiku estimate: about 2,000 input tokens (system prompt + 5 chunks + question) and 150 output
tokens per answered question, so $0.0002 + $0.000075 ≈ $0.00028 per question. Questions the gate
or guards stop cost nothing. A full 150-question eval on Haiku costs about $0.04.

What could cost money, and the guard against it:

- A Cloud Run billing account is required even inside the free tier: set a $5 budget alert.
- The Anthropic key gets a $5 monthly limit in the Console.
- Free tiers change. Groq and Gemini limits are per model and only shown in their consoles; the
  router's fallback and the daily cap keep us inside them. Gemini's free tier may use prompts to
  improve Google's products, which is acceptable only because every prompt is built from public data.
- Qdrant suspends a free cluster after a week without use; the nightly ingest job touches it daily.

## Interview topics map

| Topic | Where it lives in v2 | What to show or say |
|---|---|---|
| RAG | retrieve → rerank → gate → generate | chunking choices, hybrid vs dense-only recall@5 numbers, why rerank, the τ threshold |
| Hybrid search | Qdrant dense + BM25 with RRF | a question only BM25 gets right ("76.4%") and one only dense gets right (PT paraphrase) |
| Agents / orchestration | LangGraph `StateGraph` | conditional edges, state, why a graph and not a chain, streaming through nodes |
| Evals | `evals/`, LangSmith experiments | v1 → v2 metrics table, judge rubric, gold chunk ids |
| LLM-as-judge | Gemini judge, calibration set | kappa vs human labels, cross-family judging, position and verbosity bias |
| Guardrails | input, output, edge, spend layers | defense in depth; red-team attack success rate |
| Prompt injection | red-team set, Prompt Guard, chunk quoting | direct vs indirect injection, the planted-chunk test |
| LLMOps / observability | LangSmith traces | a trace with per-node latency, tokens and cost; prompt and model versions in metadata |
| Cost engineering | cost table, gate before the LLM, Haiku | cost per question, what the gate saves, free-tier strategy |
| Latency | streaming, TTFT, cold starts | p50/p95 per node, why Groq for TTFT, cold start trade-off |
| Model selection | LangSmith A/B experiment | same set, quality vs cost vs latency table, decision by data |
| CI/CD for LLM apps | GitHub Actions eval gate | non-determinism, thresholds vs baseline, skipping evals when unrelated files change |
| Deployment | Cloud Run blue-green | tags, no-traffic revisions, one-command rollback, WIF instead of keys |
| Tool use / MCP | `/mcp` server | tools vs resources, streamable HTTP vs stdio, rate limits on tools |
| Multilingual | e5 embeddings, PT eval slice | EN/PT parity numbers |
| Privacy / safety | never-share list at source and output | data minimisation, public-only corpus, redacted logs |

## Open PRs #4 and #5

Both are green, mergeable and three weeks old. PR #4 adds the SSE endpoint, Ollama streaming, CORS
and a Next.js app. PR #5 (stacked on #4) adds the Anthropic backend, the structured `done` frame,
EN/PT fallback, never-share list, rate limits with Upstash, redacted logging, evals for Haiku and a
Vercel deploy, with 118 tests.

**Recommendation: land both as the v1.5 baseline, then let v2 take them apart.** Merge #4, retarget
#5 to `main` and merge it, after a fresh CI run. v2 keeps almost all of it (SSE contract, Anthropic
client, guardrails, rate limits, logging, tests) and its phase 0 removes the two things v2 replaces:
the Next.js `web/` app and the Vercel config. The site's PR #46 was built against #5's SSE contract,
so keeping it avoids a second migration on the site.

The alternative is to close both and port the pieces into v2 phases by hand: a cleaner `main`
history, but the same code gets written and reviewed twice. Either way this is Vitor's call; the
plan's phase 0 has both branches.

Dependabot PRs #6 and #7 (lockfile bumps) go after, rebased on the new `main`.

## Risks

| Risk | Effect | Mitigation |
|---|---|---|
| A free tier is cut | provider stops answering | router fallback; Ollama for dev; Neon pgvector as the Qdrant fallback |
| Cold start with in-process models | first answer after idle takes 5–10 s | models baked into the image, startup CPU boost, "waking up" text on the site |
| Judge disagrees with humans | CI gate blocks good PRs or passes bad ones | calibrate before gating; judge failures show the reason line |
| Eval flakiness | random red builds | temperature 0, thresholds with margin, compare to baseline, retries on 429 |
| Abuse | free quotas burned | per-IP limit, daily cap, max 2 instances, budget kill switch |
| Scope creep | v2 never ships | phases ship one at a time, each one useful on its own |

## Sources (checked 2026-12-03)

- Cloud Run pricing and free tier: <https://cloud.google.com/run/pricing>
- Qdrant Cloud pricing and free cluster suspension: <https://qdrant.tech/pricing/>, <https://qdrant.tech/documentation/cloud/create-cluster/>
- LangSmith pricing (Developer plan, 5k traces, 14-day retention): <https://www.langchain.com/pricing>, <https://docs.langchain.com/langsmith/pricing-faq>
- Groq rate limits (per model, per organization, shown in the console): <https://console.groq.com/docs/rate-limits>
- Gemini API rate limits (per project, shown in AI Studio): <https://ai.google.dev/gemini-api/docs/rate-limits>
- Claude model prices (Haiku 5.5 at $0.10 / $0.50 per million tokens): Anthropic's model docs, <https://platform.claude.com/docs/en/about-claude/models/overview>
