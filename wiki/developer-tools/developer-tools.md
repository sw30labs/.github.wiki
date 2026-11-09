---
id: developer-tools
title: Developer Tools
tags: [python, cli, mcp, llm, openai, langgraph, security, mlx, cuda]
created: 2026-04-11
updated: 2026-11-09
freshness: fresh
---

# Developer Tools

## Summary
The Developer Tools category spans 7 live repositories: code intelligence (GitNexus Fleet), repository packaging (RepoBundle), file hygiene (Cleanroom), dual-Spark desk infrastructure ([[dgx-spark-roce-lab]] lab notes + [[twin-dgx-spark-petg-wall-mounts]] PETG CAD), a native macOS four-pane RDP workspace ([[quadrdp]]), and a dependency-free local repo atlas ([[repos-atlas]]). The category has thinned twice. The pyautogen 0.3.1 generation — the two AutoGen generators, OllamaPDF2Markdown, Word-to-Markdown Converter — was archived through 2025; the 2026-08-18 sweep then took Nemotron Parse on DGX Spark and Animated GIF Creator, retiring the format-conversion and media-utility threads outright. What remains treats repositories, files, and the physical/cluster desk as first-class objects: index them, bundle them, clean them, cable them, mount them. Cleanroom is the only one that is *agentic* about a single file rather than batch-processing many.

## Key claims
- GitNexus Fleet indexes repositories into KuzuDB graph databases capturing functions, classes, files, call graphs, imports, and community structure. [^src:gitnexus-fleet]
- The tool runs in three phases: parallel cloning (5 workers), parallel indexing (3 workers via GitNexus), and MCP server + HTTP dashboard startup. [^src:gitnexus-fleet]
- Queries are served via MCP (stdio protocol) supporting query, impact analysis, context retrieval, and Cypher graph queries. [^src:gitnexus-fleet]
- RepoBundle serializes an entire Git repository (text + binary files) into a single human-readable text file using only Python stdlib — no external dependencies. A Raycast-inspired desktop GUI (`scripts/gui.py`) was added in April 2026, wrapping the CLI export/import workflows in a tkinter interface. [^src:repobundle]
- Cleanroom runs a four-agent LangGraph pipeline (Analyze → Recommend → Remediate → QA) over a single file of any format, writing a `*.cleaned.*` sibling rather than mutating the original in place. [^src:cleanroom]
- Cleanroom's deterministic phases need no LLM at all, so a `safe` run produces a working cleaned file with the model endpoint offline; semantic read, rewrite, and judge steps are attempted and degrade rather than fail. [^src:cleanroom]
- Cleanroom separates what it can prove from what it cannot: invisible-Unicode and AI-frontmatter removal are counted and verifiable, container metadata is partial, statistical text-watermark reduction and the QA verdict are explicitly best-effort, and C2PA soft binding, pixel/audio/video watermarks, and training backdoors are out of scope. [^src:cleanroom]
- Cleanroom ships the org's provider seam as a first-class config: `provider: omlx | dgx` in `cleanroom.yaml`, with precedence explicit-args → env → YAML → defaults, unknown keys rejected loudly, and secrets confined to env vars. [^src:cleanroom]
- Cleanroom's dashboard is loopback-only by construction — loopback binding *and* a loopback `Host` check — matching the local-only posture of Skillspector's bridge and STRIDE-Lite's GUI. [^src:cleanroom]

- dgx-spark-roce-lab records a 2026-09-05 measure→compare→pick on a one-cable dual DGX Spark (N911 QSFP DAC): Netplan `40-cx7.yaml` fabric on `.100`/`.101`, MTU 9000, winning NCCL config and dead ends, plus a scoped sudoers drop-in. [^src:dgx-spark-roce-lab]
- twin-dgx-spark-petg-wall-mounts is a Rev-1 digital prototype — PETG wall shelves for two Sparks and two Noctua NF-A12x15 fans on a Bambu H2S. Meshes passed geometry/slicing checks; they have not been printed, fitted, or load-rated. Exhaust faces the room so NVIDIA's 400 mm rear clearance uses room depth. [^src:twin-dgx-spark-petg-wall-mounts]

- QuadRDP is a native AppKit + FreeRDP 3 workspace: four inference-server desktops in one 2×2 window, Keychain-backed passwords, Connect all, expand/restore without reconnecting. [^src:quadrdp]
- repos-atlas surveys a folder of Git repos with Python stdlib only and writes one self-contained HTML atlas (pulse chart, map, attention list); optional local-model briefs plus Focus-next / Let-go panels from a private `goals.md`. [^src:repos-atlas]
- Survey never mutates inspected repos; the only allowed non-loopback model endpoint is `api.openai.com`, announced with a `CLOUD:` banner before the first call. [^src:repos-atlas]

## Open questions
- Could GitNexus Fleet's graph indices feed into the org wiki for automated cross-repo dependency mapping?
- Cleanroom and Skillspector both detect invisible-Unicode and ASCII smuggling with their own rule code. Should one of them own that detector?
- Cleanroom flags container metadata but does not strip it, pending exiftool/c2patool. Does that land as a dependency, or as a `pdf`-style optional extra?
- Do the RoCE lab notes and PETG mounts stay in Developer Tools, or graduate into a desk-infra drawer once more hardware artifacts land?

## Related
- [[local-inference-mlx]] (complementary local AI tooling; Cleanroom's default `omlx` provider lives here)
- [[local-inference-dgx]] (Cleanroom's `dgx` provider targets the shared vLLM host; [[spark-serve]] assumes the RoCE fabric these lab notes document)
- [[agentic-frameworks]] (Cleanroom is this category's LangGraph entry)
- [[ai-security-pentesting]] (Cleanroom and Skillspector overlap on provenance-mark and smuggling detection)

## Articles
- [[gpt-5-5-voice-carplay-interface|GPT-5.5 Voice on iOS and CarPlay: A Real Interface Breakthrough]] — 2026-07-29.
  *Sometimes the breakthrough is the interface finally fitting the human.* [^src:articles-published §gpt-5-5-voice-carplay-interface]
- [[timeline|Navigating the AI Coding Boom: Why Zero Trust Still Rules]] — 2025-03-25. [^src:zero-trust-ai-coding-boom]

## Sources
[^src:gitnexus-fleet]: raw/gitnexus-fleet.stub.md
[^src:repobundle]: raw/repobundle.stub.md
[^src:cleanroom]: raw/cleanroom.stub.md
[^src:zero-trust-ai-coding-boom]: raw/zero-trust-ai-coding-boom.stub.md
[^src:articles-published]: raw/articles-published.stub.md
[^src:dgx-spark-roce-lab]: raw/dgx-spark-roce-lab.stub.md
[^src:twin-dgx-spark-petg-wall-mounts]: raw/twin-dgx-spark-petg-wall-mounts.stub.md
[^src:quadrdp]: raw/quadrdp.stub.md
[^src:repos-atlas]: raw/repos-atlas.stub.md
