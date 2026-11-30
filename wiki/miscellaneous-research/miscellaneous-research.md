---
id: miscellaneous-research
title: Miscellaneous Research
tags: [python, apple-silicon, cuda, video, cli, neuroscience, fmri]
created: 2026-08-29
updated: 2026-11-30
freshness: fresh
---

# Miscellaneous Research

## Summary
The drawer for live research instruments that do not belong in security, OSCAL, agents, or local inference. Six repositories: [[videocortex]] (Apple Silicon) and [[videocortex-spark]] (NVIDIA DGX Spark / GB10) — the same TRIBE v2 encoding instrument on two machines — plus [[cortex-hit-encode]], a closed experiment that vendored the encode path to test hit vs matched non-hit separation and falsified the thesis, and [[basigstoke-view]], a one-town spatial intelligence console, and [[atlas-workbench]], an evidence-grounded operational-risk scenario workbench, and [[roadmap]], a public idea inbox. Drop a clip, see which cortical regions the model's average subject would fire — or open a custom canvas locked on Basingstoke. This is not a holding pen for unfinished tools; it is the place for work that is real and public and just not in the rest of the taxonomy.

## Key claims
- videocortex is the encoding direction: stimulus in, predicted fMRI out, for TRIBE v2's **average subject**. It is not a decoder and it is not a mind-reader. [^src:videocortex]
- The Mac repo is the local instrument around an upstream model: Metal instead of a silent CPU fallback, a `doctor` preflight that fails in five seconds instead of twenty gigabytes in, and plates / PIP overlays you can put in a slide. [^src:videocortex]
- Upstream `device="auto"` never picks Metal. videocortex resolves CUDA → MPS → CPU, rewrites all four hard-coded `device: cuda` fields in the published checkpoint, and patches WhisperX float16-on-CPU plus Llama 3.2 GQA so Metal does not LLVM-abort. [^src:videocortex]
- The renderer is a separate install from the model. `pip install -e .` gives working `draw` / synthetic samples with nilearn only; `.[predict]` is the torch + tribev2 half. [^src:videocortex]
- Colour limits are computed once over the whole run. Per-frame restretch is treated as a lie — a quiet TR would render as vividly as a startling one — and a test fails if it creeps back in. [^src:videocortex]
- The wrapper is MIT. TRIBE v2 weights are CC-BY-NC-4.0; `meta-llama/Llama-3.2-3B` is gated. [^src:videocortex]
- The command deck is stdlib HTTP on loopback `:8730` — Host pin, non-loopback refuse — matching Cleanroom / Skillspector / STRIDE-Lite. Overlay from the deck does not touch the model. [^src:videocortex]
- videocortex-spark is the GB10 sibling, not a silent CPU fallback and not a Metal tree with the serial numbers filed off. CUDA 13 / aarch64; `doctor` refuses a CUDA-12 wheel that looks empty; UMA headroom comes from `/proc/meminfo`, never `nvidia-smi`. [^src:videocortex-spark]
- The Spark deck had a circular `loadRun` → `show("runs")` → `loadRun` re-entry: visiting the runs view stacked nested invocations, rebuilt the detail pane, and left the player flickering at 0:00. `show()` is now the only caller. [^src:videocortex-spark]
- Spark adds two verbs the Mac stub does not yet document: `export` (one-file WebGL `brain.html`, run-wide scale) and `sonify` (`|predicted BOLD|` as loudness, shared scale, Destrieux stand-in voices). Same honesty contract. [^src:videocortex-spark]
- Encoding is not attention: visual cortex still fires for an unexpected walker in a counting-task clip. The Spark tree ships the recipe (`examples/encode-is-not-attention/`); do not vendor someone else's gorilla footage. [^src:videocortex-spark]

- cortex-hit-encode is **CLOSED (2026-09-14)**: H1 (encode separation between hit-labeled tracks and matched non-hits) is not supported at the frozen `mean_auditory_roi_energy` endpoint across two pre-registered rounds; H0 stands. Point estimates sat on the wrong side of zero both times. [^src:cortex-hit-encode]
- The experiment vendors VideoCortex's encode/render/doctor/fetch path as `che` / `cortex-hit-encode` and does not depend on a sibling checkout at runtime. TRIBE weights and media stay out of git. The instrument survives; there is no round 3 at this endpoint. [^src:cortex-hit-encode]
- Binding non-goals: not a hit predictor, not a decoder, not mind-reading, not wired into artist-twin Compose. [^src:cortex-hit-encode]

- BASINGSTOKE·VIEW is a local intelligence console permanently pointed at one town (Basingstoke, Hampshire): custom canvas (no Cesium/Leaflet), real SRTM hillshade and marching-squares contours, OSGB36 grid refs, and keyless live feeds (OpenSky, USGS, Open-Meteo, CelesTrak/ISS). [^src:basigstoke-view]
- The static server binds 127.0.0.1 and proxies only an allowlisted set of open-data hosts; zero npm runtime deps, zero API keys, zero tracking. [^src:basigstoke-view]

- Atlas Workbench turns public research into reviewable operational-risk scenarios; a scenario is a hypothesis, not a prediction. One command (`atlas up`) loads a fictional demo corpus into a local dashboard. [^src:atlas-workbench]
- Human review is the explicit boundary: every pending record shows why it can or cannot be approved. The deterministic path needs no model; model generation (oMLX or DGX vLLM) is a bounded judge-and-revise loop and optional. [^src:atlas-workbench]
- Independent personal project: no employer or proprietary data, hypothetical outputs only; all state lives in one directory (`~/.atlas`). [^src:atlas-workbench]
- Roadmap is a public idea inbox: each idea is a dated entry with context and a status (inbox, exploring, active, parked, done). The insight is the artifact; code only carries it. [^src:roadmap]
- The first entry (2026-11-30) is git for agents: auto-research agents that commit every few minutes outgrow linear Git history, so the hypothesis is a time-series-style experiment log with diff, metric and hypothesis per run. [^src:roadmap]

## Open questions
- Do `export` and `sonify` land back on the Mac tree, or do they stay Spark-only?
- ScreenLens is video-in / captions-out. Is there a useful shared "video as stimulus" seam, or are they just both videos?
- cortex-hit-encode closed at one auditory-ROI endpoint. Does a different TRIBE readout reopen a *different* experiment, or is hit-label acoustic signature simply absent?
- The loopback command-deck pattern now appears in five public repos. Does it become a shared primitive, or stay copy-pasted?

## Related
- [[singularity-atlas]] (the other Atlas-named dashboard; AI build-out feeds rather than risk scenarios)
- [[local-inference-mlx]] (ScreenLens is the org's other video-in tool; videocortex is not MLX)
- [[local-inference-dgx]] (screen-lens-dgx is the Spark video-in counterpart; videocortex-spark is cortex, not captions)
- [[developer-tools]] (Cleanroom's loopback deck is the same local-only posture)
- [[ai-security-pentesting]] (STRIDE-Lite / Skillspector share the loopback GUI habit, not the science)

## Articles
None yet that are about this work.

## Sources
[^src:videocortex]: raw/videocortex.stub.md
[^src:videocortex-spark]: raw/videocortex-spark.stub.md
[^src:cortex-hit-encode]: raw/cortex-hit-encode.stub.md
[^src:basigstoke-view]: raw/basigstoke-view.stub.md
[^src:atlas-workbench]: raw/atlas-workbench.stub.md
[^src:roadmap]: raw/roadmap.stub.md
