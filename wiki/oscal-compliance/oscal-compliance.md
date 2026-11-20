<!--
id: oscal-compliance
title: OSCAL & Compliance
tags: [oscal, nist, security, compliance, langgraph, langchain, zero-trust, digital-twin, rag, faiss, vllm, cuda]
created: 2026-04-11
updated: 2026-11-20
freshness: fresh
-->

# OSCAL & Compliance

Ten repositories. They are one control plane at different layers, not a drawer of toys. OSCAL is the shared data model: catalogs and profiles at authoring time, the policy brain at runtime (deny by default), and assessment-results when intended state and live behavior disagree. [[genai-regulatory-intel]] sits adjacent — it feeds *what* the policy should care about and does not emit OSCAL. [^src:genai-regulatory-intel]

## How they compound

![OSCAL compound pipeline — authoring fans into WHERE-then-WHAT and skills admission, both landing in drift/evidence](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-pipeline.png)

*[[genai-regulatory-intel]] feeds authoring off-spine. Authoring fans into the request path (WHERE then WHAT) and skills admission in parallel; both land in drift/evidence.*

## Three uses of OSCAL

![Three uses of OSCAL — authoring is disjoint; Policy ∩ Evidence is skills-guardrails and presence-gate](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/oscal-compliance/oscal-compound-venn.png)

*Authoring is disjoint on purpose. The only real overlap is Policy ∩ Evidence: [[oscal-skills-guardrails]] (admission + CI assessment-results) and [[oscal-presence-gate]] (fail-closed WHERE + observations). [[genai-regulatory-intel]] stays outside.*

**OSCAL-as-authoring** — write and review the artifacts the rest of the plane consumes.

[[oscal-agent-lab]] · [[oscal-zero-trust-lens]] · [[oscal-cac-playgd]]

**OSCAL-as-policy** — deny by default; unknown is not a maybe.

[[oscal-agent-guardrails]] · [[oscal-skills-guardrails]] · [[oscal-presence-gate]]

**OSCAL-as-evidence** — intended vs actual, as assessment-results.

[[oscal-digital-twin-playground]] · [[driftlab]] · [[driftlab-dgx]] · [[oscal-skills-guardrails]] · [[oscal-presence-gate]]

## Layer by layer

Same spine as the pipeline. Scan the last column.

| | Layer | Repos | Job | OSCAL as | Non-negotiable |
| ---: | --- | --- | --- | --- | --- |
| 1 | **Authoring**<br>*policy brain* | [[oscal-agent-lab]] [^src:oscal-agent-lab]<br>[[oscal-zero-trust-lens]] [^src:oscal-zero-trust-lens]<br>[[oscal-cac-playgd]] [^src:oscal-cac-playgd] | FAISS over 1,196 NIST 800-53 controls (Q&A, diff, profile, validate). SP 800-53 Rev 5 → 7 Zero Trust dimensions vs an SSP. PR-style OSCAL diffs with a risk delta. | catalog / profile / SSP | Humans write what the rest of the plane consumes. |
| 2 | **WHERE**<br>*ahead of the enforcer* | [[oscal-presence-gate]] [^src:oscal-presence-gate] | Presence verifier before policy. OAuth carries identity, not presence. Stale / absent / unsigned / integrity-failed collapses to unknown. EO 14117 / DOJ DSP. CISA Restricted Transactions (20 controls) + PRES overlay, NIST OSCAL v1.1.3. | profile in, assessment-results observation out | Unknown fails closed for covered data. |
| 3 | **WHAT**<br>*runtime PEP* | [[oscal-agent-guardrails]] [^src:oscal-agent-guardrails] | OSCAL profile as the policy brain. allow / deny / needs_approval. | profile as policy | Unknown tools are never invoked. |
| 4 | **Skills**<br>*admission* | [[oscal-skills-guardrails]] [^src:oscal-skills-guardrails] | Same fail-closed pattern, tools → Agent Skills. Dual evidence: static Skillspector + local LLM rubric. Digest-locked. CI emits assessment-results. SG-1…SG-9 mapped to 800-53. | profile + assessment-results | A skill can score 100/A statically and still be denied on meaning. |
| 5 | **Evidence**<br>*intended vs actual* | [[oscal-digital-twin-playground]] [^src:oscal-digital-twin-playground]<br>[[driftlab]] [^src:driftlab] / [[driftlab-dgx]] [^src:driftlab-dgx] | Twin: SSP vs live YAML → assessment-results + POA&M. DriftLab: live traces vs certified baseline, sandboxed micro-experiments, CA-7. DL-8 meters token / iteration / CPU / wall-clock budgets the baseline already declared. mlx and dgx share the 2.1.0 deterministic path. | assessment-results / POA&M | The LLM is advisory. It never sets a severity or a verdict. |
| — | **Off-spine** | [[genai-regulatory-intel]] [^src:genai-regulatory-intel] | 4-agent Research → Validate → Reflect → Persist across 16 financial jurisdictions. SQLite + ChromaDB. | *does not emit OSCAL* | Feeds *what* the policy should care about. Stops there. |

The five original labs share LangGraph and target Python 3.10+.

### Edges

| Wired | Still a gap |
| --- | --- |
| Guardrails pattern copied to skills (tools → skills, same deny-by-default) | Twin / Zero-Trust findings do not auto-feed [[oscal-cac-playgd]] remediation |
| Presence sits *ahead* of the enforcer (WHERE then WHAT) | [[oscal-agent-guardrails]] is not yet the shared runtime PEP for the other tools |
| Twin (config drift) and DriftLab (behavior drift) both emit assessment-results | |
| DriftLab DL-8 meters budgets the baseline already declared | |

## Family

[[oscal-agent-lab]] · [[oscal-zero-trust-lens]] · [[oscal-cac-playgd]] · [[oscal-agent-guardrails]] · [[oscal-skills-guardrails]] · [[oscal-digital-twin-playground]] · [[driftlab]] · [[driftlab-dgx]] · [[oscal-presence-gate]] · [[genai-regulatory-intel]]

## Related

- [[ai-security-pentesting]] (OSCAL frameworks provide compliance context for pentesting; oscal-skills-guardrails pairs with Skillspector for skill vetting)
- [[agentic-frameworks]] (shared LangGraph / DeepAgents patterns)

## Articles

- [[oauth-presence-artefacts-vol-3|From Article to Artefacts Vol 3 — OAuth Can Prove Who Your Agent Works For]] — 2026-07-28.
  *Long-form edition of the presence-gap argument, with the CISA requirements encoded as an OSCAL catalog and overlay — oscal-presence-gate companion.* [^src:articles-published §oauth-presence-artefacts-vol-3]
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
