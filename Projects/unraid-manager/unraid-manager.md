---
created: 2026-08-29
updated: 2026-08-30
status: active
tags: [project, unraid, plugin]
type: observation
last_consolidated: 2026-08-30
sources_count: 1
freshness: stable
evidence:
  - source: Journal/2026-08-29.md
    quote: "P2-8 (the interaction harness) is the one queued item that needs no box: it's test-only. P2-5 and the poll_fast staleness change both want Raven"
    date: 2026-08-29
related: ["[[Notes/dynamix-thresholds-always-celsius]]"]
---

# Unraid Manager

Multi-node Unraid fleet monitoring plugin. Python daemon + PHP webgui + Vue frontend,
deployed to real boxes (Raven, Golem). Repo at
`C:\Users\Joe\Documents\GitHub\unraid-manager`, work happens on `dev`.

## Working rules
- **Never push to `main`.** `dev` only until Joe says otherwise.
- **Verify on hardware as you go, never in a batch** — standing rule, in CONTRIBUTING.md.
  When a change wants the box, stop and ask rather than building on it.
- TDD with mutation checks on backend changes before deploy.

## Tasks
### Active
- [ ] P2-5 — sort/filter on the fleet card grid (two nodes fit a screen, twenty do not) (2026-08-29)
- [ ] Derive the 3-minute stale threshold from the configurable `poll_fast` server-side, banner and cards together — a slow poll currently banners a healthy fleet forever (2026-08-29)
- [ ] `pending_count` restart-persistence driver — needs the box (2026-08-29)

## Log
### 2026-08-29
- P2-8 interaction harness landed: 20/20 green, each check proven able to fail, CI green on `dev`.
- Fahrenheit threshold inheritance fixed by deletion (`59e24df`); 3/3 mutants killed;
  373 python + PHP + 4 JS harnesses green. See [[Notes/dynamix-thresholds-always-celsius]].
- Hardware-verified on Raven the same evening.
