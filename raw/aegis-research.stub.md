---
id: aegis-research
name: AEGIS
repo_path: ~/Documents/sw30labs/repos/aegis-research
remote_url: https://github.com/sw30labs/aegis-research.git
primary_language: Markdown
framework: research proposal (no runtime)
category: ai-security
stacks: [pentest, agentic, compliance]
ingested: 2026-09-14
last_commit_date: 2026-09-06
---

# AEGIS

## Purpose
Research proposal for an integrated, locally operated appliance for **governed security assessment** — hardware + software + AI — that is more reproducible, easier to supervise, and less dependent on remote inference. Status is proposal only: architecture, testable hypotheses, and experiment protocols. No appliance implementation, custom chip, trained model, or measured AEGIS results in this edition.

## Architecture
Three layers that must each demonstrate something measurable:
- **Hardware** — local inference, isolation boundaries, operator controls and device identity.
- **Software** — scope enforcement, tool mediation, evidence capture, reproducible workflows; enforcement outside the model.
- **AI** — propose actions, interpret evidence, assist reporting under fixed evaluation with calibrated uncertainty and human review.

Proposed path: Operator/scope → Policy & approval controller → AI planner (local inference) → Tool broker → Isolated assessment runtime → authorized lab targets + evidence store → human-reviewed findings, with an independent stop control on the broker. Every execution path needs an enforcement boundary; a fast model, container, signature, or physical switch alone is not enough.

## Dependencies
Docs and experiment protocols only (`docs/`, `experiments/`, `RESEARCH.md`). No install command — there is no implementation to install. First experiment is protocol [AEGIS-E001](experiments/AEGIS-E001.md).

## CI/CD
None observed (proposal corpus).

## Entities and topics
- [[agentic-ai-pentesting]] — related methodology, not an AEGIS integration
- [[oscal-skills-guardrails]] / [[driftlab-dgx]] / [[tslit-dspy-dgx]] — research connections only
- Tags: [pentest, agentic, compliance, research-proposal, local-inference]
