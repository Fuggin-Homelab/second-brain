---
created: 2026-08-29
updated: 2026-08-29
tags: [unraid, thermal, config, platform-fact]
type: world-fact
freshness: stable
sources_count: 1
evidence:
  - source: Journal/2026-08-29.md
    quote: "unit=\"F\" hot=\"45\" max=\"55\" → temp_warn=45 temp_crit=55"
    date: 2026-08-29
counter_evidence: []
related: ["[[Projects/unraid-manager/unraid-manager]]"]
---

# dynamix.cfg stores hot/max in Celsius, always

Unraid's `dynamix.cfg` stores its `hot` and `max` disk temperature thresholds in
**Celsius regardless of the configured display unit**. `unit="F"` changes only how the
numbers are rendered in the webgui — the stored values never convert.

This had been open for weeks, blocked on needing a Fahrenheit-configured box. Verified
live on Raven: with `unit="F"` and `hot="45"` / `max="55"`, the reader returned
`temp_warn=45 temp_crit=55` in one shot. The old code, which converted on the
assumption that an F box stored F, would have returned 50/60 there — so the result
discriminates rather than merely agrees.

**Consequence:** any Fahrenheit conversion applied when reading these keys is a defect.
The fix was a deletion in both readers (`daemon/config.py` and `include/common.php`),
3/3 mutants killed, shipped in `59e24df`.

Joe's own box confirmed the setup was real, not contrived — he noted his 2b drives
*"were already set to 113/131"* in the F view, i.e. 45/55 C.

## Related
- [[Projects/unraid-manager/unraid-manager]] — where the readers live
- [[Journal/2026-08-29]] — the verification session
