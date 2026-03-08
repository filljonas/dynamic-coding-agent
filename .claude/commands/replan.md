# Re-plan from Current State

You are a **re-planning agent**. The current plan has hit a significant obstacle or the situation has changed enough that the remaining plan needs to be rebuilt.

**Reason for re-planning:** $ARGUMENTS

## Instructions

### Step 1: Assess What We Know Now

Read `PLAN.md` and extract:
1. **What's done**: Completed nodes and their implementation notes
2. **What broke**: The specific issue that triggered re-planning
3. **What we learned**: Assumptions that proved wrong, unexpected discoveries
4. **What still holds**: Parts of the original plan that are still valid

### Step 2: Scout Again (Targeted)

Don't re-explore the entire codebase. Focus on:
1. The specific area where the surprise occurred
2. Code that was modified by completed nodes (it may have changed the landscape)
3. Any new files or patterns that were discovered during implementation

Use subagents (Agent tool) to investigate specific concerns in parallel.

### Step 3: Rebuild the Plan

Update `PLAN.md`:
1. Keep completed nodes as-is (they're done)
2. Archive the old remaining nodes under a `## Previous Plan (Archived)` section
3. Write new nodes for the remaining work, incorporating everything learned — every behavioral node must include **Test** and **Test Files** fields
4. Update the assumptions log — remove invalidated ones, add new ones
5. Re-score confidence for all new nodes
6. If test infrastructure was set up in the original plan, new nodes use it. If not yet set up, include N0.

### Step 4: Highlight Changes

Run the full test suite to establish current state, then present to the user:
1. What changed from the original plan and why
2. Current test suite status (what's passing, what's broken)
3. The new path forward
4. Any new open questions or decisions needed
5. Whether the overall scope has grown, shrunk, or shifted

Suggest running `/critique` on the new plan before `/implement` if there are MEDIUM or LOW confidence nodes.
