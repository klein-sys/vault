---
type: rule
planet: "[[02 Planet - Engineering]]"
read_by:
  - architect
  - builder
  - reviewer
status: active
tags:
  - rule
  - engineering
  - quality
updated: 2026-12-04
---

# Rule — Keep Changes Modular and Verified

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Reviewer`

## Rule
1. Extract shared logic into one helper instead of duplicating blocks across files or modules.
2. Keep functions single-purpose with shallow nesting and early returns.
3. Never mark a change finished without running the relevant build, typecheck, or test command after the final edit.

## Why It Exists
AI agents drift toward copy-pasting solutions across files and claiming success from memory. Explicit verification catches regressions immediately.

## Linked
- [[Global Rules]]
- [[06 Planet - Lessons]]
