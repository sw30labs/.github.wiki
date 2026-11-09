<!--
id: singularity-atlas
title: The Singularity Atlas
compound: product
repo: singularity-atlas
updated: 2026-11-09
diagram_pin: cathrynlavery/diagram-design@4da4dfb
-->

# The Singularity Atlas

The AI build-out does not arrive as one story. It arrives as fourteen tabs. This is the board.

[singularity-atlas](https://github.com/sw30labs/singularity-atlas) fuses public feeds — models, fabs, capital, robots, launches — into a globe, eight vectors, a 0–100 Singularity Index, and a daily brief written on-machine. No API keys. Nothing uploaded. Apache 2.0 on the code. [^src:singularity-atlas]

Two clocks, on purpose:

- **Local live** — `http://localhost:8055`. Ingest every 15 minutes *inside* uvicorn. Stops when the process stops.
- **Public 24h** — static board in companion repo [[singularity-atlas-site]] (dated `YYYY-MM-DD/` folders with `snapshot.json` + `board.png`). Yesterday’s board, replaced at least daily. Not the FastAPI globe.

## How it compounds

![Public feeds through LangGraph into Neo4j, an optional Ollama brief, and a zero-build dashboard](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/singularity-atlas/architecture.png)

*Sources → LangGraph ingest → Neo4j. The Daily Loop is optional. The dashboard is local. The dashed line to Pages is the snapshot, not a live socket.*

## Layer by layer

| | Layer | Where | Job | Non-negotiable |
| ---: | --- | --- | --- | --- |
| 1 | **Feeds** | `singularity_atlas/config.py` | Public sources only. Datacenters, fabs, labs, pads, capital, models. | No API keys. No accounts. |
| 2 | **Ingest** | LangGraph + APScheduler | Every 15 min inside the dashboard process. `POST /api/ingest` for a manual cycle. | Ingest dies when uvicorn dies. Not cron-inside-the-app forever. |
| 3 | **Graph** | Neo4j (`:7476` / bolt `:7689`) | Stories, entities, co-mentions. | The graph stays on the machine that runs Atlas. |
| 4 | **Index** | composite 0–100 | Capability · Compute · Capital · Embodiment · Agency · Security · Space · Culture. Slow Takeoff → Point of Inflexion → Singularity dial. | A number with a date, not a prophecy. |
| 5 | **Brief** | *The Daily Loop* | qwen3 on Ollama, or heuristics if Ollama is down. | LLM is optional. The board still works. |
| 6 | **Dashboard** | FastAPI `:8055` | Globe, eight panels, convergence radar (entities crossing ≥2 streams in 72h), Loop Archive search. | Local. Not GitHub Pages. |
| 7 | **Public snapshot** | [[singularity-atlas-site]] | Frozen Daily Loop + index + vectors + globe capture, published as dated static folders. | Last 24 hours. No Neo4j. No `ref/`. |

### Edges

| Wired | Still a gap |
| --- | --- |
| Public-feed ingest, no keys | Live atlas and public site are separate repos — exporter lives outside this tree |
| In-process 15-min scheduler | Convergence radar still richest on the local board |
| Optional Ollama Daily Loop | |
| Licence fence around `ref/` | |
| Public 24h board via [[singularity-atlas-site]] (daily dated snapshots since 2026-10-09) | |

## What never ships

`ref/` is gitignored. A local *Innermost Loop* archive (all rights reserved) and a local *Accelerando* (CC BY-NC-ND) may sit on a developer machine. This repository does not redistribute either. The public snapshot is public feeds plus the on-machine brief — not the corpus.

## Run it

```bash
./setup_and_run.sh --sync    # → http://localhost:8055
```

Docker Neo4j, uv, optional Ollama. Fresh clone starts with an empty Loop archive until `--sync` or the daily job pulls the public Substack feed (latest 20 editions into `data/loop_issues/`).

## Related

- [[agentic-frameworks]]
- [[singularity-atlas-site]] — static public 24h board companion (dated snapshots; no Neo4j / no `ref/`)
- [[loopscope]] — local live dashboard for graphs; Atlas is the other local board, for the build-out rather than one agent
- [[ai-security-pentesting]]

## Sources

[^src:singularity-atlas]: raw/singularity-atlas.stub.md
[^src:singularity-atlas-site]: raw/singularity-atlas-site.stub.md
