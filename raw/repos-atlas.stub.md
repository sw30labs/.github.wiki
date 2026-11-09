---
id: repos-atlas
name: repos-atlas
repo_path: ~/Documents/sw30labs/repos/repos-atlas
remote_url: https://github.com/sw30labs/repos-atlas.git
primary_language: Python
framework: stdlib-only CLI → static HTML
category: developer-tools
stacks: [cli]
ingested: 2026-11-09
last_commit_date: 2026-10-08
---

## Purpose
Dependency-free local repo atlas: survey a folder of Git repos with Python stdlib only, then write one self-contained HTML dashboard (commit-pulse chart, project map, language mix, attention list, searchable table). Optional local-model briefs plus Focus-next / Let-go panels driven by a private `goals.md`. Apache-2.0.

## Architecture
- `survey.py` — walk repos (any depth), never mutates inspected trees; writes `survey.json`.
- `atlas.py` — render `index.html` (or `--demo` → fictional fixture → `demo.html`).
- `review.py` — optional OpenAI-compatible briefs; only loopback endpoints and `https://api.openai.com` accepted; cloud use prints a `CLOUD:` banner before the first call.
- Focus scoring is arithmetic (goal fit × momentum × stage × distance); model picks up to three from the top five.
- ADRs cover one-static-file, survey-does-not-mutate, prune-by-marker, reading≠measuring, local-reasoning contract, focus-is-arithmetic, OpenAI endpoint.

## Dependencies
Python 3.10+, Git on PATH. Runtime dependencies: none (stdlib only). Optional local model server or OpenAI key via `.env`.

## CI/CD
GitHub Actions `ci.yml` + `secrets.yml`; Dependabot; tests on Linux/macOS/Windows (`test_repos_atlas.py`, `test_public_release.py`).

## Entities and topics
- [[developer-tools]]
- Tags: [python, cli, llm]
