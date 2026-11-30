---
id: roadmap
name: Roadmap (idea inbox)
repo_path: ~/Documents/sw30labs/repos/roadmap
remote_url: https://github.com/sw30labs/roadmap.git
primary_language: Markdown
framework: n/a
category: miscellaneous-research
stacks: []
ingested: 2026-11-30
last_commit_date: 2026-11-30
---

# Roadmap

## Purpose
Public idea inbox: hypotheses captured from commutes and conversations, so they do not evaporate. The mode is in ideas: the insight is the artifact and code only carries it (the same philosophy as TSLIT). Each idea gets a dated entry with context, a status (inbox, exploring, active, parked, done) and links.

## Architecture
- README with a table of current ideas; one dated file per idea under docs/ideas/; docs/idea-template.md as the starting point.
- docs/idea-loop.svg and an animated GIF (scripts/make_loop_gif.py) illustrate the capture loop.
- Anyone can contribute through issues, forks or pull requests.

## Dependencies
None at runtime; the GIF script is the only code.

## CI/CD
None.

## Entities and topics
- [[miscellaneous-research]]
- [[tslit-dspy-dgx]] (shares the ideas-over-code philosophy)
- Tags: [cli]
