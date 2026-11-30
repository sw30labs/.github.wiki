# Change Log — sw30labs Wiki

## 2026-09-14 — weekday ingest: 4 new live repos

**Change detection:** 4 new public non-archived repos with no stub (`aegis-research`, `cortex-hit-encode`, `dgx-spark-roce-lab`, `twin-dgx-spark-petg-wall-mounts`); 0 archive-purge candidates; article sync clean (36/36); compound topology unchanged (oscal-compliance live set + TSLIT survivor/`tslit`+`tslit-dspy-ar` history). Prior wiki tip `e235607` — no unapplied remote divergence.

**Ingest:**
- `aegis-research` → `ai-security` (stacks: pentest, agentic, compliance). Research proposal for a locally operated governed assessment appliance; architecture + protocols only.
- `dgx-spark-roce-lab` → `developer-tools` (stacks: dgx, cli). Dual-Spark RoCE/NCCL lab notes (N911 QSFP, Netplan fabric).
- `twin-dgx-spark-petg-wall-mounts` → `developer-tools` (stacks: dgx). PETG wall-mount CAD digital prototype for two Sparks.
- `cortex-hit-encode` → `miscellaneous-research` (stacks: cli, neuroscience). Closed TRIBE hit-encode experiment; thesis falsified; `che` instrument kept. Category chosen from README (VideoCortex/TRIBE encoding sibling), not flagged.

Home 42→46 live; DGX stack 8→10; Agentic 24→25; CLI 13→15; Compliance 12→13; Pentest 8→9; Neuroscience line added (3). Index + both sitemaps regenerated. No compound PNG redraw. Articles untouched. Not pushed.

## 2026-09-02 — LoopScope product page

Promoted `loopscope` from stub-only to a product page (`wiki/loopscope/loopscope.md`), same shape as The Singularity Atlas: HTML-comment metadata (no YAML fences), short argument, one editorial PNG, layer table, Wired vs Still a gap.

**Repo refresh:** cloned `sw30labs/loopscope` (v0.1.0b1, last commit 2026-08-23). Stub `last_commit_date` already 2026-08-23; architecture line-count drift (`langgraph.py` 736→737) and new `topology.py` (76) recorded. Nightshift public README confirms the LoopScope hook on `:7788` — named as a live Ralph consumer in Related/Wired; not ingested, no Nightshift wiki page.

**Diagram:** `wiki/loopscope/architecture.{mmd,html,svg,png}` — diagram-design @ `4da4dfb`, doc-inline + balanced + mixed + light (stone+rust). Wiki image URL after push: `https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/loopscope/architecture.png`.

**Postlude:** Index wiki-row added; agentic-frameworks Related gained `[[loopscope]]`; Home category line gained the product wikilink. Atlas already linked `[[loopscope]]`. Sitemaps regenerated. Not pushed.

## 2026-08-30 — videocortex-spark (miscellaneous research)

**Ingest:** `videocortex-spark` (transferred from `ai-agents-cybersecurity` and made public) → second row in the miscellaneous-research drawer, sibling of `videocortex`. TRIBE v2 encoding instrument on NVIDIA DGX Spark (GB10 / CUDA 13 / UMA). Stacks: cli, neuroscience, dgx.

Spark-shaped facts captured: CUDA-12 wheel refuse, `/proc/meminfo` not nvidia-smi, circular `loadRun`/`show("runs")` re-entry on the command deck, `export` → self-contained `brain.html`, `sonify` on the shared colour-map scale. Honesty contract unchanged.

Home 39→40 live; NVIDIA DGX Spark stack 7→8; dual-platform siblings list gains videocortex. Index + both sitemaps regenerated. Category stays a drawer — no compound page, no fake Venn.


## 2026-08-29 — miscellaneous research + videocortex

New category `miscellaneous-research` (drawer, not compound) for live research instruments that do not belong in security, OSCAL, agents, or local inference.

**Ingest:** `videocortex` (just made public) → first and only row. Encoding instrument around Meta TRIBE v2: stimulus in, predicted fMRI out, average subject. MIT wrapper; model is CC-BY-NC-4.0. Stacks: cli, neuroscience. New stack id `neuroscience` and tags `neuroscience`, `fmri` added to SCHEMA.

Home 38→39 live. Index + SCHEMA + both sitemaps regenerated. No diagram — a one-repo drawer does not get a fake Venn.

## 2026-08-28 — weekday curator check

**Change detection:** 1 new live repo (`LangGraph_STRIDE`); 7 stubs whose remotes are now `Public archive` on the org listing; article sync clean (34/34); light date bumps for `cleanroom` and `loopscope`.

**Archived purge (org listing authoritative; ends the 2026-08-18 contested set):**
- Removed stubs: `sttbench`, `qwenbench-mlx`, `sst-autoresearch`, `ace-step-1-5-mlx`, `longcat-video-avatar-1-5-mlx`, `tslit`, `tslit-dspy-ar`.
- Dropped Home rows + category claims/src defs for the five non-TSLIT archives.
- TSLIT compound page `wiki/tslit/tslit.md` kept as collapsed-lineage story; archived siblings remain history there, not live inventory. Stub files for the archived trees deleted; citations on the compound and ai-security pages now point at the live `tslit-dspy-dgx` spine.

**Ingest:** `langgraph-stride` → `ai-security` (obvious SCHEMA home next to STRIDE-Lite). Home + Index + ai-security claims updated. Stacks: langgraph, agentic, pentest, dgx, mlx.

**Not pushed.** Bundle + apply-wiki-update.sh for Nic.


All significant additions and updates to the knowledge base.

## 2026-07-04

### Ingest 3 new public repos: oscal-skills-guardrails, skillspector-trial, dflash-mlx-trial

Incremental update run. Three repos added to the org since mid-June (all
previously unstubbed) ingested and wired into their categories.

**New stubs (raw/):**
- `oscal-skills-guardrails.stub.md` — category `oscal-compliance`; stacks
  [oscal, agentic, langgraph, mcp, compliance, cli]. OSCAL-as-policy carried
  from tools to Agent Skills; dual-evidence admission, digest lockfile, CI
  gate, assessment-results audit. Direct descendant of oscal-agent-guardrails.
- `skillspector-trial.stub.md` — category `ai-security`; stacks [agentic].
  Single-file offline scanner grading Agent Skills A–F; the static evidence
  stream consumed by oscal-skills-guardrails.
- `dflash-mlx-trial.stub.md` — category `local-inference-mlx`; stacks [mlx].
  DFlash block-diffusion speculative decoding for Qwen3.6-27B on Apple
  Silicon; ~3.37× measured, identical output.

**Category pages updated:** oscal-compliance (6→ six OSCAL repos, new key
claim + cross-ref), ai-security-pentesting (added Skillspector, supply-chain
framing), local-inference-mlx (14→15 repos, DFlash claim). All `updated:`
bumped to 2026-07-04.

**Home.md / Index.md:** added all three repos to their category tables and
the index; refreshed header counts (43 repos) and cross-cutting stack tallies.

**Cross-references established:** oscal-skills-guardrails ↔ skillspector-trial
(consumer/engine), oscal-skills-guardrails → oscal-agent-guardrails (ancestor),
dflash-mlx-trial ↔ qwenbench-mlx / local-mlx-responsesAPI-server, and a
Qwen3.6-27B-bf16 + oMLX thread linking dflash and oscal-skills-guardrails.

**Environment note:** the Cowork sandbox mount could not run git or the
sitemap generator over the wiki repo (fuse layer blocks lockfiles and
deadlocks on bulk reads). Wiki files were written host-side and are on disk;
`Sitemap.md` / `Sitemap-Stacks.md` still need regenerating locally (one
command — see the run summary), and the commit/push is a manual step.

## 2026-04-15 (afternoon)

### Taxonomy migration — SCHEMA.md yaml block + stub classification

Completed the structural migration flagged in the morning run. SCHEMA.md
now carries a fenced ```yaml taxonomy block (5 categories, 10 stacks)
parseable by `scripts/taxonomy.py`, and every stub declares its
`category:` and `stacks:` in frontmatter.

**SCHEMA.md:**
- Added canonical yaml block with `categories:` (ai-security,
  oscal-compliance, agentic-frameworks, local-inference-mlx,
  developer-tools) and `stacks:` (mlx, oscal, agentic, pentest,
  compliance, rag, mcp, langgraph, converter, cli).
- Kept tag whitelist, voice, freshness threshold (90 days), and
  directory-structure prose below the yaml fence.
- Added "Rules" and "How scripts use this file" sections per template.

**Stub frontmatter (55 stubs):**
- All 33 repo stubs got `category:` and `stacks:` assigned.
- All 22 article summary stubs got `category:` (single, by primary topic).
  Article stubs generally get an empty `stacks: []` — 14 of them carry
  no stack since the article is opinion/analysis rather than tied to a
  specific tech stack. The validator treats missing stacks as
  informational, not an error.
- Injection respects remote_url, repo_path, and all other prior fields.

**Stack adoption after migration:**
agentic 21, langgraph 17, converter 8, compliance 7, mlx 7, oscal 6,
pentest 6, cli 3, rag 2, mcp 1. 14 stubs are unclassified (mostly
article stubs without tech-stack ties).

**Sitemaps regenerated:**
- `Sitemap.md` — category view, updated in place.
- `Sitemap-Stacks.md` — new file, stacks view. Shows adoption table
  + mermaid graph grouped by stack with dashed edges for secondary
  memberships.

Post-flight `detect_changes.py` reports `taxonomy.ok: True`, zero
bad/missing categories, zero bad stacks.

---

## 2026-04-15

### Incremental update — stub hygiene pass

Change detection found no new repos on GitHub, no new articles in
`articles-published`, and no stale wiki pages. Cleanup focused on stub
frontmatter drift accumulated from a previous session's paths and a
batch of upstream repo renames.

**Stub path normalization (23 stubs):**
All stubs pointing at `/sessions/epic-magical-hawking/Documents/sw30labs/...`
migrated to the canonical `~/Documents/sw30labs/repos/<dir>` form
required by the skill's path policy. Session paths are ephemeral; the
`~/Documents` form survives across runs.

**Stub remote_url fixes (8 stubs):**
These stubs pointed at GitHub URLs for repos that have since been
renamed. Updated to the current canonical names so remote_url-keyed
matching in `detect_changes.py` stops flagging them as "new":

- `mlx-youtubescribe`: `MLX-YouTubeScribe.git` → `youtube-scribe-mlx.git`
- `screenlens`: `screenlens.git` → `screen-lens.git`
- `strixresearch`: `strixresearch.git` → `strix-research.git`
- `n8n2langraph`: `N8n2langraph.git` → `n8n-to-langraph.git`
- `projectpulse`: `projectpulse.git` → `project-pulse-sap.git`
- `local-mlx-responsesAPI-server`: → `mlx-responses-api-server.git`
- `qwen3-vl-python-ocr-script-mlx`: → `qwen-ocr-mlx.git`
- `tslit`: `TSLIT.git` → `tslit.git` (case change)

**last_commit_date refreshed (2 stubs):**
- `mlx-youtubescribe`: 2026-04-11 → 2026-04-12
- `qwen3-vl-python-ocr-script-mlx`: 2026-04-11 → 2026-04-12

**Articles:** All 22 articles remain in 1:1 sync with `articles-published`
(latest commit 2026-04-11). No timeline churn.

**Open item (not applied):** `SCHEMA.md` does not yet contain the
fenced ```yaml taxonomy block that the newer `detect_changes.py` /
`generate_sitemap.py` scripts expect (for `categories:` / `stacks:`
validation). The current schema still documents the taxonomy in prose
only. Post-flight detect_changes reports `category_count: 0` and
`stack_count: 0` for that reason. Left untouched in this pass — migrating
to the YAML schema is a structural change that should be done
deliberately, probably alongside adding `category:` / `stacks:` to every
stub's frontmatter.

---

## 2026-04-13

### Incremental update — 9 new repos ingested

**New stubs created (9):**
- `autogen-doc-generator` → Developer Tools (AutoGen-based code documentation generator)
- `autogen-mermaid-generator` → Developer Tools (AutoGen GroupChat Mermaid diagram generator)
- `autogen-requirements-agent` → Agentic Frameworks (experimental strict JSON inter-agent messaging)
- `nvd-extractor` → AI Security (NVD API vulnerability extraction with network attack vector filtering)
- `ollama-pdf2markdown` → Developer Tools (PDF→Markdown via Ollama multimodal, Mistral Small 3.1)
- `repobundle` → Developer Tools (Git repo export/import as single text files, stdlib only)
- `word-to-markdown-converter` → Developer Tools (.docx→Markdown converter)
- `animated-gif-creator` → Developer Tools (image folder / MOV → animated GIF)
- `deepseekvl2-pdf-ocr` → Local Inference & MLX (local PDF OCR via DeepSeek-VL2 on NVIDIA CUDA)

**Path fixes:**
- Updated 7 stubs with stale session paths (`n8n2langraph`, `local-mlx-responsesAPI-server`,
  `projectpulse`, `screenlens`, `strixresearch`, `mlx-youtubescribe`, `qwen3-vl-python-ocr-script-mlx`)
  to point to current `~/Documents/sw30labs/repos/` locations.

**Category pages updated:**
- Developer Tools: expanded from 1 repo to 7, rewrote summary
- AI Security: added NVD-Extractor claim
- Agentic Frameworks: added AutoRequirementsAgent claim, updated summary (5→6 repos)
- Local Inference & MLX: added DeepSeek-VL2 OCR claim, updated summary (8→9 repos)

**Articles:** All 22 articles already synced — no new articles since last run.

**Home.md:** Updated repo count (23→32), added all new repo rows to category tables.

---

## 2026-04-11

**Bootstrap**: Created wiki schema and directory structure for sw30labs organization. Initialized with taxonomy covering AI security, OSCAL compliance, agentic frameworks, local inference (MLX), and developer tools. Established tag whitelist, freshness thresholds (90 days), and voice guidelines (concise, technical, present tense, practitioner-oriented).

- Created: SCHEMA.md, Index.md, Log.md
- Created: raw/, wiki/ai-security/, wiki/oscal-compliance/, wiki/agentic-frameworks/, wiki/local-inference-mlx/, wiki/developer-tools/

**Bulk Ingest (23 repositories)**: Cloned and ingested all 23 public repos from github.com/sw30labs. Created 23 raw stubs and 5 category wiki pages. Updated Index.md and Home.md.

- **Stubs created (23):** tslit, pentest-regulatory-intel, strixresearch, agentic-ai-pentesting, oscal-agent-guardrails, oscal-digital-twin-playground, oscal-zero-trust-lens, oscal-agent-lab, oscal-cac-playgd, agent-stack, deepagent-azure-cli, n8n2langraph, sst-autoresearch, projectpulse, tars-ai, screenlens, qwenbench-mlx, mlx-distillation-explained, local-mlx-responsesAPI-server, audiobook-generator, qwen3-vl-python-ocr-script-mlx, mlx-youtubescribe, gitnexus-fleet
- **Wiki pages created (5):** ai-security-pentesting, oscal-compliance, agentic-frameworks, local-inference-mlx, developer-tools
- **Contradictions surfaced:** 0
- **Index.md updated:** yes
- **Home.md updated:** yes

## 2026-04-11 — Incremental Update (wiki-curator first run)

**Result:** No changes required. All 23 repos pulled — all already up to date. Change detection confirms:
- 23/23 GitHub repos cloned and stubbed
- 5/5 category wiki pages present and indexed
- 0 new repos, 0 updated repos, 0 stale pages, 0 orphan stubs, 0 unindexed pages

**Observations for next run:**
- 2 repos inactive >90 days: TSLIT (last commit 2025-12-05), N8n2langraph (2025-11-29) — will trigger stale-page warnings after next freshness check
- Most active repos: projectpulse (Apr 10), sst-autoresearch (Apr 9), screenlens (Apr 8)
- Tag `qwen` appears in 4+ stubs but is not in SCHEMA whitelist — consider adding
- MLX-YouTubeScribe uses both `chromadb` and `langgraph` but isn't cross-referenced with pentest-regulatory-intel (also uses both)

## 2026-04-11 — Articles Timeline Integration

**Articles Ingest (22 published articles)**: Cloned github.com/sw30labs/articles-published and created article stubs + timeline page. Articles span 2023-04-23 to 2026-03-08 across all 5 wiki categories.

- **Stubs created (22):** revolutionizing-cyber-risk-advisory-ai, safeguarding-datasets-llm-era, transforming-crypto-mining-hardware, ai-generated-code-zero-trust, digital-twins-incident-response, asics-dethrone-gpus-llm, osi-model-natural-language-layer, ai-supply-chain-governance, asics-vs-gpus-grid, custom-silicon-gpt-story, rise-agentic-security, agentic-pentesting-layer7, 72-hour-civilization-agents, oscal-phantom-compliance, agentic-pipeline-code-optional, automated-ai-news-workflow, intelligence-event-horizon, understanding-agent-security-analogies, ai-agent-security-governance, one-person-conglomerate-reality, best-ai-unrestricted-access, zero-trust-ai-coding-boom
- **Wiki pages created (1):** articles-timeline (wiki/articles/timeline.md)
- **Category pages updated (5):** ai-security-pentesting (+11 articles), oscal-compliance (+2), agentic-frameworks (+4), local-inference-mlx (+4), developer-tools (+1)
- **Index.md updated:** yes — added Published Articles section
- **Contradictions surfaced:** 0

## 2026-04-11 — Wiki Curator Update (merged skill)

**Operation:** Full update using merged wiki-curator skill (articles integration built-in).

**Repo sync:** All 24 repos pulled (including articles-published). 0 new repos, 0 updated repos.

**Articles sync:** 22/22 articles already ingested. No new articles found.

**New content:**
- Created `raw/articles-published.stub.md` (repo-level stub for the articles collection — was previously missing)
- Updated `Index.md` to include the articles-published stub

**Issues:** None. Wiki fully current.

**Observations:**
- 2 repos remain inactive >90 days: TSLIT (last commit 2025-12-05), N8n2langraph (2025-11-29)
- Tag `qwen` still not in SCHEMA whitelist despite appearing in 4+ stubs
- All article stubs present but no individual article detail pages exist yet (only timeline + stubs)

## 2026-04-11 — Article Sync + Sitemap Generation

**Operator:** wiki-curator (automated)

### Changes
- **Articles synced:** Created 22 article detail pages in `wiki/articles/` from `articles-published` repo
  - AI Security: 16 articles
  - Local Inference & MLX: 4 articles
  - OSCAL & Compliance: 1 article
  - Agentic Frameworks: 1 article
- **Timeline regenerated:** `wiki/articles/timeline.md` now lists all 22 articles chronologically
- **Index updated:** Published Articles section now includes all article wiki pages (not just raw stubs)
- **Sitemap generated:** `Sitemap.md` created with Mermaid flowchart showing full wiki structure

### Repo status
- 24 repos on GitHub, 24 cloned, all up to date (no new commits)
- No new repos to ingest
- No updated repos to refresh
- No stale pages detected

### Notes
- `articles-published` stub flagged as orphan (expected — it's a meta-stub not cited by wiki pages)
- Many slug-based article filenames lack embedded dates; used git commit dates as fallback

## 2026-04-22

### Update run — two new repos ingested

Picked up two new public repos in the sw30labs org since the last run:
**wiki-vs-rag** (agentic-frameworks) and **nemotron-parse-spark**
(developer-tools). All 35 GitHub repos cloned; no `updated_repos`,
no `stale_pages`, no `orphan_stubs`. Articles repo unchanged
(still 22 articles, all already mapped to wiki pages).

**New stubs:**
- `raw/wiki-vs-rag.stub.md` — Reproducible benchmark of single-shot RAG
  vs agentic-RAG vs wiki-navigation vs QMD over the sw30labs wiki corpus
  pinned at `c130a3b`. Headline result: agentic-RAG is the Pareto winner
  (4.77 quality vs 4.69 for wiki-nav at 45% of the cost; 11–2 vs 17 ties
  against single-shot RAG). QMD is cheapest ($0.005/query, no embedding
  API) but collapses on branch / cross-branch synthesis (2.83 / 3.37 vs
  4.5+ for the others). Categorized `agentic-frameworks`,
  `stacks: [agentic, rag]`.
- `raw/nemotron-parse-spark.stub.md` — Test harness for NVIDIA Nemotron
  Parse v1.2 (<1B-param ViT-H + mBART document-understanding model) on
  DGX Spark (Grace Blackwell GB10, 128 GB unified memory). CLI + REPL +
  batch processor + benchmark; transformers and vLLM backends share a
  single postprocessing path. Notes the load-bearing 4-token v1.2 prompt
  and the 1024×1280 / 1664×2048 image-sizing contract.
  Categorized `developer-tools`, `stacks: [converter, cli]`.

**Pages updated:**
- `wiki/agentic-frameworks/agentic-frameworks.md` — bumped summary from
  6 to 7 repos; added 3 key claims for wiki-vs-rag (the four-arm setup,
  the agentic-RAG Pareto result, the QMD branch/cross-branch collapse);
  added 2 open questions; tags now include `rag, benchmark`; updated to
  2026-04-22.
- `wiki/developer-tools/developer-tools.md` — bumped summary from 7 to
  8 repos; added 3 key claims for nemotron-parse-spark (NVIDIA Nemotron
  Parse on DGX Spark, the 4-token v1.2 prompt contract, the image-sizing
  envelope); added 1 open question (Nemotron vs DeepSeek-VL2 vs Qwen3-VL);
  tags now include `benchmark`; updated to 2026-04-22.
- `Home.md` — repo count 32 → 34, last-updated 2026-04-15 → 2026-04-22;
  added rows for wiki-vs-rag (Agentic Frameworks table) and
  nemotron-parse-spark (Developer Tools table).
- `Index.md` — added `wiki-vs-rag` and `nemotron-parse-spark` stub rows
  to the relevant category tables.
- `Sitemap.md` and `Sitemap-Stacks.md` — regenerated to pick up the new
  stubs (2 nodes added to agentic-frameworks and developer-tools
  diagrams; new entries in the agentic / rag / converter / cli stacks).

### Repo status
- 35 repos on GitHub, 35 cloned, all up to date.
- 2 new repos ingested (wiki-vs-rag, nemotron-parse-spark).
- 0 updated repos.
- 0 stale pages.
- 0 orphan stubs.
- Taxonomy validation: all 57 stubs have valid `category:` and known
  `stacks:` entries. 14 article stubs still report `stubs_missing_stacks`
  — informational, expected for opinion/analysis pieces.

### Notes
- Articles repo unchanged since the previous run; no new article pages
  needed.
- The `wiki-vs-rag` repo benchmarks **this very wiki** as its corpus
  (pinned at commit `c130a3b`) — the reflexive loop is a nice symptom
  that the wiki is now substrate for downstream agent work, not just
  documentation.
- The `nemotron-parse-spark` stub deliberately calls out the prompt /
  image-size landmines from the model card so future readers don't
  silently degrade output by tweaking either.

## 2026-05-19

### Sync run — rename drift fix + local-clone audit

Routine sync. No new repos, no new articles, no content updates to wiki
pages. The bulk of this run was untangling stub/repo state drift that
had accumulated since the last sync.

**Stub frontmatter fixed:**
- `raw/local-mlx-responsesAPI-server.stub.md` — corrected `remote_url`
  and `repo_path` from `mlx-responses-api-server` to
  `local-mlx-responsesAPI-server`. The repo was renamed on GitHub
  (the old URL still redirects), but the stub was pointing at the
  pre-rename path. Without this fix, `detect_changes.py` reported the
  cloned dir as a "new repo" and the stub as a "missing repo" at the
  same time.

**Articles:**
- 22 articles in `articles-published` ✓ 22 wiki pages with matching
  `source_file`. Nothing to ingest. Timeline `updated:` left at
  2026-04-11 per the timeline-stability rule (no content changed).

**Pages updated:** none.

**Sitemap:** not regenerated — no pages added or removed; structure
unchanged.

### Repo status
- 34 repos on GitHub, 24 cloned locally, 0 updated.
- 11 stub `missing_repos` (stubs whose `repo_path` directory doesn't
  exist on the host — same set listed in the rename audit below).
- 17 `uncloned_repos` (on GitHub, not cloned locally) — overlaps
  heavily with the missing list.
- 0 stale pages, 0 orphan stubs, 0 unindexed pages.
- Taxonomy validation: 0 missing/bad categories, 0 bad stacks. 14
  article stubs still flag `stubs_missing_stacks` — informational,
  unchanged from prior runs.

### Rename audit
The following GitHub repos appear to have been renamed since the prior
clones were taken. Local clone directories still use the old names but
their `origin` remotes silently redirect, so `git pull` works:

| Old (local dir + stub repo_path) | New (current GitHub) | HEAD parity |
|---|---|---|
| MLX-YouTubeScribe | youtube-scribe-mlx | host behind by 1 commit |
| QWEN3-VL-Python-OCR-Script-MLX | qwen-ocr-mlx | host behind by 1 commit |
| N8n2langraph | n8n-to-langraph | in sync |
| strixresearch | strix-research | in sync |
| screenlens | screen-lens | in sync |
| mlx-responses-api-server *(stub only)* | local-mlx-responsesAPI-server | stub fixed this run |

Two local clones (`MLX-YouTubeScribe`, `QWEN3-VL-Python-OCR-Script-MLX`)
fetched the new commit objects but `git pull` couldn't update HEAD
because the macOS host blocked the sandbox from removing
`.git/index.lock` (Cowork mount permissions). On the host, a plain
`git pull` resolves it. The stubs already record the up-to-date
`last_commit_date`, so no wiki action is needed.

### Sandbox limitations encountered (for future runs)
- `git clone` into the mounted `repos/` failed for all 17 uncloned
  repos with `could not lock config file ... File exists`. The host
  mount allows file creation but blocks the lock-file dance git uses
  during clone init. Worked around by cloning to `/tmp` inside the
  sandbox for introspection; the 17 broken half-clones the failed
  attempts left behind were cleaned up via
  `allow_cowork_file_delete`.
- `projectpulse` (private repo) requires interactive auth; skipped.

### Action items the user should run on the host
```bash
cd ~/Documents/sw30labs/repos
# Fast-forward the two stuck clones
git -C MLX-YouTubeScribe pull
git -C QWEN3-VL-Python-OCR-Script-MLX pull

# Clone the 17 repos the sandbox couldn't (all stubs already exist):
for r in OllamaPDF2Markdown AutogenMermaidGenerator AutogenDocGenerator \
         animated-GIF-Creator AutogenRequirementsAgent \
         Word-to-Markdown-Converter youtube-scribe-mlx \
         deepseekvl2-PDF-OCR-private NVD-Extractor RepoBundle \
         qwen-ocr-mlx n8n-to-langraph mlx-responses-api-server \
         strix-research screen-lens wiki-vs-rag nemotron-parse-spark; do
  git clone --depth 1 https://github.com/sw30labs/$r.git
done
```

Once those land, the next sync will have a real cloned working tree
for introspection (today's run could only see what shipped in the
existing stubs).
diff a/Log.md b/Log.md	(rejected hunks)
@@ -273,3 +273,32 @@ no `stale_pages`, no `orphan_stubs`. Articles repo unchanged
 - The `nemotron-parse-spark` stub deliberately calls out the prompt /
   image-size landmines from the model card so future readers don't
   silently degrade output by tweaking either.
+
+---
+
+## 2026-05-29 — wiki-curator v2.7 run
+
+**New repos ingested (6):**
+- `bonsai-image-ternary-4b-mlx-2bit` → local-inference-mlx [mlx, cli]
+- `genai-regulatory-intel` → oscal-compliance [agentic, langgraph, compliance, rag]
+- `lance-3b-video-bf16` → local-inference-mlx [mlx, cli]
+- `stable-audio-3` → local-inference-mlx [cli]
+- `sulphur-2-base` → local-inference-mlx [mlx, cli]
+- `supertonic-3-mlx` → local-inference-mlx [mlx, cli]
+
+**Updated stubs (1):**
+- `repobundle` — last_commit_date bumped 2025-05-27 → 2026-04-26; GUI (tkinter, `scripts/gui.py`) added
+
+**Taxonomy fix (1):**
+- `nvd-extractor` — stacks assigned [pentest, cli] (was [])
+
+**Wiki pages updated:**
+- `wiki/local-inference-mlx/local-inference-mlx.md` — summary updated (9→14 repos), 5 new claims + sources
+- `wiki/oscal-compliance/oscal-compliance.md` — summary updated (5→6 repos), genai-regulatory-intel claim + source
+- `wiki/developer-tools/developer-tools.md` — RepoBundle claim updated to reflect GUI
+
+**Other:**
+- Index.md: 6 new entries added
+- Sitemap.md and Sitemap-Stacks.md regenerated
+- Missing repos (private, expected): project-pulse-sap, deepseekvl2-PDF-OCR-private
+- Articles: 22 in repo, all 22 already indexed — no new articles

---

## 2026-07-09 — wiki-curator update run

**New repos ingested (8):**
- `STTbench` → local-inference-mlx [mlx, converter, cli] — STT cost/speed/accuracy benchmark (OpenAI vs local MLX Whisper)
- `ace-step-1.5-mlx` → local-inference-mlx [mlx, cli] — text-to-song wrapper (follows local-mlx-wrapper-pattern)
- `ltx-2.3-mlx` → local-inference-mlx [mlx, cli] — LTX 2.3 text/image/audio-to-video (shares ltx-2-mlx runtime with Sulphur)
- `longcat-video-avatar-1.5-mlx` → local-inference-mlx [mlx, cli] — talking-avatar video wrapper
- `driftlab` → oscal-compliance [oscal, compliance, agentic, langgraph] — runtime OSCAL drift observer with sandboxed micro-experiments
- `langgraph-checkpoints-vs-stores` → agentic-frameworks [langgraph, agentic] — runnable offline checkpoints-vs-stores reference
- `venture-pathfinder` → agentic-frameworks [langgraph, agentic, mlx] — repo-scanning venture pathfinder on Neo4j + OMLX
- `strix-omlx` → ai-security [pentest, mlx, agentic] — points Strix pentest agent at a local OMLX server (companion to strix-research)

**Rename resolved (1):**
- `local-mlx-responsesAPI-server` stub → remote_url/repo_path repointed to `mlx-responses-api-server` (old URL 301-redirects); stub id kept stable to preserve Index/citation links; last_commit_date corrected to 2026-03-07

**Updated stubs (3):**
- `tars-ai` — architecture rewrite: LLM + TTS now served by a local OMLX server over the OpenAI protocol (`/v1/chat/completions` + `/v1/audio/speech`, Qwen3-TTS Voice Design), replacing in-process mlx-lm/mlx-audio; last_commit_date → 2026-07-06
- `pentest-regulatory-intel` — CLI refactored into a package + periodic regulation-monitoring mode noted; last_commit_date → 2026-07-06
- `screenlens` — trivial gitignore chore; last_commit_date → 2026-06-27 (no content change)

**Wiki pages updated:**
- `wiki/local-inference-mlx/local-inference-mlx.md` — summary 15→19 repos, 4 new claims + sources, stale TARS claim refreshed to OMLX
- `wiki/oscal-compliance/oscal-compliance.md` — summary 7→8 repos, driftlab claim + source
- `wiki/agentic-frameworks/agentic-frameworks.md` — summary 7→9 repos, 2 new claims + sources, removed a duplicated "Open questions" block
- `wiki/ai-security/ai-security-pentesting.md` — strix-omlx claim + source
- `wiki/local-inference-mlx/local-mlx-wrapper-pattern.md` — +3 repos in pattern list and port table (ace-step 8789, ltx 8788, longcat 8796); also newly added to Index (was unindexed)
- `Home.md` — header 43→50 repos + date; 8 new repo rows; tars-ai description de-staled; renamed server link; cross-cutting stack counts refreshed

**Other:**
- Index.md: 9 new entries (8 stubs + local-mlx-wrapper-pattern page)
- Sitemap.md and Sitemap-Stacks.md regenerated (both views)
- Missing repos: `project-pulse-sap` (projectpulse stub) — remote 404s; known-private/expected per prior runs, stub retained
- Articles: 22 in repo, all 22 already synced — no new articles; timeline `updated:` left unchanged per stability rule
- Taxonomy validator: clean (0 bad category, 0 bad stacks, 0 missing category)

**Post-commit cleanup (same run):**
- Normalized 3 new stub IDs to drop version dots (tooling `CITATION_RE` excludes `.`, which caused false orphans): `ace-step-1.5-mlx`→`ace-step-1-5-mlx`, `ltx-2.3-mlx`→`ltx-2-3-mlx`, `longcat-video-avatar-1.5-mlx`→`longcat-video-avatar-1-5-mlx` (remote_url/repo_path keep the real dotted repo names)
- Fixed a pre-existing broken citation: `[^src:asics-dethrone-gpus-llm]` was used in the Local Inference articles list but never defined in Sources — added the missing definition
- Regenerated both sitemaps; detect_changes now reports 0 orphans, 0 unindexed, clean taxonomy

## 2026-07-16 — wiki-curator update run

**Updated stubs (3):**
- `driftlab` — v2.1.0: control family DL-1..7 → DL-1..8 (Resource Budget, SC-6/CA-7); new `driftlab.sensor` plane (process meter, multi-currency budget ledger, `BudgetExceeded` breaker) with the two-planes rule (resource telemetry on its own lossy-permitted JSONL stream, never in decision traces); enforcement delegated to platform (cgroup v2 / OMLX gateway quotas); proof engine dogfoods the sensor; Apache-2.0 since v2.0.0 RELEASE 2; tests 92 → 51 post-restructure; last_commit_date → 2026-07-15
- `screenlens` — architecture rewrite: captioning moved off in-process mlx-vlm onto a local oMLX server via OpenAI-compatible `/v1` (`omlx_client`, Ollama fallback); v0.2 reconstruction pipeline (Classify → Plan → Reconstruct → QA) rebuilds code/docs/demo artifacts; transcribe + OCR modules; idempotent Conda launcher `setup_and_run.sh`; mlx-vlm + huggingface-hub dropped from deps; last_commit_date → 2026-07-13
- `langgraph-checkpoints-vs-stores` — chapters 2–3 landed same local day as ingest (caught by content diff, not date diff): production persistence (kill-and-resume across PIDs, SQL peek, offline semantic search, backend matrix over memory/SQLite/Postgres/Redis on compose ports 5442/6390) and HITL + time travel; `backend-integration` CI vs real service containers; Apache-2.0

**No-op verifications:**
- `oscal-skills-guardrails` — 07-05Z commits (initial release, skill-gate CI, ROADMAP) already fully captured in stub
- `RepoBundle`, `animated-GIF-Creator`, `genai-regulatory-intel`, `qwen-ocr-mlx` — pushed_at vs stub gaps are timezone skew; HEAD local dates match stubs, content verified current
- `youtube-scribe-mlx` — 0 commits after stub date
- Articles: 22 sources ↔ 22 pages, all matched via source_file; timeline untouched per stability rule

**Wiki pages updated:**
- `wiki/oscal-compliance/oscal-compliance.md` — DL-8 certified-resource-budget claim
- `wiki/local-inference-mlx/local-inference-mlx.md` — ScreenLens claim refreshed to oMLX seam + reconstruction; open question refined (TARS-AI + ScreenLens now share the OMLX pattern)
- `wiki/agentic-frameworks/agentic-frameworks.md` — chapters 2–3 claim for checkpoints-vs-stores
- `Home.md` — screenlens repo URL fixed (screenlens → screen-lens), 3 rows refreshed, date bump

**Other:**
- Fresh-session selective sync: 9 repos re-cloned (4 flagged + 4 borderline + articles); remaining 41 screened via GitHub API pushed_at vs stub dates — no new repos
- No pages added/removed → Index.md and sitemaps unchanged
- Known issues carried: project-pulse-sap remote still 404 (private/expected); 23 article pages >90d freshness threshold (static content, expected); 13 article stubs without stacks (informational)

## 2026-07-22 — wiki-curator update run

**Taxonomy changes (user-approved):**
- New category `local-inference-dgx` (Local Inference & DGX Spark) — 6th category, dir `wiki/local-inference-dgx/`
- New stack `dgx` (NVIDIA DGX Spark — GB10 / CUDA / local vLLM)
- Tag whitelist += `cuda`, `vllm`, `dspy`

**Stubs created (6):**
- `bonsai-ternary-27b-dgx` (local-inference-dgx) — Ternary Bonsai 27B chat stack: PrismML llama.cpp CUDA fork + llama-server :8080 + Textual TUI; shared HF cache convention
- `screen-lens-dgx` (local-inference-dgx) — DGX-only ScreenLens fork: vLLM Qwen3.6-27B-FP8 captioning, OpenCLIP on CUDA, ChromaDB, compose.dgx-spark.yaml
- `driftlab-dgx` (oscal-compliance) — DriftLab 2.1.0 on DGX Spark; advisory layer retargeted OMLX → shared local vLLM
- `ralph-dgx` (agentic-frameworks) — DeepAgents Code CLI + Ralph goal loop against local vLLM (Qwen3-Coder-Next-FP8); install→patch→overlay harness
- `tslit-dspy-ar` (ai-security) — TSLIT v0.2: DSPy/MIPROv2-compiled analyzer + autoresearch loop, replaces the v0.1 LangGraph analyzer
- `tslit-dspy-dgx` (ai-security) — DGX port; detector-provenance policy (Nemotron brain via vLLM; adversary-origin weights are scan targets only)

**Renames handled (2):**
- `driftlab` — GitHub repo now `driftlab-mlx` (same HEAD verified via ls-remote); stub id kept, remote_url/repo_path updated, cross-ref to driftlab-dgx
- `screenlens` — GitHub repo now `screen-lens-mlx` (same verification); stub id kept, cross-ref to screen-lens-dgx; no content changes beyond the rename in either repo

**Deletions (user-approved):**
- `projectpulse` stub deleted; rows/claims/footnote removed from Index.md, Home.md, agentic-frameworks.md (repo private/gone since April; user opted to purge this run instead of carrying the stub)

**Stub touch-ups:**
- `nemotron-parse-spark` — stacks += dgx (targets DGX Spark; predates the stack)

**Wiki pages:**
- NEW `wiki/local-inference-dgx/local-inference-dgx.md` — overview, 4 claims, dual-platform open questions
- `oscal-compliance.md` — 8→9 repos; dual-platform DriftLab claim
- `agentic-frameworks.md` — ProjectPulse out, RalphDGX in (still 9 repos); stale ProjectPulse open question removed
- `ai-security-pentesting.md` — TSLIT-DSPy generation note in summary + 2 claims + 1 open question
- `local-inference-mlx.md` — ScreenLens rename/dual-platform claim; Related += local-inference-dgx
- `Home.md` — 50→56 repos; new DGX section; renamed repo links; stack counts refreshed (langgraph 23, agentic 23, mlx 18, cli 17, dgx 6, …); dual-platform pattern noted

**Other:**
- Index.md: +7 rows (6 new stubs + local-inference-dgx page, new category section), −1 (projectpulse)
- Sitemap.md + Sitemap-Stacks.md regenerated (both views; new category + dgx stack diagrams)
- Articles: 22 sources ↔ 22 pages matched via source_file; no new articles since 2026-04-11; timeline untouched per stability rule
- Run environment: cloud session — fresh depth-1 clones from GitHub; org repo list via web listing (API org endpoint blocked in sandbox); renames verified by comparing ls-remote HEAD SHAs
- Known issues carried: 23 article pages >90d freshness threshold (static content, expected); 13 article stubs without stacks (informational)

## 2026-07-29 — wiki-curator update run

**Stubs created (1):**
- `oscal-presence-gate` (oscal-compliance; stacks oscal, compliance, agentic, langgraph, cli) — OSCAL as the policy brain for WHERE: presence verifier ahead of the policy enforcer for delegated agent traffic (EO 14117 / DOJ DSP / CISA); unknown presence fails closed; unofficial OSCAL encoding of the CISA Security Requirements (20 controls) + 5-control PRES overlay; evidence as assessment-results with custody records; vendored NIST v1.1.3 schemas; 18 tests incl. Shanghai scenario. Category auto-suggested from content (sibling of oscal-skills-guardrails) — flagged for user confirmation in the run summary.

**Stubs refreshed (2):**
- `driftlab-dgx` — last_commit_date 2026-07-20 → 2026-07-28 (v2.1.1: registry-relative path resolution fix, legacy estate trace shapes accepted; no architectural change, category-page claims unchanged)
- `articles-published` — last_commit_date → 2026-07-29; 22 → 34 articles

**Articles ingested (12, all git-dated 2026-07-29, date_source: git-commit):**
- ai-security (5): agent-skills-new-supply-chain, kimi-k3-best-and-safe-enough, regintel-pentest-regulation-agent, historical-anomaly-open-frontier, skip-the-victory-lap
- agentic-frameworks (5): cowork-routines-managed-agents, anthropic-managed-agents-sovereign-skills, the-human-agent-orchestrator, ralph-autoresearch-rubrics-difference, wiki-vs-rag-qmd-followup
- oscal-compliance (1): oauth-agent-identity-presence-gap (companion to the new oscal-presence-gate repo)
- developer-tools (1): gpt-5-5-voice-carplay-interface
- agent-skills-new-supply-chain also listed on oscal-compliance page as secondary (primary: ai-security)

**Wiki pages:**
- 12 NEW `wiki/articles/*.md` pages (v2.7 shape: clean titles, `[^src:articles-published §slug]` citations)
- `timeline.md` — +July 2026 section (12 entries); `updated:` bumped (content changed)
- `oscal-compliance.md` — 9→10 repos in summary; +2 presence-gate claims; +2 article entries; sources += oscal-presence-gate, articles-published
- `ai-security-pentesting.md` — +5 article entries (newest first); sources += articles-published
- `agentic-frameworks.md` — +5 article entries; sources += articles-published
- `developer-tools.md` — +1 article entry; sources += articles-published
- `Home.md` — 56→57 repos, 22→34 articles; oscal-presence-gate row; stack counts refreshed (langgraph 24, agentic 24, cli 18, compliance 11, oscal 9)
- `Index.md` — +1 stub row (oscal-presence-gate), +12 article rows

**Other:**
- Sitemap.md + Sitemap-Stacks.md regenerated (pages added)
- Run environment: cloud session — thin clones (blob-filtered) for date detection, full depth-1 clones only for changed repos; org repo list via web listing (API org endpoint blocked in sandbox)
- Known issues carried: 23 article pages >90d freshness threshold (static content, expected); 13 article stubs without stacks (informational)

## 2026-08-18 — wiki-curator update run

**Stubs created (2):**
- `ai-os-1` (local-inference-dgx; stacks dgx, agentic) — research corpus, not a runtime, for a model-aware distributed inference OS on N ≥ 2 DGX Sparks with DwarfStar as the engine. No `src/` on purpose; `PAPER.md` is the source of truth. Frozen JSON schemas, append-only forum over a Tier-0 ontology (13 closed relation verbs, Challenge forks a Claim), closed C1–C5 confidence rubric, pruned inner-loop keepers, independent critic scores. First multi-box repo in the category.
- `cleanroom` (developer-tools; stacks langgraph, agentic, cli, mlx, dgx) — agentic file-hygiene pipeline, four-agent LangGraph run (Analyze → Recommend → Remediate → QA) over one file of any format, writing a `*.cleaned.*` sibling. Deterministic phases need no LLM; semantic/rewrite/judge degrade gracefully. Explicit verifiable / partial / best-effort / out-of-scope split. `provider: omlx | dgx` seam, loopback-only dashboard.

**Stubs refreshed (4):**
- `tars-ai` — last_commit 2026-07-06 → 2026-07-31. **Architectural change:** LangGraph removed entirely (dependency gone, no `StateGraph` in tree); three-node graph replaced by a command registry + `ConversationOrchestrator`. Multi-character crew with per-character voice descriptions, background-thread TTS, TUI, session persistence, 59 unit tests. Framework field and `stacks:` corrected (dropped `langgraph`).
- `screenlens` — last_commit 2026-07-13 → 2026-08-11. **Re-converged to dual-platform:** one shared OpenAI-compatible client now serves both vLLM/CUDA (Linux ARM64) and oMLX/MPS (Apple Silicon); provider-neutral `--backend`/`--inference-*` flags added, `--omlx-*` kept compatible. Split vision/text model roles with a capability guard, documented+guarded `deepseek-v4` BOS-degeneration failure mode (`InferenceDegenerateError`), web command deck, resume/caching/batching efficiency passes. `stacks:` += dgx.
- `skillspector-trial` — last_commit 2026-07-03 → 2026-08-07. Optional AI Analyst added: loopback Node bridge (:8787) + three-pass local oMLX review (Triage / Adjudicate / Verdict); six-view command deck; 74 → 193 tests plus real-Chrome e2e. `stacks:` += mlx.
- `venture-pathfinder` — last_commit 2026-05-31 → 2026-08-08. Loopback command deck on :8766 (Situation Room, Project Registry, Venture Radar, Pattern Matrix, Sparring Room, Operations, Self-Improvement), background jobs with browser polling, `ingest --prune` to reconcile Neo4j to the current profile set, Fabric/Understand-Anything attribution recorded.

**Wiki pages:**
- `local-inference-dgx.md` — 2→3 repos; +4 AI-OS-1 claims; **new "Resolved questions" section** answering the July open question about dual-platform convergence (ScreenLens shipped the seam; the fork still exists); 2 new open questions
- `developer-tools.md` — 8→9 repos; +5 Cleanroom claims; +2 open questions (shared smuggling detector, metadata-strip dependency); Related += local-inference-dgx, ai-security-pentesting
- `local-inference-mlx.md` — TARS-AI LangGraph removal + multi-character claims; ScreenLens re-convergence, model-role split, and BOS-degeneration guard claims; +2 open questions
- `ai-security-pentesting.md` — +3 Skillspector AI Analyst / test-growth claims; +2 open questions; Related += developer-tools, local-inference-mlx
- `agentic-frameworks.md` — +3 Venture Pathfinder command-deck claims, +1 AI-OS-1 forum-ontology claim; +3 open questions (hand-rolled command decks, graphs that no longer earn their dependency, Challenge-forks-a-Claim for this wiki); Related += local-inference-dgx, developer-tools
- `Home.md` — 57→59 repos; AI-OS-1 and cleanroom rows; refreshed descriptions for tars-ai, screen-lens-mlx, skillspector-trial, venture-pathfinder; stack counts refreshed (agentic 26, langgraph 24, mlx 20, cli 19, compliance 11, converter 10, dgx 9, oscal 9, pentest 8, rag 4, mcp 2) and re-sorted by count
- `Index.md` — +2 stub rows (ai-os-1 under DGX, cleanroom under Developer Tools)

**Lint fixes:**
- 11 article stubs pointed at `[[ai-security]]`, which is not a resolvable target (the page id is `ai-security-pentesting`). Repointed. Remaining dangling link: `wiki-vs-rag.stub.md → [[wiki-curator]]` — left alone, there is no wiki page for the curator itself.

**Other:**
- Articles: 34 sources ↔ 34 pages matched via `source_file`; no new articles since 2026-07-29; timeline untouched per the stability rule; `articles-published` stub last_commit unchanged
- Sitemap.md + Sitemap-Stacks.md regenerated (pages added)
- Run environment: cloud session — fresh temp workspace, thin blob-filtered clones for date detection, full depth-1 clones for the 6 new/changed repos; org repo list via the web listing (API org endpoint blocked in sandbox), unioned with stub `remote_url`s to recover 2 repos the paginated listing dropped
- Known issues carried: 22 article pages past the 90-day freshness threshold (static content, expected); 13 article stubs without `stacks:` (informational)

## 2026-08-18 — archived-repo purge (follow-up to the update run above)

**Policy change:** archived GitHub repos are no longer tracked in the wiki.
Discovery previously used `type=public`, which includes archived repos, so
every run had been documenting retired work as if it were live. Going forward
the curator reads the "Public archive" pill from the org listing and excludes
those repos from discovery, stub creation, and refresh.

**Stubs deleted (7)** — all archived on GitHub during 2025:

| Stub | Category | Archived |
|---|---|---|
| `autogen-doc-generator` | developer-tools | 2025-05-20 |
| `autogen-mermaid-generator` | developer-tools | 2025-05-20 |
| `autogen-requirements-agent` | agentic-frameworks | 2025-05-27 |
| `word-to-markdown-converter` | developer-tools | 2025-07-07 |
| `ollama-pdf2markdown` | developer-tools | 2025-07-23 |
| `deepseekvl2-pdf-ocr` | local-inference-mlx | 2025-07-24 |
| `nvd-extractor` | ai-security | 2025-09-22 |

**Wiki pages:**
- `developer-tools.md` — 9→5 live repos; summary rewritten (the whole pyautogen 0.3.1 generation is retired; Nemotron Parse is what remains of the format-conversion thread); 4 claims and 4 source defs removed; 2 open questions dropped as moot; the DeepSeek-VL2 comparison arm noted as archived in a third
- `agentic-frameworks.md` — 9→8 repos; summary rewritten (LangGraph is now the sole dominant framework — the AutoGen generation is gone); AutoRequirementsAgent claim + source removed
- `ai-security-pentesting.md` — NVD Extractor claim + source removed
- `local-inference-mlx.md` — 19→18 repos; DeepSeek-VL2 PDF OCR claim, source, and summary sentence removed
- `Home.md` — 59→52 live repos, with the 7 archived called out in the header; 6 repo rows removed; stack counts recomputed (langgraph 24, agentic 23, mlx 20, cli 18, compliance 11, dgx 9, oscal 9, pentest 7, converter 6, rag 4, mcp 2 — converter took the biggest hit, 10→6)
- `Index.md` — 7 stub rows removed
- `nemotron-parse-spark` and `cleanroom` stubs — cross-references to deleted stubs removed

**Verification:** no broken wikilinks introduced, no dangling `[^src:]` citations,
no orphaned source definitions, no orphan stubs, no unindexed pages. The only
dangling link in the wiki remains the pre-existing `wiki-vs-rag.stub.md → [[wiki-curator]]`.

**Method note:** the archived list came from the "Public archive" pills on the
org listing pages, cross-checked against individual repo pages. Per-repo checks
are unreliable on their own — two non-archived repos (`stable-audio-3`,
`animated-GIF-Creator`) returned a fabricated archive notice dated *today*,
while every genuine archive carried a distinct 2025 date. Trust the org listing;
treat a per-repo "archived today" claim as suspect unless the listing agrees.

## 2026-08-22 — wiki-curator update run

**Stubs created (3):**
- `loopscope` (agentic-frameworks; stacks langgraph, agentic, cli) — local live dashboard for LangGraph graphs and Ralph loops, in-process on :7788, ring buffer over a websocket, JSONL record/replay. The design invariant is non-invasiveness: `attach()` appends a callback handler to an existing config rather than wrapping nodes, `raise_error=False` and `publish()` swallows its own exceptions, so a broken dashboard cannot take down the run. `RalphLoop` makes **stall** a first-class terminator alongside `done()`/`max_iters`/`max_seconds`. Measurement limits (node identity via `graph:step:N` filtering, edge traversal inferred from execution order, truncated+redacted state deltas) documented rather than hidden.
- `stride-lite` (ai-security; stacks langgraph, agentic, pentest, compliance, mlx) — STRIDE/DREAD threat models + ATT&CK-templated kill-chain scenarios + a linked-note Vault with a phase × lane Campaign Score and deterministic HTML/SVG export. v2.1 adds buy-side agent-runtime templates (MNPI exfil, MCP abuse, shadow agents, poisoned copilot). Unusually candid limits section: the three scenario QA nodes auto-approve, the default CVE feed is one sample record, mistyped ATT&CK T-IDs are flagged not rewritten. Demo data is synthetic by construction (ACME `APP-*`, project-native `SL-xx` controls); Contingency Atlas explicitly carved out as separate and non-public.
- `singularity-atlas` (agentic-frameworks; stacks langgraph, agentic, rag, cli) — feed-fusion situational awareness for the AI build-out: globe, eight vector panels, composite 0–100 Singularity Index with a Stross epoch dial, convergence radar (entities crossing ≥2 streams in 72h), and a locally-written Daily Loop. LangGraph → Neo4j, APScheduler *in-process* rather than cron so ingest stops when uvicorn does, LLM optional with heuristic fallback throughout. Draws an explicit third-party-content boundary: Apache-2.0 covers repo code only, `ref/` gitignored and never redistributed; tip commit (2026-08-19) is "Stop publishing Accelerando".

**Stubs refreshed:** none — `detect_changes.py` reported 0 `updated_repos`; every tracked repo's tip commit still matches its stub's `last_commit_date`.

**Archived-repo purge (11).** All archived on GitHub 2026-08-18, confirmed by two independent signals (org listing pill *and* the repository's own archive banner):

| Stub | Category |
|---|---|
| `venture-pathfinder` | agentic-frameworks |
| `n8n2langraph` | agentic-frameworks |
| `bonsai-ternary-27b-dgx` | local-inference-dgx |
| `dflash-mlx-trial` | local-inference-mlx |
| `bonsai-image-ternary-4b-mlx-2bit` | local-inference-mlx |
| `ltx-2-3-mlx` | local-inference-mlx |
| `stable-audio-3` | local-inference-mlx |
| `lance-3b-video-bf16` | local-inference-mlx |
| `audiobook-generator` | local-inference-mlx |
| `animated-gif-creator` | developer-tools |
| `nemotron-parse-spark` | developer-tools |

**Wiki pages:**
- `local-inference-mlx.md` — 18→12 repos; summary rewritten (the media-wrapper thread lost its image-generation, text-to-video, audio-generation, audiobook and speculative-decoding arms in one day); 6 claims + 6 source defs removed; Sulphur 2 Base reframed as the last surviving `ltx-2-mlx` consumer; the deepseek-v4 BOS-guard open question dropped its Venture Pathfinder arm
- `local-mlx-wrapper-pattern.md` — 8→4 repos using the pattern; ports table 7→4 rows; variations table lost the PrismML, Gradio and dual-pipeline rows; summary now records that the pattern outlived four of its wrappers
- `agentic-frameworks.md` — 8 repos held steady (−2 archived, +2 new); summary rewritten; 10 new claims across loopscope and The Singularity Atlas; N8n2LangGraph open question dropped as moot; command-deck question recounted 4→5 and re-listed; 2 new open questions (should ralph-dgx hook loopscope; did Pathfinder's "graph is derived state, not the record" discipline survive anywhere)
- `ai-security-pentesting.md` — +5 STRIDE-Lite claims; summary extended to name threat modeling; +2 open questions (rubber-stamp QA nodes as a home for the deterministic-finding-then-local-model-ruling pattern; one agent-runtime technique catalog or three)
- `developer-tools.md` — 5→3 repos; summary rewritten (format-conversion and media-utility threads now both retired; what remains treats repositories and files as first-class objects); 4 claims + 2 source defs removed; Nemotron/DeepSeek-VL2 comparison question dropped as moot; Cleanroom's loopback-posture claim re-anchored from Venture Pathfinder to STRIDE-Lite
- `local-inference-dgx.md` — 3→2 repos; summary rewritten; 2 claims + 1 source def removed; the MLX-media-wrapper DGX-sibling question noted as possibly answering itself by attrition
- `Home.md` — 52→44 live repos, 7→18 archived; 3 rows added, 11 removed; stack counts recomputed and re-sorted (agentic 24, langgraph 24, mlx 16, cli 13, compliance 12, oscal 9, pentest 8, dgx 7, rag 5, converter 3, mcp 2 — mlx took the biggest hit, 20→16)
- `Index.md` — 11 stub rows removed, 3 added

**Lint fixes:**
- `Home.md` carried an orphan row for `deepseekvl2-PDF-OCR-private`, whose stub was deleted in the 2026-08-18 purge but whose table row was never removed — the header said 52 while the tables held 53. Removed; the two now agree.
- 6 `[[wikilink]]` cross-references to purged stubs removed from 5 surviving stubs (`ai-os-1`, `longcat-video-avatar-1-5-mlx` ×2, `ace-step-1-5-mlx`, `mlx-youtubescribe`, `tars-ai`).

**Method note — the previous run's archive call was wrong, and this is why.**
The 2026-08-18 entry recorded `stable-audio-3` and `animated-GIF-Creator` as *false positives*: their repository pages showed an archive banner dated that same day, the org listing showed them live, and the run concluded the banner was fabricated. Today both signals agree they are archived, dated 2026-08-18. The org listing was the unreliable half: fetching
`https://github.com/orgs/sw30labs/repositories?type=public` still returns a **stale cached snapshot** — 59 repos, newest row 2026-07-29, missing `AI-OS-1` and `cleanroom` (ingested 2026-08-18) as well as all three repos ingested today. Adding a `sort` parameter returns the live page: 64 repos over 3 pages, internally consistent with its own header count.

Revised guidance, superseding "trust the org listing":
- The org listing is authoritative for **repo names** (union across pages matched the header exactly, 30+30+4=64) but its **status pills are not** — three fetches of the same listing disagreed with each other, and `?type=archived` returned only 9 of the ≥16 genuinely archived repos.
- The **per-repo archive banner is the reliable signal** when asked as a strict yes/no with a control. This run validated the probe against two knowns before trusting it: `NVD-Extractor` (archived, returned YES with its true 2025-09-22 date) and `articles-published` (live, returned NO). Both correct.
- The "archived *today* = hallucination" heuristic is too blunt. It fails exactly when the owner archives a batch on the day a run happens, which is what happened on 2026-08-18. Prefer agreement between two independent signals over any single date heuristic.
- 5 repos remain **contested** and were deliberately left in place: `STTbench`, `longcat-video-avatar-1-5-mlx`, `ace-step-1-5-mlx`, `sst-autoresearch`, `qwenbench-mlx`. The org listing marks them archived; their own repository pages show no archive banner. Re-check next run.

**Other:**
- Articles: 34 sources ↔ 34 pages matched via `source_file`; no new articles since 2026-07-29; timeline untouched per the stability rule; `articles-published` stub `last_commit_date` unchanged
- Sitemap.md + Sitemap-Stacks.md regenerated (pages added and removed)
- Verification: no broken wikilinks introduced, no dangling `[^src:]` citations, no source defs pointing at missing stub files, no orphan stubs, no unindexed pages, taxonomy valid (0 missing/bad categories, 0 bad stacks). `detect_changes.py` reports a fully reconciled tree. The only dangling link in the wiki remains the pre-existing `wiki-vs-rag.stub.md → [[wiki-curator]]`.
- Run environment: cloud session — fresh temp workspace, thin blob-filtered clones for date detection, full depth-1 clones for the 3 new repos; archived repos' clones deleted after the purge so they stop registering as new
- Known issues carried: 22 article pages past the 90-day freshness threshold (static content, expected); 13 article stubs without `stacks:` (informational)

## 2026-08-28 — oscal-compliance compound-system prototype

Not a full curator ingest. In-place rewrite of the existing `oscal-compliance` category page as a compound-system argument (one control plane at five layers), not a second repo table.

**Page:** `wiki/oscal-compliance/oscal-compliance.md` — frontmatter `id`/`title`/`tags` kept; `updated:` bumped to 2026-08-28. Key claims folded into the argument with the same `[^src:]` markers. Articles and source definitions preserved. Open questions rewritten as the two still-unwired edges (twin/ZT findings do not auto-feed cac-playgd; agent-guardrails is not yet the shared runtime PEP). Venn skipped — the three OSCAL uses (authoring / policy / evidence) have empty intersections, so the page uses labeled lists instead.

**Diagram assets** (beside the page; GitHub wiki does not render mermaid):
- `oscal-compound-pipeline.mmd` — source of truth, 9 nodes, top-down: authoring fans into request path (WHERE then WHAT) and skills admission in parallel; both land in drift/evidence; genai-regulatory-intel dashed off-spine. First render was a 1904×121 LR pancake; redrawn TB 1053×928.
- `oscal-compound-pipeline.png` — rendered preview, embedded in the page
- `oscal-compound-pipeline.svg` — same render, vector companion

**Index.md / Sitemap:** untouched. Page title unchanged; Index has no description line to bump. Sitemap not regenerated.

**Not done:** no product-repo clones, no other category factory-roll, no push. Throwaway wiki clone; wiki-curator never pushes.

## 2026-08-28 — oscal-compliance editorial diagrams

Replaced mermaid.ink pipeline PNG with a diagram-design editorial redraw (stone+rust, doc-inline). Added a three-set Venn: authoring disjoint on purpose; only Policy ∩ Evidence is real (oscal-skills-guardrails, oscal-presence-gate). Mermaid remains source of truth (.mmd); HTML+SVG live in Documents/diagrams/oscal-compliance. Wiki page embeds PNG via raw.githubusercontent.com/wiki URLs.

## 2026-08-28 — TSLIT collapsed-lineage page

Not a full curator ingest. New compound page `wiki/tslit/tslit.md` for the TSLIT lineage after Nic archived `tslit` and `tslit-dspy-ar` into live `tslit-dspy-dgx`.

**Shape (not an OSCAL Venn):** short argument, editorial collapse diagram, detective≠target diagram, layer table inside the survivor, history table of archives, Wired vs Still a gap. Archives labeled archived, never equal-billing.

**Home.md:** dropped live rows for the two archives; `tslit-dspy-dgx` blurb corrected (Ollama / Muse-light, not vLLM / Nemotron); dual-platform siblings no longer list tslit-dspy (no public mlx TSLIT repo). Link to [[tslit]].

**Stubs:** archive banners on `tslit` and `tslit-dspy-ar`; live stub refreshed from README/PAPER 2026-08-27.

**Not done:** no product-repo clones, no push. Throwaway wiki clone; wiki-curator never pushes.

## 2026-08-28 — Singularity Atlas product page

New wiki page `wiki/singularity-atlas/singularity-atlas.md`. Argument: fourteen tabs → one board. Architecture PNG reused from the repo's diagram-design `docs/architecture.html` (same stone+rust pin). Layer table includes a planned public 24h GitHub Pages snapshot; that exporter is not in the repo yet. Licence fence on `ref/` called out so a daily publish cannot smuggle the Loop corpus.

Sits on top of the TSLIT collapsed-lineage commit in this clone. Wiki-curator never pushes.

## 2026-09-02 — weekday check: ingest nightshift + spark-serve; sync 2 articles

**QUIET?** No — four-bucket gate tripped on new repos and article sync.

**New repos ingested**
- `nightshift` → `agentic-frameworks` / stacks `[agentic, langgraph, cli]` — overnight Ralph loop (Spark DS4 writer + Mac oMLX critic), frozen 3-item brief, morning `night/YYYY-MM-DD` branch; prefers [[loopscope]]
- `spark-serve` → `local-inference-dgx` / stacks `[dgx, cli]` — Mac CLI + SwiftUI to swap catalogued vLLM recipes on a live two-Spark :8000 endpoint (not cluster bring-up)

**Articles synced** (source files new in articles-published)
- `you-dont-ship-the-skill-its-stricter-cousin` (2026-08-11) → agentic-frameworks
- `custom-ai-silicon-splitting-two` (2026-08-28) → local-inference-mlx

**Not done this run**
- No archived-repo purge (none of the 25 archives still had stubs)
- No oscal-compliance / TSLIT topology change — no diagram redraw
- Tip-date bumps alone on youtube-scribe-mlx / tslit-dspy-dgx / singularity-atlas left alone (weekday quiet policy)
- Never pushed; bundle + apply-wiki-update.sh shipped for owner apply

**Counts:** Home now 42 live / 36 articles. Org listing: 44 public non-archived excluding `.github` wait — 43 live non-`.github` from org scrape; Home tracks documented product repos.


## 2026-11-09 — ingest 7 public repos (owner-approved)

Nic approved adding all seven stub-less live public repos detected by the weekday change-detection pass. Fresh wiki clone tip was still `0df5c61` (2026-09-14); prior Oct 13 / Oct 19 ingest bundles were never applied.

**New stubs**
- `basigstoke-view` → `miscellaneous-research` / stacks `[cli]` — one-town local intelligence console (Basingstoke)
- `clef-playground` → `local-inference-mlx` / stacks `[mlx]` — Cloudflare Clef MLX playground + SystemOne API
- `image-atlas` → `agentic-frameworks` / stacks `[langgraph, agentic, dgx]` — LICENSE-only tip; stub from GitHub description (music-atlas twin intent)
- `PorterForcesAI` → `agentic-frameworks` / stacks `[langgraph, agentic]` — Porter Five Forces LangGraph board toolkit (slug `porterforcesai`)
- `QuadRDP` → `developer-tools` / stacks `[cli]` — native macOS FreeRDP 2×2 workspace (slug `quadrdp`)
- `repos-atlas` → `developer-tools` / stacks `[cli]` — dependency-free repo atlas HTML dashboard
- `singularity-atlas-site` → `agentic-frameworks` / stacks `[cli]` — static public 24h board; cross-ref [[singularity-atlas]]

**Page updates**
- Home 46→53 live; category tables + stack counts; Index rows for all seven
- Category claim/summary refreshes: agentic-frameworks, local-inference-mlx, developer-tools, miscellaneous-research
- [[singularity-atlas]] product page: public-24h gap closed via [[singularity-atlas-site]] (HTML-comment metadata preserved; Wired/gap + layer 7 rewritten)

**Notes / honesty**
- `image-atlas` and `singularity-atlas-site` ship without README (description + tree only for the former; dated snapshot tree + static board for the latter)
- `image-atlas` has no source beyond LICENSE — page says so
- `singularity-atlas-site` tip publishes daily through 2026-11-09; no production hostname asserted beyond the repo itself
- Articles not re-synced this run (owner asked for the 7 repos only)
- Never pushed; never touched `sw30labs/.github` landing repo



## 2026-11-20 — weekday check: article sync (1 new article)

**Change detection (`detect_changes.py`):** 79 org repos via API (`.github` excluded; 25 archived, incl. `tslit` and `tslit-dspy-ar`). 0 new repos; 0 archive-purge candidates (no stub points at an archived repo); 24 `updated_repos` flagged (tip-date bumps only, not refreshed); 0 missing; 34 stale pages (>90d threshold); 0 orphan stubs; 0 unindexed pages; 13 stubs missing stacks (article stubs, informational); taxonomy OK. Compound topology unchanged: oscal-compliance live set and TSLIT survivor `tslit-dspy-dgx` with archived `tslit` / `tslit-dspy-ar` as history. No diagrams redrawn.

**Article sync:** 37 source files vs 36 synced. Added [[oauth-presence-artefacts-vol-3]] (From Article to Artefacts Vol 3, published 2026-07-28, repo commit 2026-09-08) → `oscal-compliance`.
- New page `wiki/articles/oauth-presence-artefacts-vol-3.md`; timeline entry (July 2026) and `updated:` bumped
- Articles bullet added to [[oscal-compliance]] (membership and diagrams untouched); Index row added
- `articles-published` stub: `last_commit_date` 2026-09-08, count 37; Home article count 36→37
- Cross-linked to [[oauth-agent-identity-presence-gap]] (shorter companion edition) and [[oscal-presence-gate]]
- Never pushed; never touched `sw30labs/.github`

## 2026-11-23 — weekday ingest: atlas-workbench

**Change detection:** 1 new public non-archived repo with no stub (`atlas-workbench`, last commit 2026-11-21); 0 archive-purge candidates; articles-published unchanged (no edits); compound topology unchanged (oscal-compliance live set; TSLIT survivor `tslit-dspy-dgx`, siblings history only). Prior wiki tip `92e74cc`.

**Ingest:** `atlas-workbench` → `miscellaneous-research` (stacks: langgraph, cli). Category chosen from README (operational-risk research instrument; not security, OSCAL, agents or inference), same precedent as cortex-hit-encode. Home 53→54; LangGraph 26→27; CLI 19→20. Index + both sitemaps regenerated. Applied 2026-11-24 on top of the 2026-11-20 article sync (prior tip was `92e74cc` when this entry was written).

## 2026-11-30 — weekday ingest: roadmap

**Change detection:** 1 new public non-archived repo with no stub (`roadmap`, last commit 2026-11-30); 0 archive-purge candidates; articles-published unchanged (37 source files, all synced); compound topology unchanged (oscal-compliance live set; TSLIT survivor `tslit-dspy-dgx`, siblings history only). 26 `updated_repos` flagged (tip-date bumps only, not refreshed).

**Ingest:** `roadmap` -> `miscellaneous-research` (no stacks). Public idea inbox; no other category fits, same drawer precedent as cortex-hit-encode and atlas-workbench. Home 54->55. Index + both sitemaps regenerated.
