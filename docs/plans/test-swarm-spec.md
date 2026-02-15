# Expert Swarm Test Spec

## Goal

Verify parallel worker spawning with expertise inheritance.

## Tasks

1. Worker 1: Create docs/test-output/worker1.txt with "Worker 1 completed"
2. Worker 2: Create docs/test-output/worker2.txt with "Worker 2 completed"
3. Worker 3: Create docs/test-output/worker3.txt with "Worker 3 completed"

## Expected

All 3 files created, workers executed in parallel.

## Test Procedure

In Claude Code session:
1. Read docs/plans/test-swarm-spec.md
2. Spawn 3 workers in single message with EXPERTISE_PATH
3. Each worker creates their file
4. Verify all 3 files exist
5. Run improve-agent to verify expertise access

## Spawning Example

```
Task(prompt="Worker 1: Create docs/test-output/worker1.txt with content 'Worker 1 completed'\nEXPERTISE_PATH: /home/darae/workspaces/coding-light/.agent/experts/orchestration/expertise.yaml")
Task(prompt="Worker 2: Create docs/test-output/worker2.txt with content 'Worker 2 completed'\nEXPERTISE_PATH: /home/darae/workspaces/coding-light/.agent/experts/orchestration/expertise.yaml")
Task(prompt="Worker 3: Create docs/test-output/worker3.txt with content 'Worker 3 completed'\nEXPERTISE_PATH: /home/darae/workspaces/coding-light/.agent/experts/orchestration/expertise.yaml")
```