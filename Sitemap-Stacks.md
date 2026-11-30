---
id: sitemap-stacks
title: Wiki Sitemap — by Stack
tags: [meta]
created: 2026-04-15
updated: 2026-11-30
freshness: fresh
---

# Wiki Sitemap — by Stack

Cross-cutting view of the sw30labs wiki: repos grouped by tech stack
rather than by wiki category. A repo can belong to multiple stacks —
it appears in every stack's section; its *primary* stack (first in
`stacks:`) is marked with a solid edge, secondary stacks with a
dashed edge and dashed stroke.

To keep each diagram readable, the map is split into one small
diagram per stack. See [[SCHEMA]]'s `stacks:` block for the canonical
list of stack IDs.

## Adoption

| Stack | Repos |
|-------|-------|
| Agentic | 27 |
| LangGraph / LangChain | 27 |
| CLI / Tooling | 21 |
| Apple MLX | 14 |
| Compliance | 13 |
| NVIDIA DGX Spark | 13 |
| OSCAL | 9 |
| Pentest | 8 |
| RAG | 5 |
| Neuroscience | 3 |
| Converter | 2 |
| MCP | 2 |
| _Unclassified_ | 2 |

## Apple MLX

`mlx` — 14 repos (9 primary, 5 secondary).

```mermaid
graph LR
    s_mlx(["Apple MLX"])
    r_cleanroom("Cleanroom")
    s_mlx -.-> r_cleanroom
    r_clef_playground("Clef playground")
    s_mlx --> r_clef_playground
    r_langgraph_stride("LangGraph_STRIDE")
    s_mlx -.-> r_langgraph_stride
    r_local_mlx_responsesAPI_server("MLX Local Inference Server")
    s_mlx --> r_local_mlx_responsesAPI_server
    r_mlx_distillation_explained("MLX Distillation Explained")
    s_mlx --> r_mlx_distillation_explained
    r_mlx_youtubescribe("MLX-YouTubeScribe")
    s_mlx --> r_mlx_youtubescribe
    r_qwen3_vl_python_ocr_script_mlx("Qwen3 VL OCR Script (MLX)")
    s_mlx --> r_qwen3_vl_python_ocr_script_mlx
    r_screenlens("ScreenLens")
    s_mlx --> r_screenlens
    r_skillspector_trial("Skillspector")
    s_mlx -.-> r_skillspector_trial
    r_stride_lite("STRIDE-Lite")
    s_mlx -.-> r_stride_lite
    r_strix_omlx("strix-omlx")
    s_mlx -.-> r_strix_omlx
    r_sulphur_2_base("Sulphur 2 Base Local")
    s_mlx --> r_sulphur_2_base
    r_supertonic_3_mlx("Supertonic 3 MLX")
    s_mlx --> r_supertonic_3_mlx
    r_tars_ai("TARS-AI")
    s_mlx --> r_tars_ai
    classDef secondary stroke-dasharray: 5 3;
    class r_cleanroom,r_langgraph_stride,r_skillspector_trial,r_stride_lite,r_strix_omlx secondary;
```

## OSCAL

`oscal` — 9 repos (9 primary, 0 secondary).

```mermaid
graph LR
    s_oscal(["OSCAL"])
    r_driftlab("DriftLab")
    s_oscal --> r_driftlab
    r_driftlab_dgx("DriftLab DGX")
    s_oscal --> r_driftlab_dgx
    r_oscal_agent_guardrails("OSCAL Agent Guardrails")
    s_oscal --> r_oscal_agent_guardrails
    r_oscal_agent_lab("OSCAL Agent Lab")
    s_oscal --> r_oscal_agent_lab
    r_oscal_cac_playgd("OSCAL Compliance-as-Code Playground")
    s_oscal --> r_oscal_cac_playgd
    r_oscal_digital_twin_playground("OSCAL Digital Twin Playground")
    s_oscal --> r_oscal_digital_twin_playground
    r_oscal_presence_gate("OSCAL Presence Gate")
    s_oscal --> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_oscal --> r_oscal_skills_guardrails
    r_oscal_zero_trust_lens("OSCAL Zero Trust Lens")
    s_oscal --> r_oscal_zero_trust_lens
```

## Agentic

`agentic` — 27 repos (7 primary, 20 secondary).

```mermaid
graph LR
    s_agentic(["Agentic"])
    r_aegis_research("AEGIS")
    s_agentic -.-> r_aegis_research
    r_agent_stack("The Agent Stack")
    s_agentic --> r_agent_stack
    r_agentic_ai_pentesting("Enterprise AI-assisted Application …")
    s_agentic -.-> r_agentic_ai_pentesting
    r_ai_os_1("AI-OS-1")
    s_agentic -.-> r_ai_os_1
    r_cleanroom("Cleanroom")
    s_agentic -.-> r_cleanroom
    r_deepagent_azure_cli("DeepAgent Azure CLI")
    s_agentic --> r_deepagent_azure_cli
    r_driftlab("DriftLab")
    s_agentic -.-> r_driftlab
    r_driftlab_dgx("DriftLab DGX")
    s_agentic -.-> r_driftlab_dgx
    r_genai_regulatory_intel("RegIntel-AgenticAI — GenAI Regulato…")
    s_agentic --> r_genai_regulatory_intel
    r_image_atlas("image-atlas")
    s_agentic -.-> r_image_atlas
    r_langgraph_checkpoints_vs_stores("LangGraph Checkpoints vs Stores")
    s_agentic -.-> r_langgraph_checkpoints_vs_stores
    r_langgraph_stride("LangGraph_STRIDE")
    s_agentic -.-> r_langgraph_stride
    r_loopscope("loopscope")
    s_agentic -.-> r_loopscope
    r_nightshift("Nightshift")
    s_agentic --> r_nightshift
    r_oscal_agent_guardrails("OSCAL Agent Guardrails")
    s_agentic -.-> r_oscal_agent_guardrails
    r_oscal_agent_lab("OSCAL Agent Lab")
    s_agentic -.-> r_oscal_agent_lab
    r_oscal_presence_gate("OSCAL Presence Gate")
    s_agentic -.-> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_agentic -.-> r_oscal_skills_guardrails
    r_porterforcesai("PorterForcesAI")
    s_agentic -.-> r_porterforcesai
    r_ralph_dgx("RalphDGX (DeepAgents Code CLI + Ral…")
    s_agentic --> r_ralph_dgx
    r_singularity_atlas("The Singularity Atlas")
    s_agentic -.-> r_singularity_atlas
    r_skillspector_trial("Skillspector")
    s_agentic --> r_skillspector_trial
    r_stride_lite("STRIDE-Lite")
    s_agentic -.-> r_stride_lite
    r_strix_omlx("strix-omlx")
    s_agentic -.-> r_strix_omlx
    r_tars_ai("TARS-AI")
    s_agentic -.-> r_tars_ai
    r_tslit_dspy_dgx("TSLIT-DSPy — DGX Spark Port")
    s_agentic -.-> r_tslit_dspy_dgx
    r_wiki_vs_rag("Wiki-fed Agents vs. RAG Benchmark")
    s_agentic --> r_wiki_vs_rag
    classDef secondary stroke-dasharray: 5 3;
    class r_aegis_research,r_agentic_ai_pentesting,r_ai_os_1,r_cleanroom,r_driftlab,r_driftlab_dgx,r_image_atlas,r_langgraph_checkpoints_vs_stores,r_langgraph_stride,r_loopscope,r_oscal_agent_guardrails,r_oscal_agent_lab,r_oscal_presence_gate,r_oscal_skills_guardrails,r_porterforcesai,r_singularity_atlas,r_stride_lite,r_strix_omlx,r_tars_ai,r_tslit_dspy_dgx secondary;
```

## Pentest

`pentest` — 8 repos (6 primary, 2 secondary).

```mermaid
graph LR
    s_pentest(["Pentest"])
    r_aegis_research("AEGIS")
    s_pentest --> r_aegis_research
    r_agentic_ai_pentesting("Enterprise AI-assisted Application …")
    s_pentest --> r_agentic_ai_pentesting
    r_langgraph_stride("LangGraph_STRIDE")
    s_pentest -.-> r_langgraph_stride
    r_pentest_regulatory_intel("RegIntel (Penetration Testing Regul…")
    s_pentest --> r_pentest_regulatory_intel
    r_stride_lite("STRIDE-Lite")
    s_pentest -.-> r_stride_lite
    r_strix_omlx("strix-omlx")
    s_pentest --> r_strix_omlx
    r_strixresearch("Strix Research")
    s_pentest --> r_strixresearch
    r_tslit_dspy_dgx("TSLIT-DSPy — DGX Spark Port")
    s_pentest --> r_tslit_dspy_dgx
    classDef secondary stroke-dasharray: 5 3;
    class r_langgraph_stride,r_stride_lite secondary;
```

## Compliance

`compliance` — 13 repos (0 primary, 13 secondary).

```mermaid
graph LR
    s_compliance(["Compliance"])
    r_aegis_research("AEGIS")
    s_compliance -.-> r_aegis_research
    r_driftlab("DriftLab")
    s_compliance -.-> r_driftlab
    r_driftlab_dgx("DriftLab DGX")
    s_compliance -.-> r_driftlab_dgx
    r_genai_regulatory_intel("RegIntel-AgenticAI — GenAI Regulato…")
    s_compliance -.-> r_genai_regulatory_intel
    r_oscal_agent_guardrails("OSCAL Agent Guardrails")
    s_compliance -.-> r_oscal_agent_guardrails
    r_oscal_agent_lab("OSCAL Agent Lab")
    s_compliance -.-> r_oscal_agent_lab
    r_oscal_cac_playgd("OSCAL Compliance-as-Code Playground")
    s_compliance -.-> r_oscal_cac_playgd
    r_oscal_digital_twin_playground("OSCAL Digital Twin Playground")
    s_compliance -.-> r_oscal_digital_twin_playground
    r_oscal_presence_gate("OSCAL Presence Gate")
    s_compliance -.-> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_compliance -.-> r_oscal_skills_guardrails
    r_oscal_zero_trust_lens("OSCAL Zero Trust Lens")
    s_compliance -.-> r_oscal_zero_trust_lens
    r_pentest_regulatory_intel("RegIntel (Penetration Testing Regul…")
    s_compliance -.-> r_pentest_regulatory_intel
    r_stride_lite("STRIDE-Lite")
    s_compliance -.-> r_stride_lite
    classDef secondary stroke-dasharray: 5 3;
    class r_aegis_research,r_driftlab,r_driftlab_dgx,r_genai_regulatory_intel,r_oscal_agent_guardrails,r_oscal_agent_lab,r_oscal_cac_playgd,r_oscal_digital_twin_playground,r_oscal_presence_gate,r_oscal_skills_guardrails,r_oscal_zero_trust_lens,r_pentest_regulatory_intel,r_stride_lite secondary;
```

## RAG

`rag` — 5 repos (0 primary, 5 secondary).

```mermaid
graph LR
    s_rag(["RAG"])
    r_genai_regulatory_intel("RegIntel-AgenticAI — GenAI Regulato…")
    s_rag -.-> r_genai_regulatory_intel
    r_screen_lens_dgx("ScreenLens-DGX")
    s_rag -.-> r_screen_lens_dgx
    r_screenlens("ScreenLens")
    s_rag -.-> r_screenlens
    r_singularity_atlas("The Singularity Atlas")
    s_rag -.-> r_singularity_atlas
    r_wiki_vs_rag("Wiki-fed Agents vs. RAG Benchmark")
    s_rag -.-> r_wiki_vs_rag
    classDef secondary stroke-dasharray: 5 3;
    class r_genai_regulatory_intel,r_screen_lens_dgx,r_screenlens,r_singularity_atlas,r_wiki_vs_rag secondary;
```

## MCP

`mcp` — 2 repos (1 primary, 1 secondary).

```mermaid
graph LR
    s_mcp(["MCP"])
    r_gitnexus_fleet("GitNexus Fleet")
    s_mcp --> r_gitnexus_fleet
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_mcp -.-> r_oscal_skills_guardrails
    classDef secondary stroke-dasharray: 5 3;
    class r_oscal_skills_guardrails secondary;
```

## LangGraph / LangChain

`langgraph` — 27 repos (9 primary, 18 secondary).

```mermaid
graph LR
    s_langgraph(["LangGraph / LangChain"])
    r_agent_stack("The Agent Stack")
    s_langgraph -.-> r_agent_stack
    r_atlas_workbench("Atlas Workbench")
    s_langgraph --> r_atlas_workbench
    r_cleanroom("Cleanroom")
    s_langgraph --> r_cleanroom
    r_deepagent_azure_cli("DeepAgent Azure CLI")
    s_langgraph -.-> r_deepagent_azure_cli
    r_driftlab("DriftLab")
    s_langgraph -.-> r_driftlab
    r_driftlab_dgx("DriftLab DGX")
    s_langgraph -.-> r_driftlab_dgx
    r_genai_regulatory_intel("RegIntel-AgenticAI — GenAI Regulato…")
    s_langgraph -.-> r_genai_regulatory_intel
    r_image_atlas("image-atlas")
    s_langgraph --> r_image_atlas
    r_langgraph_checkpoints_vs_stores("LangGraph Checkpoints vs Stores")
    s_langgraph --> r_langgraph_checkpoints_vs_stores
    r_langgraph_stride("LangGraph_STRIDE")
    s_langgraph --> r_langgraph_stride
    r_loopscope("loopscope")
    s_langgraph --> r_loopscope
    r_mlx_distillation_explained("MLX Distillation Explained")
    s_langgraph -.-> r_mlx_distillation_explained
    r_mlx_youtubescribe("MLX-YouTubeScribe")
    s_langgraph -.-> r_mlx_youtubescribe
    r_nightshift("Nightshift")
    s_langgraph -.-> r_nightshift
    r_oscal_agent_guardrails("OSCAL Agent Guardrails")
    s_langgraph -.-> r_oscal_agent_guardrails
    r_oscal_agent_lab("OSCAL Agent Lab")
    s_langgraph -.-> r_oscal_agent_lab
    r_oscal_cac_playgd("OSCAL Compliance-as-Code Playground")
    s_langgraph -.-> r_oscal_cac_playgd
    r_oscal_digital_twin_playground("OSCAL Digital Twin Playground")
    s_langgraph -.-> r_oscal_digital_twin_playground
    r_oscal_presence_gate("OSCAL Presence Gate")
    s_langgraph -.-> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_langgraph -.-> r_oscal_skills_guardrails
    r_oscal_zero_trust_lens("OSCAL Zero Trust Lens")
    s_langgraph -.-> r_oscal_zero_trust_lens
    r_pentest_regulatory_intel("RegIntel (Penetration Testing Regul…")
    s_langgraph -.-> r_pentest_regulatory_intel
    r_porterforcesai("PorterForcesAI")
    s_langgraph --> r_porterforcesai
    r_screen_lens_dgx("ScreenLens-DGX")
    s_langgraph -.-> r_screen_lens_dgx
    r_screenlens("ScreenLens")
    s_langgraph -.-> r_screenlens
    r_singularity_atlas("The Singularity Atlas")
    s_langgraph --> r_singularity_atlas
    r_stride_lite("STRIDE-Lite")
    s_langgraph --> r_stride_lite
    classDef secondary stroke-dasharray: 5 3;
    class r_agent_stack,r_deepagent_azure_cli,r_driftlab,r_driftlab_dgx,r_genai_regulatory_intel,r_mlx_distillation_explained,r_mlx_youtubescribe,r_nightshift,r_oscal_agent_guardrails,r_oscal_agent_lab,r_oscal_cac_playgd,r_oscal_digital_twin_playground,r_oscal_presence_gate,r_oscal_skills_guardrails,r_oscal_zero_trust_lens,r_pentest_regulatory_intel,r_screen_lens_dgx,r_screenlens secondary;
```

## Converter

`converter` — 2 repos (0 primary, 2 secondary).

```mermaid
graph LR
    s_converter(["Converter"])
    r_mlx_youtubescribe("MLX-YouTubeScribe")
    s_converter -.-> r_mlx_youtubescribe
    r_qwen3_vl_python_ocr_script_mlx("Qwen3 VL OCR Script (MLX)")
    s_converter -.-> r_qwen3_vl_python_ocr_script_mlx
    classDef secondary stroke-dasharray: 5 3;
    class r_mlx_youtubescribe,r_qwen3_vl_python_ocr_script_mlx secondary;
```

## CLI / Tooling

`cli` — 21 repos (8 primary, 13 secondary).

```mermaid
graph LR
    s_cli(["CLI / Tooling"])
    r_atlas_workbench("Atlas Workbench")
    s_cli -.-> r_atlas_workbench
    r_basigstoke_view("BASINGSTOKE·VIEW")
    s_cli --> r_basigstoke_view
    r_cleanroom("Cleanroom")
    s_cli -.-> r_cleanroom
    r_cortex_hit_encode("cortex-hit-encode")
    s_cli --> r_cortex_hit_encode
    r_deepagent_azure_cli("DeepAgent Azure CLI")
    s_cli -.-> r_deepagent_azure_cli
    r_dgx_spark_roce_lab("dgx-spark-roce-lab")
    s_cli -.-> r_dgx_spark_roce_lab
    r_loopscope("loopscope")
    s_cli -.-> r_loopscope
    r_nightshift("Nightshift")
    s_cli -.-> r_nightshift
    r_oscal_presence_gate("OSCAL Presence Gate")
    s_cli -.-> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    s_cli -.-> r_oscal_skills_guardrails
    r_quadrdp("QuadRDP")
    s_cli --> r_quadrdp
    r_ralph_dgx("RalphDGX (DeepAgents Code CLI + Ral…")
    s_cli -.-> r_ralph_dgx
    r_repobundle("RepoBundle")
    s_cli --> r_repobundle
    r_repos_atlas("repos-atlas")
    s_cli --> r_repos_atlas
    r_singularity_atlas("The Singularity Atlas")
    s_cli -.-> r_singularity_atlas
    r_singularity_atlas_site("Singularity Atlas public site")
    s_cli --> r_singularity_atlas_site
    r_spark_serve("spark-serve")
    s_cli -.-> r_spark_serve
    r_sulphur_2_base("Sulphur 2 Base Local")
    s_cli -.-> r_sulphur_2_base
    r_supertonic_3_mlx("Supertonic 3 MLX")
    s_cli -.-> r_supertonic_3_mlx
    r_videocortex("videocortex")
    s_cli --> r_videocortex
    r_videocortex_spark("videocortex-spark")
    s_cli --> r_videocortex_spark
    classDef secondary stroke-dasharray: 5 3;
    class r_atlas_workbench,r_cleanroom,r_deepagent_azure_cli,r_dgx_spark_roce_lab,r_loopscope,r_nightshift,r_oscal_presence_gate,r_oscal_skills_guardrails,r_ralph_dgx,r_singularity_atlas,r_spark_serve,r_sulphur_2_base,r_supertonic_3_mlx secondary;
```

## NVIDIA DGX Spark

`dgx` — 13 repos (5 primary, 8 secondary).

```mermaid
graph LR
    s_dgx(["NVIDIA DGX Spark"])
    r_ai_os_1("AI-OS-1")
    s_dgx --> r_ai_os_1
    r_cleanroom("Cleanroom")
    s_dgx -.-> r_cleanroom
    r_dgx_spark_roce_lab("dgx-spark-roce-lab")
    s_dgx --> r_dgx_spark_roce_lab
    r_driftlab_dgx("DriftLab DGX")
    s_dgx -.-> r_driftlab_dgx
    r_image_atlas("image-atlas")
    s_dgx -.-> r_image_atlas
    r_langgraph_stride("LangGraph_STRIDE")
    s_dgx -.-> r_langgraph_stride
    r_ralph_dgx("RalphDGX (DeepAgents Code CLI + Ral…")
    s_dgx -.-> r_ralph_dgx
    r_screen_lens_dgx("ScreenLens-DGX")
    s_dgx --> r_screen_lens_dgx
    r_screenlens("ScreenLens")
    s_dgx -.-> r_screenlens
    r_spark_serve("spark-serve")
    s_dgx --> r_spark_serve
    r_tslit_dspy_dgx("TSLIT-DSPy — DGX Spark Port")
    s_dgx -.-> r_tslit_dspy_dgx
    r_twin_dgx_spark_petg_wall_mounts("twin-dgx-spark-petg-wall-mounts")
    s_dgx --> r_twin_dgx_spark_petg_wall_mounts
    r_videocortex_spark("videocortex-spark")
    s_dgx -.-> r_videocortex_spark
    classDef secondary stroke-dasharray: 5 3;
    class r_cleanroom,r_driftlab_dgx,r_image_atlas,r_langgraph_stride,r_ralph_dgx,r_screenlens,r_tslit_dspy_dgx,r_videocortex_spark secondary;
```

## Neuroscience

`neuroscience` — 3 repos (0 primary, 3 secondary).

```mermaid
graph LR
    s_neuroscience(["Neuroscience"])
    r_cortex_hit_encode("cortex-hit-encode")
    s_neuroscience -.-> r_cortex_hit_encode
    r_videocortex("videocortex")
    s_neuroscience -.-> r_videocortex
    r_videocortex_spark("videocortex-spark")
    s_neuroscience -.-> r_videocortex_spark
    classDef secondary stroke-dasharray: 5 3;
    class r_cortex_hit_encode,r_videocortex,r_videocortex_spark secondary;
```

## Unclassified

2 repos have no `stacks:` field declared. These are
typically legacy stubs that pre-date the stack taxonomy.

```mermaid
graph LR
    u(["Unclassified"])
    x_articles_published("Published Articles Collection")
    u --> x_articles_published
    x_roadmap("Roadmap (idea inbox)")
    u --> x_roadmap
```

## Legend

- **Rounded boxes** — repos in the stack
- **Solid arrows** — primary stack (first in the repo's `stacks:` list)
- **Dashed arrows + dashed stroke** — secondary stack membership
- **Unclassified section** — repos without a `stacks:` field

