---
id: sitemap
title: Wiki Sitemap
tags: [meta]
created: 2026-04-15
updated: 2026-04-15
freshness: fresh
---

# Wiki Sitemap

Visual map of the sw30labs wiki structure. Categories are grouped boxes,
wiki pages are rectangles, repo stubs are rounded boxes, and articles are
diamond shapes. Edges show citation relationships; dashed edges link to articles.

Regenerated automatically by the wiki curator. Do not edit by hand.

```mermaid
graph TD
    root(["sw30labs Wiki"])

    subgraph cat_agentic_frameworks["Agentic Frameworks"]
        page_agentic_frameworks["Agentic Frameworks"]
        stub_agent_stack("The Agent Stack")
        page_agentic_frameworks --> stub_agent_stack
        stub_agentic_pipeline_code_optional("agentic-pipeline-code-optional")
        page_agentic_frameworks --> stub_agentic_pipeline_code_optional
        stub_autogen_requirements_agent("AutogenRequirementsAgent")
        page_agentic_frameworks --> stub_autogen_requirements_agent
        stub_automated_ai_news_workflow("automated-ai-news-workflow")
        page_agentic_frameworks --> stub_automated_ai_news_workflow
        stub_best_ai_unrestricted_access("best-ai-unrestricted-access")
        page_agentic_frameworks --> stub_best_ai_unrestricted_access
        stub_deepagent_azure_cli("DeepAgent Azure CLI")
        page_agentic_frameworks --> stub_deepagent_azure_cli
        stub_n8n2langraph("N8n2LangGraph Converter")
        page_agentic_frameworks --> stub_n8n2langraph
        stub_one_person_conglomerate_reality("one-person-conglomerate-reali…")
        page_agentic_frameworks --> stub_one_person_conglomerate_reality
        stub_projectpulse("ProjectPulse")
        page_agentic_frameworks --> stub_projectpulse
        stub_sst_autoresearch("SST-AutoResearch")
        page_agentic_frameworks --> stub_sst_autoresearch
        art_generative_ai_digital_twins_for_proactive_and{{"(Generative AI - Digital Twin…"}}
        page_agentic_frameworks -.-> art_generative_ai_digital_twins_for_proactive_and
    end
    root --> cat_agentic_frameworks

    subgraph cat_ai_security["AI Security & Pentesting"]
        page_ai_security_pentesting["AI Security & Pentesting"]
        stub_72_hour_civilization_agents("72-hour-civilization-agents")
        page_ai_security_pentesting --> stub_72_hour_civilization_agents
        stub_agentic_ai_pentesting("Enterprise AI-assisted Applic…")
        page_ai_security_pentesting --> stub_agentic_ai_pentesting
        stub_agentic_pentesting_layer7("agentic-pentesting-layer7")
        page_ai_security_pentesting --> stub_agentic_pentesting_layer7
        stub_ai_agent_security_governance("ai-agent-security-governance")
        page_ai_security_pentesting --> stub_ai_agent_security_governance
        stub_ai_generated_code_zero_trust("ai-generated-code-zero-trust")
        page_ai_security_pentesting --> stub_ai_generated_code_zero_trust
        stub_digital_twins_incident_response("digital-twins-incident-respon…")
        page_ai_security_pentesting --> stub_digital_twins_incident_response
        stub_intelligence_event_horizon("intelligence-event-horizon")
        page_ai_security_pentesting --> stub_intelligence_event_horizon
        stub_nvd_extractor("NVD-Extractor")
        page_ai_security_pentesting --> stub_nvd_extractor
        stub_osi_model_natural_language_layer("osi-model-natural-language-la…")
        page_ai_security_pentesting --> stub_osi_model_natural_language_layer
        stub_pentest_regulatory_intel("RegIntel (Penetration Testing…")
        page_ai_security_pentesting --> stub_pentest_regulatory_intel
        stub_revolutionizing_cyber_risk_advisory_ai("revolutionizing-cyber-risk-ad…")
        page_ai_security_pentesting --> stub_revolutionizing_cyber_risk_advisory_ai
        stub_rise_agentic_security("rise-agentic-security")
        page_ai_security_pentesting --> stub_rise_agentic_security
        stub_safeguarding_datasets_llm_era("safeguarding-datasets-llm-era")
        page_ai_security_pentesting --> stub_safeguarding_datasets_llm_era
        stub_strixresearch("Strix Research")
        page_ai_security_pentesting --> stub_strixresearch
        stub_tslit("TSLIT (Time-Shift LLM Integri…")
        page_ai_security_pentesting --> stub_tslit
        stub_understanding_agent_security_analogies("understanding-agent-security-…")
        page_ai_security_pentesting --> stub_understanding_agent_security_analogies
        art_agentic_ai_pentesting_for_layer_7_the{{"(Agentic AI Pentesting for La…"}}
        page_ai_security_pentesting -.-> art_agentic_ai_pentesting_for_layer_7_the
        art_ai_agent_security_governance_from_emerging_startups{{"(AI Agent Security Governance…"}}
        page_ai_security_pentesting -.-> art_ai_agent_security_governance_from_emerging_startups
        art_ai_generated_code_zero_trust{{"(AI-Generated Code: A Zero Tr…"}}
        page_ai_security_pentesting -.-> art_ai_generated_code_zero_trust
        art_do_we_need_a_new_layer_in{{"(Do We Need a New Layer in th…"}}
        page_ai_security_pentesting -.-> art_do_we_need_a_new_layer_in
        art_how_i_automated_my_ai_news_workflow{{"(🚀 How I Automated My AI News…"}}
        page_ai_security_pentesting -.-> art_how_i_automated_my_ai_news_workflow
        art_navigating_the_ai_coding_boom_why_zero{{"(Navigating the AI Coding Boo…"}}
        page_ai_security_pentesting -.-> art_navigating_the_ai_coding_boom_why_zero
        art_revolutionizing_cyber_risk_advisory_services_with_generative{{"(Revolutionizing Cyber Risk A…"}}
        page_ai_security_pentesting -.-> art_revolutionizing_cyber_risk_advisory_services_with_generative
        art_safeguarding_datasets_llm_era{{"(Safeguarding Valuable Datase…"}}
        page_ai_security_pentesting -.-> art_safeguarding_datasets_llm_era
        art_the_72hour_civilization_how_autonomous_ai_agents{{"(The 72-Hour Civilization: Ho…"}}
        page_ai_security_pentesting -.-> art_the_72hour_civilization_how_autonomous_ai_agents
        art_the_ai_supply_chain_is_the_real{{"(The AI Supply Chain Is the R…"}}
        page_ai_security_pentesting -.-> art_the_ai_supply_chain_is_the_real
        art_the_intelligence_event_horizon_surviving_the_autonomous{{"(The Intelligence Event Horiz…"}}
        page_ai_security_pentesting -.-> art_the_intelligence_event_horizon_surviving_the_autonomous
        art_the_oneperson_conglomerate_is_real_but_its{{"(The One-Person Conglomerate …"}}
        page_ai_security_pentesting -.-> art_the_oneperson_conglomerate_is_real_but_its
        art_the_rise_of_agentic_security_consulting{{"The Rise of Agentic Security …"}}
        page_ai_security_pentesting -.-> art_the_rise_of_agentic_security_consulting
        art_understanding_ai_agent_security_two_analogies_that{{"(Understanding AI Agent Secur…"}}
        page_ai_security_pentesting -.-> art_understanding_ai_agent_security_two_analogies_that
        art_why_the_best_ai_youll_ever_have{{"(Why the Best AI You'll Ever …"}}
        page_ai_security_pentesting -.-> art_why_the_best_ai_youll_ever_have
        art_why_your_agentic_ai_pipeline_might_not{{"(Why Your Agentic AI Pipeline…"}}
        page_ai_security_pentesting -.-> art_why_your_agentic_ai_pipeline_might_not
    end
    root --> cat_ai_security

    subgraph cat_developer_tools["Developer Tools"]
        page_developer_tools["Developer Tools"]
        stub_animated_gif_creator("animated-GIF-Creator")
        page_developer_tools --> stub_animated_gif_creator
        stub_autogen_doc_generator("AutogenDocGenerator")
        page_developer_tools --> stub_autogen_doc_generator
        stub_autogen_mermaid_generator("AutogenMermaidGenerator")
        page_developer_tools --> stub_autogen_mermaid_generator
        stub_gitnexus_fleet("GitNexus Fleet")
        page_developer_tools --> stub_gitnexus_fleet
        stub_ollama_pdf2markdown("OllamaPDF2Markdown")
        page_developer_tools --> stub_ollama_pdf2markdown
        stub_repobundle("RepoBundle")
        page_developer_tools --> stub_repobundle
        stub_word_to_markdown_converter("Word-to-Markdown-Converter")
        page_developer_tools --> stub_word_to_markdown_converter
        stub_zero_trust_ai_coding_boom("zero-trust-ai-coding-boom")
        page_developer_tools --> stub_zero_trust_ai_coding_boom
    end
    root --> cat_developer_tools

    subgraph cat_local_inference_mlx["Local Inference & MLX"]
        page_local_inference_mlx["Local Inference & MLX"]
        stub_asics_dethrone_gpus_llm("asics-dethrone-gpus-llm")
        page_local_inference_mlx --> stub_asics_dethrone_gpus_llm
        stub_asics_vs_gpus_grid("asics-vs-gpus-grid")
        page_local_inference_mlx --> stub_asics_vs_gpus_grid
        stub_audiobook_generator("Audiobook Generator")
        page_local_inference_mlx --> stub_audiobook_generator
        stub_custom_silicon_gpt_story("custom-silicon-gpt-story")
        page_local_inference_mlx --> stub_custom_silicon_gpt_story
        stub_deepseekvl2_pdf_ocr("deepseekvl2-PDF-OCR-private")
        page_local_inference_mlx --> stub_deepseekvl2_pdf_ocr
        stub_local_mlx_responsesAPI_server("MLX Local Inference Server")
        page_local_inference_mlx --> stub_local_mlx_responsesAPI_server
        stub_mlx_distillation_explained("MLX Distillation Explained")
        page_local_inference_mlx --> stub_mlx_distillation_explained
        stub_mlx_youtubescribe("MLX-YouTubeScribe")
        page_local_inference_mlx --> stub_mlx_youtubescribe
        stub_qwen3_vl_python_ocr_script_mlx("Qwen3 VL OCR Script (MLX)")
        page_local_inference_mlx --> stub_qwen3_vl_python_ocr_script_mlx
        stub_qwenbench_mlx("QwenBench MLX")
        page_local_inference_mlx --> stub_qwenbench_mlx
        stub_screenlens("ScreenLens")
        page_local_inference_mlx --> stub_screenlens
        stub_tars_ai("TARS-AI")
        page_local_inference_mlx --> stub_tars_ai
        stub_transforming_crypto_mining_hardware("transforming-crypto-mining-ha…")
        page_local_inference_mlx --> stub_transforming_crypto_mining_hardware
        art_asics_vs_gpus_was_never_the_final{{"(ASICs vs. GPUs was never the…"}}
        page_local_inference_mlx -.-> art_asics_vs_gpus_was_never_the_final
        art_custom_silicon_is_coming_for_gpus_but{{"(Custom Silicon Is Coming for…"}}
        page_local_inference_mlx -.-> art_custom_silicon_is_coming_for_gpus_but
        art_transforming_obsolete_crypto_mining_hardware_a_communitydriven{{"(Transforming Obsolete Crypto…"}}
        page_local_inference_mlx -.-> art_transforming_obsolete_crypto_mining_hardware_a_communitydriven
        art_will_asics_dethrone_gpus_for_llm_inference{{"(Will ASICs Dethrone GPUs for…"}}
        page_local_inference_mlx -.-> art_will_asics_dethrone_gpus_for_llm_inference
    end
    root --> cat_local_inference_mlx

    subgraph cat_oscal_compliance["OSCAL & Compliance"]
        page_oscal_compliance["OSCAL & Compliance"]
        stub_ai_supply_chain_governance("ai-supply-chain-governance")
        page_oscal_compliance --> stub_ai_supply_chain_governance
        stub_oscal_agent_guardrails("OSCAL Agent Guardrails")
        page_oscal_compliance --> stub_oscal_agent_guardrails
        stub_oscal_agent_lab("OSCAL Agent Lab")
        page_oscal_compliance --> stub_oscal_agent_lab
        stub_oscal_cac_playgd("OSCAL Compliance-as-Code Play…")
        page_oscal_compliance --> stub_oscal_cac_playgd
        stub_oscal_digital_twin_playground("OSCAL Digital Twin Playground")
        page_oscal_compliance --> stub_oscal_digital_twin_playground
        stub_oscal_phantom_compliance("oscal-phantom-compliance")
        page_oscal_compliance --> stub_oscal_phantom_compliance
        stub_oscal_zero_trust_lens("OSCAL Zero Trust Lens")
        page_oscal_compliance --> stub_oscal_zero_trust_lens
        art_from_article_to_artefacts_vol_2_when{{"From article to artefacts Vol…"}}
        page_oscal_compliance -.-> art_from_article_to_artefacts_vol_2_when
    end
    root --> cat_oscal_compliance

    subgraph cat_articles["Articles"]
        page_articles_timeline["Articles Timeline"]
        stub_articles_published("Published Articles Collection")
        page_articles_timeline --> stub_articles_published
    end
    root --> cat_articles

```

## Legend

- **Rectangles** — wiki pages (category overviews, topic pages)
- **Rounded boxes** — repo stubs (one per repository)
- **Diamonds** — article pages (published LinkedIn articles)
- **Solid arrows** — citation (page cites a stub as source)
- **Dashed arrows** — article reference (page links to a related article)
- **Cross-subgraph arrows** — cross-category references
