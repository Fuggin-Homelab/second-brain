---
created: 2026-07-10
updated: 2026-07-10
status: active
tags: [project, unraid, plugin, hba]
type: observation
last_consolidated: 2026-07-10
sources_count: 1
freshness: stable
evidence:
  - source: Journal/2026-07-10.md
    quote: "No chart library is bundled — the plugin ships only the lsiutil binary (hbaviewer.x86_64) and extracts a txz; no sysstat/iostat/rrdtool, and no time-series storage anywhere."
    date: 2026-07-10
related: []
---

# HBAviewer

Unraid plugin that detects and reports on HBAs. Repo at
`C:\Users\Joe\Documents\GitHub\Unraid-HBAviewer`.

## Overview
Ships the `lsiutil` binary (`hbaviewer.x86_64`) and extracts a txz. Frontend polls an
ajax endpoint. The drive → controller → `/dev` mapping already exists in the plugin.

**No chart library, no time-series storage, no sysstat/iostat/rrdtool** — anything
graph-shaped has to bring its own.

## Tasks
### Active
- [ ] Review the real-time graphing plan HTML doc, then decide whether to build it (2026-07-10)

## Log
### 2026-07-10
- Explored the repo for a real-time HBA graphing plan.
- Design settled: four metric families, live in-browser history, Chart.js bundled.
- Stopped before implementing; plan delivered as a standalone HTML doc for later review.
