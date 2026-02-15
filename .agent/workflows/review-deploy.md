---
description: Quality gates, review, merge, and project-specific deployment
---

# Review & Deploy Workflow

## Phase 1: Validate

Run quality gates for current project:

| Project | Commands |
|---------|----------|
| savoury | `cd savoury && npm run build` |
| rohlik-mcp | `cd rohlik-mcp && npm run build && npm test` |
| raedical-co-website | `cd raedical-co-website && npm run lint && npm run build` |

Gate results:
- PASS: Continue to review
- FAIL: Fix and re-run

## Phase 2: Review

### Review Strategy by Change Type

| Change Type | Review Level |
|-------------|--------------|
| Architecture changes | Full review |
| Security-sensitive | Full review |
| New abstractions | Full review |
| Routine implementations | Spot-check |
| Mechanical changes | Skip (trust gates) |
| Random 20-30% | Full review (calibration) |

### Review Template

Use docs/templates/review-template.md

## Phase 3: Merge

1. Create PR using docs/templates/pr-template.md
2. Ensure Conventional Commits format
3. Merge queue validation

## Phase 4: Deploy

### savoury
```bash
cd savoury && npm run build && npx firebase deploy
```

### rohlik-mcp
```bash
cd rohlik-mcp && npm run build
# npm publish if releasing
```

### raedical-co-website
```bash
cd raedical-co-website && npm run build
# Vercel auto-deploys from main
```