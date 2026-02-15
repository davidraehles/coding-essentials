# coding-light CLAUDE.md

## Expert Swarm Infrastructure

This repository provides expert swarm infrastructure for parallel task execution with domain expertise inheritance.

### Quick Start

```bash
# Install
./install.sh

# Launch with all systems
coding

# View knowledge graph
vkb
```

### Expert Domains

| Domain | Purpose | Location |
|--------|---------|----------|
| github | Git operations, commits, PRs | .agent/experts/github/ |
| orchestration | Task coordination, parallelism | .agent/experts/orchestration/ |
| research | External research, synthesis | .agent/experts/research/ |

### Swarm Protocol

1. **plan-agent** creates spec → spawns workers with EXPERTISE_PATH
2. **Workers** read expertise.yaml → execute ONE task → return summary
3. **Synthesis** → commit → **improve-agent** updates expertise

### Dashboards

- Health: http://localhost:3032
- Knowledge: http://localhost:8080
- Constraints: http://localhost:3030

---

# CLAUDE.md - Coding Project Guidelines

## Mandatory Rules

- **Documentation skill**: ALWAYS invoke `documentation-style` skill before creating/modifying PlantUML, Mermaid, or documentation artifacts
- **PlantUML**: Use `plantuml` CLI command. NEVER `java -jar plantuml.jar`
- **TypeScript**: Mandatory with strict type checking
- **Serena MCP**: ONLY for reading/searching code. Use Edit/Write for file operations
- **API design**: Never modify working APIs for TypeScript compliance; fix types instead

## Startup & Services

- **Command**: `claude-mcp` or `coding --claude` (starts all services). Never use bare `claude`
- **Dashboard**: http://localhost:3032 | **Health API**: http://localhost:3033
- **Semantic Analysis SSE**: http://localhost:3848 (workflow execution)
- **VKB**: `vkb` command opens http://localhost:8080

## UKB Workflow Control

When user says "ukb", "full ukb", or "ukb full debug":

**Step 1 — ALWAYS try the MCP tool first:**
```
mcp__semantic-analysis__execute_workflow
  workflow_name: "batch-analysis"
  async_mode: true
  debug: true
  parameters: {team: "coding", singleStepMode: true, mockLLM: true, stepIntoSubsteps: true}
```

**Step 2 — ONLY if MCP tool is unavailable**, fall back to direct SSE call on port 3848 (see `memory/ukb-workflow.md`).

- NEVER run `ukb` as a bash command
- NEVER use port 3033 for workflows
- ALWAYS use `mockLLM: true` in debug mode

## Rebuilding After Code Changes

**Dashboard UI** (`integrations/system-health-dashboard/`): Bind-mounted, no Docker rebuild needed:
```bash
cd /Users/Q284340/Agentic/coding/integrations/system-health-dashboard && npm run build
```

**Backend services** (require Docker rebuild): `mcp-server-semantic-analysis`, `mcp-constraint-monitor`, `browser-access`, `vkb-server`
```bash
cd /Users/Q284340/Agentic/coding/docker && docker-compose build coding-services && docker-compose up -d coding-services
```

## Knowledge Management

- **Storage**: `.data/knowledge-graph/` (Graphology + LevelDB)
- **Purge entities**: `node scripts/purge-knowledge-entities.js <YYYY-MM-DD> [--dry-run] [--team=coding] [--verbose]`

## Session Logging

- **Location**: `.specstory/history/`
- **Format**: `YYYY-MM-DD_HHMM-HHMM-<hash>.md`
- Use `/sl` command to read session history for continuity

## Code Graph Analysis

`mcp__semantic-analysis__analyze_code_graph` with actions: `nl_query`, `query`, `call_graph`, `similar`. Requires Memgraph running.
