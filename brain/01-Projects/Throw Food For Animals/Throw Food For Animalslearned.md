---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: throw-food
status: reviewed
---

# Throw Food For Animals — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Published standalone browser build with a Python assembly script and browser suite.
- **Decision to understand** — Maintain the builder modules as the editable source and generate both HTML entry points from them.
- **First check** — Build twice, compare the generated entry points, and test the throw-to-catch loop with touch.
- **Next action** — Check save isolation and the mobile layouts before publishing game or control changes. [Workflow verification](workflow.md#verification)

## Purpose

A responsive 3D throwing game that exposes the maths through trajectory and activity mechanics.

## What I learned

- Generated entry points can drift if edited independently. Rebuild them together and compare their bytes before publishing.
- Include layout-specific input checks and persistence in browser QA. Desktop input does not exercise independent touch controls. A demo mode with separate storage avoids changing a normal save.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [throw-brooo README](https://github.com/klein-sys/throw-brooo/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.
