---
id: agentic-frameworks
title: Agentic Frameworks
tags: [python, langgraph, langchain, azure, openai, mlx, audio, cli, stt, tts, rag, benchmark, vllm, cuda, fastapi]
created: 2026-04-11
updated: 2026-11-09
freshness: fresh
---

# Agentic Frameworks

## Summary
Repositories demonstrating diverse agentic AI patterns — from a mental model visualization (Agent Stack) through coding assistants (DeepAgent Azure CLI on Azure/MLX, RalphDGX on DGX Spark/vLLM), a head-to-head benchmark of agentic-RAG against three retrieval baselines (Wiki-vs-RAG), a runnable checkpoints-vs-stores reference, live in-process observability for graphs and Ralph loops (loopscope), and feed-fusion situational awareness over a Neo4j entity graph (The Singularity Atlas) with a static public 24h board ([[singularity-atlas-site]]), a Porter Five Forces board toolkit ([[porterforcesai]]), and an early LangGraph image studio stub ([[image-atlas]]). Nightshift adds the overnight Ralph loop: Spark DS4 writer + Mac oMLX critic against a frozen three-item brief, producing a morning `night/YYYY-MM-DD` branch. LangGraph is the sole dominant orchestration framework here. August 2026 archives removed N8n2LangGraph, Venture Pathfinder, and SST-AutoResearch from live inventory. Tool-loop budgets, Karpathy-style autoresearch loops, and hand-rolled loopback command decks recur across the set.


## Key claims
- Agent Stack decomposes agentic systems into 10 layers, reframing the LLM as a fallible component within a larger deterministic system. [^src:agent-stack]
- DeepAgent Azure CLI provides a full coding agent (file R/W, shell, glob, grep, sub-agents) wired to Azure OpenAI with Textual TUI, reasoning effort control (low/medium/high), and SQLite session persistence. [^src:deepagent-azure-cli]
- DeepAgent Azure CLI can run fully offline using a local MLX server that emulates the Azure OpenAI API. [^src:deepagent-azure-cli]
- RalphDGX wraps the DeepAgents Code CLI (`dcode`) in a Ralph/tenacity goal loop on DGX Spark: an install → patch → overlay harness that retargets DeepAgents at a local vLLM server (Qwen3-Coder-Next-FP8, :8000/v1), with a doctor/install/test/run lifecycle and cloud fallback. [^src:ralph-dgx]
- Wiki-vs-RAG benchmarks four agent patterns over the sw30labs wiki corpus (single-shot RAG, agentic-RAG with ≤8-turn tool loop, wiki navigation with precomputed sitemap, and QMD local hybrid retriever) with Claude Sonnet 4.6 as the agent and Claude Opus 4.7 as the LLM-judge. [^src:wiki-vs-rag]
- Agentic-RAG is the Pareto winner on the 30-query eval — same quality as wiki-nav (4.77 vs 4.69, Δ inside noise) at ~45% of the per-query cost; beats single-shot RAG 11–2 with 17 ties for 4.2× the spend. [^src:wiki-vs-rag]
- QMD (BM25 FTS5 + EmbeddingGemma + Qwen3 reranker, fully on-device) is the cheapest arm at $0.005/query with zero embedding API spend, ties on narrow factoids, and collapses on branch / cross-branch synthesis (quality 2.83 / 3.37 vs 4.5+ for the other three) — confirming its "AI grep" framing. [^src:wiki-vs-rag]

- LangGraph Checkpoints vs Stores is a runnable, offline reference that distinguishes thread-scoped checkpoints (resume, time travel, interrupts, fault tolerance) from cross-thread stores (durable user memory), with every quoted output captured from a real CI-gated run and no LLM calls. [^src:langgraph-checkpoints-vs-stores]
- Chapters 2–3 of the checkpoints-vs-stores reference take the same graphs to production persistence — kill-and-resume across processes, a one-graph backend matrix over memory/SQLite/Postgres/Redis with CI against real service containers — and to human-in-the-loop interrupts and time travel. [^src:langgraph-checkpoints-vs-stores]
- AI-OS-1 pushes the "corpus is the source of truth" stance further than any agentic repo here: its forum is an append-only graph of Claims, Decisions, and Challenges over 13 closed relation verbs, where a Challenge forks a Claim rather than deleting it, and confidence is a closed C1–C5 rubric no mechanism can climb without a lab. [^src:ai-os-1]

- loopscope is a local live dashboard for LangGraph state graphs and Ralph loops that runs inside the agent's own process, serves `127.0.0.1:7788`, and pushes over a websocket from a thread-safe ring buffer — no collector, no database, no accounts. [^src:loopscope]
- The hook is additive rather than wrapping: `attach()` publishes the topology and appends a callback handler to an existing LangChain config, so forgetting the hook leaves the agent running and only the dashboard empty. `raise_error=False` plus swallowed exceptions in `publish()` enforce the rule that a broken dashboard must never take down the run it is watching. [^src:loopscope]
- `RalphLoop` gives retry-until-done first-class termination — `done()`, `max_iters`, `max_seconds`, or **stall**, when the driving signal has not improved for `stall_after` passes, which is the failure mode a Ralph loop actually has. `it.done()` sets a flag instead of raising, because an exception thrown in a `for` body never reaches the generator that yielded it. [^src:loopscope]
- Node identity comes from `metadata["langgraph_node"]` filtered to runs tagged `graph:step:N`; without that filter routers and chains inside a node double-count as node executions. Edge traversal is inferred from execution order — exact for sequential graphs, approximate under parallel fan-out. [^src:loopscope]
- Runs can be recorded to JSONL and replayed at arbitrary speed (`python -m loopscope.replay runs/tonight.jsonl --speed 8`), which is the answer to overnight loops that converge while nobody is watching. [^src:loopscope]

- The Singularity Atlas fuses public AI-buildout feeds — models, fabs, capital, robots, launches — into one local situational-awareness dashboard: a 3D globe, eight vector panels (Capability, Compute, Capital, Embodiment, Agency, Security, Space, Culture), a composite 0–100 Singularity Index with a Slow Takeoff → Point of Inflexion → Singularity dial, and a daily brief. No API keys, no account, nothing uploaded. [^src:singularity-atlas]
- Ingest runs on APScheduler *inside* the dashboard process every 15 minutes rather than under cron, so it stops when uvicorn does; a LangGraph pipeline writes stories and entities into Neo4j. [^src:singularity-atlas]
- The LLM is optional by construction: qwen3 on local Ollama writes *The Daily Loop*, and every panel degrades to heuristics when Ollama is offline — the same "local model or nothing, but never a hard dependency" stance as the MLX tools. [^src:singularity-atlas]
- A convergence radar surfaces entities crossing two or more streams inside 72 hours. The repo credits the idea to worldmonitor's cross-stream correlation and retargets it from country instability to AI-buildout signal. [^src:singularity-atlas]
- Licence scope is drawn explicitly around third-party content: the Apache-2.0 grant covers repository code only, and `ref/` — a local *Accelerando* copy and the *Innermost Loop* archive — is gitignored and never redistributed. The 2026-08-19 commit stopped publishing *Accelerando* outright. [^src:singularity-atlas]

- PorterForcesAI (0.1 beta) is a local evidence-led Porter Five Forces toolkit: typed LangGraph analysis, bounded Deep Agents research (DuckDuckGo only), a Ralph supervisor with stall/budget stops, deterministic NPV/ROI math the LLM cannot invent, and content-bound approvals over SQLite — loopback FastAPI + decision-room UI. [^src:porterforcesai]
- singularity-atlas-site is the static public 24h board exported from the live Atlas — dated snapshot folders (2026-10-09 through tip), globe + vectors + brief JSON, no Neo4j and no `ref/` corpus. [^src:singularity-atlas-site]
- image-atlas is declared as a LangGraph image studio (Qwen-Image on Spark, PE rewriters, LoopScope + Ralph) but the public tip is LICENSE-only; treat as intent until source lands. [^src:image-atlas]



- Nightshift is a local overnight coding agent: critic (Mac oMLX) freezes exactly three checkable upgrades, writer (Spark DS4) edits only the target repo, and the host's real pytest/script output is the truth signal — morning product is a `night/YYYY-MM-DD` branch plus LoopScope replay, not a chat log. [^src:nightshift]
- Nightshift refuses to expand the brief after freeze, reverts gold-plating outside approved paths, never force-pushes or commits to main/master, and falls back to JSONL + a tiny stdlib :7788 page when LoopScope is missing. [^src:nightshift]

## Open questions
- Could Wiki-vs-RAG's tool-loop harness be repurposed to benchmark DeepAgent Azure CLI's agent loop against the same corpus?
- Does the Wiki-vs-RAG result generalize to corpora that aren't already organized as a Karpathy-style wiki?
- Five repos now ship a loopback "command deck" (Skillspector, ScreenLens, Cleanroom, STRIDE-Lite, The Singularity Atlas), plus loopscope's dashboard — each hand-rolled, each on its own port. Is there a shared deck worth extracting, or is the duplication the point?
- TARS-AI removed LangGraph once its nodes were all HTTP calls. Where else here is the graph doing real orchestration versus decorating a linear pipeline?
- AI-OS-1's forum ontology and this wiki's own stub/claim/citation model solve nearly the same problem. Should the wiki adopt Challenge-forks-a-Claim instead of the current `contradicts:` tag?
- loopscope reads a Ralph loop's convergence signal from inside the process. RalphDGX drives its loop from logs and exit codes — is it the first repo here that should be hooking loopscope instead?
- The Singularity Atlas and Venture Pathfinder both built a Neo4j entity graph over scanned sources. Pathfinder is archived; did its `ingest --prune` "graph is derived state, not the record" discipline survive anywhere?

- Does Nightshift's critic/writer split belong hooked to loopscope by default, or is the optional install enough?

## Related
- [[singularity-atlas]] (product page — local live board vs public 24h snapshot)
- [[singularity-atlas-site]] (static public 24h board companion)
- [[loopscope]] (product page — live local board for one agent run)
- [[nightshift]] (overnight Ralph loop; prefers LoopScope as the replay)

- [[ai-security-pentesting]] (Agent Stack mental model, DeepAgent Azure context)
- [[local-inference-mlx]] (SST-AutoResearch and DeepAgent use MLX backends; TARS-AI left this category's framework behind)
- [[oscal-compliance]] (shared LangGraph patterns)
- [[local-inference-dgx]] (AI-OS-1's research plane assumes the ralph-dgx outer loop)
- [[developer-tools]] (Cleanroom is a four-agent LangGraph pipeline filed by its deliverable, not its framework)

## Articles
- [[you-dont-ship-the-skill-its-stricter-cousin|You Don't Ship the Skill. You Ship Its Stricter Cousin]] — 2026-08-11.
  *Productizing a skill into a scoring app drifts strict ~1 point; ship a documented offset, not parity.* [^src:articles-published §you-dont-ship-the-skill-its-stricter-cousin]
- [[cowork-routines-managed-agents|Cowork, Routines, and Managed Agents: Choosing the Right Layer for Agentic Work]] — 2026-07-29.
  *Operator, developer, and platform layers — and why they can't be consolidated yet.* [^src:articles-published §cowork-routines-managed-agents]
- [[anthropic-managed-agents-sovereign-skills|Anthropic Managed Agents and the Rise of Sovereign Skills]] — 2026-07-29.
  *Hosted agents vs sovereign .skill files; the unit of value moves from code to capability.* [^src:articles-published §anthropic-managed-agents-sovereign-skills]
- [[the-human-agent-orchestrator|The Human-Agent Orchestrator]] — 2026-07-29.
  *The Orchestration Design Canvas: six layers that make agent deployments defensible.* [^src:articles-published §the-human-agent-orchestrator]
- [[ralph-autoresearch-rubrics-difference|Ralph, Autoresearch, and Rubrics: What Is Actually Different?]] — 2026-07-29.
  *One loop pattern; the evaluator — deterministic or LLM — is the real axis.* [^src:articles-published §ralph-autoresearch-rubrics-difference]
- [[wiki-vs-rag-qmd-followup|Wiki vs RAG: Where the Old Approach Still Wins]] — 2026-07-29.
  *Adding qmd as a fourth benchmark arm: a Pareto point for grep-shaped queries.* [^src:articles-published §wiki-vs-rag-qmd-followup]
- [[timeline|Why Your Agentic AI Pipeline Might Not Need Code]] — 2026-02-11. [^src:agentic-pipeline-code-optional]
- [[timeline|How I Automated My AI News Workflow]] — 2025-06-21. [^src:automated-ai-news-workflow]
- [[timeline|The One-Person Conglomerate Is Real]] — 2026-03-08. [^src:one-person-conglomerate-reality]
- [[timeline|The Best AI You'll Ever Have Unrestricted Access To]] — 2026-02-24. [^src:best-ai-unrestricted-access]

## Sources
[^src:agent-stack]: raw/agent-stack.stub.md
[^src:deepagent-azure-cli]: raw/deepagent-azure-cli.stub.md
[^src:ralph-dgx]: raw/ralph-dgx.stub.md
[^src:wiki-vs-rag]: raw/wiki-vs-rag.stub.md
[^src:agentic-pipeline-code-optional]: raw/agentic-pipeline-code-optional.stub.md
[^src:automated-ai-news-workflow]: raw/automated-ai-news-workflow.stub.md
[^src:one-person-conglomerate-reality]: raw/one-person-conglomerate-reality.stub.md
[^src:best-ai-unrestricted-access]: raw/best-ai-unrestricted-access.stub.md
[^src:langgraph-checkpoints-vs-stores]: raw/langgraph-checkpoints-vs-stores.stub.md
[^src:ai-os-1]: raw/ai-os-1.stub.md
[^src:loopscope]: raw/loopscope.stub.md
[^src:nightshift]: raw/nightshift.stub.md
[^src:singularity-atlas]: raw/singularity-atlas.stub.md
[^src:singularity-atlas-site]: raw/singularity-atlas-site.stub.md
[^src:porterforcesai]: raw/porterforcesai.stub.md
[^src:image-atlas]: raw/image-atlas.stub.md
[^src:articles-published]: raw/articles-published.stub.md
