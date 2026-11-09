---
id: singularity-atlas-site
name: Singularity Atlas public site
repo_path: ~/Documents/sw30labs/repos/singularity-atlas-site
remote_url: https://github.com/sw30labs/singularity-atlas-site.git
primary_language: HTML
framework: static (globe.gl + vanilla JS)
category: agentic-frameworks
stacks: [cli]
ingested: 2026-11-09
last_commit_date: 2026-11-09
---

## Purpose
Static public 24h board for The Singularity Atlas — dated snapshot folders exported from the live Mac atlas, with globe, vectors, brief JSON, and entity graph slices. Companion to [[singularity-atlas]]; no Neo4j runtime and no `ref/` corpus. GitHub description: "Singularity Atlas public 24h board (static, published from the Mac)." Apache-2.0 implied by org default; tip has no README.

## Architecture
- Root `index.html` + `app.js` + `style.css` + vendored `globe.gl` drive the live board view.
- Dated folders `YYYY-MM-DD/` each hold `index.html`, `board.png`, and `snapshot.json` (keys include `si`, `vectors`, `graph`, `brief`, `feeds`, `convergence`, `last_ingest`).
- `data/` carries `state.json`, `entities.json`, and per-entity graph/archive JSON (openai, nvidia, anthropic, spacex, …).
- Cloudflare-style `_headers` and `404.html` present; publish appears to be a static host, not the FastAPI `:8055` globe.
- As of ingest tip, daily folders run continuously from 2026-10-09 through 2026-11-09 (29 snapshots); tip commit message: "Publish 24h public snapshot 2026-11-09 (live atlas)".

## Dependencies
None at runtime beyond the browser. No Python package, no model weights, no Neo4j.

## CI/CD
No `.github/workflows` in the shallow tip. Publishing is driven by the live atlas exporter on the Mac.

## Entities and topics
- [[singularity-atlas]] — live local board this site snapshots
- [[agentic-frameworks]]
- Tags: [cli, llm]
