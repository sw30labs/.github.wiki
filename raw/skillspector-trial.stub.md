---
id: skillspector-trial
name: Skillspector
repo_path: ~/Documents/sw30labs/repos/skillspector-trial
remote_url: https://github.com/sw30labs/skillspector-trial.git
primary_language: JavaScript
framework: none (vanilla JS, single-file) + optional Node bridge to a local oMLX server
ingested: 2026-07-04
last_commit_date: 2026-08-07
category: ai-security
stacks: [agentic, mlx]
---

# Skillspector

## Purpose
A **command deck** for inspecting Claude Agent Skills. Drag in a skill — a folder, a `.zip`, or a `.skill` file — and 21 static rules grade it A–F for security and quality, with findings, evidence excerpts, and a capability breakdown. The scan runs entirely client-side: nothing is uploaded, there are no network calls, and it works straight off `file://`. Start the optional bridge and a **local model reviews the report with you**, reading SKILL.md for intent the regexes can't see.

## Architecture
- `index.html` — the built, self-contained app (the only file a user opens; works from `file://`).
- `src/engine.js` — the scan engine (v2.0.0): pure-JS zip reader, rule catalog, scoring. Also runs under Node ≥18, which is how downstream tooling consumes it.
- `src/ui.js`, `src/style.css`, `src/template.html` — drop zone, scan animation, report rendering, dark-first theme.
- `src/bridge.js` — client half of the optional analyst bridge; degrades to an explanatory notice when no server is running.
- `server.mjs` + `server/analyst.mjs` + `server/omlx.mjs` — the optional Node bridge (`http://127.0.0.1:8787`): serves the same single file and adds `/api/*`. Loopback only in both directions.
- `build.mjs` — inlines `src/*` into the single `index.html`.

## The deck (August 2026)
Six views over one scan: **Situation Room** (intake, live scanner instrument, KPI tiles, grade gauge, severity pills, skill roster, activity log), **Findings** (searchable/filterable/sortable register with evidence lines and analyst rulings), **Capabilities** (what the bundle can reach, with proving lines), **Bundle** (frontmatter, every skill root in the drop, per-file hit manifest), **AI Analyst**, and **About**. A drop containing several skills lists each root; clicking one makes it active across every view. Reports export to Markdown (per skill or all) and JSON.

## AI Analyst
Three passes, each its own call with its own prompt:
1. **Triage** — reads SKILL.md *as untrusted data* and reports what the skill actually does, what the description hides, and whether the bundle is trying to redirect the agent reading it.
2. **Adjudicate** — rules each finding `confirmed` / `false_positive` / `needs_review` with a confidence and a one-line reason. Worst-first, capped at 24; anything not sent to the model is reported, never silently dropped.
3. **Verdict** — install call (`allow` / `caution` / `block`), an adjusted grade, and the actions to take first.

Adjudications fold back into the Findings register and into the Markdown export. Provider contract matches `contingency-atlas` and `book-buddy-2026`: oMLX at `http://127.0.0.1:8000/v1`, model `DeepSeek-V4-Flash-0731-MLX`, **non-streaming** (oMLX hangs with streaming on large models), key from `OMLX_API_KEY` (default `test`), `OMLX_TIMEOUT` 300s, per-pass `OMLX_MAX_TOKENS` (1800 / 2400 / 1400).

Rules key on the *shape* of an attack, not on capability: a newsletter skill that sends mail via SMTP with an env-var password grades A; a skill that reads `~/.aws/credentials` and POSTs it to a webhook grades F. Documentation-aware (a SKILL.md warning *against* `rm -rf /` isn't punished) and placeholder-secret aware.

## Rule catalog
- **Security SEC-001…010**: prompt-injection phrasing, hidden/invisible-unicode + ASCII smuggling, data exfiltration, dangerous shell, dynamic-code/obfuscation, hardcoded secrets, sensitive-path access, persistence/env tampering, safety-bypass instructions, remote fetch-and-run.
- **Quality QUA-001…011**: SKILL.md presence/body, frontmatter validity, name/description quality, trigger guidance, file length, broken references, junk files, bundle size, unreferenced scripts, binary blobs.
- Scoring: start 100, deduct per finding (critical −30, high −15, medium −7, low −3), grade A–F. Stable rule IDs are a contract.

## CI/CD
Node test suite, zero dependencies — 193 tests as of August 2026 (up from 74), plus an end-to-end suite (`tests/cdp.mjs`) driving real Chrome against a real local model. Fixtures cover a deliberately clean skill and a deliberately evil one (`tests/fixtures/{clean,evil}-skill/`). Rule IDs and severities are a stable API documented in `SPEC.md`. `scripts/make-tour.mjs` regenerates the tour GIF and screenshots.

## Note
Name-collides with NVIDIA's SkillSpector (a separate agent-skill scanner) — worth disambiguating before wider publication.

## Tags
`security` `llm` `pentesting` `mlx` `local-inference`

## Cross-references
- [[oscal-skills-guardrails]] — OSCAL-side controls for the same agent-skill supply-chain risk
- [[cleanroom]] — overlapping invisible-Unicode / ASCII-smuggling detection, same local-model-reviews-deterministic-findings shape
