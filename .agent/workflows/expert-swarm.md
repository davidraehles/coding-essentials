---
description: Parallel worker spawning with expertise inheritance
---

# Expert Swarm Workflow

## When to Use

5+ independent tasks within single domain with existing expertise.yaml.

## Protocol

### 1. Expert Lead Preparation

1. Verify expertise.yaml exists (500-750 lines target)
2. Create spec files in docs/plans/
3. Identify task decomposition

### 2. Worker Spawning

All workers in SINGLE message for true parallelism:

```
Task(prompt="Worker 1: {task}\nEXPERTISE_PATH: {absolute-path-to-expertise.yaml}")
Task(prompt="Worker 2: {task}\nEXPERTISE_PATH: {absolute-path-to-expertise.yaml}")
...
```

### 3. Worker Execution

Each worker:
1. Reads expertise.yaml (focus on relevant sections)
2. Executes ONE narrow task
3. Returns summary (NOT full content)

### 4. Synthesis

Expert lead:
1. Collects summaries from all workers
2. Verifies consistency
3. Updates indexes/references
4. Commits changes

### 5. Improve Phase

After swarm completes:
1. Run {domain}-improve-agent
2. Analyzes git history + changed files
3. Updates expertise.yaml
4. Next swarm benefits from learnings

## Communication

- **Spec files:** docs/plans/{feature}-spec.md
- **TeammateTool:** If available (experimental), use for broadcast/read

## Constraints

- Workers NEVER update expertise.yaml (race conditions)
- Workers NEVER receive context from other workers
- Improve agent runs ONLY after swarm completes