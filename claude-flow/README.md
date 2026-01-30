# Claude Flow Integration

Claude Flow provides multi-agent coordination for the Agentic Quality Gate system.

## Setup

Add Claude Flow as an MCP server:

```bash
claude mcp add claude-flow npx claude-flow@v3alpha mcp start
```

## Usage

Claude Flow is accessed via MCP tools, not local files. Once added, you can:

### Start the Daemon

```bash
npx claude-flow@v3alpha daemon start
```

### Spawn Agent Swarms

Within Claude Code, use the Task tool with anti-drift configuration:

```javascript
// Recommended settings
{
  topology: "hierarchical",  // Single coordinator
  maxAgents: 6,              // Small team
  strategy: "specialized"    // Clear roles
}
```

### Memory Coordination

Share context across agents and sessions:

```bash
# Store patterns
npx claude-flow@v3alpha memory store \
  --namespace "project" \
  --key "auth-pattern" \
  --value "Use httpOnly cookies for tokens"

# Search context
npx claude-flow@v3alpha memory search --query "authentication"
```

## Available Agents

| Agent | Purpose |
|-------|---------|
| `coder` | Implementation |
| `tester` | Test generation |
| `reviewer` | Code review |
| `researcher` | Codebase exploration |
| `contract-validator` | Verify Specflow contracts |

## Documentation

Full documentation: https://github.com/ruvnet/claude-flow

## Why Claude Flow?

Within each Ralph iteration, complex tasks benefit from multiple specialized agents working together. Claude Flow:

- Coordinates agents without drift
- Shares memory across sessions
- Uses hierarchical topology for alignment
- Provides specialized agents for different tasks
