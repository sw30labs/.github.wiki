---
id: agent-stack
name: The Agent Stack
repo_path: ~/Documents/sw30labs/repos/agent-stack
remote_url: https://github.com/sw30labs/agent-stack.git
primary_language: HTML/JavaScript
framework: vis.js
ingested: 2026-04-11
last_commit_date: 2026-04-11
category: agentic-frameworks
stacks: [agentic, langgraph]
---

# The Agent Stack

## Purpose
Interactive visualization of a 10-layer architecture for reliable AI agents. Decomposes agentic systems into layers: 0-1 (Substrate & Model), 2-3 (Prompt & Context), 4-5 (Tools & Loop), 6-8 (Memory, Agents, Orchestration), 9-10 (Verification & Interface). Also contains Mermaid diagrams for an article on explaining AI agent security to boards.

## Architecture
- **Single static HTML file** (index.html) using vis.js for interactive node-graph visualization
- No backend required
- Visualizes AI agent architecture as a layered system decomposition

## Key Features
- Interactive 10-layer architecture visualization
- Mermaid diagrams for security/board-level explanation
- Reframes LLM as a fallible component within a larger deterministic system

## Tags
- security

## Cross-references
- [[agentic-ai-pentesting]]
- [[oscal-agent-guardrails]]
