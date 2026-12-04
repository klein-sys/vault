---
type: core-rule
planet: "[[00 Start Here]]"
read_by:
  - lead
  - architect
  - builder
  - reviewer
  - designer
tags:
  - sun
  - rules
updated: 2026-12-04
---

# Global Rules (All Shared Projects)

Universal defaults that apply regardless of which project or stack is active.

## 1. Brain-First Execution
- Before planning or building non-trivial work, inspect [[00 Start Here]] and read the relevant Planet hub, active `Rule` notes, and recent entries in [[06 Planet - Lessons]].
- Keep context targeted: retrieve only what applies to the task at hand.

## 2. Concrete Rules Over Vague Advice
- Prefer specific, testable constraints (timings, thresholds, exact layout hierarchy, explicit edge cases) over generic advice like "make it clean".
- When adding a rule, list **why** it exists and which **agent roles** (`read_by`) must follow it.

## 3. Show Why Visuals Work
- Never save reference screenshots without commentary. Use [[Template - Visual Gallery]] (`Shows`, `Why it works`, `Avoid`, `Linked`).

## 4. Close the Loop With Lessons
- When a bug takes real investigation or a design choice pays off, log a dated entry in [[06 Planet - Lessons]] with the root cause and the transferable rule.

## 5. Keep Connections Alive
- Every note must have YAML properties (`type`, `planet`, `tags`) and at least one `[[wikilink]]` so there are no forgotten orphans in the graph.
