---
id: cortex-hit-encode
name: cortex-hit-encode
repo_path: ~/Documents/sw30labs/repos/cortex-hit-encode
remote_url: https://github.com/sw30labs/cortex-hit-encode.git
primary_language: Python
framework: TRIBE v2 encode instrument (vendored VideoCortex path) + pytest
category: miscellaneous-research
stacks: [cli, neuroscience]
ingested: 2026-09-14
last_commit_date: 2026-09-14
---

# cortex-hit-encode

## Purpose
Closed (2026-09-14) experiment: encode hit-labeled tracks vs matched non-hits with a VideoCortex / TRIBE v2 average-subject cortical map and test whether “hitness” leaves an acoustic fingerprint in the encoding. **Thesis falsified at the tested operationalization** — H1 (encode separation) not supported; H0 stands across two pre-registered rounds (30 s previews and full-track WAVs). Not a hit predictor, not a decoder, not wired into artist-twin.

## Architecture
- Vendors the VideoCortex encode / render / doctor / fetch path as package `cortex_hit_encode`; CLI `che` (also `cortex-hit-encode`). Does **not** vendor TRIBE weights or media.
- Primary endpoint frozen: `mean_auditory_roi_energy` with within-pair permutation test.
- Round v0 (`30e6d8b`): 14 pairs, dz −0.21, perm p 0.448. Round v2 (`c396d13`): 11 pairs, dz −0.055, perm p 0.841. Hits marginally *lower* both times; loudness/duration covariates changed nothing.
- `docs/conclusion.md` is the final call; `analysis/report-v{0,2}.md` hold numbers. No round 3 at this endpoint; the `che` instrument survives as a reusable artifact.

## Dependencies
Python ≥3.11. Renderer: numpy, nilearn, nibabel, matplotlib, scipy, pillow, huggingface_hub. Predict extra: tribev2 + torch ≥2.5.1,<2.7. Dev: pytest. MIT wrapper; TRIBE weights stay CC-BY-NC-4.0 / gated as upstream.

## CI/CD
Local pytest; no GitHub Actions observed.

## Entities and topics
- [[videocortex]] / [[videocortex-spark]] — upstream encode instrument (Mac / Spark); this repo vendors the path, does not depend on a sibling checkout at runtime
- Tags: [neuroscience, fmri, tribe, encoding, falsification, cli]
