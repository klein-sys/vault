---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: ashen-tangent
status: reviewed
---

# Ashen Tangent — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Published browser RPG with desktop and touch input and documented tests.
- **Decision to understand** — Put the calculus rule into the ward and counter loop. A correct derivative changes the player’s combat outcome.
- **First check** — Open a boss encounter, show one correctly matched counter, then compare a mismatch.
- **Next action** — Run the maths and input suites before changing boss tuning. Repeat the boss demo on touch if the HUD or controls change. [Workflow verification](workflow.md#verification)

## Purpose

A Three.js action RPG that ties spell choices and counter timing to trigonometric derivatives.

## What I learned

- Map each displayed function to its derivative and use the match to govern a visible state change. The ward gives the learner immediate feedback.
- Separate mathematical and gameplay state from browser rendering. The project has focused suites for boss AI, combat, progression, and input that can catch different failures.

Related lessons include [Teach with a visible game action](../../06-Lessons/Teach%20with%20a%20visible%20game%20action.md) · [Verify the actual browser delivery path](../../06-Lessons/Verify%20the%20actual%20browser%20delivery%20path.md).

## Research and sources

Published source inspected for this project. [ashen-tangent-but-3d README](https://github.com/klein-sys/ashen-tangent-but-3d/blob/main/README.md) · [biundless README](https://github.com/klein-sys/biundless/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.
