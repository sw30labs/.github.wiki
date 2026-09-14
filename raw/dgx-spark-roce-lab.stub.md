---
id: dgx-spark-roce-lab
name: dgx-spark-roce-lab
repo_path: ~/Documents/sw30labs/repos/dgx-spark-roce-lab
remote_url: https://github.com/sw30labs/dgx-spark-roce-lab.git
primary_language: Markdown
framework: lab notes (Netplan / NCCL / RoCE)
category: developer-tools
stacks: [dgx, cli]
ingested: 2026-09-14
last_commit_date: 2026-09-05
---

# dgx-spark-roce-lab

## Purpose
Lab notes from a 2026-09-05 measure→compare→pick session on a one-cable dual NVIDIA DGX Spark cluster (GB10 / nvidia-open kernel). Captures the winning NCCL/RoCE config, dead ends, Netplan fabric, and a scoped sudoers drop-in. Physical interconnect: NVIDIA N911-class QSFP DAC, right↔right.

## Architecture
- Management on `enP7s7` / `192.168.86.x`; RoCE fabric on CX7 ports with MTU 9000:
  - sparkone / sparktwo: `enp1s0f1np1` = `192.168.100.10/11`, `enP2p1s0f1np1` = `192.168.101.10/11`
- Live fabric matches `/etc/netplan/40-cx7.yaml` (not the older runbook `90-spark-manual.yaml`).
- GitHub Pages site: https://sw30labs.github.io/dgx-spark-roce-lab/ — lab notes, LinkedIn draft, sudoers example.

## Dependencies
Documentation and ops snippets only. No Python package. Assumes two Sparks already cabled.

## CI/CD
None observed. Pages published from `docs/`.

## Entities and topics
- [[spark-serve]] — cluster model switcher that assumes this fabric exists
- [[ai-os-1]] — multi-Spark inference OS research corpus
- [[ralph-dgx]] / [[nightshift]] — consumers of the two-node :8000 endpoint
- Tags: [dgx, roce, nccl, qsfp, netplan, lab-notes]
