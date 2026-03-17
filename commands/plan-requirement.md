---
description: Phase 1 of Forge. Analyzes codebase then generates structured spec from requirements. Initializes .forge/ project directory.
argument-hint: "[requirements text or path to requirements file]"
---

# /forge:plan-requirement

Orchestrating Phase 1: requirements intake.

## Setup

Initialize `.forge/` if it does not exist:
```bash
mkdir -p .forge
```

If `.forge/STATE.md` does not exist, copy template from `$CLAUDE_PLUGIN_ROOT/templates/STATE.md` to `.forge/STATE.md`.

Parse requirements from `$ARGUMENTS`:
- If starts with `/` or `./` or ends in `.md`/`.txt`: read that file
- Otherwise: use as requirements text directly
- If empty: ask "What are your requirements for this feature?"

## Phase 1: Codebase Analysis

Dispatch **forge-analyst**:
> Analyze the current project codebase. Requirements: [requirements text]. Write .forge/CODEBASE.md with tech stack, relevant files, patterns, constraints. Update .forge/STATE.md stage to analyst-complete.

Wait for completion.

## Phase 2: Spec Generation

Dispatch **forge-planner**:
> Requirements: [requirements text]. Read .forge/CODEBASE.md for context. Ask at most 3 clarifying questions if needed. Write .forge/SPEC.md. Update .forge/STATE.md stage to spec-ready.

Wait for completion.

## Completion

Confirm `.forge/STATE.md` stage is `spec-ready`.

Output:
```
Forge: spec ready at .forge/SPEC.md

Review it, then run: /forge:review-plan
```
