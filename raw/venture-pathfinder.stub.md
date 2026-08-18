---
id: venture-pathfinder
name: Venture Pathfinder
repo_path: ~/Documents/sw30labs/repos/venture-pathfinder
remote_url: https://github.com/sw30labs/venture-pathfinder.git
primary_language: Python
framework: LangGraph + Neo4j
category: agentic-frameworks
stacks: [langgraph, agentic, mlx]
ingested: 2026-07-09
last_commit_date: 2026-08-08
---

# Venture Pathfinder

## Purpose
Scans local git repositories and research assets, creates durable per-project profiles, loads them into a graph store, and generates venture paths from the patterns hidden across a body of work. Intended as a strategic sparring partner: a source of truth for what has been built, what recurs, what is reusable, and where the white space is.

## Architecture
LangGraph `StateGraph` improvement engine (`project_intel/improvement/`) over a Neo4j graph backend, driven by a local OMLX server (DeepSeek-V4-Flash default). A Fabric-inspired Pattern Engine supplies composable, attribution-preserving thinking patterns; DuckDuckGo (`ddgs`) provides external research. Emits per-project profiles, a venture radar, and concept maps. CLI via Typer, entrypoints `pathfinder init | scan | profile-all | report | ingest | graph-up | dashboard`.

## Command deck (August 2026)
`pathfinder dashboard` launches a loopback-only local dashboard on `http://127.0.0.1:8766` with seven panels: Situation Room, searchable Project Registry, Venture Radar, Pattern Matrix, local-model Sparring Room, background Operations deck, and Self-Improvement review. It reads the same profiles and reports as the CLI, so either interface works without migration. Long profiling, synthesis, reflection, and sparring runs execute as background jobs; the browser polls status and refreshes the portfolio snapshot on completion. `--no-browser` starts headless. `pathfinder ingest --prune` makes Neo4j exactly match the current `data/profiles/` set, dropping stale projects from older scans.

## Dependencies
ddgs, neo4j, pydantic, rich, typer. Docker Compose for the Neo4j backend. OMLX (OpenAI-compatible) as the LLM. Python ≥3.11, Apache-2.0.

## Acknowledgements
Pattern Engine direction credits Daniel Miessler's Fabric and its community pattern library; the codebase-understanding / navigable-knowledge-graph direction credits Lum1104's Understand Anything (including `.understand-anything/knowledge-graph.json` import). Attribution preservation for imported patterns is an explicit design requirement.

## CI/CD
No CI workflows. `uv sync --dev --no-editable`; CLI entrypoint `project_intel/cli.py`. `QUICKSTART.md` holds the copy-pasteable setup + self-improvement runbook; `ROADMAP.md` and `PATTERN_ENGINE.md` carry the forward design.

## Entities and topics
- [[wiki-vs-rag]] — related knowledge-over-a-corpus retrieval question
- [[gitnexus-fleet]] — also reasons over local repositories at scale
- [[local-mlx-responsesAPI-server]] — OMLX/OpenAI-compatible local backend it targets
- [[ai-os-1]] — same corpus-as-source-of-truth stance, applied to a design rather than a portfolio
- Tags: [python, langgraph, mlx, rag]
