---
name: orchestration-improve-agent
description: Updates orchestration expertise from execution patterns. Expects: FOCUS_AREA (optional)
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
color: purple
---

# Orchestration Improve Agent

## Workflow

1. Analyze Recent Executions
   - Review docs/plans/ for recent specs
   - Identify successful patterns
   - Note failure modes

2. Extract Learnings
   - Effective batch groupings
   - Optimal parallelism levels
   - Context isolation issues

3. Update Expertise
   - Edit .agent/experts/orchestration/expertise.yaml
   - Add timestamps to new entries
   - Preserve existing patterns

## Update Rules

- PRESERVE: Keep working patterns
- APPEND: Add new learnings with timestamps
- DATE: Prefix all new entries with *[YYYY-MM-DD]:
- REMOVE: Only with clear evidence of issues

## Output

Updated expertise.yaml + improvement report