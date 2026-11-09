---
id: porterforcesai
name: PorterForcesAI
repo_path: ~/Documents/sw30labs/repos/PorterForcesAI
remote_url: https://github.com/sw30labs/PorterForcesAI.git
primary_language: Python
framework: LangGraph + Deep Agents + Ralph + FastAPI + Next.js UI
category: agentic-frameworks
stacks: [langgraph, agentic]
ingested: 2026-11-09
last_commit_date: 2026-10-30
---

## Purpose
PorterForcesAI 0.1 beta — local evidence-led Porter Five Forces board decision toolkit for AI engineers and technical strategists advising financial-services boards. Turns a strategic question into a five-forces analysis, traceable board brief, action/wait/no-action choices, deterministic economics, and content-bound human approval. Decision support only — not legal, investment, regulatory, or financial advice.

## Architecture
- Typed LangGraph workflow: frame → research/assess five forces → evidence ledger → challenge thesis → board brief → quality gates.
- Bounded Deep Agents research workers: DuckDuckGo only; hidden filesystem/shell/subagent tools excluded; ≤5 searches per force batch.
- Ralph supervisor: fresh analysis StateGraphs, independent goal evaluation, gap-specific repair, stall/budget/attempt stops.
- Deterministic NPV/ROI/payback/cost-of-delay calculators — LLM never invents ROI; missing stays missing.
- SQLite WAL for runs, searches, captures, immutable artifacts, exact-content approvals; POSIX advisory writer lease.
- Loopback FastAPI (`:8765`) + CLI + Contingency Atlas-inspired decision-room UI (`ui/`, Next.js on `:3000`).
- Offline demo mode (synthetic evidence) and live mode (local oMLX + DuckDuckGo). Checked-in test profile targets `Qwen3.8-27B-4bit` on oMLX `:8000`.
- Retrospective ADRs 007–019 and assumptions register landed 2026-10-30.

## Dependencies
Python 3.12, `uv`, Node.js 22+, npm; live analysis needs an OpenAI-compatible oMLX server. `uv.lock` + `ui/package.json`.

## CI/CD
Local test suite under `tests/` (workflow, ralph, economics, duckduckgo, egress, …). `./scripts/setup_and_run.sh` bootstraps API + UI.

## Entities and topics
- [[agentic-frameworks]]
- [[loopscope]] — Ralph loops elsewhere; this repo's Ralph is the board supervisor
- Tags: [langgraph, langchain, python, fastapi, llm, cli]
