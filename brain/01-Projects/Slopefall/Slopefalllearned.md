---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: slopefall
status: reviewed
---

# Slopefall — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Static dependency-free distribution documented in the public repository.
- **Decision to understand** — Pair a visibly misaligned bridge with a reversible adjustment and a successful crossing.
- **First check** — Walk to the seam before and after alignment. Reload after aligning the bridge and check the checkpoint.
- **Next action** — On the deployed URL, confirm the root route loads and its artwork requests succeed. [Workflow verification](workflow.md#verification)

## Purpose

A top-down browser adventure that teaches continuity with an adjustable bridge.

## What I learned

- A bad setting, a visible seam, and an immediate successful crossing make a clear before-and-after lesson.
- A static deployment should point at the actual site output directory. An HTML entry point alone cannot prove adjacent assets survived deployment.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [rpg-2.0 README](https://github.com/klein-sys/rpg-2.0/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.

<!-- github-repository-audit:start -->
## GitHub audit checkpoint

The Vercel configuration publishes the checked-in dist folder. The site does not need an install or build command to serve the current committed artifact.

**Resume check** — Inspect the deployed root and its adjacent assets before accepting a visual or route change.

- [klein-sys/rpg-2.0 at 530410a3](https://github.com/klein-sys/rpg-2.0/tree/530410a3be06263fe5a3e12267a3c06e34c82b2a) · [README.md](https://github.com/klein-sys/rpg-2.0/blob/530410a3be06263fe5a3e12267a3c06e34c82b2a/README.md) · [vercel.json](https://github.com/klein-sys/rpg-2.0/blob/530410a3be06263fe5a3e12267a3c06e34c82b2a/vercel.json) · [dist/index.html](https://github.com/klein-sys/rpg-2.0/blob/530410a3be06263fe5a3e12267a3c06e34c82b2a/dist/index.html)

See the [GitHub repository register](../../99-System/GitHub%20Repository%20Register.md) for branch, release, and tree coverage and the [GitHub skill inventory](../../Codex/GitHub%20Skill%20Inventory.md) for available source records.
<!-- github-repository-audit:end -->
