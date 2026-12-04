---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: cyber-rail
status: reviewed
---

# Cyber-Rail Defender — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Playable Vite build with a documented standalone HTML output.
- **Decision to understand** — Require the two one-sided limits and the bridge node to agree. Use a separate derivative-driven combat action.
- **First check** — Try an incorrect weld, then line up both limits and the node. Try a shot near a sector transition.
- **Next action** — Check launch-time state and touch controls before changing track or projectile behaviour. [Workflow verification](workflow.md#verification)

## Purpose

A five-sector browser game about rail continuity and timing shots with trigonometric derivatives.

## What I learned

- Matching the limits alone can still leave an undefined or incorrect bridge node. The game makes the learner correct both conditions.
- Capture ammo and derivative at projectile launch. That event carries the values the player acted on even if the train reaches another sector before impact.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [RAIL README](https://github.com/klein-sys/RAIL/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.

<!-- github-repository-audit:start -->
## GitHub audit checkpoint

The commit history includes a touch-control visibility follow-up. The tracked math tests and source entry let a future audit check the build path and the rule separately.

**Resume check** — Verify controls at the tablet/desktop breakpoint and check direct-open standalone play after rebuilding.

- [klein-sys/RAIL at 69ac2e15](https://github.com/klein-sys/RAIL/tree/69ac2e1525d58aa5dc3d318c0f14060234a4cd63) · [README.md](https://github.com/klein-sys/RAIL/blob/69ac2e1525d58aa5dc3d318c0f14060234a4cd63/README.md) · [package.json](https://github.com/klein-sys/RAIL/blob/69ac2e1525d58aa5dc3d318c0f14060234a4cd63/package.json) · [src/main.ts](https://github.com/klein-sys/RAIL/blob/69ac2e1525d58aa5dc3d318c0f14060234a4cd63/src/main.ts) · [test/calculus.test.mjs](https://github.com/klein-sys/RAIL/blob/69ac2e1525d58aa5dc3d318c0f14060234a4cd63/test/calculus.test.mjs)

See the [GitHub repository register](../../99-System/GitHub%20Repository%20Register.md) for branch, release, and tree coverage and the [GitHub skill inventory](../../Codex/GitHub%20Skill%20Inventory.md) for available source records.
<!-- github-repository-audit:end -->
