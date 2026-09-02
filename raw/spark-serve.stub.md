---
id: spark-serve
name: spark-serve
repo_path: ~/Documents/sw30labs/repos/spark-serve
remote_url: https://github.com/sw30labs/spark-serve.git
primary_language: Python
framework: Python CLI + SwiftUI GUI wrapper
category: local-inference-dgx
stacks: [dgx, cli]
ingested: 2026-09-02
last_commit_date: 2026-08-31
---

# spark-serve

## Purpose
Mac CLI (+ thin SwiftUI menu-bar app) that remotely switches which catalogued
vLLM model a two-node NVIDIA DGX Spark cluster is serving. Not a cluster setup
guide — cabling, QSFP/RoCE, SSH, and fabric stay with NVIDIA's docs. Assumes the
cluster already exists and the Mac can SSH to both nodes. Live OpenAI-compatible
endpoint stays on the head node's LAN :8000.

## Architecture
- Python CLI owns all SSH / docker / NCCL work: `list`, `status`, `up <id>`,
  `stop`, `logs`.
- Catalog in gitignored `models.toml` (from `models.example.toml`): head/worker
  SSH hosts, QSFP master_addr, lan_url, hf_cache_host, per-model tables with
  `wrapper = "vllm"` or `"dsv4"`.
- `up` stops prior spark-serve vLLM, starts worker rank-1 headless then head
  rank-0; refuses if :8000 is a foreign occupant. Optionally retargets Hermes
  `spark` in `~/.hermes/config.yaml`. Never touches local oMLX/GLM on the Mac.
- GUI (`gui/SparkServeApp`) shells out to the CLI only — no SSH of its own.

## Dependencies
Python 3.11+ (tomllib); Swiftc / Command Line Tools for the GUI. No Python
package index deps beyond stdlib. `models.toml` must stay local (IPs/hostnames).

## CI/CD
No CI workflows observed. Manual `make -C gui` builds the app bundle.

## Entities and topics
- [[nightshift]]
- [[ralph-dgx]]
- [[ai-os-1]]
- Tags: [dgx, vllm, cli, local-inference, cuda]
