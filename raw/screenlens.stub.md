---
id: screenlens
name: ScreenLens
repo_path: ~/Documents/sw30labs/repos/screen-lens-mlx
remote_url: https://github.com/sw30labs/screen-lens-mlx.git
primary_language: Python
framework: LangGraph + oMLX/vLLM (OpenAI-compatible) + OpenCLIP + ChromaDB
ingested: 2026-04-11
last_commit_date: 2026-08-11
category: local-inference-mlx
stacks: [mlx, dgx, langgraph, rag]
---

# ScreenLens

## Purpose
Local video scene intelligence (inspired by NVIDIA VSS, rebuilt from scratch). Processes screen recordings through a LangGraph-orchestrated pipeline: smart keyframe extraction, multimodal captioning against a local OpenAI-compatible server, CLIP embedding, ChromaDB vector search, LLM summarization, and reconstruction of visible code, docs, PDFs, and GUI walkthroughs — no cloud dependencies.

**Re-converged to dual-platform (August 2026).** The repo now ships both backends behind one client: Linux/ARM64 (DGX Spark) defaults to vLLM + CUDA, Apple Silicon defaults to oMLX + MPS, Ollama remains an optional fallback. This partly reverses the July 2026 fork — `screen-lens-dgx` split off as a CUDA-only branch, and the mainline has since absorbed a CUDA path of its own. The repo keeps its `screen-lens-mlx` GitHub name and this stub keeps the stable id `screenlens`.

## Architecture
LangGraph StateGraph pipeline: Ingest → Caption → Embed → Classify → Plan → Reconstruct → QA (reflection, retry when incomplete) → Save. Search path: query → semantic search → summarize.

- **Hybrid keyframe detection**: SSIM (scene change) + pHash (visual similarity) + HSV histogram (color), with bounded long static intervals — only distinct screens are captured
- **Shared inference client** (`src/omlx_client.py`): one small OpenAI-compatible client serves both vLLM and oMLX, including image data URLs and `chat_template_kwargs.enable_thinking=false` for Qwen-style models. Platform detection changes defaults, not the pipeline
- **Provider-neutral flags**: `--backend`, `--inference-url`, `--inference-model`, `--inference-api-key`, `--device`, `--batch-size`; `--vllm-*` and legacy `--omlx-*` spellings both still resolve. `SCREENLENS_BACKEND`/`_DEVICE`/`_BATCH_SIZE` override platform defaults
- **Two model roles against one endpoint**: `vision` (captioning, verbatim OCR — must be vision-capable) and `text` (summaries, reconstruction plan/QA, transcript cleanup — never sees an image). On DGX both resolve to the single served vLLM checkpoint; on Apple Silicon they split (Qwen3.6-27B-bf16 sees, DeepSeek-V4-Flash reasons) and resolve independently
- **Web command deck** (`src/web/`) alongside the Typer+Rich CLI; the deck's vision selector only offers models that can see, and `cli models` reports which side of the vision line each served model falls on
- **Launchers**: `setup_and_run_dgx.sh` (doctor/setup/llm-up/llm-wait/smoke/run — reuses an already-ready exact-model service rather than starting a conflicting container) and `setup_and_run_macos.sh` (Conda); the macOS script refuses to run on Linux/ARM64 so pip CPU wheels cannot displace CUDA 13 wheels

## Platform defaults
| Host | Inference | Embeddings | Concurrent image requests |
|---|---|---|---:|
| Linux ARM64 / DGX Spark | vLLM (`nvidia/Qwen3.6-27B-NVFP4`) | CUDA | 2 |
| Darwin ARM64 / Apple Silicon | oMLX | MPS | 4 |
| Other | oMLX unless overridden | CPU | 4 |

## Known failure mode, guarded
`DeepSeek-V4-Flash-0731-MLX` (the older 8-bit build) under oMLX emits its BOS token until the token budget runs out when a multi-sentence system prompt accompanies a markdown list item with a leading indent (`\n   - `) — which every caption has. ScreenLens folds the system prompt into the user turn for `deepseek-v4` ids as the verified fix, and raises `InferenceDegenerateError` on any output that still degenerates rather than saving it as a summary. Failures are loud, not silent.

## Efficiency passes (August 2026)
- Re-running a pipeline resumes the newest prior run (frames, per-frame captions, populated vector store, cached OCR) when the stored video path/size and extraction config still match; `--fresh` forces a new run folder
- Process-wide shared CLIP embedder — the web deck and multi-collection searches load OpenCLIP once
- Search and full-video summaries cached per run folder in `summary_cache.json`, keyed by model + prompt content
- Captioning keeps all pending frames in flight in one pool with `batch_size` workers instead of stalling at chunk boundaries
- Verbatim OCR sends in-memory JPEG q92 re-encodes (on-disk frames stay lossless PNG), shrinking payloads ~5–10×
- Reconstruction persists Pass-1 segment notes to `output/segment_notes.json` and caches the planning generation across QA retries

## Key Technologies
- **Framework**: LangGraph; vLLM (CUDA) or oMLX (MPS) for all VLM/LLM inference
- **Vision-Language**: Qwen3.6 (NVFP4 on DGX, bf16 on Apple Silicon)
- **Embedding**: OpenCLIP ViT-B-32
- **Vector DB**: ChromaDB
- **Interfaces**: Typer + Rich CLI, web command deck

## Dependencies
langgraph, langchain, langchain-ollama, langchain-community, chromadb, open-clip-torch, opencv-python-headless, scikit-image, Pillow, numpy, torch, tqdm, typer, rich, pydantic. Apache-2.0, v0.2.0, Python ≥3.11. `compose.dgx-spark.yaml` for the Spark service; `docs/DGX_SPARK.md` covers CUDA wheel pins, cache sharing, memory sizing, and service ownership.

## Tags
python, langgraph, mlx, apple-silicon, cuda, vllm, local-inference, chromadb, video, ocr

## Cross-references
- [[qwen3-vl-python-ocr-script-mlx]] — shared Qwen3 VL models
- [[tars-ai]] — sibling consumer of a local OMLX server over the OpenAI protocol
- [[screen-lens-dgx]] — the July 2026 CUDA-only fork, now overlapped by the mainline's own vLLM path
- [[cleanroom]] — same dual-backend (`omlx` | `dgx`) provider seam and per-platform launcher pair
