<!--
id: loopscope
title: LoopScope
compound: product
repo: loopscope
updated: 2026-09-02
diagram_pin: cathrynlavery/diagram-design@4da4dfb
-->

# LoopScope

LoopScope is the live local board for one agent run — graphs and Ralph — the way Atlas is the live local board for the AI build-out. The owner watches graphs live from the same process as the agent.

[loopscope](https://github.com/sw30labs/loopscope) attaches inside that process, serves `http://127.0.0.1:7788`, and shows the run as it happens: which node is hot, how the graph is wired, whether this pass improved on the last. One hook. No collector, no database, no accounts. Apache-2.0. v0.1.0b1. [^src:loopscope]

Observability must not break the observed run. `attach()` is additive; forget the hook and the agent still runs. `raise_error=False` on the handler. `publish()` swallows its own exceptions. Loopback only, no auth — a 0.1 beta limit. Measurement is for watching, not for auditing.

## How it compounds

![Agent run through attach() into an EventBus ring, a websocket, and dashboard :7788](https://raw.githubusercontent.com/wiki/sw30labs/.github/wiki/loopscope/architecture.png)

*Agent → attach() → EventBus ring → websocket → dashboard `:7788`. JSONL is a side path. Forget the hook and the agent still runs.*

## Layer by layer

| | Layer | Where | Job | Non-negotiable |
| ---: | --- | --- | --- | --- |
| 1 | **Hook** | `attach()` | Publish topology; append a callback handler to an existing LangChain config. | Additive. Does not rewrite the graph or wrap nodes. Forget it and the agent still runs. |
| 2 | **EventBus** | `bus.py` | Thread-safe ring, 4000 events. Topology pinned, never evicted. Optional JSONL. | `publish()` swallows its own exceptions. A broken dashboard cannot take down the run. |
| 3 | **Server** | `server.py`, uvicorn thread | Own thread, own event loop. `start()` returns immediately. Default `127.0.0.1:7788`. | Publishing is safe from any thread. Bind `0.0.0.0` prints a warning. |
| 4 | **LangGraph** | `langgraph.py` + `topology.py` | Callback handler; topology extraction; one draw-shaped payload. | `raise_error=False`. Node identity from `metadata["langgraph_node"]` filtered to `graph:step:N`. |
| 5 | **RalphLoop** | `ralph.py` | Retry-until-done. Terminates on `done()`, `max_iters`, `max_seconds`, or **stall**. | `it.done()` sets a flag; it does not raise. Outer loop and inner graph share one timeline via `attach_graph()`. |
| 6 | **Layout** | `layout.py` | Layering, cycle-breaking, hub detection, orbit placement, colour — computed in Python. | The browser only draws coordinates. |
| 7 | **Dashboard** | `static/dashboard.html` | Single-file frontend. Mesh, stage stepper, passes tape, live feed. | No build step. Loopback websocket; same-origin browsers and loopback clients only. |
| 8 | **Replay** | `replay.py`, JSONL | `python -m loopscope.replay runs/tonight.jsonl --speed 8`. | Overnight loops that wrap the ring lose early lines unless `jsonl=` was set. |

### Edges

| Wired | Still a gap |
| --- | --- |
| Additive `attach()`; forget-hook agent still runs | No auth (0.1 beta, loopback only) |
| `raise_error=False`; `publish()` swallows exceptions | Parallel fan-out: edge traversal is approximate |
| In-process uvicorn thread + 4000-event ring | Ring wrap on overnight runs unless `jsonl=` |
| LangGraph + RalphLoop on one timeline | [[ralph-dgx]] still drives from logs and exit codes — not hooked |
| Python layout; browser draws coords | Watching, not auditing (truncation, redaction) |
| JSONL record/replay | |
| Nightshift hooks `:7788` as a live Ralph consumer | |

## Run it

```bash
./setup_and_run.sh                 # venv + tests + Ralph demo → http://127.0.0.1:7788
./setup_and_run.sh --langgraph
./setup_and_run.sh --combo
python -m loopscope.replay runs/tonight.jsonl --speed 8
```

Local only. There is no GitHub Pages snapshot.

## Related

- [[agentic-frameworks]]
- [[singularity-atlas]] — the other local board, for the AI build-out rather than one agent
- [[ralph-dgx]]
- [[langgraph-checkpoints-vs-stores]]
- Nightshift — live Ralph consumer on `:7788` (public README). Not ingested.

## Sources

[^src:loopscope]: raw/loopscope.stub.md
