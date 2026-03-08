# Dynamic Coding Agent for Claude Code

A set of Claude Code commands that turn the default plan-then-execute workflow into an adaptive, checkpoint-driven process. Plans are living artifacts that get updated as reality unfolds — not fixed scripts the agent blindly follows.

## The Problem

Coding agents typically: create a plan → execute it linearly → done. If something unexpected happens mid-implementation, they power through rather than re-evaluate. This works for simple tasks but fails badly for exploratory coding where the path isn't clear upfront.

## The Solution

Six slash commands that separate discovery, planning, critique, implementation, and recovery into distinct phases with explicit confidence scoring and escalation rules.

## Setup

Copy into any project:

```bash
cp -r .claude/ /path/to/your/project/
cp CLAUDE.md /path/to/your/project/
```

Or symlink if you want a single source of truth:

```bash
ln -s /path/to/dynamic_coding_agent/.claude /path/to/your/project/.claude
ln -s /path/to/dynamic_coding_agent/CLAUDE.md /path/to/your/project/CLAUDE.md
```

## Commands

### `/discover <idea>`

The starting point. Takes a raw, possibly vague idea and turns it into a negotiated understanding. Scouts the codebase, researches the ecosystem, and produces `BRIEF.md` with:
- Agent's rephrasing of your intent (so misunderstandings surface early)
- Codebase context that constrains the approach
- Research findings — best practices, recommended libraries, common pitfalls (via web search)
- Scope options (minimal / recommended / extended)
- Implied decisions you need to make, ranked by impact

```
/discover Add authentication to the API
/discover I want some kind of caching layer, not sure what approach
```

Run it multiple times to refine — answers accumulate in the `## Resolved` section. Once key decisions are made, move to `/plan`.

### `/plan [optional instructions]`

Reads `BRIEF.md` (if it exists) and produces a structured `PLAN.md`. The plan is grounded in the negotiated intent from discovery, not a raw one-liner. Does targeted web research for implementation details (API docs, migration guides, known issues). Contains:
- Reference to the agreed scope from the brief
- Implementation-level assumptions
- Numbered plan nodes with dependencies (sharpened by research — correct API signatures, known edge cases)
- Confidence scores (HIGH / MEDIUM / LOW) per node
- Open questions and risk areas

```
/plan
/plan Focus on the backend first, we'll do frontend later
```

For simple tasks, you can skip `/discover` and pass a task directly: `/plan Add a health check endpoint`.

### `/critique [optional focus]`

Adversarially reviews `PLAN.md`. For each node, checks precision, assumptions, hidden dependencies, scope, and edge cases. Spawns subagents to investigate specific concerns. Categorizes findings as BLOCKER / RISK / SUGGESTION and updates the plan.

```
/critique
/critique Focus on the database migration nodes
```

### `/implement [optional instructions]`

Executes the plan node-by-node with mandatory checkpoints. After each node: updates `PLAN.md`, re-evaluates downstream nodes, and pauses if escalation conditions are triggered.

**Hard stops** (always pauses):
- Blocker discovered
- Assumption proven wrong
- Needs to modify unexpected files
- Approach is fundamentally wrong

**Soft stops** (pauses if confidence isn't HIGH):
- Multiple reasonable approaches
- More changes than expected
- Potential side effects

```
/implement
/implement Skip N1, it's already done manually
```

### `/checkpoint [optional concern]`

Reviews current progress at any point. Shows completed/remaining nodes, assumption status, deviations from the original plan, and recommends next action.

```
/checkpoint
/checkpoint I'm worried about the migration approach
```

### `/replan <reason>`

When implementation hits a fundamental issue, rebuilds the remaining plan while preserving completed work. Archives old nodes, incorporates lessons learned, and re-scouts the affected area.

```
/replan The auth library doesn't support refresh tokens the way we assumed
```

## Typical Workflow

```
/discover <idea>      # Clarify intent, surface decisions
  ↳ iterate until key decisions are resolved
/plan                 # Build structured plan from brief
/critique             # Find gaps before coding
/implement            # Execute with checkpoints
  ↳ /checkpoint       # Check progress anytime
  ↳ /replan <reason>  # Recover from surprises
```

For simple, well-understood tasks you can skip discovery:
```
/plan Add a health check endpoint
/implement
```

The agent may pause during `/implement` to present findings and options. You decide whether to continue, adjust, or re-plan.

## How It Works

Commands use two shared artifacts:
- `BRIEF.md` — the negotiated intent (written by `/discover`, read by `/plan`)
- `PLAN.md` — the living execution plan (written by `/plan`, read/updated by all other commands)

The `CLAUDE.md` file defines behavioral rules (confidence scoring, escalation conditions, checkpoint behavior) that apply globally — even when using Claude Code outside these commands.

### Plan Node Format

```markdown
### N1: Create auth middleware
- **Description**: Add JWT validation middleware to Express app
- **Files**: src/middleware/auth.ts, src/types/auth.ts
- **Dependencies**: None
- **Confidence**: HIGH
- **Rationale**: Standard pattern, existing middleware examples in codebase
- **Status**: PENDING
```

### Confidence Levels

| Level | Meaning | Agent Behavior |
|-------|---------|----------------|
| HIGH | Clear path, well-understood code | Proceeds autonomously |
| MEDIUM | Likely correct but unknowns remain | Proceeds with extra caution, soft stops active |
| LOW | Significant uncertainty | Pauses before starting, asks for guidance |

### Escalation Ladder

When surprises occur, the agent prefers the cheapest fix:

1. **Local patch** — fix just the affected node
2. **Partial re-plan** — re-plan from current point forward
3. **Full re-plan** — start over with new information

## Customization

Edit `CLAUDE.md` to adjust:
- **Escalation thresholds** — e.g., change "2 unexpected files" to a different number
- **Confidence definitions** — make them domain-specific
- **Checkpoint frequency** — add rules for when checkpoints are mandatory
- **Plan format** — add fields relevant to your project (e.g., test requirements, API contracts)
