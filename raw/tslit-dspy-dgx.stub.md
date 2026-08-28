---
id: tslit-dspy-dgx
name: TSLIT-DSPy — DGX Spark Port
repo_path: ~/Documents/sw30labs/repos/tslit-dspy-dgx
remote_url: https://github.com/sw30labs/tslit-dspy-dgx.git
primary_language: Python
framework: DSPy (MIPROv2) + Ollama
category: ai-security
stacks: [pentest, agentic, dgx]
ingested: 2026-07-22
last_commit_date: 2026-08-27
---

# TSLIT-DSPy — DGX Spark Port

## Purpose
Live TSLIT spine on NVIDIA DGX Spark. Time-shift integrity testing: probe a scan-target (who + when), then a compiled DSPy detector. Ollama only. Default detective Muse Glimmer; default target Qwen. Detector ≠ target (`model_policy.py`). Lineage page: [[tslit]].

## Architecture
Four-stage DSPy analyzer (ThreatClassifier → EvidenceExtractor → RiskScorer → QAValidator) plus `probe_campaign.py` in one tree. Campaigns: mini 14 / plus 43 / sharp 20 / full 154 EN/ZH. Pairwise triage default. Hypotheses, not certificates. Karpathy overnight agent withdrawn.

## Dependencies
dspy, python-dotenv, Ollama at 127.0.0.1:11434. Python >=3.12; package 0.2.0; 10 test files as of 2026-08-27.

## CI/CD
No CI workflows in-repo.

## Entities and topics
- [[tslit-dspy-ar]] — the upstream DSPy analyzer this ports
- [[tslit]] — v0.1 origin
- [[driftlab-dgx]] — same DGX host conventions and shared local vLLM stack
- Tags: [python, security, llm, dspy, ollama, cuda, pentesting]
