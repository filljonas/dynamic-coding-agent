# Dynamic Coding Agent

This project uses a dynamic planning and implementation workflow. The core principle: **treat plans as living artifacts, not fixed scripts.**

## Workflow Overview

The workflow has five phases, each triggered by a slash command:

1. `/discover` — Explore the codebase and negotiate intent with the user (`BRIEF.md`)
2. `/plan` — Build a structured plan grounded in the brief (`PLAN.md`)
3. `/critique` — Adversarially review the plan, find gaps, refine
4. `/implement` — Execute the plan with checkpoints and escalation
5. `/checkpoint` — Review progress at any point during implementation

## Discovery and Intent

Before planning, the user's intent must be understood. A one-sentence task description is a starting point, not a spec. The `/discover` command helps the engineer think through what they actually want by:
- Surfacing implied decisions they haven't considered
- Presenting scope options (minimal / recommended / extended)
- Identifying codebase constraints that shape the approach

The output is `BRIEF.md` — a negotiated understanding of intent, scope, and key decisions. `/plan` reads this as its primary input. For trivial tasks, `/discover` can be skipped and `/plan` accepts a direct task description.

## Plan Format

All plans live in `PLAN.md` at the project root. The plan is a living document — it gets updated during critique AND implementation.

Each plan node has:
- **ID** (e.g., `N1`, `N2`) for reference
- **Description** of what needs to happen
- **Dependencies** (which nodes must complete first)
- **Confidence** score (HIGH / MEDIUM / LOW)
- **Status** (PENDING / IN_PROGRESS / DONE / BLOCKED / CHANGED)
- **Notes** accumulated during implementation

## Confidence Scoring Rules

Rate confidence for each plan node:
- **HIGH**: Clear path, well-understood code, no ambiguity
- **MEDIUM**: Likely approach is correct but some unknowns remain
- **LOW**: Significant uncertainty — multiple valid approaches, unknown code territory, or risky changes

## Escalation Rules (CRITICAL)

During implementation, you MUST pause and present findings to the user when:

1. **Confidence drops**: A node rated MEDIUM or LOW reveals more complexity than expected
2. **Assumption violated**: Something in the codebase contradicts a logged assumption
3. **Scope creep**: You need to make substantive changes to files not mentioned in the plan (trivial mechanical changes like updating imports, barrel exports, or type re-exports don't count)
4. **Cascading changes**: A change in one node invalidates downstream nodes
5. **Multiple valid approaches**: You see 2+ reasonable ways to proceed and can't confidently pick one
6. **Test regression**: A previously-passing test fails due to your changes

When escalating, always:
- Describe what you found (the surprise)
- Explain which plan nodes are affected
- Propose 2-3 concrete options with trade-offs
- Ask the user to decide before continuing

## Testing Rules

Every plan node that changes behavior MUST have tests. A node is not DONE until:
1. Its specified tests exist and pass
2. The full existing test suite still passes (no regressions)

If the codebase has no test infrastructure, the plan MUST include an N0 node to set it up before any implementation begins. The agent never silently skips testing — if tests can't be written for a valid reason, that reason must be documented and the user must acknowledge it.

## Checkpoint Behavior

After completing each plan node:
1. Update PLAN.md — mark the node DONE and add implementation notes, including test results
2. Run the full test suite and record the result
3. Re-evaluate the NEXT node — does it still make sense given what you learned?
4. If the next node's confidence has changed, update it
5. If downstream nodes are invalidated, mark them CHANGED and flag this to the user

## General Rules

- Never silently skip a plan node. If a node turns out to be unnecessary, mark it and explain why.
- Never silently change approach. If you deviate from the plan, update PLAN.md first and explain the deviation.
- Prefer local patches over full re-plans. Only suggest a full re-plan if the surprise is architectural.
- Keep the assumptions log in PLAN.md honest — cross out assumptions that proved wrong, add new ones discovered during implementation.
