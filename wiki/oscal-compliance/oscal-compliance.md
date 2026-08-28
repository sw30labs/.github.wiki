---
id: oscal-compliance
title: OSCAL & Compliance
tags: [oscal, nist, security, compliance, langgraph, langchain, zero-trust, digital-twin, rag, faiss, vllm, cuda]
created: 2026-04-11
updated: 2026-08-28
freshness: fresh
---

# OSCAL & Compliance

## The argument

Ten repositories. They are one control plane at different layers, not a drawer of toys. OSCAL is the shared data model: catalogs and profiles at authoring time, the policy brain at runtime (deny by default), and assessment-results when intended state and live behavior disagree. [[genai-regulatory-intel]] sits adjacent — it feeds *what* the policy should care about and does not emit OSCAL. [^src:genai-regulatory-intel]

## How they compound

![OSCAL compound pipeline — authoring fans into WHERE-then-WHAT and skills admission, both landing in drift/evidence](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-pipeline.png)

*Editorial redraw (diagram-design, not mermaid.ink). [[genai-regulatory-intel]] feeds authoring off-spine. Authoring fans into the request path (WHERE then WHAT) and skills admission in parallel; both land in drift/evidence. Mermaid source: [oscal-compound-pipeline.mmd](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-pipeline.mmd). SVG: [oscal-compound-pipeline.svg](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-pipeline.svg).*

Authoring is the policy brain. [[oscal-agent-lab]] builds a FAISS index over 1,196 NIST 800-53 controls and exposes four agents — Q&A, diff, profile generation, validate. [^src:oscal-agent-lab] [[oscal-zero-trust-lens]] classifies SP 800-53 Rev 5 into 7 Zero Trust dimensions and computes coverage against an SSP. [^src:oscal-zero-trust-lens] [[oscal-cac-playgd]] reviews OSCAL diffs PR-style with a risk delta (increase / decrease / neutral) and recommendations. [^src:oscal-cac-playgd] Those five original labs share LangGraph and target Python 3.10+. [^src:oscal-agent-guardrails] [^src:oscal-digital-twin-playground] [^src:oscal-zero-trust-lens] [^src:oscal-agent-lab] [^src:oscal-cac-playgd]

Runtime WHAT is [[oscal-agent-guardrails]]: an OSCAL profile as the policy brain; unknown tools are denied by default (allow / deny / needs_approval) — the tool is never invoked unless the profile allows it. [^src:oscal-agent-guardrails]

Skills admission carries the same whitelist / fail-closed pattern from tools to Agent Skills. [[oscal-skills-guardrails]] drives dual-evidence admission from a single OSCAL profile (SG-1…SG-9, 800-53 mapped): static Skillspector scan plus a local LLM rubric judge, digest-locked integrity, and OSCAL assessment-results as CI build evidence. A skill can score 100/A statically and still be denied on meaning. [^src:oscal-skills-guardrails]

Drift and evidence split design-time from runtime, both as assessment-results. [[oscal-digital-twin-playground]] diffs SSP intended against live YAML actual and emits assessment-results plus POA&M fragments. [^src:oscal-digital-twin-playground] DriftLab observes live agent traces against a certified OSCAL baseline, runs sandboxed micro-experiments to prove behavioral drift, keeps the LLM advisory-only (it never sets a severity or verdict), and emits CA-7 assessment-results. [^src:driftlab] DL-8 (SC-6/CA-7) is the runtime meter for budgets the baseline already declared — tokens, iterations, CPU, wall-clock — compiled fail-closed; a stdlib sensor meters spend onto a separate telemetry plane while hard enforcement stays with the platform (cgroup v2, OMLX gateway quotas). [^src:driftlab] [[driftlab]] (`driftlab-mlx`, Apple Silicon / OMLX) and [[driftlab-dgx]] are dual-platform siblings on the same 2.1.0 deterministic path; only the optional advisory narrative layer is retargeted at the host's shared local vLLM stack. [^src:driftlab-dgx]

Runtime WHERE is [[oscal-presence-gate]]: a presence verifier *ahead* of the enforcer. OAuth delegation propagates identity, not presence; stale, absent, unsigned, or integrity-failed location assertions collapse to unknown, and unknown fails closed for covered data (EO 14117 / DOJ Data Security Program). Runtime policy — blocked countries, PT1H attestation window, PT8H delegation TTL — loads from OSCAL files; every decision is an assessment-results observation with the delegation-custody record embedded. The repo ships an unofficial OSCAL encoding of the CISA Security Requirements for Restricted Transactions (Sections I–II, 20 controls) plus a five-control PRES overlay, validated against vendored official NIST OSCAL v1.1.3 schemas. [^src:oscal-presence-gate]

[[genai-regulatory-intel]] is a 4-agent Research → Validate → Reflect → Persist LangGraph state machine with OpenAI Responses API web search that autonomously tracks GenAI regulation across 16 financial jurisdictions; structured data lives in SQLite + ChromaDB. It feeds the policy question; it is not on the OSCAL data-model spine. [^src:genai-regulatory-intel]

Compound edges that are real:

- Guardrails → skills-guardrails: the same whitelist / fail-closed pattern, tools → skills.
- Guardrails / skills / presence: OSCAL-as-policy (deny by default).
- Digital-twin + DriftLab: OSCAL-as-evidence (assessment-results). Twin is design-time config drift; DriftLab is runtime behavior drift.
- Presence-gate sits in front of the enforcer: WHERE then WHAT.
- DriftLab DL-8 meters the resource budgets the baseline declared.

## Three uses of OSCAL

![Three uses of OSCAL — authoring is disjoint; Policy ∩ Evidence is skills-guardrails and presence-gate](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-venn.png)

*Authoring is disjoint on purpose. The only real overlap is Policy ∩ Evidence: [[oscal-skills-guardrails]] (admission + CI assessment-results) and [[oscal-presence-gate]] (fail-closed WHERE + observations). [[genai-regulatory-intel]] stays outside and does not emit OSCAL. Mermaid source: [oscal-compound-venn.mmd](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-venn.mmd). SVG: [oscal-compound-venn.svg](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-venn.svg).*

**OSCAL-as-authoring** — write and review the artifacts the rest of the plane consumes.

[[oscal-agent-lab]] · [[oscal-zero-trust-lens]] · [[oscal-cac-playgd]]

**OSCAL-as-policy** — deny by default; unknown is not a maybe.

[[oscal-agent-guardrails]] · [[oscal-skills-guardrails]] · [[oscal-presence-gate]]

**OSCAL-as-evidence** — intended vs actual, as assessment-results.

[[oscal-digital-twin-playground]] · [[driftlab]] · [[driftlab-dgx]] · [[oscal-skills-guardrails]] · [[oscal-presence-gate]]

**Outside:** [[genai-regulatory-intel]] feeds *what* the policy should care about. It does not emit OSCAL.

## What is still unwired

Pattern exists; integration does not. Do not treat these as done.

- [[oscal-digital-twin-playground]] and [[oscal-zero-trust-lens]] findings do not automatically feed [[oscal-cac-playgd]] remediation.
- [[oscal-agent-guardrails]] is not yet dropped in as the shared runtime PEP for the other tools.

## Family

[[oscal-agent-lab]] · [[oscal-zero-trust-lens]] · [[oscal-cac-playgd]] · [[oscal-agent-guardrails]] · [[oscal-skills-guardrails]] · [[oscal-digital-twin-playground]] · [[driftlab]] · [[driftlab-dgx]] · [[oscal-presence-gate]] · [[genai-regulatory-intel]]

## Related

- [[ai-security-pentesting]] (OSCAL frameworks provide compliance context for pentesting; oscal-skills-guardrails pairs with Skillspector for skill vetting)
- [[agentic-frameworks]] (shared LangGraph / DeepAgents patterns)

## Articles

- [[oauth-agent-identity-presence-gap|OAuth Can Prove Who Your Agent Works For. It Cannot Prove Where That Person Is Standing.]] — 2026-07-29.
  *The presence gap in delegated agent traffic — companion article to oscal-presence-gate.* [^src:articles-published §oauth-agent-identity-presence-gap]
- [[agent-skills-new-supply-chain|Agent Skills Are the New Supply Chain]] — 2026-07-29 (primary: ai-security).
  *Dual-evidence skill admission under OSCAL policy — the oscal-skills-guardrails build story.* [^src:articles-published §agent-skills-new-supply-chain]
- [[timeline|The AI Supply Chain Is the Real Enterprise Bottleneck]] — 2026-01-11. [^src:ai-supply-chain-governance]
- [[timeline|Phantom Controls in Agent-Generated Compliance]] — 2026-02-11. [^src:oscal-phantom-compliance]

## Sources
[^src:genai-regulatory-intel]: raw/genai-regulatory-intel.stub.md
[^src:oscal-agent-guardrails]: raw/oscal-agent-guardrails.stub.md
[^src:oscal-digital-twin-playground]: raw/oscal-digital-twin-playground.stub.md
[^src:oscal-zero-trust-lens]: raw/oscal-zero-trust-lens.stub.md
[^src:oscal-agent-lab]: raw/oscal-agent-lab.stub.md
[^src:oscal-cac-playgd]: raw/oscal-cac-playgd.stub.md
[^src:oscal-skills-guardrails]: raw/oscal-skills-guardrails.stub.md
[^src:ai-supply-chain-governance]: raw/ai-supply-chain-governance.stub.md
[^src:oscal-phantom-compliance]: raw/oscal-phantom-compliance.stub.md
[^src:driftlab]: raw/driftlab.stub.md
[^src:driftlab-dgx]: raw/driftlab-dgx.stub.md
[^src:oscal-presence-gate]: raw/oscal-presence-gate.stub.md
[^src:articles-published]: raw/articles-published.stub.md
