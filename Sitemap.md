---
id: sitemap
title: Wiki Sitemap
tags: [meta]
created: 2026-04-15
updated: 2026-11-30
freshness: fresh
---

# Wiki Sitemap

Visual map of the sw30labs wiki. To keep each diagram readable, the
map is split: a high-level overview followed by one small diagram
per category. Rectangles are category pages, rounded boxes are repo
stubs, parallelograms are articles.

Regenerated automatically by the wiki curator. Do not edit by hand.

## Overview

```mermaid
graph LR
    root(["sw30labs Wiki"])
    cat_ai_security["AI Security & Pentesting<br/>9 repos · 12 articles"]
    root --> cat_ai_security
    cat_oscal_compliance["OSCAL & Compliance<br/>10 repos · 1 articles"]
    root --> cat_oscal_compliance
    cat_agentic_frameworks["Agentic Frameworks<br/>11 repos · 4 articles"]
    root --> cat_agentic_frameworks
    cat_local_inference_mlx["Local Inference & MLX<br/>9 repos · 5 articles"]
    root --> cat_local_inference_mlx
    cat_local_inference_dgx["Local Inference & DGX Spark<br/>3 repos · 0 articles"]
    root --> cat_local_inference_dgx
    cat_developer_tools["Developer Tools<br/>8 repos · 0 articles"]
    root --> cat_developer_tools
    cat_miscellaneous_research["Miscellaneous Research<br/>6 repos · 0 articles"]
    root --> cat_miscellaneous_research
    idx[/Index/]
    log[/Log/]
    sm[/Sitemap-Stacks/]
    root --> idx
    root --> log
    root --> sm
```

See [[Index]] for the full entry-point list and [[Sitemap-Stacks]]
for the stacks view (grouped by tech stack rather than category).

## AI Security & Pentesting

Category page: [[ai-security-pentesting]] — 9 repos, 12 articles.

```mermaid
graph LR
    p_ai_security["AI Security & Pentesting"]
    r_aegis_research("AEGIS")
    p_ai_security --> r_aegis_research
    r_agentic_ai_pentesting("Enterprise AI-assisted Application …")
    p_ai_security --> r_agentic_ai_pentesting
    r_langgraph_stride("LangGraph_STRIDE")
    p_ai_security --> r_langgraph_stride
    r_pentest_regulatory_intel("RegIntel (Penetration Testing Regul…")
    p_ai_security --> r_pentest_regulatory_intel
    r_skillspector_trial("Skillspector")
    p_ai_security --> r_skillspector_trial
    r_stride_lite("STRIDE-Lite")
    p_ai_security --> r_stride_lite
    r_strix_omlx("strix-omlx")
    p_ai_security --> r_strix_omlx
    r_strixresearch("Strix Research")
    p_ai_security --> r_strixresearch
    r_tslit_dspy_dgx("TSLIT-DSPy — DGX Spark Port")
    p_ai_security --> r_tslit_dspy_dgx
    a_agentic_pentesting_layer7[/"Agentic AI Pentesting for Layer 7: …"/]
    p_ai_security -.-> a_agentic_pentesting_layer7
    a_ai_agent_security_governance[/"AI Agent Security Governance: From …"/]
    p_ai_security -.-> a_ai_agent_security_governance
    a_ai_generated_code_zero_trust[/"AI-Generated Code: A Zero Trust App…"/]
    p_ai_security -.-> a_ai_generated_code_zero_trust
    a_ai_supply_chain_governance[/"The AI Supply Chain Is the Real Ent…"/]
    p_ai_security -.-> a_ai_supply_chain_governance
    a_digital_twins_incident_response[/"Generative AI - Digital Twins for P…"/]
    p_ai_security -.-> a_digital_twins_incident_response
    a_intelligence_event_horizon[/"The Intelligence Event Horizon: Sur…"/]
    p_ai_security -.-> a_intelligence_event_horizon
    a_osi_model_natural_language_layer[/"Do We Need a New Layer in the OSI M…"/]
    p_ai_security -.-> a_osi_model_natural_language_layer
    a_revolutionizing_cyber_risk_advisory_ai[/"Revolutionizing Cyber Risk Advisory…"/]
    p_ai_security -.-> a_revolutionizing_cyber_risk_advisory_ai
    a_rise_agentic_security[/"The Rise of Agentic Security Consul…"/]
    p_ai_security -.-> a_rise_agentic_security
    a_safeguarding_datasets_llm_era[/"Safeguarding Valuable Datasets in t…"/]
    p_ai_security -.-> a_safeguarding_datasets_llm_era
    a_understanding_agent_security_analogies[/"Understanding AI Agent Security: Tw…"/]
    p_ai_security -.-> a_understanding_agent_security_analogies
    a_zero_trust_ai_coding_boom[/"Navigating the AI Coding Boom: Why …"/]
    p_ai_security -.-> a_zero_trust_ai_coding_boom
```

## OSCAL & Compliance

Category page: [[oscal-compliance]] — 10 repos, 1 articles.

```mermaid
graph LR
    p_oscal_compliance["OSCAL & Compliance"]
    r_driftlab("DriftLab")
    p_oscal_compliance --> r_driftlab
    r_driftlab_dgx("DriftLab DGX")
    p_oscal_compliance --> r_driftlab_dgx
    r_genai_regulatory_intel("RegIntel-AgenticAI — GenAI Regulato…")
    p_oscal_compliance --> r_genai_regulatory_intel
    r_oscal_agent_guardrails("OSCAL Agent Guardrails")
    p_oscal_compliance --> r_oscal_agent_guardrails
    r_oscal_agent_lab("OSCAL Agent Lab")
    p_oscal_compliance --> r_oscal_agent_lab
    r_oscal_cac_playgd("OSCAL Compliance-as-Code Playground")
    p_oscal_compliance --> r_oscal_cac_playgd
    r_oscal_digital_twin_playground("OSCAL Digital Twin Playground")
    p_oscal_compliance --> r_oscal_digital_twin_playground
    r_oscal_presence_gate("OSCAL Presence Gate")
    p_oscal_compliance --> r_oscal_presence_gate
    r_oscal_skills_guardrails("OSCAL Skills Guardrails")
    p_oscal_compliance --> r_oscal_skills_guardrails
    r_oscal_zero_trust_lens("OSCAL Zero Trust Lens")
    p_oscal_compliance --> r_oscal_zero_trust_lens
    a_oscal_phantom_compliance[/"From article to artefacts Vol 2 - W…"/]
    p_oscal_compliance -.-> a_oscal_phantom_compliance
```

## Agentic Frameworks

Category page: [[agentic-frameworks]] — 11 repos, 4 articles.

```mermaid
graph LR
    p_agentic_frameworks["Agentic Frameworks"]
    r_agent_stack("The Agent Stack")
    p_agentic_frameworks --> r_agent_stack
    r_deepagent_azure_cli("DeepAgent Azure CLI")
    p_agentic_frameworks --> r_deepagent_azure_cli
    r_image_atlas("image-atlas")
    p_agentic_frameworks --> r_image_atlas
    r_langgraph_checkpoints_vs_stores("LangGraph Checkpoints vs Stores")
    p_agentic_frameworks --> r_langgraph_checkpoints_vs_stores
    r_loopscope("loopscope")
    p_agentic_frameworks --> r_loopscope
    r_nightshift("Nightshift")
    p_agentic_frameworks --> r_nightshift
    r_porterforcesai("PorterForcesAI")
    p_agentic_frameworks --> r_porterforcesai
    r_ralph_dgx("RalphDGX (DeepAgents Code CLI + Ral…")
    p_agentic_frameworks --> r_ralph_dgx
    r_singularity_atlas("The Singularity Atlas")
    p_agentic_frameworks --> r_singularity_atlas
    r_singularity_atlas_site("Singularity Atlas public site")
    p_agentic_frameworks --> r_singularity_atlas_site
    r_wiki_vs_rag("Wiki-fed Agents vs. RAG Benchmark")
    p_agentic_frameworks --> r_wiki_vs_rag
    a_72_hour_civilization_agents[/"The 72-Hour Civilization: How Auton…"/]
    p_agentic_frameworks -.-> a_72_hour_civilization_agents
    a_agentic_pipeline_code_optional[/"Why Your Agentic AI Pipeline Might …"/]
    p_agentic_frameworks -.-> a_agentic_pipeline_code_optional
    a_automated_ai_news_workflow[/"How I Automated My AI News Workflow…"/]
    p_agentic_frameworks -.-> a_automated_ai_news_workflow
    a_one_person_conglomerate_reality[/"The One-Person Conglomerate Is Real…"/]
    p_agentic_frameworks -.-> a_one_person_conglomerate_reality
```

## Local Inference & MLX

Category page: [[local-inference-mlx]] — 9 repos, 5 articles.

```mermaid
graph LR
    p_local_inference_mlx["Local Inference & MLX"]
    r_clef_playground("Clef playground")
    p_local_inference_mlx --> r_clef_playground
    r_local_mlx_responsesAPI_server("MLX Local Inference Server")
    p_local_inference_mlx --> r_local_mlx_responsesAPI_server
    r_mlx_distillation_explained("MLX Distillation Explained")
    p_local_inference_mlx --> r_mlx_distillation_explained
    r_mlx_youtubescribe("MLX-YouTubeScribe")
    p_local_inference_mlx --> r_mlx_youtubescribe
    r_qwen3_vl_python_ocr_script_mlx("Qwen3 VL OCR Script (MLX)")
    p_local_inference_mlx --> r_qwen3_vl_python_ocr_script_mlx
    r_screenlens("ScreenLens")
    p_local_inference_mlx --> r_screenlens
    r_sulphur_2_base("Sulphur 2 Base Local")
    p_local_inference_mlx --> r_sulphur_2_base
    r_supertonic_3_mlx("Supertonic 3 MLX")
    p_local_inference_mlx --> r_supertonic_3_mlx
    r_tars_ai("TARS-AI")
    p_local_inference_mlx --> r_tars_ai
    a_asics_dethrone_gpus_llm[/"Will ASICs Dethrone GPUs for LLM In…"/]
    p_local_inference_mlx -.-> a_asics_dethrone_gpus_llm
    a_asics_vs_gpus_grid[/"ASICs vs. GPUs was never the final …"/]
    p_local_inference_mlx -.-> a_asics_vs_gpus_grid
    a_best_ai_unrestricted_access[/"Why the Best AI You'll Ever Have Un…"/]
    p_local_inference_mlx -.-> a_best_ai_unrestricted_access
    a_custom_silicon_gpt_story[/"Custom Silicon Is Coming for GPUs -…"/]
    p_local_inference_mlx -.-> a_custom_silicon_gpt_story
    a_transforming_crypto_mining_hardware[/"Transforming Obsolete Crypto Mining…"/]
    p_local_inference_mlx -.-> a_transforming_crypto_mining_hardware
```

## Local Inference & DGX Spark

Category page: [[local-inference-dgx]] — 3 repos, 0 articles.

```mermaid
graph LR
    p_local_inference_dgx["Local Inference & DGX Spark"]
    r_ai_os_1("AI-OS-1")
    p_local_inference_dgx --> r_ai_os_1
    r_screen_lens_dgx("ScreenLens-DGX")
    p_local_inference_dgx --> r_screen_lens_dgx
    r_spark_serve("spark-serve")
    p_local_inference_dgx --> r_spark_serve
```

## Developer Tools

Category page: [[developer-tools]] — 8 repos, 0 articles.

```mermaid
graph LR
    p_developer_tools["Developer Tools"]
    r_articles_published("Published Articles Collection")
    p_developer_tools --> r_articles_published
    r_cleanroom("Cleanroom")
    p_developer_tools --> r_cleanroom
    r_dgx_spark_roce_lab("dgx-spark-roce-lab")
    p_developer_tools --> r_dgx_spark_roce_lab
    r_gitnexus_fleet("GitNexus Fleet")
    p_developer_tools --> r_gitnexus_fleet
    r_quadrdp("QuadRDP")
    p_developer_tools --> r_quadrdp
    r_repobundle("RepoBundle")
    p_developer_tools --> r_repobundle
    r_repos_atlas("repos-atlas")
    p_developer_tools --> r_repos_atlas
    r_twin_dgx_spark_petg_wall_mounts("twin-dgx-spark-petg-wall-mounts")
    p_developer_tools --> r_twin_dgx_spark_petg_wall_mounts
```

## Miscellaneous Research

Category page: [[miscellaneous-research]] — 6 repos, 0 articles.

```mermaid
graph LR
    p_miscellaneous_research["Miscellaneous Research"]
    r_atlas_workbench("Atlas Workbench")
    p_miscellaneous_research --> r_atlas_workbench
    r_basigstoke_view("BASINGSTOKE·VIEW")
    p_miscellaneous_research --> r_basigstoke_view
    r_cortex_hit_encode("cortex-hit-encode")
    p_miscellaneous_research --> r_cortex_hit_encode
    r_roadmap("Roadmap (idea inbox)")
    p_miscellaneous_research --> r_roadmap
    r_videocortex("videocortex")
    p_miscellaneous_research --> r_videocortex
    r_videocortex_spark("videocortex-spark")
    p_miscellaneous_research --> r_videocortex_spark
```

## Legend

- **Rectangles** — category overview pages
- **Rounded boxes** — repo stubs (one per repository)
- **Parallelograms** — article pages (published articles)
- **Solid arrows** — repo stubs cited by the category page
- **Dashed arrows** — articles summarised under the category

