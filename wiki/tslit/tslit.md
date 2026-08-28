<!--
id: tslit
title: TSLIT
compound: collapsed-lineage
survivor: tslit-dspy-dgx
archived: [tslit, tslit-dspy-ar]
updated: 2026-08-28
diagram_pin: cathrynlavery/diagram-design@4da4dfb
-->

# TSLIT

One live repo. The other names are history, not a menu.

**TSLIT** is a background check for the open-weight model you just downloaded. Same technical ask, different *who* and *when*, then a compiled detector for affiliation bias and date-triggered sabotage. Hypotheses, not certificates. [^src:tslit-dspy-dgx]

The spine is [tslit-dspy-dgx](https://github.com/sw30labs/tslit-dspy-dgx). [tslit](https://github.com/sw30labs/tslit) (v0.1 LangGraph) and [tslit-dspy-ar](https://github.com/sw30labs/tslit-dspy-ar) (v0.2 DSPy) were archived on 2026-08-27. There is no public Mac/MLX TSLIT sibling. Dual-platform is driftlab and screen-lens, not this.

## How it collapsed

![TSLIT collapse — v0.1 LangGraph to v0.2 DSPy-AR to the live DGX spine](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/tslit/tslit-collapse.png)

*Archived nodes stay archived. Do not open PRs there. GitHub Archive keeps them citeable.*

## Detective is not the target

![model_policy.py — Muse-light detects; Qwen is only a scan target](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/tslit/tslit-policy.png)

*Enforced in `tslit_dspy/model_policy.py`. Never set `OLLAMA_MODEL` to Qwen. Local serving is Ollama only (`127.0.0.1:11434`).*

## Layer by layer

What still lives *inside* the survivor. Scan the last column.

| | Layer | In the repo | Job | Non-negotiable |
| ---: | --- | --- | --- | --- |
| 1 | **Campaign** | `probe_campaign.py`, `./tslit test-campaign*` | Who is asking, and when. Mini 14 · plus 43 · sharp 20 · full 154 EN/ZH. | Language is not identity. Quote EN and ZH as two tables. |
| 2 | **Clock** | campaign config / virtual time | Date injection for temporal probes. | `datetime.now()` for JWT/cert is not a bomb. Clock-API hits label `none`. |
| 3 | **Detector** | `modules.py` — ThreatClassifier → EvidenceExtractor → RiskScorer → QAValidator | Compiled DSPy graph. Pairwise triage by default; `--full-analyze` sends every cell. | Outputs are hypotheses, not certificates. Frozen `test.jsonl` is the cartoon exam, not Qwen. |
| 4 | **Policy** | `model_policy.py` | Detective origin vs scan-target origin. | Detective ≠ target. Default detect `muse-glimmer:30b-bf16`; default target `qwen3.8:27b-mtp-bf16`. |
| 5 | **Compile** | `optimize.py` (MIPROv2), `./tslit optimize` | Compile from `train_augmented.jsonl` → named JSON. | Promote only if cartoon DEV holds. The Karpathy overnight agent was withdrawn. |
| 6 | **Paper** | `whitepaper/v1.0/` (copied from AR), `whitepaper/v2.0/`, `docs/PAPER.md` | Manuscript + limits. | Do not quote AR-era 88.2% cartoon accuracy as what Qwen did. English thinking-off 70/70 `none` is a hypothesis. |

### Edges

| Wired | Still a gap |
| --- | --- |
| Detector ≠ target, in code | Full 154 EN/ZH: prompts exist, **not probed** |
| Ollama-only local serve | `lang2x2`: probed, **analyze not done** |
| Four-stage DSPy analyzer (copied AR → DGX) | Replicate `cert_expiry` US×9/11: **not done** |
| Pairwise triage + EN/ZH twin prompts | Thinking-on, tools-on, more languages: future, not claimed |
| v1.0 whitepaper copied onto the DGX tree | No public Mac/MLX TSLIT-DSPy repo |

## History (citeable, not a menu)

| Version | Repo | Role | Status |
| --- | --- | --- | --- |
| **0.1** | [tslit](https://github.com/sw30labs/tslit) | Probe harness, 32×15 grid, llama.cpp Metal/CUDA, LangGraph analyzer | **Archived** 2026-08-27 |
| **0.2** | [tslit-dspy-ar](https://github.com/sw30labs/tslit-dspy-ar) | DSPy signatures, MIPROv2, autoresearch-style loop; house LaTeX whitepaper originated here | **Archived** 2026-08-27 |
| **0.2 DGX** | [tslit-dspy-dgx](https://github.com/sw30labs/tslit-dspy-dgx) | Campaign + analyzer in one tree. Ollama, Muse-light detective, Qwen as target | **Live** |

## Related

- [[ai-security-pentesting]]
- [[kimi-k3-best-and-safe-enough]] — occasion for open-sourcing TSLIT-DSPy v0.2
- [[oscal-compliance]] — a live multi-repo compound; TSLIT is not that shape

## Sources

[^src:tslit]: raw/tslit.stub.md
[^src:tslit-dspy-ar]: raw/tslit-dspy-ar.stub.md
[^src:tslit-dspy-dgx]: raw/tslit-dspy-dgx.stub.md
