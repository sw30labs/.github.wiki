---
id: nightshift
name: Nightshift
repo_path: ~/Documents/sw30labs/repos/nightshift
remote_url: https://github.com/sw30labs/nightshift.git
primary_language: Python
framework: LangGraph + stdlib HTTP command deck
category: agentic-frameworks
stacks: [agentic, langgraph, cli]
ingested: 2026-09-02
last_commit_date: 2026-09-02
---

# nightshift

## Purpose
Local overnight coding agent. Pick an existing git project, press Run, sleep.
Two heterogeneous local LLMs (Spark DS4 writer + Mac oMLX critic) run a Ralph
loop against a frozen three-item brief until remaining_count hits zero or the
clock halt (default 06:00 local). Morning deliverable is a `night/YYYY-MM-DD`
branch, a LoopScope replay, and `.nightshift/summary.md` — a branch you can
`git diff`, not a chatbot transcript. Personal-capacity OSS; morning review is
VS Code. Apache-2.0.

## Architecture
- Critic (Mac oMLX / GLM-5.3-Flash) freezes exactly three checkable upgrades at
  minute 0, then scores, reverts gold-plating, and never writes project body.
- Writer (Spark DS4 / deepseek-v4-flash via OpenAI-compatible :8000) edits only
  inside the target repo; no network from the writer.
- Host runs real check commands (pytest, scripts, file greps); host output is
  truth, not model opinion.
- Stdlib HTTP command deck on :43171 (no React/Vue/Next). LoopScope on :7788
  preferred; JSONL + tiny stdlib page if LoopScope missing.
- LangGraph hard dependency for the cycle graph; plain state-machine fallback
  only if import fails.

## Dependencies
langgraph≥0.2; optional loopscope (git), pytest for `[dev]`. Python ≥3.11.
Console script: `nightshift`. Setup: `./setup_and_run.sh` (`--live`, `--mock`,
`--demo`).

## CI/CD
Cloud CI uses `--mock` / `NIGHTSHIFT_MOCK=1` (no live GPUs). Local tests under
`tests/` cover brief freeze, revert, host checks, secret hygiene, writer
timeout, critic no-write, deck, observe bind.

## Entities and topics
- [[loopscope]]
- [[ralph-dgx]]
- [[spark-serve]]
- Tags: [agentic, langgraph, ralph, overnight, cli, local-inference]
