---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: three-ancient-seals
status: reviewed
---

# The Three Ancient Seals — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Public Vite and standalone builds are documented. The working copies represent different revisions.
- **Decision to understand** — Keep stabilization and timing in the world, while using the key chest for a discrete question with a retry.
- **First check** — Trigger a chest’s retry hint, earn the named key and check that the guardian and gate requirements both apply.
- **Next action** — Before a classroom demo, test the exact build in both served and offline modes. [Workflow verification](workflow.md#verification)

## Purpose

A third-person dungeon RPG with calculus-based motion and stabilization mechanisms and separate radical-rationalization key chests.

## What I learned

- Check puzzle logic, input, and persistence independently. A correctly calculated result can still leave a gate or encounter in the wrong state.
- A direct-file release needs an explicit build and test. The documented offline script inlines the pieces the browser would otherwise load as modules or assets.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [The-Three-Ancient-Seals README](https://github.com/klein-sys/The-Three-Ancient-Seals/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.

<!-- github-repository-audit:start -->
## GitHub audit checkpoint

The historical visual and standalone build overhaul preceded the radical rationalization key chests. The tests cover a mix of mathematical rules and runtime checks. Treat the newly added learning step as a separate regression surface.

**Resume check** — Check the retry, correct answer, named key, and exit gate on the exact served or direct-file build used for a demo.

- [klein-sys/The-Three-Ancient-Seals at 4e5e9d5f](https://github.com/klein-sys/The-Three-Ancient-Seals/tree/4e5e9d5fce2bca344c1165a35fab932b3813f454) · [README.md](https://github.com/klein-sys/The-Three-Ancient-Seals/blob/4e5e9d5fce2bca344c1165a35fab932b3813f454/README.md) · [package.json](https://github.com/klein-sys/The-Three-Ancient-Seals/blob/4e5e9d5fce2bca344c1165a35fab932b3813f454/package.json) · [tests/e2e_verify.mjs](https://github.com/klein-sys/The-Three-Ancient-Seals/blob/4e5e9d5fce2bca344c1165a35fab932b3813f454/tests/e2e_verify.mjs) · [src/math/calculusModels.ts](https://github.com/klein-sys/The-Three-Ancient-Seals/blob/4e5e9d5fce2bca344c1165a35fab932b3813f454/src/math/calculusModels.ts)

See the [GitHub repository register](../../99-System/GitHub%20Repository%20Register.md) for branch, release, and tree coverage and the [GitHub skill inventory](../../Codex/GitHub%20Skill%20Inventory.md) for available source records.
<!-- github-repository-audit:end -->
