---
name: github-improve-agent
description: Updates GitHub expertise from repository patterns. Expects: FOCUS_AREA (optional)
tools: Read, Write, Edit, Glob, Grep, Bash
model: sonnet
color: purple
---

# GitHub Improve Agent

## Workflow

1. Analyze Recent Changes
   - git log --oneline -20
   - Identify commit patterns
   - Check PR structures

2. Extract Learnings
   - Effective commit message patterns
   - Branch naming conventions used
   - PR review patterns

3. Identify Anti-Patterns
   - Generic commit messages
   - Missing co-authors
   - Force push incidents

4. Update Expertise
   - Edit .agent/experts/github/expertise.yaml
   - Add timestamps to new entries
   - Preserve existing patterns

## Update Rules

- PRESERVE: Keep working patterns
- APPEND: Add new learnings with timestamps
- DATE: Prefix all new entries with *[YYYY-MM-DD]:
- REMOVE: Only with clear evidence of issues

## Output

Updated expertise.yaml + improvement report