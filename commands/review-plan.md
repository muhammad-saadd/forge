---
description: Phase 2 of Forge. Reviews spec quality and generates PLAN.md with task dependency graph. Run after /forge:plan-requirement.
---

# /forge:review-plan

Orchestrating Phase 2: plan generation.

## Pre-flight

Read `.forge/STATE.md`. If stage is not `spec-ready` or later:
Print "No spec found. Run /forge:plan-requirement first." and halt.

## Dispatch forge-reviewer

Dispatch **forge-reviewer**:
> Read .forge/SPEC.md and .forge/CODEBASE.md. Run two-pass review: Pass 1 verifies spec quality (max 2 attempts). Pass 2 generates PLAN.md with task dependency graph, tdd flags, and file paths. Update .forge/STATE.md stage to plan-ready.

Wait for completion.

## Completion

Read `.forge/PLAN.md`, count tasks.

Output:
```
Forge: plan ready at .forge/PLAN.md
Tasks: N total

Next: /forge:execute-plan
```
