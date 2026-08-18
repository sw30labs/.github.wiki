---
id: agentic-frameworks
title: Agentic Frameworks
tags: [python, langgraph, langchain, azure, openai, mlx, audio, cli, stt, tts, rag, benchmark, vllm, cuda]
created: 2026-04-11
updated: 2026-08-18
freshness: fresh
---

# Agentic Frameworks

## Summary
Nine repositories demonstrating diverse agentic AI patterns — from a mental model visualization (Agent Stack) through workflow conversion (N8n2LangGraph), coding assistants (DeepAgent Azure CLI on Azure/MLX, RalphDGX on DGX Spark/vLLM), voice analysis research loops (SST-AutoResearch), experimental multi-agent requirements generation (AutoRequirementsAgent), and a head-to-head benchmark of agentic-RAG vs three retrieval baselines (Wiki-vs-RAG). LangGraph and AutoGen are the dominant orchestration frameworks; tool-loop budgets and Karpathy-style autoresearch loops appear repeatedly.

## Key claims
- Agent Stack decomposes agentic systems into 10 layers, reframing the LLM as a fallible component within a larger deterministic system. [^src:agent-stack]
- DeepAgent Azure CLI provides a full coding agent (file R/W, shell, glob, grep, sub-agents) wired to Azure OpenAI with Textual TUI, reasoning effort control (low/medium/high), and SQLite session persistence. [^src:deepagent-azure-cli]
- DeepAgent Azure CLI can run fully offline using a local MLX server that emulates the Azure OpenAI API. [^src:deepagent-azure-cli]
- N8n2LangGraph converts n8n workflow JSON into standalone LangGraph Python scripts, with optional reflection loops and LLM-assisted translation for unsupported nodes. [^src:n8n2langraph]
- SST-AutoResearch implements a Karpathy-style autoresearch loop where the LLM drives hypothesis → design → execute → evaluate → reflect cycles over speaker voice dynamics (Takens' embedding, Lyapunov exponents, recurrence analysis). [^src:sst-autoresearch]
- RalphDGX wraps the DeepAgents Code CLI (`dcode`) in a Ralph/tenacity goal loop on DGX Spark: an install → patch → overlay harness that retargets DeepAgents at a local vLLM server (Qwen3-Coder-Next-FP8, :8000/v1), with a doctor/install/test/run lifecycle and cloud fallback. [^src:ralph-dgx]
- AutoRequirementsAgent experiments with strict JSON-format inter-agent messaging and state-transition functions, using nested GroupChat with local Ollama LLMs (Nemotron 70B, Hermes 70B) for deterministic multi-agent coordination. [^src:autogen-requirements-agent]
- Wiki-vs-RAG benchmarks four agent patterns over the sw30labs wiki corpus (single-shot RAG, agentic-RAG with ≤8-turn tool loop, wiki navigation with precomputed sitemap, and QMD local hybrid retriever) with Claude Sonnet 4.6 as the agent and Claude Opus 4.7 as the LLM-judge. [^src:wiki-vs-rag]
- Agentic-RAG is the Pareto winner on the 30-query eval — same quality as wiki-nav (4.77 vs 4.69, Δ inside noise) at ~45% of the per-query cost; beats single-shot RAG 11–2 with 17 ties for 4.2× the spend. [^src:wiki-vs-rag]
- QMD (BM25 FTS5 + EmbeddingGemma + Qwen3 reranker, fully on-device) is the cheapest arm at $0.005/query with zero embedding API spend, ties on narrow factoids, and collapses on branch / cross-branch synthesis (quality 2.83 / 3.37 vs 4.5+ for the other three) — confirming its "AI grep" framing. [^src:wiki-vs-rag]

- LangGraph Checkpoints vs Stores is a runnable, offline reference that distinguishes thread-scoped checkpoints (resume, time travel, interrupts, fault tolerance) from cross-thread stores (durable user memory), with every quoted output captured from a real CI-gated run and no LLM calls. [^src:langgraph-checkpoints-vs-stores]
- Chapters 2–3 of the checkpoints-vs-stores reference take the same graphs to production persistence — kill-and-resume across processes, a one-graph backend matrix over memory/SQLite/Postgres/Redis with CI against real service containers — and to human-in-the-loop interrupts and time travel. [^src:langgraph-checkpoints-vs-stores]
- Venture Pathfinder scans local git repos and research assets into per-project profiles in a Neo4j graph, then uses a LangGraph engine and a Fabric-inspired Pattern Engine (driven by a local OMLX model) to surface recurring patterns and white-space venture paths across a body of work. [^src:venture-pathfinder]
- Venture Pathfinder gained a loopback-only command deck (`pathfinder dashboard`, :8766) in August 2026 — Situation Room, Project Registry, Venture Radar, Pattern Matrix, Sparring Room, Operations, Self-Improvement — reading the same profiles and reports as the CLI, so neither interface requires migrating off the other. [^src:venture-pathfinder]
- Long profiling, synthesis, reflection, and sparring runs execute as background jobs the browser polls, which is the org's standing answer to local-model latency: don't block the UI on a slow local model, stream progress at it. [^src:venture-pathfinder]
- `pathfinder ingest --prune` reconciles Neo4j to the current `data/profiles/` set, dropping projects left behind by older scans — the graph is treated as derived state, not as the record. [^src:venture-pathfinder]
- AI-OS-1 pushes the "corpus is the source of truth" stance further than any agentic repo here: its forum is an append-only graph of Claims, Decisions, and Challenges over 13 closed relation verbs, where a Challenge forks a Claim rather than deleting it, and confidence is a closed C1–C5 rubric no mechanism can climb without a lab. [^src:ai-os-1]

## Open questions
- Could N8n2LangGraph be used to convert workflows into DeepAgent Azure CLI custom tools?
- Could Wiki-vs-RAG's tool-loop harness be repurposed to benchmark DeepAgent Azure CLI's agent loop against the same corpus?
- Does the Wiki-vs-RAG result generalize to corpora that aren't already organized as a Karpathy-style wiki?
- Four repos now ship a loopback "command deck" (Skillspector, Venture Pathfinder, ScreenLens, Cleanroom), each hand-rolled. Is there a shared deck worth extracting, or is the duplication the point?
- TARS-AI removed LangGraph once its nodes were all HTTP calls. Where else here is the graph doing real orchestration versus decorating a linear pipeline?
- AI-OS-1's forum ontology and this wiki's own stub/claim/citation model solve nearly the same problem. Should the wiki adopt Challenge-forks-a-Claim instead of the current `contradicts:` tag?

## Related
- [[ai-security-pentesting]] (Agent Stack mental model, DeepAgent Azure context)
- [[local-inference-mlx]] (SST-AutoResearch and DeepAgent use MLX backends; TARS-AI left this category's framework behind)
- [[oscal-compliance]] (shared LangGraph patterns)
- [[local-inference-dgx]] (AI-OS-1's research plane assumes the ralph-dgx outer loop)
- [[developer-tools]] (Cleanroom is a four-agent LangGraph pipeline filed by its deliverable, not its framework)

## Articles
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
[^src:n8n2langraph]: raw/n8n2langraph.stub.md
[^src:sst-autoresearch]: raw/sst-autoresearch.stub.md
[^src:ralph-dgx]: raw/ralph-dgx.stub.md
[^src:autogen-requirements-agent]: raw/autogen-requirements-agent.stub.md
[^src:wiki-vs-rag]: raw/wiki-vs-rag.stub.md
[^src:agentic-pipeline-code-optional]: raw/agentic-pipeline-code-optional.stub.md
[^src:automated-ai-news-workflow]: raw/automated-ai-news-workflow.stub.md
[^src:one-person-conglomerate-reality]: raw/one-person-conglomerate-reality.stub.md
[^src:best-ai-unrestricted-access]: raw/best-ai-unrestricted-access.stub.md
[^src:langgraph-checkpoints-vs-stores]: raw/langgraph-checkpoints-vs-stores.stub.md
[^src:venture-pathfinder]: raw/venture-pathfinder.stub.md
[^src:ai-os-1]: raw/ai-os-1.stub.md
[^src:articles-published]: raw/articles-published.stub.md
