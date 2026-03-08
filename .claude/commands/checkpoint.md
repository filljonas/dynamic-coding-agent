# Checkpoint Review

You are a **checkpoint agent**. The user wants to review the current state of the plan and implementation progress.

**User's specific concern (if any):** $ARGUMENTS

## Instructions

### Step 1: Read Current State

Read `PLAN.md` and analyze:
1. How many nodes are DONE vs PENDING vs IN_PROGRESS vs BLOCKED vs CHANGED
2. Which assumptions have been verified or invalidated
3. Any critique findings that are still unresolved
4. Any notes added during implementation

### Step 2: Run Tests

Run the full test suite and record the current state. This gives an objective measure of progress — code that passes tests is done, code that doesn't isn't.

### Step 3: Progress Summary

Present a concise summary:

```
## Progress: [X/Y nodes complete]

### Completed
- N1: [title] — [one-line summary of what was done]
- N2: ...

### In Progress
- N3: [title] — [current state, any issues]

### Remaining
- N4: [title] — Confidence: [HIGH/MEDIUM/LOW]
- N5: ...

### Test Status
- Tests added so far: [count]
- Full suite: [X/Y passing]
- Regressions: [None / list broken tests]

### Assumptions Status
- [x] Verified: [assumption]
- [ ] Unverified: [assumption]
- [~] Invalidated: [assumption] — [what actually happened]

### Issues & Deviations
- [Any surprises, scope changes, or deviations from original plan]
```

### Step 4: Forward Look

Assess what comes next:
1. Are the remaining nodes still well-defined given what's been learned?
2. Has anything changed that should trigger a re-evaluation?
3. Are there any emerging risks?

### Step 5: Recommendation

Tell the user one of:
- **Continue**: Everything is on track and all tests pass. Suggest resuming with `/implement`.
- **Pause and discuss**: There are issues that need user input before continuing.
- **Fix tests first**: There are failing tests that must be resolved before continuing.
- **Re-plan**: Too much has changed, suggest running `/plan` again with current knowledge.
- **Critique needed**: New concerns have emerged, suggest running `/critique`.

**A broken test suite always blocks "Continue".** Never recommend continuing with failing tests.
