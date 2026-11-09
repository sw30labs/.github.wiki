---
id: quadrdp
name: QuadRDP
repo_path: ~/Documents/sw30labs/repos/QuadRDP
remote_url: https://github.com/sw30labs/QuadRDP.git
primary_language: Objective-C
framework: AppKit + FreeRDP 3
category: developer-tools
stacks: [cli]
ingested: 2026-11-09
last_commit_date: 2026-10-30
---

## Purpose
Native macOS FreeRDP 2×2 workspace for four inference-server desktops in one window. Configure once, Keychain passwords, Connect all, expand/restore without reconnecting. Source builds via Homebrew FreeRDP; ad-hoc signed. Not a portable notarized distribution yet.

## Architecture
- `QDApp.m` — window, tiles, menus, dialogs.
- `QDSession.m` — one FreeRDP instance + worker per connection (frames, certs, remote cursors, input queue off the main thread).
- `QDDesktopView.m` — 30 Hz draw, newest-frame-only.
- `QDProfile.m` — profile JSON at `~/Library/Application Support/QuadRDP/profiles.json` (no passwords) + Keychain service `local.quadrdp.password`.
- Manual connect only — no auto-reconnect, no connect-on-launch.
- In-process FreeRDP peer test harness over socket pairs (TLS/RDP handshakes, pixels, input isolation, cert persistence) needs no Windows credentials.
- Retrospective ADRs 0001–0012 and assumptions register (2026-10-30).

## Dependencies
macOS, Xcode CLT, Homebrew `freerdp` + `pkg-config`. FreeRDP is Apache-2.0.

## CI/CD
Local `scripts/build.sh` / `scripts/test.sh` / `run.command`. No GitHub Actions in tip.

## Entities and topics
- [[developer-tools]]
- [[local-inference-dgx]] — typical targets are inference-server desktops
- Tags: [cli, apple-silicon]
