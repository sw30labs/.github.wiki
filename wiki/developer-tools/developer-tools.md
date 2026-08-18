---
id: developer-tools
title: Developer Tools
tags: [python, cli, mcp, ocr, llm, openai, benchmark, langgraph, security, mlx, cuda]
created: 2026-04-11
updated: 2026-08-18
freshness: fresh
---

# Developer Tools

## Summary
The Developer Tools category spans 9 repositories covering code intelligence (GitNexus Fleet), AI-powered documentation and diagram generation (AutoGen Doc Generator, AutoGen Mermaid Generator), document format conversion (OllamaPDF2Markdown, Word-to-Markdown Converter, Nemotron Parse on DGX Spark), repository packaging (RepoBundle), media utilities (Animated GIF Creator), and file hygiene (Cleanroom). The AutoGen-based tools share a common pyautogen 0.3.1 foundation; the format converters address the recurring need to move content between formats for LLM ingestion pipelines and now span Apple-Silicon (Ollama) and NVIDIA-Blackwell (Nemotron Parse) backends. Cleanroom is the first repo here to be *agentic* about a single file rather than batch-converting many.

## Key claims
- GitNexus Fleet indexes repositories into KuzuDB graph databases capturing functions, classes, files, call graphs, imports, and community structure. [^src:gitnexus-fleet]
- The tool runs in three phases: parallel cloning (5 workers), parallel indexing (3 workers via GitNexus), and MCP server + HTTP dashboard startup. [^src:gitnexus-fleet]
- Queries are served via MCP (stdio protocol) supporting query, impact analysis, context retrieval, and Cypher graph queries. [^src:gitnexus-fleet]
- AutoGen Doc Generator uses pyautogen 0.3.1 GroupChat with specialized agents (code analyst, documentation writer, quality reviewer) to auto-generate comprehensive documentation from any codebase. [^src:autogen-doc-generator]
- AutoGen Mermaid Generator uses a similar GroupChat pattern with a coder agent, manager agent, and Autogen manager to generate Mermaid diagrams from source code with quality-gated iterations. [^src:autogen-mermaid-generator]
- OllamaPDF2Markdown converts PDF pages to images then processes them through Ollama multimodal models (Mistral Small 3.1 24B) with intermediate saves every 5 pages for crash resilience. [^src:ollama-pdf2markdown]
- RepoBundle serializes an entire Git repository (text + binary files) into a single human-readable text file using only Python stdlib — no external dependencies. A Raycast-inspired desktop GUI (`scripts/gui.py`) was added in April 2026, wrapping the CLI export/import workflows in a tkinter interface. [^src:repobundle]
- Word-to-Markdown Converter preserves heading hierarchy, bullet lists, and table structures when converting .docx to Markdown. [^src:word-to-markdown-converter]
- Animated GIF Creator supports both image-folder-to-GIF and MOV-to-GIF workflows with automatic resizing and configurable frame duration. [^src:animated-gif-creator]
- Nemotron Parse on DGX Spark wraps NVIDIA's <1 B-parameter document-understanding model (ViT-H C-RADIO encoder → mBART decoder) on Grace Blackwell GB10, exposing both transformers and vLLM backends through a single postprocessing path. [^src:nemotron-parse-spark]
- The Nemotron v1.2 prompt requires exactly four directive tokens after `</s><s>`; the harness pins them in `DEFAULT_PROMPT` and guards the constants with a `TestPromptConstants` test, since dropping any one silently degrades output structure. [^src:nemotron-parse-spark]
- The harness's image-sizing contract enforces the model card's 1024×1280 min / 1664×2048 max envelope through a single `iter_document_images` entrypoint — bypassing it produces silent quality degradation. [^src:nemotron-parse-spark]
- Cleanroom runs a four-agent LangGraph pipeline (Analyze → Recommend → Remediate → QA) over a single file of any format, writing a `*.cleaned.*` sibling rather than mutating the original in place. [^src:cleanroom]
- Cleanroom's deterministic phases need no LLM at all, so a `safe` run produces a working cleaned file with the model endpoint offline; semantic read, rewrite, and judge steps are attempted and degrade rather than fail. [^src:cleanroom]
- Cleanroom separates what it can prove from what it cannot: invisible-Unicode and AI-frontmatter removal are counted and verifiable, container metadata is partial, statistical text-watermark reduction and the QA verdict are explicitly best-effort, and C2PA soft binding, pixel/audio/video watermarks, and training backdoors are out of scope. [^src:cleanroom]
- Cleanroom ships the org's provider seam as a first-class config: `provider: omlx | dgx` in `cleanroom.yaml`, with precedence explicit-args → env → YAML → defaults, unknown keys rejected loudly, and secrets confined to env vars. [^src:cleanroom]
- Cleanroom's dashboard is loopback-only by construction — loopback binding *and* a loopback `Host` check — matching the local-only posture of Skillspector's bridge and Venture Pathfinder's command deck. [^src:cleanroom]

## Open questions
- Could GitNexus Fleet's graph indices feed into the org wiki for automated cross-repo dependency mapping?
- Could AutoGen Doc Generator + AutoGen Mermaid Generator be composed into a single documentation pipeline?
- Is OllamaPDF2Markdown superseded by the Qwen-based OCR tools in local-inference-mlx for Apple Silicon users — and by Nemotron Parse on the NVIDIA side?
- How do Nemotron Parse's bounding-box + class outputs compare with DeepSeek-VL2 and Qwen3-VL on the same arXiv / NIST sample set?
- Cleanroom and Skillspector both detect invisible-Unicode and ASCII smuggling with their own rule code. Should one of them own that detector?
- Cleanroom flags container metadata but does not strip it, pending exiftool/c2patool. Does that land as a dependency, or as a `pdf`-style optional extra?

## Related
- [[local-inference-mlx]] (complementary local AI tooling; OllamaPDF2Markdown overlaps with Qwen VL OCR; Cleanroom's default `omlx` provider lives here)
- [[local-inference-dgx]] (Cleanroom's `dgx` provider targets the shared vLLM host)
- [[agentic-frameworks]] (AutoGen tools share agent orchestration patterns; Cleanroom is the category's LangGraph entry)
- [[ai-security-pentesting]] (Cleanroom and Skillspector overlap on provenance-mark and smuggling detection)

## Articles
- [[gpt-5-5-voice-carplay-interface|GPT-5.5 Voice on iOS and CarPlay: A Real Interface Breakthrough]] — 2026-07-29.
  *Sometimes the breakthrough is the interface finally fitting the human.* [^src:articles-published §gpt-5-5-voice-carplay-interface]
- [[timeline|Navigating the AI Coding Boom: Why Zero Trust Still Rules]] — 2025-03-25. [^src:zero-trust-ai-coding-boom]

## Sources
[^src:gitnexus-fleet]: raw/gitnexus-fleet.stub.md
[^src:autogen-doc-generator]: raw/autogen-doc-generator.stub.md
[^src:autogen-mermaid-generator]: raw/autogen-mermaid-generator.stub.md
[^src:ollama-pdf2markdown]: raw/ollama-pdf2markdown.stub.md
[^src:repobundle]: raw/repobundle.stub.md
[^src:word-to-markdown-converter]: raw/word-to-markdown-converter.stub.md
[^src:animated-gif-creator]: raw/animated-gif-creator.stub.md
[^src:nemotron-parse-spark]: raw/nemotron-parse-spark.stub.md
[^src:cleanroom]: raw/cleanroom.stub.md
[^src:zero-trust-ai-coding-boom]: raw/zero-trust-ai-coding-boom.stub.md
[^src:articles-published]: raw/articles-published.stub.md
