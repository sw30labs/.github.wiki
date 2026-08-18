---
id: tars-ai
name: TARS-AI
repo_path: ~/Documents/sw30labs/repos/tars-ai
remote_url: https://github.com/sw30labs/tars-ai.git
primary_language: Python
framework: OMLX (OpenAI SDK) — LangGraph dropped in the July 2026 refactor
category: local-inference-mlx
stacks: [mlx, agentic]
ingested: 2026-04-11
last_commit_date: 2026-07-31
---

# TARS-AI

## Purpose
Conversational AI embodying TARS from Interstellar. Fully local, no cloud APIs — text in, TARS voice out. Both the LLM and the TTS run on a local OMLX server (OpenAI-compatible MLX inference); the client holds no models and downloads nothing, and needs no Apple Silicon of its own.

## Architecture
As of the 2026-07-31 refactor the LangGraph StateGraph is gone — `langgraph` is no longer a dependency and no `StateGraph` remains in the tree. The agent is now a plain command registry plus a `ConversationOrchestrator`, both driving OpenAI-SDK clients against a local OMLX server (`http://127.0.0.1:8000`):

```
Command registry (settings / save / crew commands)
ConversationOrchestrator (multi-character turns)
  Personality prompt → OMLXLLM (/v1/chat/completions) → TARSVoice (/v1/audio/speech)
```

- **Personality prompt** (`core/prompt.py`): humor, honesty, discretion, trust — adjustable at runtime ("Set humor to 50")
- **OMLXLLM** (`core/agent.py`): default model `MiniMax-M2.7-ultra-uncensored-heretic-oQ4-MLX`; Qwen thinking now disabled by default
- **TARSVoice** (`tts/engine.py`): Qwen3-TTS Voice Design via `/v1/audio/speech`, voice generated from a text *description* sent as the OpenAI `instructions` field. Synthesis runs on a background thread, so one character's voice renders while the next is already generating
- **Multi-character crew** (`core/characters.py`, `core/character_commands.py`): summonable guests (Brand, Dr. Mann, Prof. Brand, Murphy), each carrying its own voice description
- **TUI** (`ui.py`) and session persistence (`core/persistence.py`) added in the same refactor

An earlier design ran models in-process (mlx-lm Llama 3.1 8B 4-bit + mlx-audio Kokoro-82M); both moved to the OMLX box and load on demand. Text-only mode (`--no-voice`) runs anywhere.

## Key Technologies
- **Framework**: none — direct OpenAI SDK against OMLX (OpenAI-compatible MLX server)
- **LLM**: served by OMLX (MiniMax-M2.7 heretic, MLX)
- **TTS**: Qwen3-TTS-12Hz-1.7B-VoiceDesign-bf16 via OMLX `/v1/audio/speech` (needs oMLX v0.3.0+)
- **Client SDK**: OpenAI Python SDK

## Dependencies
openai, langchain-core (message types only), sounddevice, soundfile, numpy, rich, pyyaml, pytest. LLM + TTS are offloaded to the OMLX server; no mlx-lm/mlx-audio/langgraph in the client. Env-var names follow the `strix-omlx` convention (`OMLX_MODEL`/`STRIX_LLM`, `OMLX_URL`/`LLM_API_BASE`, `OMLX_API_KEY`/`LLM_API_KEY`).

## CI/CD
No CI workflows. 59 unit tests under `tests/` (commands, orchestrator, persistence, settings, UI) with a `conftest.py`; `setup_and_run.sh` launcher.

## Tags
python, mlx, apple-silicon, local-inference, tts, llm

## Cross-references
- [[audiobook-generator]] — shared TTS domain
- [[local-mlx-responsesAPI-server]] — the OMLX-style local OpenAI-compatible backend TARS-AI depends on
- [[strix-omlx]] — sibling project driving a local OMLX server via the OpenAI protocol; source of the shared env-var convention
- [[screenlens]] — sibling consumer of the same oMLX seam
