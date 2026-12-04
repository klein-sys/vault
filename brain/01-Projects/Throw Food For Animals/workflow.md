---
type: workflow
planet: "[[01 Planet - Projects]]"
tags: [workflow, vault-audit]
updated: 2026-12-04
project-id: throw-food
status: reviewed
---

# Throw Food For Animals — Workflow

[[01 Planet - Projects]]

See the [project lessons and source evidence](Throw%20Food%20For%20Animalslearned.md).

## Setup and run

The build needs Python and the test suite uses Node and Playwright. Follow the project’s browser setup. Regenerate the HTML from `builder/` before testing or deploying.

- `npm ci`
- `npm run build`
- `npm test`

## Verification

Build twice, compare the generated entry points, and test the throw-to-catch loop with touch.

Check save isolation and the mobile layouts before publishing game or control changes.

Commands and checks here were taken from project evidence or described as next actions. The vault audit did not rerun the project.

## Relevant skills

Use [the routing guide](../../Codex/Skill%20Routing.md) to match the current deliverable and confirm installed availability.
