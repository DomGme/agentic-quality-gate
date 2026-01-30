# Agentic Quality Gate

**A starter template for autonomous AI development with three layers of protection against drift.**

Clone this repo and start building. All tools included.

---

## What's Included

| Tool | Purpose | Credit |
|------|---------|--------|
| **[Ralph](https://github.com/snarktank/ralph)** | Autonomous execution loop | [Ryan Carson](https://github.com/snarktank) / [Geoffrey Huntley](https://ghuntley.com/ralph/) |
| **[Specflow](https://github.com/Hulupeep/Specflow)** | Self-enforcing contracts | [Hulupeep](https://github.com/Hulupeep) |
| **[Claude Flow](https://github.com/ruvnet/claude-flow)** | Multi-agent coordination | [rUv](https://github.com/ruvnet) |

---

## Quick Start

### Prerequisites

```bash
brew install jq
npm install -g @anthropic-ai/claude-code
```

### Setup

```bash
# Clone this starter
git clone https://github.com/YOUR_USERNAME/agentic-quality-gate.git my-project
cd my-project

# Add Claude Flow MCP server
claude mcp add claude-flow npx claude-flow@v3alpha mcp start

# Create your PRD using Ralph's skill
# In Claude Code, say: "Load the prd skill and create a PRD for [your feature]"
# Then: "Load the ralph skill and convert it to prd.json"

# Run the autonomous loop
./ralph/ralph.sh --tool claude 50
```

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                   SPECFLOW (Contracts Layer)                     │
│                                                                  │
│  Define what must NEVER be broken:                               │
│  • ARCH contracts: "No localStorage for tokens"                  │
│  • FEAT contracts: "Passwords hashed with bcrypt"                │
│  • JOURNEY contracts: "User can complete checkout"               │
│                                                                  │
│  Violation = build fails. Period.                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RALPH (Execution Loop)                        │
│                                                                  │
│  Autonomous loop with fresh context per iteration:               │
│  1. Pick next story from prd.json                                │
│  2. Implement ONE story                                          │
│  3. Run quality gates                                            │
│  4. Commit only if ALL pass                                      │
│  5. Repeat until done                                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                CLAUDE FLOW (Coordination Layer)                  │
│                                                                  │
│  Multi-agent swarms within each iteration:                       │
│  • Specialized agents (coder, tester, reviewer)                  │
│  • Shared memory across sessions                                 │
│  • Anti-drift patterns                                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Directory Structure

```
agentic-quality-gate/
├── ralph/                 # Autonomous execution loop
│   ├── ralph.sh           # The main loop script
│   ├── CLAUDE.md          # Instructions for Claude Code
│   ├── prompt.md          # Instructions for Amp
│   ├── prd.json.example   # Example PRD format
│   └── skills/            # PRD generation skills
│       ├── prd/           # Create PRDs
│       └── ralph/         # Convert to prd.json
├── specflow/              # Self-enforcing contracts
│   ├── agents/            # 16 automation agents
│   ├── docs/              # Methodology docs
│   ├── examples/          # Contract examples
│   └── LLM-MASTER-PROMPT.md
├── claude-flow/           # Multi-agent coordination
│   └── README.md          # Setup instructions
├── docs/
│   └── contracts/         # YOUR project's contracts go here
└── COMBINED-CLAUDE.md     # Integrated instructions template
```

---

## The Workflow

### 1. Define Contracts (Specflow)

Before coding, define what must never be broken:

```yaml
# docs/contracts/feature_auth.yml
rules:
  non_negotiable:
    - id: AUTH-001
      forbidden_patterns:
        - pattern: /localStorage\.setItem.*token/i
          message: "Tokens must use httpOnly cookies"
```

See `specflow/` for full documentation and examples.

### 2. Create Your PRD (Ralph)

Use Ralph's skills to generate your PRD:

```
# In Claude Code:
"Load the prd skill and create a PRD for user authentication"

# Then convert to Ralph format:
"Load the ralph skill and convert tasks/prd-auth.md to prd.json"
```

### 3. Run Autonomous Loop (Ralph + Claude Flow)

```bash
./ralph/ralph.sh --tool claude 50
```

Each iteration:
- Fresh Claude Code instance (prevents context drift)
- Implements ONE user story
- Runs all quality gates
- Commits only if everything passes
- Repeats until all stories complete

### 4. Quality Gates (Automatic)

Every commit must pass:

```bash
npm test -- contracts    # Specflow pattern scanning
npm test                 # Unit tests
npm run typecheck        # TypeScript
npm run lint             # ESLint
npx playwright test      # E2E (UI stories)
```

---

## Key Concepts

### Why Three Layers?

| Layer | What It Prevents |
|-------|------------------|
| **Specflow** | Architectural drift (wrong patterns in code) |
| **Ralph** | Context drift (LLM forgetting requirements) |
| **Claude Flow** | Coordination drift (agents working at cross purposes) |

### Fresh Context Per Iteration

Ralph spawns a NEW Claude Code instance for each story. This prevents the LLM from accumulating drift over long sessions.

Memory persists via:
- `progress.txt` - learnings for future iterations
- `prd.json` - which stories are done
- Git history - what was built

### Contracts Are Enforced, Not Requested

Specflow contracts aren't suggestions. They're tests that scan your source code:

```
LLM writes: localStorage.setItem('token', jwt)
Contract test: FAILS
Build: BLOCKED
```

The LLM can't "forget" the rule. The gate catches it.

---

## Customization

### Add Your Own Contracts

1. Create YAML in `docs/contracts/`
2. Create test in `src/__tests__/contracts/`
3. See `specflow/CONTRACT-SCHEMA.md` for format

### Adjust Quality Gates

Edit what Ralph checks in `ralph/CLAUDE.md` under "Quality Requirements".

### Use Different AI Tools

Ralph supports both Claude Code and Amp:

```bash
./ralph/ralph.sh --tool claude 50   # Claude Code
./ralph/ralph.sh --tool amp 50      # Amp
```

---

## Learn More

- **Ralph**: See `ralph/README.md` and [original repo](https://github.com/snarktank/ralph)
- **Specflow**: See `specflow/README.md` and [original repo](https://github.com/Hulupeep/Specflow)
- **Claude Flow**: See [documentation](https://github.com/ruvnet/claude-flow)

---

## Credits

This starter template bundles three excellent open-source tools:

- **[Ralph](https://github.com/snarktank/ralph)** by Ryan Carson — The autonomous AI agent loop. Based on [Geoffrey Huntley's concept](https://ghuntley.com/ralph/).
- **[Specflow](https://github.com/Hulupeep/Specflow)** by Hulupeep — Specs that enforce themselves.
- **[Claude Flow](https://github.com/ruvnet/claude-flow)** by rUv — Multi-agent swarm orchestration.

All tools are MIT licensed. This template just puts them together.

---

## License

MIT
