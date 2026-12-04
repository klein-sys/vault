---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: emberbrook
status: reviewed
---

# Emberbrook — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Public gameplay prototype. Its README leaves the course topic undecided and marks combat values as temporary.
- **Decision to understand** — Test the exploration and battle loop while the final maths mechanic is still undecided.
- **First check** — Start from the village and check an interior transition plus the first route into the forest.
- **Next action** — Confirm the intended lesson with course material before replacing the prototype’s temporary combat rules. [Workflow verification](workflow.md#verification)

## Purpose

A top-down browser RPG gameplay prototype with exploration, dialogue and timed, turn-based battles.

## What I learned

- Prototype movement and combat before committing to a teaching mechanic. Explicitly label temporary values so the design team can change them safely.
- Verify progression from a fresh save and from a return point. A player who resumes in a later area may never see changes made in the starting village.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [real-math-thoooo README](https://github.com/klein-sys/real-math-thoooo/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.

<!-- github-repository-audit:start -->
## GitHub audit checkpoint

The latest regions and mobile framing build on earlier playtest flows. The repository includes a deliberate route back to the village and tracks tests separately from level artwork.

**Resume check** — Check village-to-forest transitions in the current build and how a resumed save reaches the changed area.

- [klein-sys/real-math-thoooo at 7651fde1](https://github.com/klein-sys/real-math-thoooo/tree/7651fde14bbb1baddf025ff2dbf1a61ca20c1885) · [README.md](https://github.com/klein-sys/real-math-thoooo/blob/7651fde14bbb1baddf025ff2dbf1a61ca20c1885/README.md) · [docs/GAME-DESIGN.md](https://github.com/klein-sys/real-math-thoooo/blob/7651fde14bbb1baddf025ff2dbf1a61ca20c1885/docs/GAME-DESIGN.md) · [tests/game.test.cjs](https://github.com/klein-sys/real-math-thoooo/blob/7651fde14bbb1baddf025ff2dbf1a61ca20c1885/tests/game.test.cjs)

See the [GitHub repository register](../../99-System/GitHub%20Repository%20Register.md) for branch, release, and tree coverage and the [GitHub skill inventory](../../Codex/GitHub%20Skill%20Inventory.md) for available source records.
<!-- github-repository-audit:end -->
