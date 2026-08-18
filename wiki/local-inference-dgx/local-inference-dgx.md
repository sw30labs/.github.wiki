---
id: local-inference-dgx
title: Local Inference & DGX Spark
tags: [python, cuda, vllm, llm, local-inference, langgraph, chromadb, video, cli, qwen]
created: 2026-07-22
updated: 2026-08-18
freshness: fresh
---

# Local Inference & DGX Spark

## Summary
The CUDA counterpart to [[local-inference-mlx]]: repositories whose product is local inference on NVIDIA DGX Spark (GB10, Linux aarch64). Three live here today — a ternary-quantized 27B chat stack on a custom llama.cpp fork, the DGX-only fork of the ScreenLens video-intelligence pipeline, and AI-OS-1, a *design corpus* rather than a runtime, aimed at multi-Spark MoE serving. Purpose-specific DGX ports (driftlab-dgx, tslit-dspy-dgx, ralph-dgx, nemotron-parse-spark) stay with their sibling categories and are tracked cross-cuttingly via the `dgx` stack in [[Sitemap-Stacks]]. The recurring host pattern: one shared local vLLM server on :8000 (Qwen3.6-27B-FP8 or Qwen3-Coder-Next-FP8) serving several projects, plus a shared HF model cache under `~/models/huggingface`.

AI-OS-1 is the category's first move past single-box work: everything else here assumes one Spark, while AI-OS-1 asks what changes when there are N of them on a ConnectX-7 fabric.

## Key claims
- Ternary Bonsai 27B runs the Prism ML ternary-quantized 27B chat model (~7.2 GB Q2_0 GGUF) on DGX Spark via the PrismML llama.cpp CUDA fork, fronted by `llama-server` (OpenAI-compatible, :8080) and a Textual TUI with thinking-stream display. [^src:bonsai-ternary-27b-dgx]
- Model weights stay out of the repos: DGX projects share one HF cache (`~/models/huggingface`), the same convention across the Desktop DGX fleet. [^src:bonsai-ternary-27b-dgx]
- ScreenLens-DGX is the DGX-only fork of dual-platform screen-lens: identical LangGraph pipeline (SSIM + pHash + HSV keyframing → captioning → OpenCLIP → ChromaDB → reconstruction), but captioning always targets vLLM :8000 with Qwen3.6-27B-FP8 at concurrency 2 — the macOS/oMLX path is removed entirely. [^src:screen-lens-dgx]
- ScreenLens-DGX ships a Docker path (`compose.dgx-spark.yaml`) alongside the bare-metal setup script — the first containerized deployment in the ScreenLens family. [^src:screen-lens-dgx]
- AI-OS-1 is published as a research corpus, not a runtime: there is no `src/` on purpose, `PAPER.md` is the source of truth, and implementation is gated on Phase 0 lab measurements. [^src:ai-os-1]
- AI-OS-1's thesis is that decode on CX7-connected Sparks is bound by sequential activation hops when a fitting model is pipeline-split, and by cold-expert traffic when unified memory is oversubscribed; a model-aware OS that sees phase, layer kind, and expert ids can admit, place, and prefetch around both. [^src:ai-os-1]
- The bandwidth budget is stated explicitly: 273 GB/s memory bandwidth per box is the intended remaining bound, inter-box ConnectX-7 at 200 Gbps is first-order, and on-die NVLink-C2C is not an inter-box link. [^src:ai-os-1]
- Design claims stay separable from measured ones via a closed C1–C5 confidence rubric — new mechanisms start at C2 and cannot reach C4/C5 without a lab. [^src:ai-os-1]
- AI-OS-1's forum is an append-only knowledge graph over a Tier-0 ontology (Claim, Decision, Challenge, Experiment, Evidence, …) with 13 closed relation verbs; a Challenge forks a Claim rather than deleting it. [^src:ai-os-1]

## Resolved questions
- *Could the dual-platform split (mlx/dgx sibling repos) converge on a single repo with a provider-neutral inference seam instead of two trees?* — **Partly yes, as of August 2026.** ScreenLens's mainline (`screen-lens-mlx`) re-absorbed a CUDA path: one shared OpenAI-compatible client serves both vLLM and oMLX, platform detection changes defaults rather than the pipeline, and `--vllm-*` / `--omlx-*` flags both resolve to provider-neutral options. `screen-lens-dgx` still exists as a separate tree, so the fork has not been retired — but the seam that would allow it has shipped. Cleanroom was born with the same seam (`provider: omlx | dgx` in one YAML). [^src:screenlens] [^src:cleanroom]

## Open questions
- Will the remaining MLX-only media wrappers (LTX, Sulphur, LongCat) grow DGX siblings — and if so, does a shared vLLM multimodal endpoint replace their per-app runtimes?
- Now that the mainline ScreenLens carries a vLLM path, does `screen-lens-dgx` still earn a separate tree, or does it become a deployment profile?
- AI-OS-1 assumes N ≥ 2 Sparks. Does the lab exist yet, and which Phase 0 measurement moves the first C2 claim to C4?

## Related
- [[local-inference-mlx]] (the Apple Silicon half of every dual-platform pair)
- [[oscal-compliance]] (driftlab-dgx carries the runtime compliance observer to this host)
- [[ai-security-pentesting]] (tslit-dspy-dgx runs its detection brain on the shared vLLM stack)
- [[agentic-frameworks]] (ralph-dgx points DeepAgents Code CLI at the same server; AI-OS-1's research plane assumes that outer loop)
- [[developer-tools]] (nemotron-parse-spark was the org's first DGX Spark repo; cleanroom targets this host as a provider)

## Sources
[^src:bonsai-ternary-27b-dgx]: raw/bonsai-ternary-27b-dgx.stub.md
[^src:screen-lens-dgx]: raw/screen-lens-dgx.stub.md
[^src:ai-os-1]: raw/ai-os-1.stub.md
[^src:screenlens]: raw/screenlens.stub.md
[^src:cleanroom]: raw/cleanroom.stub.md
