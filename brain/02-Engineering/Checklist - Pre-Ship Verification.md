---
type: checklist
planet: "[[02 Planet - Engineering]]"
read_by:
  - builder
  - reviewer
  - lead
status: active
tags:
  - checklist
  - engineering
  - verification
  - qa
updated: 2026-12-04
---

# Checklist — Pre-Ship Verification

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Builder`, `Reviewer`, `Lead`

## Pre-Ship Gate (Run After Final Edit)
1. **Build / Packaging:** Clean build passes (`python -m py_compile`, `PyInstaller` spec check, `tsc --noEmit`, or project build command) with zero unresolved imports or missing assets.
2. **Types & Lint:** Static type checks and linters pass cleanly on modified files without suppressed errors.
3. **Tests:** Full targeted + regression test suite passes after the final edit (`pytest`, `vitest`, etc.) with no skipped assertions or weakened expectations.
4. **Security & Hygiene Scan:**
   - No secrets, tokens, or `.env` files staged (`git status` / `git diff`).
   - Archive/path inputs validate traversal (`is_relative_to`, PEP 706 `filter="data"`).
   - No unguarded destructive commands or unclosed subprocess/file handles.
5. **Diff Review:** Re-read `git diff` to confirm changes match scope, duplicate logic was extracted, and no debug leftovers remain.
6. **Close the Loop:** If a non-obvious bug or constraint was solved, add a dated note in [[06 Planet - Lessons]].

## Why It Exists
Prevents premature "done" reports based on memory or partial runs before final edits.

## Linked
- [[02 Planet - Engineering]]
- [[Rule - Keep Changes Modular and Verified]]
- [[Rule - Auth and Secrets Hygiene]]
- [[06 Planet - Lessons]]
