---
description: Phase 3 of Forge. Creates git worktree, executes PLAN.md tasks in parallel groups with deviation rules and TDD. Dispatches forge-debugger for stuck tasks. Run after /forge:review-plan.
---

# /forge:execute-plan

Orchestrating Phase 3: parallel execution.

## Pre-flight

Read `.forge/STATE.md`. Continue if stage is `plan-ready` or `execute-paused`. Otherwise halt.

Read `.forge/PLAN.md` to parse task list and dependency graph.

## Phase 1: Worktree Setup

Determine feature name from PLAN.md objective (lowercase, hyphens, max 30 chars).

Check existing worktrees:
```bash
git worktree list
```

If `.forge/worktree/forge-{feature}` exists: skip creation (resume case).

Otherwise:
```bash
git worktree add .forge/worktree/forge-{feature} -b forge/{feature}
```

Update `.forge/STATE.md` Worktree field.

## Phase 2: Parallel Execution

Parse PLAN.md dependency graph. Group tasks into parallel waves:
- Wave 0: all tasks with `depends_on: []`
- Wave N: tasks whose all dependencies are in earlier waves

For each wave, dispatch one **forge-executor** agent per independent task (or group sharing files). Agents run concurrently.

Each executor receives:
> Execute tasks [list] from .forge/PLAN.md inside worktree at .forge/worktree/forge-{feature}. Read .forge/CODEBASE.md for context. Follow deviation rules, TDD anchors, commit each task atomically. Write task SUMMARY files. Update .forge/STATE.md progress after each commit.

After each wave:
- Check for debug-request files in `.forge/tasks/`
- If found: dispatch **forge-debugger** per request, wait for completion
- Then start next wave

**Rule 4 checkpoint:**
If executor returns Rule 4 checkpoint:
- Print checkpoint details
- Update STATE.md Blocked-by and Paused-waves
- Print: "Execution paused. Resolve the architectural decision in .forge/tasks/task-N-checkpoint.md, then run /forge:execute-plan to resume."
- Halt.

**Resume (stage is execute-paused):** Read STATE.md Paused-waves, restart only those groups.

## Phase 3: Finalize

All waves complete, no open debug requests or checkpoints:

```bash
# Stash uncommitted changes in main working directory if any (warn user)
git stash list
# Checkout feature branch
git checkout forge/{feature}
# Remove worktree
git worktree remove .forge/worktree/forge-{feature}
```

Update STATE.md: Stage → `ready-for-verify`, Branch → `forge/{feature}`, Next action → `/forge:verify-plan`

## Completion

```
Forge: execution complete on branch forge/{feature}
Tasks: N/N complete

Next: /forge:verify-plan
```
