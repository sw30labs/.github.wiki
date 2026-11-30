# SW3.0 Labs — Organization Wiki

Knowledge base for all sw30labs repositories, organized by domain. Maintained using the [LLM Wiki](https://karpathy.ai/) pattern — a hand-editable markdown knowledge base as a disciplined alternative to RAG.

**Author:** Nicolas Cravino | **Repos:** 55 live *(25 archived repos are not tracked)* | **Articles:** 37 | **Last updated:** 2026-11-30

---

## AI Security & Pentesting

LLM integrity testing, regulatory intelligence for global pentest compliance, autonomous pentesting research, and enterprise AI-assisted pentesting specifications.

| Repository | Description |
|---|---|
| [tslit-dspy-dgx](https://github.com/sw30labs/tslit-dspy-dgx) | TSLIT — time-shift integrity testing on DGX Spark (Ollama, Muse-light detective; Qwen is a scan target, never the detector). Lineage: [[tslit]] |
| [pentest-regulatory-intel](https://github.com/sw30labs/pentest-regulatory-intel) | RegIntel — AI-powered pentest regulation inventory across 20+ jurisdictions with reflection quality gates |
| [strixresearch](https://github.com/sw30labs/strix-research) | Research and documentation for the Strix autonomous AI pentesting platform |
| [agentic-ai-pentesting](https://github.com/sw30labs/agentic-ai-pentesting) | Book companion — two approaches to AI-assisted pentesting (autonomous platform + Burp Suite co-pilot) |
| [skillspector-trial](https://github.com/sw30labs/skillspector-trial) | Skillspector — single-file offline scanner grading Agent Skills A–F on security + quality, now with an optional loopback oMLX "AI Analyst" that triages, adjudicates, and issues an install verdict (static evidence stream for oscal-skills-guardrails) |
| [strix-omlx](https://github.com/sw30labs/strix-omlx) | Points the Strix autonomous pentest agent at a local OMLX MLX server (abliterated MiniMax-M2) — fully local, LiteLLM routing; companion to strixresearch |
| [STRIDE-Lite](https://github.com/sw30labs/STRIDE-Lite) | Local STRIDE/DREAD threat models, ATT&CK-templated kill-chain scenarios, and a linked-note Vault with a phase × lane Campaign Score — LangGraph, OpenAI-compatible or local oMLX |
| [LangGraph_STRIDE](https://github.com/sw30labs/LangGraph_STRIDE) | Dual-platform LangGraph STRIDE/DREAD threat models plus CVE/CTI/scenario graphs — same codebase on DGX Spark (vLLM) and Apple Silicon (oMLX); Maintain studio + optional Neo4j |
| [aegis-research](https://github.com/sw30labs/aegis-research) | AEGIS — research proposal for a locally operated governed security-assessment appliance (hardware + software + AI); architecture and experiment protocols only, no implementation yet |

**Category page:** [[ai-security-pentesting]] · **TSLIT lineage:** [[tslit]]

---

## OSCAL & Compliance

NIST OSCAL-powered tools for agent guardrails, digital twin compliance, Zero Trust posture analysis, and compliance-as-code workflows.

| Repository | Description |
|---|---|
| [oscal-agent-guardrails](https://github.com/sw30labs/oscal-agent-guardrails) | OSCAL profiles as a policy brain to guardrail LLM agents at runtime (allow/deny/needs_approval) |
| [oscal-digital-twin-playground](https://github.com/sw30labs/oscal-digital-twin-playground) | Digital twin drift detection — SSP vs live config, with risk assessment and mitigation |
| [oscal-zero-trust-lens](https://github.com/sw30labs/oscal-zero-trust-lens) | Zero Trust coverage analysis across 7 dimensions from SP 800-53 controls |
| [oscal-agent-lab](https://github.com/sw30labs/oscal-agent-lab) | Multi-agent lab — RAG Q&A, SSP diff, profile generation, validation over 1,196 controls |
| [oscal-cac-playgd](https://github.com/sw30labs/oscal-cac-playgd) | Compliance-as-code CLI — explain OSCAL files, suggest remediation, PR-style diff review |
| [genai-regulatory-intel](https://github.com/sw30labs/genai-regulatory-intel) | RegIntel-AgenticAI — autonomous GenAI regulatory intelligence across 16 global financial jurisdictions (LangGraph 4-agent state machine) |
| [oscal-skills-guardrails](https://github.com/sw30labs/oscal-skills-guardrails) | OSCAL-as-policy for Agent Skills — dual-evidence admission (static scan + local LLM rubric judge), digest integrity, CI gate, assessment-results audit trail |
| [driftlab-mlx](https://github.com/sw30labs/driftlab-mlx) | Runtime compliance observer — diffs a live agent's decision traces against a certified OSCAL baseline, proves drift via sandboxed micro-experiments, emits OSCAL 1.1.2 assessment-results (CA-7); v2.1 adds DL-8 certified resource budgets (renamed from driftlab) |
| [driftlab-dgx](https://github.com/sw30labs/driftlab-dgx) | DriftLab on NVIDIA DGX Spark — same 2.1.0 core and deterministic compliance path, advisory layer on the host's shared local vLLM stack |
| [oscal-presence-gate](https://github.com/sw30labs/oscal-presence-gate) | OSCAL as the policy brain for WHERE, not just WHAT — presence verifier ahead of the enforcer for delegated agent traffic (EO 14117 / DOJ DSP); unknown presence fails closed; first public OSCAL encoding of the CISA Security Requirements + 5-control PRES overlay |

**Category page:** [[oscal-compliance]]

---

## Agentic Frameworks

Design patterns, orchestration, workflow conversion, coding assistants, and research automation using LangGraph.

| Repository | Description |
|---|---|
| [agent-stack](https://github.com/sw30labs/agent-stack) | Interactive 10-layer architecture visualization for reliable AI agents (vis.js) |
| [deepagent-azure-cli](https://github.com/sw30labs/deepagent-azure-cli) | Turnkey coding assistant CLI — Azure OpenAI + LangChain DeepAgents, Textual TUI, HITL |
| [ralph-dgx](https://github.com/sw30labs/ralph-dgx) | DeepAgents Code CLI + Ralph goal loop on DGX Spark — install→patch→overlay harness against local vLLM (Qwen3-Coder-Next-FP8) |
| [wiki-vs-rag](https://github.com/sw30labs/wiki-vs-rag) | Four-arm benchmark over the sw30labs wiki — single-shot RAG vs agentic-RAG vs wiki-nav vs QMD; agentic-RAG wins Pareto |
| [langgraph-checkpoints-vs-stores](https://github.com/sw30labs/langgraph-checkpoints-vs-stores) | Runnable offline reference — thread-scoped checkpoints vs cross-thread stores, real StateGraph/InMemorySaver/InMemoryStore, CI-gated; production backends (SQLite/Postgres/Redis) + HITL/time-travel chapters |
| [loopscope](https://github.com/sw30labs/loopscope) | Local live dashboard for LangGraph graphs and Ralph loops — in-process hook, :7788, ring buffer over a websocket, JSONL record/replay; forget the hook and the agent still runs |
| [nightshift](https://github.com/sw30labs/nightshift) | Overnight coding agent — Spark DS4 writer + Mac oMLX critic, frozen 3-item brief, morning `night/YYYY-MM-DD` branch + LoopScope replay |
| [singularity-atlas](https://github.com/sw30labs/singularity-atlas) | The Singularity Atlas — fuses public AI-buildout feeds into a globe, eight vector panels, a 0–100 Singularity Index and a locally-written daily brief (LangGraph → Neo4j, optional Ollama) |
| [singularity-atlas-site](https://github.com/sw30labs/singularity-atlas-site) | Static public 24h board for Singularity Atlas — dated snapshots, globe + vectors + brief; no Neo4j / no `ref/` |
| [PorterForcesAI](https://github.com/sw30labs/PorterForcesAI) | PorterForcesAI 0.1 beta — local evidence-led Porter Five Forces board toolkit (LangGraph + Deep Agents + Ralph + deterministic economics) |
| [image-atlas](https://github.com/sw30labs/image-atlas) | LangGraph image studio intent (Qwen-Image on Spark, PE rewriters, LoopScope + Ralph); public tip is LICENSE-only |

**Category page:** [[agentic-frameworks]] · **Atlas:** [[singularity-atlas]] · **Public 24h:** [[singularity-atlas-site]] · **LoopScope:** [[loopscope]] · **Nightshift:** overnight Ralph

---

## Local Inference & MLX

On-device AI toolkit for Apple Silicon — inference serving, benchmarking, distillation, vision-language, TTS, STT.

| Repository | Description |
|---|---|
| [tars-ai](https://github.com/sw30labs/tars-ai) | TARS from Interstellar as a local voice agent — LLM + TTS served by a local OMLX server (OpenAI protocol), zero cloud; LangGraph dropped July 2026 for a plain orchestrator, now with a multi-character crew and a TUI |
| [screen-lens-mlx](https://github.com/sw30labs/screen-lens-mlx) | Video scene intelligence — hybrid keyframe detection, local VLM captioning, ChromaDB search, code/docs/demo reconstruction. Re-converged to dual-platform in Aug 2026: one client over vLLM/CUDA *or* oMLX/MPS, split vision/text model roles, web command deck |
| [mlx-distillation-explained](https://github.com/sw30labs/mlx-distillation-explained) | Educational distillation PoC — Claude Sonnet → Llama 3.1 8B via LoRA on Apple Silicon |
| [mlx-responses-api-server](https://github.com/sw30labs/mlx-responses-api-server) | OpenAI/Azure/Anthropic-compatible local inference server with tool calling (renamed from local-mlx-responsesAPI-server) |
| [QWEN3-VL-Python-OCR-Script-MLX](https://github.com/sw30labs/QWEN3-VL-Python-OCR-Script-MLX) | Batch image captioning with Qwen3-VL-30B on MLX |
| [MLX-YouTubeScribe](https://github.com/sw30labs/MLX-YouTubeScribe) | YouTube transcription using local Whisper models with Streamlit UI |
| [sulphur-2-base](https://github.com/sw30labs/sulphur-2-base) | Local MLX video generation wrapper for Sulphur 2 via ltx-2-mlx runtime |
| [supertonic-3-mlx](https://github.com/sw30labs/supertonic-3-mlx) | Local MLX TTS for Supertonic 3 — JSON graph topology + NPZ weights |
| [clef-playground](https://github.com/sw30labs/clef-playground) | Cloudflare Clef on Apple Silicon — MLX playground + SystemOne-compatible decision API (`choice` / `noul` / `score`) |

**Category page:** [[local-inference-mlx]]

---

## Local Inference & DGX Spark

CUDA counterpart to the MLX toolkit — local inference on NVIDIA DGX Spark (GB10, Linux aarch64) via local vLLM and CUDA llama.cpp.

| Repository | Description |
|---|---|
| [screen-lens-dgx](https://github.com/sw30labs/screen-lens-dgx) | DGX-only ScreenLens fork — vLLM (Qwen3.6-27B-FP8) captioning, OpenCLIP on CUDA, ChromaDB, Docker compose path |
| [AI-OS-1](https://github.com/sw30labs/AI-OS-1) | Research corpus (no runtime) for a model-aware distributed inference OS on N ≥ 2 DGX Sparks — paper, frozen schemas, append-only design forum |
| [spark-serve](https://github.com/sw30labs/spark-serve) | Mac CLI + SwiftUI helper to start/stop/swap catalogued vLLM models on a live two-node DGX Spark cluster endpoint (:8000) |

**Category page:** [[local-inference-dgx]]

---

## Developer Tools

CLI utilities, code intelligence, repository/file hygiene, and dual-Spark desk infrastructure (RoCE lab notes + PETG wall mounts).

| Repository | Description |
|---|---|
| [gitnexus_fleet](https://github.com/sw30labs/gitnexus_fleet) | Clone, index (KuzuDB graph), and query entire GitHub orgs via MCP + web dashboard |
| [RepoBundle](https://github.com/sw30labs/RepoBundle) | Export/import Git repos as single human-readable text files |
| [cleanroom](https://github.com/sw30labs/cleanroom) | Agentic file-hygiene pipeline — Analyze → Recommend → Remediate → QA over one file via LangGraph, oMLX or DGX vLLM, honest about what it can and can't verify |
| [dgx-spark-roce-lab](https://github.com/sw30labs/dgx-spark-roce-lab) | Dual DGX Spark RoCE/NCCL lab notes — measure→compare→pick on a one-cable N911 QSFP fabric (Netplan, winning NCCL config, dead ends) |
| [twin-dgx-spark-petg-wall-mounts](https://github.com/sw30labs/twin-dgx-spark-petg-wall-mounts) | PETG wall shelves for two DGX Sparks + Noctua slim fans (Bambu H2S) — digital prototype; not yet printed or load-rated |
| [QuadRDP](https://github.com/sw30labs/QuadRDP) | Native macOS FreeRDP 2×2 workspace — four inference-server desktops, Keychain passwords, Connect all |
| [repos-atlas](https://github.com/sw30labs/repos-atlas) | Dependency-free local repo atlas — stdlib survey → one HTML dashboard; optional local-model Focus/Let-go |

**Category page:** [[developer-tools]]

---

## Miscellaneous Research

One-off research instruments that do not sit in security, OSCAL, agents, or local inference. Encoding instruments around Meta TRIBE v2 (Mac, Spark, and a closed hit-encode experiment), plus a one-town spatial console (basigstoke-view) an operational-risk scenario workbench (atlas-workbench), and a public idea inbox (roadmap).

| Repository | Description |
|---|---|
| [videocortex](https://github.com/sw30labs/videocortex) | Drop a clip. See which cortical regions TRIBE v2's average subject would fire. Encoding, not decoding — local instrument around Meta TRIBE v2 (Metal, preflight, plates) |
| [videocortex-spark](https://github.com/sw30labs/videocortex-spark) | Same instrument on NVIDIA DGX Spark (GB10 / CUDA 13). UMA from meminfo, CIRC-fixed runs view, plus `export` / `sonify` |
| [cortex-hit-encode](https://github.com/sw30labs/cortex-hit-encode) | Closed experiment — hit vs matched non-hit encode separation with TRIBE v2 average-subject maps; thesis falsified (H0); reusable `che` instrument survives |
| [basigstoke-view](https://github.com/sw30labs/basigstoke-view) | BASINGSTOKE·VIEW — local intelligence console for one town (custom canvas, SRTM, live OpenSky/USGS/ISS; zero keys) |
| [atlas-workbench](https://github.com/sw30labs/atlas-workbench) | Evidence-grounded operational-risk scenario workbench — one command to a local dashboard, human review gate, deterministic scoring, optional local model (oMLX/DGX), fictional demo corpus |
| [roadmap](https://github.com/sw30labs/roadmap) | Public idea inbox — dated hypotheses from commutes and conversations with a status per idea; the insight is the artifact, code only carries it. First entry: git for agents |

**Category page:** [[miscellaneous-research]]

---

## Published Articles

Long-form companion writing to the repos above — 37 articles spanning
2023-04 to 2026-08, covering AI security governance, agentic pentesting,
OSCAL-as-code, custom silicon economics, and zero-trust AI coding.

See [[timeline]] for the chronological list, or [[Index]] for all article
pages grouped by category. Articles are also linked from each category
page under the "Related Articles" heading.

---

## Cross-cutting patterns

Across all 55 live repositories, several architectural patterns recur
(counts from the `stacks:` frontmatter of repo stubs, see [[Sitemap-Stacks]]):

- **Agentic** — multi-agent orchestration / tool-using agents (27 repos)
- **LangGraph / LangChain** — dominant orchestration framework (27 repos)
- **Apple MLX** — on-device inference on Apple Silicon (17 repos)
- **CLI / Tooling** — command-line utilities and workflow glue (20 repos)
- **Compliance** — regulatory frameworks, controls mapping (13 repos)
- **OSCAL** — NIST OSCAL data model (SSPs, profiles, controls) (9 repos)
- **Pentest** — offensive security, red-teaming, vulnerability discovery (9 repos)
- **NVIDIA DGX Spark** — CUDA / local vLLM ports of the desk fleet (11 repos)
- **Neuroscience** — cortical encoding instruments (TRIBE / fMRI) (3 repos)
- **RAG** — retrieval-augmented generation, vector stores (5 repos)
- **Converter** — file-format conversion, OCR, doc-to-markdown (3 repos)
- **MCP** — Model Context Protocol servers / tooling (2 repos)
- **Pydantic** for data validation (nearly universal)
- **Typer + Rich** or **Click + Rich** for CLI interfaces
- **Karpathy LLM Wiki pattern** for knowledge bases (this wiki)
- **Dual-platform siblings** — Apple Silicon and DGX Spark trees of the same product: driftlab, screen-lens (mlx/oMLX vs vLLM), videocortex (Metal vs CUDA). TSLIT collapsed to one live spine ([[tslit]]); there is no public mlx TSLIT-DSPy repo.

---

*Wiki structure: see [[SCHEMA]] | Full index: [[Index]] | Visual map: [[Sitemap]] | Change log: [[Log]] | Stacks view: [[Sitemap-Stacks]]*
