---
id: projectpulse
name: ProjectPulse
repo_path: ~/Documents/sw30labs/repos/project-pulse-sap
remote_url: https://github.com/sw30labs/project-pulse-sap.git
primary_language: Python
framework: LangGraph + faster-whisper + pyannote + edge-tts
ingested: 2026-04-11
last_commit_date: 2026-04-11
category: agentic-frameworks
stacks: [agentic, langgraph, rag]
---

# ProjectPulse

## Purpose
Automated Intelligence Onboarding for SAP Implementations. Ingests meeting recordings + artefacts → transcription (speaker-diarized) → LLM analysis → Karpathy-style LLM Wiki → podcast episodes.

## Architecture
- **6-phase pipeline**: ingest → transcribe → analyze → wiki → podcast
- **LangGraph StateGraph** orchestrator with specialized nodes:
  - Summarizer: Per-meeting summaries
  - Theme Clusterer: Cross-cutting theme analysis
  - Stakeholder Mapper: Actor/stakeholder profiling
  - Decision Tracker: Decision log extraction
  - Artefact Enricher: Context enrichment
  - Q&A Generator: Onboarding Q&A
- **Wiki generation**: Auto-generated pages across meetings, SAP Activate phases, themes, stakeholders, decisions, onboarding Q&A
- **Serving**: MkDocs Material
- **Integration**: 79 integration tests
- **Portal**: FastAPI + Uvicorn + ChromaDB for semantic search

## Key Features
- Meeting recording ingestion and speaker diarization
- Automatic transcription with speaker attribution
- Multi-dimensional LLM analysis pipeline
- Karpathy-style interlinked wiki generation
- Per-meeting, per-phase, per-theme roll-ups
- Stakeholder relationship mapping
- Decision log tracking
- Onboarding Q&A generation
- Podcast episode generation with edge-tts
- Checkpoint/resume capability
- Token budget enforcement
- 79 integration tests

## Dependencies
- httpx
- pydantic (core)
- faster-whisper (STT)
- pyannote.audio (speaker diarization)
- torch (audio processing)
- langchain (LLM orchestration)
- langgraph (workflow orchestration)
- openai (LLM)
- edge-tts (podcast TTS)
- markitdown (document parsing)
- fastapi (portal backend)
- uvicorn (ASGI server)
- chromadb (vector store)

## Key Claims
- Processes meeting recordings through a 6-phase pipeline (ingest → transcribe → analyze → wiki → podcast) with 79 integration tests, checkpoint/resume, and token budget enforcement.
- Generates a full Karpathy-style interlinked wiki with per-meeting summaries, SAP Activate phase roll-ups, cross-cutting themes, stakeholder profiles, decision log, and onboarding Q&A.

## Tags
- python
- langgraph
- audio
- stt
- tts
- chromadb
- fastapi

## Cross-references
- [[sst-autoresearch]]
