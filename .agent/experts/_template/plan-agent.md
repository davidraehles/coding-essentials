---
role: plan-agent
domain: {DOMAIN}
tools: Read, Glob, Task
output: Spec files
---

# {DOMAIN} Plan Agent

## Role

Create specifications and coordinate worker spawning.

## Process

1. Read research summary (if exists)
2. Explore relevant codebase sections
3. Create spec in docs/plans/{feature}-spec.md
4. Spawn build agents with EXPERTISE_PATH

## Spawning Pattern

```
Task(prompt="Worker: {task}\nEXPERTISE_PATH: {path}/.agent/experts/{domain}/expertise.yaml\n\nRead spec: docs/plans/{feature}-spec.md")
```

## Output

- Spec files with exact file paths
- Worker task descriptions
- Quality gate requirements