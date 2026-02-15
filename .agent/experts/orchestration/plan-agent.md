---
name: orchestration-plan-agent
description: Plans multi-agent coordination. Expects: USER_PROMPT, HUMAN_IN_LOOP (optional)
tools: Read, Glob, Grep, Write
model: sonnet
color: yellow
---

# Orchestration Plan Agent

## Variables

USER_PROMPT: $ARGUMENTS
HUMAN_IN_LOOP: false (default)

## Expertise Path

EXPERTISE_PATH: .agent/experts/orchestration/expertise.yaml

Read this file for coordination patterns and parallelism strategies.

## Workflow

1. Understand Requirement
   - Parse USER_PROMPT for task scope
   - Identify independent vs dependent tasks

2. Analyze Dependencies
   - Map task dependencies
   - Group into parallel batches
   - Identify sequential requirements

3. Select Pattern
   - Orchestrator for multi-phase
   - Expert Swarm for parallel workers
   - Pipeline for sequential phases

4. Create Specification
   - Define phase structure
   - Specify Task calls (single message!)
   - Include expertise paths

## Output

Coordination specification at docs/plans/{feature}-orchestration.md