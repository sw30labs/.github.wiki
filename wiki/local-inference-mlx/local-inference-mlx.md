---
id: local-inference-mlx
title: Local Inference & MLX
tags: [python, mlx, apple-silicon, local-inference, langgraph, tts, stt, audio, video, ocr, benchmark, fastapi, chromadb, lora, distillation]
created: 2026-04-11
updated: 2026-08-22
freshness: fresh
---

# Local Inference & MLX

## Summary
Twelve repositories forming a local AI toolkit for Apple Silicon via MLX — inference serving (MLX Local Server), model benchmarking (QwenBench), model distillation (MLX Distillation Explained), vision-language captioning (ScreenLens, Qwen3 VL OCR), video generation (Sulphur 2 Base, LongCat Video Avatar), speech synthesis (TARS-AI, Supertonic 3 TTS), song generation (ACE-Step 1.5), and speech recognition (MLX-YouTubeScribe, STTbench). The media-wrapper thread thinned sharply in August 2026: six of these repos were archived on 2026-08-18, taking the image-generation, text-to-video, audio-generation, audiobook, and speculative-decoding arms with them. What survives is the serving-and-measurement core plus the wrappers still in rotation.

## Key claims
- MLX Local Inference Server emulates 5 API surfaces (OpenAI Chat, OpenAI Responses, Azure OpenAI Chat, Azure OpenAI Responses, Anthropic Messages) as a drop-in local replacement with full tool/function calling support. [^src:local-mlx-responsesAPI-server]
- TARS-AI runs a complete conversational AI (LLM + TTS) locally, with both models served by a local OMLX server over the OpenAI protocol (`/v1/chat/completions` + `/v1/audio/speech`, Qwen3-TTS Voice Design) and configurable personality sliders; the July 2026 refactor moved it off in-process mlx-lm/mlx-audio. [^src:tars-ai]
- TARS-AI dropped LangGraph entirely in the 2026-07-31 refactor — the three-node StateGraph became a plain command registry plus a `ConversationOrchestrator`, and `langgraph` left the dependency list. Once both the LLM and the TTS live behind one HTTP seam, the graph had little left to orchestrate. [^src:tars-ai]
- TARS-AI now runs multi-character conversations (Brand, Dr. Mann, Prof. Brand, Murphy), each with its own voice description, and renders TTS on a background thread so one character speaks while the next is generating. [^src:tars-ai]
- ScreenLens uses hybrid keyframe detection (SSIM + pHash + HSV) to only capture distinct frames, captions them with a local multimodal model over an OpenAI-compatible `/v1` (Ollama fallback), and stores CLIP embeddings in ChromaDB for semantic video search; since v0.2 it also reconstructs code/docs/demo artifacts from recordings. [^src:screenlens]
- ScreenLens re-converged to dual-platform in August 2026: one shared OpenAI-compatible client now serves both vLLM (Linux/ARM64, CUDA) and oMLX (Apple Silicon, MPS), platform detection changes defaults rather than the pipeline, and provider-neutral `--backend`/`--inference-*` flags supersede — without breaking — the `--omlx-*` spellings. The July fork `screen-lens-dgx` still exists as its own tree. [^src:screenlens]
- ScreenLens splits inference into two roles against one endpoint — `vision` (captioning, verbatim OCR) and `text` (summaries, reconstruction plan/QA) — which resolve independently on Apple Silicon (Qwen3.6 sees, DeepSeek-V4-Flash reasons) and collapse to one checkpoint on DGX. A capability guard aborts a `transcribe` run whose OCR model is text-only. [^src:screenlens]
- A concrete oMLX failure mode is documented and guarded: `DeepSeek-V4-Flash-0731-MLX` emits its BOS token until the budget runs out when a multi-sentence system prompt accompanies an indented markdown list item — which every caption is. ScreenLens folds the system prompt into the user turn for `deepseek-v4` ids and raises `InferenceDegenerateError` rather than saving degenerate output. [^src:screenlens]
- QwenBench MLX benchmarks 6 Qwen 3.5 model sizes (0.8B → 35B) with auto-judge scoring, cost-efficiency ranking, and crash-resilient incremental saves. [^src:qwenbench-mlx]
- MLX Distillation Explained demonstrates a 5-step educational distillation pipeline from Claude Sonnet (teacher) to Llama 3.1 8B (student) via LoRA, orchestrated by LangGraph with verification gates. [^src:mlx-distillation-explained]
- Qwen3 VL OCR Script batch-captions images using a local 30B vision-language model with auto-download. [^src:qwen3-vl-python-ocr-script-mlx]
- MLX-YouTubeScribe transcribes YouTube videos/playlists offline using Whisper via MLX with optional Voxtral backend and speaker diarization. [^src:mlx-youtubescribe]

- Sulphur 2 Base wraps `MLXBits/sulphur-2-distill-mlx-q4` for local video generation via the `dgrauet/ltx-2-mlx` runtime with an optional `sulphur-promptenhancer-mlx-q8`; the last surviving consumer of the `ltx-2-mlx` runtime after LTX 2.3 MLX was archived. [^src:sulphur-2-base]
- Supertonic 3 MLX runs the `mlx-community/supertonic-3` TTS model via a vendored `supertonic_mlx` graph executor using JSON topology + NPZ weights — a non-standard model format compared to GGUF/safetensors. [^src:supertonic-3-mlx]

- STTbench benchmarks speech-to-text across cost, speed, and accuracy — the same audio through hosted OpenAI (`gpt-4o-transcribe`, `gpt-4o-mini-transcribe`) and local MLX Whisper — and reports WER split into substitution/deletion/insertion, so hallucinated insertions are distinguished from genuine mishearing. [^src:sttbench]
- ACE-Step 1.5 MLX wraps the ACE Studio/StepFun text-to-song model on Apple Silicon, generating full songs with vocals from a style prompt + lyrics; follows the [[local-mlx-wrapper-pattern]] (GUI port 8789) with OMLX-powered prompt/lyrics helpers. [^src:ace-step-1-5-mlx]
- LongCat Video Avatar 1.5 MLX drives a talking-avatar video model (`mlx-community/LongCat-Video-Avatar-1.5-q4-dmd-merged`) from a portrait + audio + prompt, wrapping the `xocialize/longcat-avatar-mlx` runtime (~24 GB q4, GUI port 8796). [^src:longcat-video-avatar-1-5-mlx]

## Open questions
- TARS-AI and ScreenLens now both consume a local OMLX server over the OpenAI protocol — could the remaining in-process MLX tools (QwenBench, the media wrappers) converge on the same seam?
- What is the quality gap between QwenBench-measured model scores and real-world task performance in ScreenLens and TARS-AI?
- TARS-AI shed LangGraph once its work was HTTP calls behind one seam. Which other repos here are carrying a graph that no longer earns its dependency?
- The `deepseek-v4` BOS-degeneration guard lives in ScreenLens. Cleanroom defaults to the same model family — does the fix need to move somewhere shared?

## Related
- [[agentic-frameworks]] (DeepAgent Azure CLI uses MLX server as backend, SST-AutoResearch uses MLX; loopscope watches the graphs these tools run)
- [[ai-security-pentesting]] (TSLIT uses llama.cpp for local inference; Skillspector's AI Analyst runs on the same oMLX seam)
- [[developer-tools]] (GitNexus Fleet complements local tooling; Cleanroom defaults to `provider: omlx`)
- [[local-inference-dgx]] (the CUDA half: screen-lens-dgx forks ScreenLens; Ternary Bonsai 27B chat is the DGX cousin of Bonsai Image)
- [[local-mlx-wrapper-pattern]] (the recurring shape these repos keep converging on)

## Articles
- [[timeline|Will ASICs Dethrone GPUs for LLM Inference?]] — 2024-07-12. [^src:asics-dethrone-gpus-llm]
- [[timeline|ASICs vs. GPUs: The Grid Is the Boss]] — 2025-12-15. [^src:asics-vs-gpus-grid]
- [[timeline|Custom Silicon Is Coming for GPUs]] — 2026-01-28. [^src:custom-silicon-gpt-story]
- [[timeline|Transforming Obsolete Crypto Mining Hardware]] — 2023-05-09. [^src:transforming-crypto-mining-hardware]

## Sources
[^src:tars-ai]: raw/tars-ai.stub.md
[^src:screenlens]: raw/screenlens.stub.md
[^src:qwenbench-mlx]: raw/qwenbench-mlx.stub.md
[^src:mlx-distillation-explained]: raw/mlx-distillation-explained.stub.md
[^src:local-mlx-responsesAPI-server]: raw/local-mlx-responsesAPI-server.stub.md
[^src:qwen3-vl-python-ocr-script-mlx]: raw/qwen3-vl-python-ocr-script-mlx.stub.md
[^src:mlx-youtubescribe]: raw/mlx-youtubescribe.stub.md
[^src:sulphur-2-base]: raw/sulphur-2-base.stub.md
[^src:supertonic-3-mlx]: raw/supertonic-3-mlx.stub.md
[^src:asics-dethrone-gpus-llm]: raw/asics-dethrone-gpus-llm.stub.md
[^src:asics-vs-gpus-grid]: raw/asics-vs-gpus-grid.stub.md
[^src:custom-silicon-gpt-story]: raw/custom-silicon-gpt-story.stub.md
[^src:transforming-crypto-mining-hardware]: raw/transforming-crypto-mining-hardware.stub.md
[^src:sttbench]: raw/sttbench.stub.md
[^src:ace-step-1-5-mlx]: raw/ace-step-1-5-mlx.stub.md
[^src:longcat-video-avatar-1-5-mlx]: raw/longcat-video-avatar-1-5-mlx.stub.md
