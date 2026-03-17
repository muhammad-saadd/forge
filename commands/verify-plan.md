---
description: Phase 4 of Forge. Runs test suite and checks results against SPEC.md success criteria. Run after /forge:execute-plan completes.
---

# /forge:verify-plan

Orchestrating Phase 4: verification.

## Pre-flight

Read `.forge/STATE.md`. Continue if stage is `ready-for-verify` or `verify-failed`. Otherwise halt.

Confirm on feature branch:
```bash
git branch --show-current
```
If not on `forge/{feature}`: `git checkout forge/{feature}`

## Dispatch forge-verifier

Dispatch **forge-verifier**:
> Read .forge/SPEC.md for success criteria and .forge/CODEBASE.md for test runner command. Run full test suite. Check each success criterion. Write .forge/VERIFICATION.md with PASSED or FAILED status and evidence. Update .forge/STATE.md.

Wait for completion.

## Completion

Read `.forge/VERIFICATION.md` status.

PASSED:
```
Forge: verification PASSED
All success criteria met.

Next: /forge:ship-plan
```

FAILED:
```
Forge: verification FAILED
See .forge/VERIFICATION.md for details.

Fix failures then re-run: /forge:verify-plan
```
