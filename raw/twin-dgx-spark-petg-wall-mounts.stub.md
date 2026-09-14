---
id: twin-dgx-spark-petg-wall-mounts
name: twin-dgx-spark-petg-wall-mounts
repo_path: ~/Documents/sw30labs/repos/twin-dgx-spark-petg-wall-mounts
remote_url: https://github.com/sw30labs/twin-dgx-spark-petg-wall-mounts.git
primary_language: Python
framework: Python CAD → STL / 3MF (Bambu H2S)
category: developer-tools
stacks: [dgx]
ingested: 2026-09-14
last_commit_date: 2026-09-11
---

# twin-dgx-spark-petg-wall-mounts

## Purpose
Revision 1 (2026-09-08) digital prototype: PETG wall shelves for **two** NVIDIA DGX Sparks plus two Noctua NF-A12x15 PWM fans, generated for a Bambu Lab H2S. All structural parts are PETG; ordinary screws/nuts/washers and suitable wall fixings. Meshes passed closed-solid, assembly, hardware-clearance and H2S slicing checks — **not** printed, fitted, proof-loaded, creep-tested, or thermally measured. No certified load or cooling rating.

## Architecture
- `source/` — Python CAD generator
- `print/` — canonical STLs + optional Bambu 3MF orientation files (do not print 3MF as-is; stock Bambu walls/infill)
- `docs/` — previews, hole template, interactive HTML viewer, GLB, independent geometry audit
- Pair sized for an 18 in / 457.2 mm wall bay (440 mm wide). Exhaust faces the room so NVIDIA's 400 mm rear clearance uses room depth instead of bay depth.
- ~2.58 kg PETG / ~82 h for the pair at the stated H2S starting profile (six walls, 40% gyroid).

## Dependencies
Python CAD toolchain for regeneration; slicer for print. Apache-2.0. Not affiliated with NVIDIA, Noctua, or Bambu Lab.

## CI/CD
None observed. Geometry audit checked in under `docs/`.

## Entities and topics
- [[dgx-spark-roce-lab]] — fabric/lab notes for the same dual-Spark desk
- [[spark-serve]] — software side of the two-node cluster
- Tags: [dgx, petg, cad, wall-mount, hardware]
