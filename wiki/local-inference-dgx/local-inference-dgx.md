---
id: local-inference-dgx
title: Local Inference & DGX Spark
tags: [python, cuda, vllm, llm, local-inference, langgraph, chromadb, video, cli, qwen]
created: 2026-07-22
updated: 2026-09-02
freshness: fresh
---

# Local Inference & DGX Spark

## Summary
The CUDA counterpart to [[local-inference-mlx]]: repositories whose product is local inference on NVIDIA DGX Spark (GB10, Linux aarch64). Three live here today — the DGX-only fork of the ScreenLens video-intelligence pipeline, AI-OS-1 (a *design corpus* rather than a runtime, aimed at multi-Spark MoE serving), and spark-serve (Mac CLI that swaps the catalogued vLLM recipe on a live two-Spark cluster endpoint). The third, the ternary-quantized 27B chat stack on a custom llama.cpp fork, was archived on 2026-08-18. Purpose-specific DGX ports (driftlab-dgx, tslit-dspy-dgx, ralph-dgx) stay with their sibling categories and are tracked cross-cuttingly via the `dgx` stack in [[Sitemap-Stacks]]. The recurring host pattern: one shared local vLLM server on :8000 (Qwen3.6-27B-FP8 or Qwen3-Coder-Next-FP8) serving several projects, plus a shared HF model cache under `~/models/huggingface`.

AI-OS-1 is the category's first move past single-box work: everything else here assumes one Spark, while AI-OS-1 asks what changes when there are N of them on a ConnectX-7 fabric.

## Key claims
- ScreenLens-DGX is the DGX-only fork of dual-platform screen-lens: identical LangGraph pipeline (SSIM + pHash + HSV keyframing → captioning → OpenCLIP → ChromaDB → reconstruction), but captioning always targets vLLM :8000 with Qwen3.6-27B-FP8 at concurrency 2 — the macOS/oMLX path is removed entirely. [^src:screen-lens-dgx]
- ScreenLens-DGX ships a Docker path (`compose.dgx-spark.yaml`) alongside the bare-metal setup script — the first containerized deployment in the ScreenLens family. [^src:screen-lens-dgx]
- AI-OS-1 is published as a research corpus, not a runtime: there is no `src/` on purpose, `PAPER.md` is the source of truth, and implementation is gated on Phase 0 lab measurements. [^src:ai-os-1]
- AI-OS-1's thesis is that decode on CX7-connected Sparks is bound by sequential activation hops when a fitting model is pipeline-split, and by cold-expert traffic when unified memory is oversubscribed; a model-aware OS that sees phase, layer kind, and expert ids can admit, place, and prefetch around both. [^src:ai-os-1]
- The bandwidth budget is stated explicitly: 273 GB/s memory bandwidth per box is the intended remaining bound, inter-box ConnectX-7 at 200 Gbps is first-order, and on-die NVLink-C2C is not an inter-box link. [^src:ai-os-1]
- Design claims stay separable from measured ones via a closed C1–C5 confidence rubric — new mechanisms start at C2 and cannot reach C4/C5 without a lab. [^src:ai-os-1]
- AI-OS-1's forum is an append-only knowledge graph over a Tier-0 ontology (Claim, Decision, Challenge, Experiment, Evidence, …) with 13 closed relation verbs; a Challenge forks a Claim rather than deleting it. [^src:ai-os-1]


- spark-serve is the Mac-side operator for a live two-node DGX Spark vLLM endpoint: SSH/docker/NCCL stay in the Python CLI; the SwiftUI app only shells out; `up` refuses foreign occupants on :8000 and never touches local oMLX. [^src:spark-serve]
- Catalogued models live in a gitignored `models.toml` (vllm or dsv4 wrappers); this is not a cluster bring-up guide — fabric and pairing stay with NVIDIA's DGX Spark docs. [^src:spark-serve]

## Resolved questions
- *Could the dual-platform split (mlx/dgx sibling repos) converge on a single repo with a provider-neutral inference seam instead of two trees?* — **Partly yes, as of August 2026.** ScreenLens's mainline (`screen-lens-mlx`) re-absorbed a CUDA path: one shared OpenAI-compatible client serves both vLLM and oMLX, platform detection changes defaults rather than the pipeline, and `--vllm-*` / `--omlx-*` flags both resolve to provider-neutral options. `screen-lens-dgx` still exists as a separate tree, so the fork has not been retired — but the seam that would allow it has shipped. Cleanroom was born with the same seam (`provider: omlx | dgx` in one YAML). [^src:screenlens] [^src:cleanroom]

## Open questions
- Will the remaining MLX-only media wrappers (Sulphur, LongCat, ACE-Step) grow DGX siblings — and if so, does a shared vLLM multimodal endpoint replace their per-app runtimes? The August archive sweep removed four of their siblings, so the question may now answer itself by attrition.
- Now that the mainline ScreenLens carries a vLLM path, does `screen-lens-dgx` still earn a separate tree, or does it become a deployment profile?
- AI-OS-1 assumes N ≥ 2 Sparks. Does the lab exist yet, and which Phase 0 measurement moves the first C2 claim to C4?

## Related
- [[local-inference-mlx]] (the Apple Silicon half of every dual-platform pair)
- [[oscal-compliance]] (driftlab-dgx carries the runtime compliance observer to this host)
- [[ai-security-pentesting]] (tslit-dspy-dgx runs its detection brain on the shared vLLM stack)
- [[agentic-frameworks]] (ralph-dgx points DeepAgents Code CLI at the same server; Nightshift's writer defaults to spark-serve ds4; AI-OS-1's research plane assumes that outer loop)
- [[developer-tools]] (cleanroom targets this host as a provider; nemotron-parse-spark, the org's first DGX Spark repo, is archived)

## Sources
[^src:screen-lens-dgx]: raw/screen-lens-dgx.stub.md
[^src:ai-os-1]: raw/ai-os-1.stub.md
[^src:spark-serve]: raw/spark-serve.stub.md
[^src:screenlens]: raw/screenlens.stub.md
[^src:cleanroom]: raw/cleanroom.stub.md
