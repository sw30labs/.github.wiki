---
id: you-dont-ship-the-skill-its-stricter-cousin
title: You Don't Ship the Skill. You Ship Its Stricter Cousin
tags: [agents, llm, security]
category: agentic-frameworks
published: 2026-08-11
created: 2026-09-02
updated: 2026-09-02
freshness: fresh
source_file: you-dont-ship-the-skill-its-stricter-cousin.md
---

# You Don't Ship the Skill. You Ship Its Stricter Cousin

## Summary
Productizing an agent skill into a scoring web app does not preserve the skill's
calibration. Extracted prompts drift strict by roughly a point because the
skill's behavior lives in the whole document — rubric, examples, pushback flow,
tone — not in any rewriteable formula set.

## Key claims
- Same model, same verbatim input: skill-with-files scores ~4–4.7 while a carefully distilled prompt scores ~3 — the gap is structural, not a bug. [^src:articles-published §you-dont-ship-the-skill-its-stricter-cousin]
- Do not promise parity; ship a documented mapping and a measured offset between skill judge and product judge. [^src:articles-published §you-dont-ship-the-skill-its-stricter-cousin]
- An agent that loses access to its skill files does not error — it improvises from base-model priors; treat that like a database outage. [^src:articles-published §you-dont-ship-the-skill-its-stricter-cousin]
- If true parity is required, serve the skill itself (higher latency); extraction also flattens coaching loops and conversational controls. [^src:articles-published §you-dont-ship-the-skill-its-stricter-cousin]

## Related
- [[agentic-frameworks]]
- [[ai-security-pentesting]]
- [[timeline|Articles Timeline]]

## Sources
[^src:articles-published]: raw/articles-published.stub.md
