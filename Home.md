# SW3.0 Labs — Organization Wiki

Knowledge base for all sw30labs repositories, organized by domain. Maintained using the [LLM Wiki](https://karpathy.ai/) pattern — a hand-editable markdown knowledge base as a disciplined alternative to RAG.

**Author:** Nicolas Cravino | **Repos:** 32 | **Last updated:** 2026-04-13

---

## AI Security & Pentesting

LLM integrity testing, regulatory intelligence for global pentest compliance, autonomous pentesting research, and enterprise AI-assisted pentesting specifications.

| Repository | Description |
|---|---|
| [TSLIT](https://github.com/sw30labs/TSLIT) | Time-Shift LLM Integrity Tester — detects affiliation bias and time-based logic bombs in local LLMs (3,840 interactions/model) |
| [pentest-regulatory-intel](https://github.com/sw30labs/pentest-regulatory-intel) | RegIntel — AI-powered pentest regulation inventory across 20+ jurisdictions with reflection quality gates |
| [strixresearch](https://github.com/sw30labs/strix-research) | Research and documentation for the Strix autonomous AI pentesting platform |
| [agentic-ai-pentesting](https://github.com/sw30labs/agentic-ai-pentesting) | Book companion — two approaches to AI-assisted pentesting (autonomous platform + Burp Suite co-pilot) |
| [NVD-Extractor](https://github.com/sw30labs/NVD-Extractor) | Extract critical network-attack-vector CVEs from the NVD API, filtered for Linux/Windows/external APIs |

**Category page:** [[ai-security-pentesting]]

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

**Category page:** [[oscal-compliance]]

---

## Agentic Frameworks

Design patterns, orchestration, workflow conversion, coding assistants, and research automation using LangGraph.

| Repository | Description |
|---|---|
| [agent-stack](https://github.com/sw30labs/agent-stack) | Interactive 10-layer architecture visualization for reliable AI agents (vis.js) |
| [deepagent-azure-cli](https://github.com/sw30labs/deepagent-azure-cli) | Turnkey coding assistant CLI — Azure OpenAI + LangChain DeepAgents, Textual TUI, HITL |
| [N8n2langraph](https://github.com/sw30labs/N8n2langraph) | Convert n8n workflow JSON into standalone LangGraph Python scripts |
| [sst-autoresearch](https://github.com/sw30labs/sst-autoresearch) | Speaker voice dynamics analysis via Karpathy-style autoresearch loop (Takens' embedding, Lyapunov) |
| [project-pulse-sap](https://github.com/sw30labs/project-pulse-sap) | SAP implementation onboarding — meetings → transcription → LLM wiki → podcast |
| [AutogenRequirementsAgent](https://github.com/sw30labs/AutogenRequirementsAgent) | Experiment in strict JSON inter-agent messaging with nested GroupChat and local Ollama LLMs |

**Category page:** [[agentic-frameworks]]

---

## Local Inference & MLX

On-device AI toolkit for Apple Silicon — inference serving, benchmarking, distillation, vision-language, TTS, STT.

| Repository | Description |
|---|---|
| [tars-ai](https://github.com/sw30labs/tars-ai) | TARS from Interstellar as a local voice agent — mlx-lm + mlx-audio Kokoro, zero cloud |
| [screenlens](https://github.com/sw30labs/screenlens) | Video scene intelligence — hybrid keyframe detection, Qwen3.5-VL captioning, ChromaDB search |
| [qwenbench-mlx](https://github.com/sw30labs/qwenbench-mlx) | Benchmark suite for Qwen 3.5 family (0.8B→35B) with auto-judge and cost-efficiency scoring |
| [mlx-distillation-explained](https://github.com/sw30labs/mlx-distillation-explained) | Educational distillation PoC — Claude Sonnet → Llama 3.1 8B via LoRA on Apple Silicon |
| [local-mlx-responsesAPI-server](https://github.com/sw30labs/local-mlx-responsesAPI-server) | OpenAI/Azure/Anthropic-compatible local inference server with tool calling |
| [audiobook_generator](https://github.com/sw30labs/audiobook_generator) | Book → audiobook conversion using Qwen3-TTS + LangGraph with QA verification |
| [QWEN3-VL-Python-OCR-Script-MLX](https://github.com/sw30labs/QWEN3-VL-Python-OCR-Script-MLX) | Batch image captioning with Qwen3-VL-30B on MLX |
| [MLX-YouTubeScribe](https://github.com/sw30labs/MLX-YouTubeScribe) | YouTube transcription using local Whisper models with Streamlit UI |
| [deepseekvl2-PDF-OCR-private](https://github.com/sw30labs/deepseekvl2-PDF-OCR-private) | Local PDF OCR using DeepSeek-VL2 MoE on NVIDIA CUDA |

**Category page:** [[local-inference-mlx]]

---

## Developer Tools

CLI utilities, code intelligence, and infrastructure for managing repository fleets.

| Repository | Description |
|---|---|
| [gitnexus_fleet](https://github.com/sw30labs/gitnexus_fleet) | Clone, index (KuzuDB graph), and query entire GitHub orgs via MCP + web dashboard |
| [AutogenDocGenerator](https://github.com/sw30labs/AutogenDocGenerator) | AutoGen-powered repo documentation generator with GroupChat agents |
| [AutogenMermaidGenerator](https://github.com/sw30labs/AutogenMermaidGenerator) | AutoGen GroupChat source code → Mermaid diagram generator |
| [OllamaPDF2Markdown](https://github.com/sw30labs/OllamaPDF2Markdown) | PDF → Markdown via Ollama multimodal models (Mistral Small 3.1 24B) |
| [RepoBundle](https://github.com/sw30labs/RepoBundle) | Export/import Git repos as single human-readable text files |
| [Word-to-Markdown-Converter](https://github.com/sw30labs/Word-to-Markdown-Converter) | .docx → Markdown converter preserving headings, lists, tables |
| [animated-GIF-Creator](https://github.com/sw30labs/animated-GIF-Creator) | Image folder or MOV → animated GIF with auto-resize |

**Category page:** [[developer-tools]]

---

## Cross-cutting patterns

Across all 32 repositories, several architectural patterns recur:

- **LangGraph** is the dominant orchestration framework (used in 15+ repos)
- **Apple Silicon / MLX** is the primary local inference platform (8 repos)
- **Pydantic** for data validation (nearly universal)
- **Typer + Rich** or **Click + Rich** for CLI interfaces
- **ChromaDB** and **FAISS** for vector search
- **NIST OSCAL** as the compliance data model (5 repos)
- **Karpathy LLM Wiki pattern** for knowledge bases (ProjectPulse, this wiki)

---

*Wiki structure: see [SCHEMA.md](SCHEMA.md) | Full index: [Index.md](Index.md) | Visual map: [Sitemap.md](Sitemap.md) | Change log: [Log.md](Log.md)*
