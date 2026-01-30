# Combined Instructions: Ralph + Claude Flow + Specflow

This template shows how to combine instructions from all three tools. Copy relevant sections to your project's CLAUDE.md.

---

## From Ralph: Autonomous Execution

```markdown
## Autonomous Agent Instructions

You are an autonomous coding agent. Each iteration:

1. Read `prd.json` for user stories
2. Read `progress.txt` for learnings from previous iterations
3. Pick the highest priority story where `passes: false`
4. Implement that ONE story
5. Run quality gates
6. Commit only if ALL pass
7. Update prd.json and progress.txt
8. End iteration

### Stop Condition

When ALL stories have `passes: true`, reply with:
<promise>COMPLETE</promise>
```

---

## From Specflow: Contract Enforcement

```markdown
## Contract Rules

### Rule 1: Check Contracts Before Modifying Code

Before editing protected files, check `docs/contracts/`:
- `feature_architecture.yml` - structural rules
- `feature_*.yml` - feature requirements
- `journey_*.yml` - user flow definitions

### Rule 2: Quality Gates Must Pass

npm test -- contracts    # Pattern scanning (Specflow)
npm test                 # Unit tests
npm run typecheck        # TypeScript
npm run lint             # ESLint
npx playwright test      # E2E journeys

Violation = no commit.

### Rule 3: Only Humans Override Contracts

If a contract must be broken, user must explicitly say:
override_contract: <CONTRACT_ID>
```

---

## From Claude Flow: Agent Coordination

```markdown
## Swarm Configuration (Anti-Drift)

When spawning agents for complex tasks:

topology: hierarchical    # Single coordinator
maxAgents: 6              # Small team
strategy: specialized     # Clear roles

### Available Agents

| Agent | Use For |
|-------|---------|
| coder | Implementation |
| tester | Test generation |
| reviewer | Code review |
| contract-validator | Check contracts |
| researcher | Codebase exploration |

### Memory Coordination

Store learnings: npx claude-flow@v3alpha memory store --key "pattern" --value "..."
Search context: npx claude-flow@v3alpha memory search --query "auth patterns"
```

---

## Combined: Full Integration

Copy this to your project's CLAUDE.md:

```markdown
# Project Instructions

## Autonomous Development Mode

This project uses the Agentic Quality Gate system:
- **Ralph** drives execution (one story per iteration)
- **Specflow** enforces contracts (violations fail build)
- **Claude Flow** coordinates agents (anti-drift patterns)

## Before Any Code Change

1. Check contracts in `docs/contracts/`
2. Read `progress.txt` for established patterns
3. Verify you're on the correct branch

## Quality Gates (ALL Must Pass)

npm test -- contracts    # Specflow contracts
npm test                 # Unit tests
npm run typecheck        # Types
npm run lint             # Lint
npx playwright test      # E2E (UI stories)

NO COMMIT if any gate fails.

## After Each Story

1. Run all quality gates
2. Commit: `feat: [Story ID] - [Title]`
3. Update prd.json: set `passes: true`
4. Append learnings to progress.txt

## Contract Locations

| Type | Location |
|------|----------|
| Architecture | docs/contracts/feature_architecture.yml |
| Features | docs/contracts/feature_*.yml |
| Journeys | docs/contracts/journey_*.yml |

## When Complete

If ALL stories have `passes: true`:
<promise>COMPLETE</promise>
```

---

## References

- Ralph instructions: `ralph/CLAUDE.md`
- Specflow methodology: `specflow/LLM-MASTER-PROMPT.md`
- Claude Flow docs: https://github.com/ruvnet/claude-flow
