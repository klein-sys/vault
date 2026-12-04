---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: baroha
status: reviewed
---

# Baroha — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Published browser source with local test scripts and standalone distribution instructions.
- **Decision to understand** — Bind each floor’s puzzles and boss clear to progression while tracking progress locally.
- **First check** — Clear a route, reload, and check that the puzzle and portal state restores.
- **Next action** — Run the gameplay and model smoke tests when assets or traversal change. [Workflow verification](workflow.md#verification)

## Purpose

A static 3D dungeon game with four connected floors and calculus-driven traversal puzzles.

## What I learned

- Test models and traversal together. An asset update can affect interactive affordances even when geometry loads.
- Verify store-and-reload after changing a puzzle or portal. The saved progression is part of the core path.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [Baroha README](https://github.com/klein-sys/Baroha/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.

<!-- github-repository-audit:start -->
## GitHub audit checkpoint

The current baseline describes the four-floor puzzle loop. Two dark-fantasy overhaul branches and the asset-integration pull request are historical context. Their file trees contain no new skill entry points.

**Resume check** — Run the two documented test commands and check that the floor pack or root deployment resolves the current assets.

- [klein-sys/Baroha at 31bdeab1](https://github.com/klein-sys/Baroha/tree/31bdeab17e8d5ea1fdc1971022402815e2d13d6c) · [README.md](https://github.com/klein-sys/Baroha/blob/31bdeab17e8d5ea1fdc1971022402815e2d13d6c/README.md) · [tests/run-all-tests.js](https://github.com/klein-sys/Baroha/blob/31bdeab17e8d5ea1fdc1971022402815e2d13d6c/tests/run-all-tests.js) · [package.json](https://github.com/klein-sys/Baroha/blob/31bdeab17e8d5ea1fdc1971022402815e2d13d6c/package.json)

[Historical asset-integration review](https://github.com/klein-sys/Baroha/pull/1)

See the [GitHub repository register](../../99-System/GitHub%20Repository%20Register.md) for branch, release, and tree coverage and the [GitHub skill inventory](../../Codex/GitHub%20Skill%20Inventory.md) for available source records.
<!-- github-repository-audit:end -->
