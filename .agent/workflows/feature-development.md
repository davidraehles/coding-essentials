---
description: Full feature development lifecycle with Research-Plan-Build-Review-Improve phases
---

# Feature Development Workflow

## Scale-Adaptive Selection

- Quick Flow (<2hr): Plan → Build → Review
- Standard Flow (2-8hr): Research → Plan → Build → Review → Improve
- Full Planning (>8hr): Research → Architecture → Plan → Build → Review → Improve

## Standard Flow

### Phase 1: Research
1. Invoke research-question-agent for methodology
2. Explore codebase with Glob/Grep
3. Fetch external sources if needed
4. Create docs/plans/{feature}-research.md

### Phase 2: Plan
1. Invoke {domain}-plan-agent (github/orchestration/research)
2. Read research summary
3. Create implementation spec
4. User approval gate (optional)

### Phase 3: Build
1. Invoke {domain}-build-agent with spec path
2. Run quality gates (lint, typecheck, test)
3. Fix any failures

### Phase 4: Review
1. Code review against plan
2. Security/performance check
3. Sampling for routine implementations

### Phase 5: Improve
1. Invoke {domain}-improve-agent
2. Update expertise.yaml with learnings

## Quality Gates Per Project

| Project | Commands |
|---------|----------|
| savoury | `cd savoury && npm run build` |
| rohlik-mcp | `cd rohlik-mcp && npm run build && npm test` |
| raedical-co-website | `cd raedical-co-website && npm run lint && npm run build` |

## Expert Swarm Mode

When 5+ independent tasks exist:
1. Expert lead (plan-agent) spawns narrow workers
2. Workers receive EXPERTISE_PATH via path-passing
3. Parallel execution in single message
4. Synthesis by expert lead
5. Improve agent runs post-swarm