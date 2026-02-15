---
name: research-improve-agent
description: Updates research expertise from execution patterns. Expects: FOCUS_AREA (optional)
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
color: purple
---

# Research Improve Agent

## Workflow

1. Analyze Recent Research
   - Review docs/plans/*-research.md
   - Identify successful patterns
   - Note gaps or failures

2. Extract Learnings
   - Effective search strategies
   - Source quality indicators
   - Synthesis techniques

3. Update Expertise
   - Edit .agent/experts/research/expertise.yaml
   - Add timestamps to new entries
   - Preserve existing patterns

## Update Rules

- PRESERVE: Keep working patterns
- APPEND: Add new learnings with timestamps
- DATE: Prefix all new entries with *[YYYY-MM-DD]:
- REMOVE: Only with clear evidence of issues

## Output

Updated expertise.yaml + improvement report