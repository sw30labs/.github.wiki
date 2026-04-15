---
id: strixresearch
name: Strix Research
repo_path: ~/Documents/sw30labs/repos/strix-research
remote_url: https://github.com/sw30labs/strix-research.git
primary_language: Markdown
framework: N/A (documentation repo)
ingested: 2026-04-11
last_commit_date: 2026-04-11
category: ai-security
stacks: [pentest]
---

## Purpose
Comprehensive research and documentation repository for Strix — an autonomous AI-powered penetration testing platform. Contains command references, workflow diagrams, HITL architecture docs, autonomy configuration, TLPT framework guidance, and a vulnerable e-banking Flask app for testing.

## Architecture
Pure documentation repo with markdown files organized into docs/ (manual, process, HITL, autonomy, TLPT, OSS vs COTS), research/ (architecture deep dive, Caido analysis, fork comparison), guides/ (ebanking-vulnerable Flask app with SQLite), and templates/ (e2e pentest blueprint with YAML config + checklist).

## Dependencies
guides/ebanking-vulnerable: Flask, SQLite (requirements.txt). No Python project deps for the main repo.

## CI/CD
No CI workflows. No Docker.

## Entities and topics
- [[agentic-ai-pentesting]] (shared autonomous pentesting domain)
- [[tslit]] (related security testing)
- Tags: [security, pentesting]
