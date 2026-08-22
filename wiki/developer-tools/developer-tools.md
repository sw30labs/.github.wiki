---
id: developer-tools
title: Developer Tools
tags: [python, cli, mcp, llm, openai, langgraph, security, mlx, cuda]
created: 2026-04-11
updated: 2026-08-22
freshness: fresh
---

# Developer Tools

## Summary
The Developer Tools category spans 3 live repositories: code intelligence (GitNexus Fleet), repository packaging (RepoBundle), and file hygiene (Cleanroom). The category has thinned twice. The pyautogen 0.3.1 generation — the two AutoGen generators, OllamaPDF2Markdown, Word-to-Markdown Converter — was archived through 2025; the 2026-08-18 sweep then took Nemotron Parse on DGX Spark and Animated GIF Creator, retiring the format-conversion and media-utility threads outright. What is left is not a utility drawer but three tools that treat repositories and files as first-class objects: index them, bundle them, clean them. Cleanroom is the only one that is *agentic* about a single file rather than batch-processing many.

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

## Open questions
- Could GitNexus Fleet's graph indices feed into the org wiki for automated cross-repo dependency mapping?
- Cleanroom and Skillspector both detect invisible-Unicode and ASCII smuggling with their own rule code. Should one of them own that detector?
- Cleanroom flags container metadata but does not strip it, pending exiftool/c2patool. Does that land as a dependency, or as a `pdf`-style optional extra?

## Related
- [[local-inference-mlx]] (complementary local AI tooling; Cleanroom's default `omlx` provider lives here)
- [[local-inference-dgx]] (Cleanroom's `dgx` provider targets the shared vLLM host; the category's own DGX repo, Nemotron Parse, is archived)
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
