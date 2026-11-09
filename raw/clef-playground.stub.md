---
id: clef-playground
name: Clef playground
repo_path: ~/Documents/sw30labs/repos/clef-playground
remote_url: https://github.com/sw30labs/clef-playground.git
primary_language: Python
framework: FastAPI + MLX (Cloudflare Clef 27B 8-bit)
category: local-inference-mlx
stacks: [mlx]
ingested: 2026-11-09
last_commit_date: 2026-11-02
---

## Purpose
Run Cloudflare Clef locally on Apple Silicon with a browser playground and a SystemOne-compatible decision API. Uses the community 27B 8-bit MLX conversion (`mlx-community/clef-8bit`) with the custom decision head kept in BF16. It is a decision model (`choice` / `noul` / `score`), not chat generation. Apache-2.0; not affiliated with Cloudflare or the MLX community.

## Architecture
- `playground.py` — FastAPI server on loopback `:8766` (`GET /health`, `POST /v1/systemone`); localhost-only, single model, serialised main-thread inference.
- `playground.html` — single-file vanilla browser UI.
- `download_model.py` + `model-manifest.json` — revision-pinned download with size verification; `--verify-only` for offline check.
- `vendor/clef_mlx.py` — upstream MLX adapter vendored unchanged.
- Inputs above 16,384 tokens are rejected rather than truncated; text/JSON only.
- `smoke_test.py` covers three synthetic cases (invoice paid/overdue, checkout outage); M3 Ultra 512 GB notes: 2.7–4.2 s/case, peak MLX ~30.3 GB.
- Retrospective ADRs under `docs/adr/` (offline-only, pinned revision, SystemOne endpoint, never-truncate, etc.).

## Dependencies
Python 3.12, Apple Silicon, ~30 GB model + env; `requirements.lock.txt`. Publisher recommends ≥48 GB unified memory.

## CI/CD
No GitHub Actions in tip; local smoke via `smoke_test.py`. Double-click `start.command` launcher on macOS.

## Entities and topics
- [[local-inference-mlx]]
- Tags: [mlx, apple-silicon, fastapi, llm, local-inference]
