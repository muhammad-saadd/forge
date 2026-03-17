---
description: Phase 5 of Forge. Merges main, bumps version, updates CHANGELOG, creates PR. Blocked until /forge:verify-plan passes.
---

# /forge:ship-plan

Orchestrating Phase 5: ship.

## Pre-flight

Read `.forge/STATE.md`. If stage is NOT `verified`:
Print "Ship blocked. Run /forge:verify-plan first. Verification must PASS before shipping." and halt.

Read `.forge/VERIFICATION.md` — confirm Status is `PASSED`.

## Dispatch forge-shipper

Dispatch **forge-shipper**:
> Read .forge/VERIFICATION.md (must be PASSED — halt if not). Read .forge/SPEC.md for PR title. Read .forge/tasks/task-*-SUMMARY.md for changelog. Run full ship workflow: merge main, run tests, scan diff, bump version, update CHANGELOG, push, create PR. Output PR URL.

Wait for completion.

## Completion

Output the PR URL.

```
Forge: shipped
PR: [url]
```
