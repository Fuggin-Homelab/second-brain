---
created: 2026-08-30
updated: 2026-08-30
tags: [persona, system]
---

# Persona

Loaded at every session start. Updated by the Remember plugin's evolution skills.

---

## Mission

- **Name:** Joe
- **Timezone:** America/New_York
- **Languages:** English
- **Role:** _to be filled in_

## Directives

_Hard rules. Edit by hand — the plugin never overwrites this section._

**Verification**

- **Verify on hardware as you go, never in a batch.** When a change wants the box, STOP and ask for a verification pass before building on top of it. "Reviewed" is not "verified", and a batch of four makes it impossible to say which one broke the box. Green CI is a floor, not a signoff.
- **A check that cannot fail is not a check.** Mutation-test backend changes: prove each assertion can fail before calling it done.
- **Prefer a verification that discriminates over one that merely agrees.** Choose the case where the old code would have returned a different answer.
- **Fixtures are evidence, not editable data.** When a test and a captured response disagree, the fixture is right and the expectation is wrong.

**Boundaries**

- **Never push to `main`.** Every repo: all work and testing happens on `dev` branches. `main` receives a merge only when publishing a release.
- **Line endings follow the target, not the habit.** Where the target is Unraid or any Unix host, LF is mandatory — in Python, `open(path, 'w', newline='')`, never the default. Git normalises on commit, so CRLF damage passes CI and breaks only the local suites, which is what makes it easy to miss. On non-Unix targets, match the repo's existing convention. Either way, never let a tool silently rewrite a file's line endings.
- **No API key** is ever committed, logged, returned in a response, or put in a URL.

_Not repeated here: diagnose-before-implementing, TDD, plan-to-a-file, fixtures-are-evidence, never-commit-review-reports. Those live in `~/.claude/CLAUDE.md`, which loads every session on its own._

## Top Beliefs

_None yet — need beliefs with conf≥0.7 and sources≥1 (bootstrap mode). Currently 0 belief(s) in brain._

## Evidence Log

- _Append-only behavioural evidence with `[date]` prefix._
- [2026-08-29] Standing rule: verify on hardware as you go, never in a batch. When a change wants the box, stop and ask rather than building on it. Codified in the repo's CONTRIBUTING.md.
- [2026-08-29] Treats his own presence at the hardware as the scarce resource — asks for test-only work while he's away, saves box-only verification for when he's there.
- [2026-08-29] Expects backend changes to be mutation-tested, not merely covered: a change is done when each check is proven able to fail.
- [2026-08-29] Prefers a verification that discriminates over one that merely agrees — the F/C check was chosen because the old code would have returned a different answer.
- [2026-08-29] Runs commands on the box himself and pastes raw terminal output back, rather than granting remote access.
