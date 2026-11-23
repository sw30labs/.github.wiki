---
id: atlas-workbench
name: Atlas Workbench
repo_path: ~/Documents/sw30labs/repos/atlas-workbench
remote_url: https://github.com/sw30labs/atlas-workbench.git
primary_language: Python
framework: LangGraph + stdlib web dashboard (local, optional model endpoint)
category: miscellaneous-research
stacks: [langgraph, cli]
ingested: 2026-11-23
last_commit_date: 2026-11-21
---

# Atlas Workbench

## Purpose
Turns public research into structured, testable operational-risk scenarios: what could fail, how it would propagate, who owns the response, and what evidence supports the claim. A scenario is a hypothesis, not a prediction. This is the usability-focused edition: one command (`./start.sh` or `atlas up`) to a working dashboard on 127.0.0.1:8080 over a conspicuously fictional demo corpus. v0.2.0, Apache-2.0, alpha. Banking is the principal domain so the project can use a bounded public taxonomy.

## Architecture
- `workbench_atlas/` (~49k lines of Python incl. subpackages for CLI, scoring, frameworks, exports) behind one `atlas` command: `up`, `demo`, `run`, `status`, `doctor`, `serve`. Separate research commands: `atlas-score` (deterministic compound scoring), `atlas-eval` (pre-registered evaluation), `atlas-framework` (MITRE ATLAS catalog import), `atlas-export`.
- Flow: add research → prepare a draft → select items → human review → run analysis → scenarios. Review is the explicit human boundary (provenance, synthetic status, reference resolution).
- The deterministic path needs no model. Model-backed generation uses a bounded judge-and-revise loop against an OpenAI-compatible endpoint (oMLX or DGX vLLM via env vars); secrets stay in environment variables.
- All runtime state lives in one directory (`~/.atlas`, override with `--home` / `ATLAS_HOME`): SQLite stores, registers, exports, optional organization-context DB.
- Ontology guard (rdflib + pySHACL + owlrl) is fail-closed by default on write seams. Exports: PDF, Word, Excel, PowerPoint with provenance and checksums.
- Optional opt-in Organization workspace links scenarios to services, owners, controls and exercise evidence.

## Boundaries
Independent personal research project. No employer code or data, no proprietary taxonomy or loss-event data (ORX linked only as an external resource), outputs are hypothetical and not risk-management advice. DISCLAIMER, DATA_PROVENANCE and DATA_LICENSE are required reading before contributing data.

## Dependencies
langgraph 1.2.16, httpx, pydantic 2.14, tenacity, pyyaml, pypdf, openpyxl, reportlab, python-docx, python-pptx, rdflib, pyshacl, owlrl. Python >=3.12,<3.14.

## CI/CD
GitHub Actions: `quality.yml` and `deck-pages.yml` (walkthrough deck on GitHub Pages). Large pytest suite under `tests/` (about 80 modules).

## Entities and topics
- [[singularity-atlas]] — the other "Atlas" local dashboard, over AI build-out news rather than risk scenarios
- [[miscellaneous-research]]
- Tags: [python, langgraph, cli, local-inference]
