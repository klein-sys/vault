---
type: project
planet: "[[01 Planet - Projects]]"
tags: [project, vault-audit]
updated: 2026-12-04
project-id: taskee
status: reviewed
---

# Taskee — What I learned

[[01 Planet - Projects]]

## Resume here

- **Current state** — Public fork with documented mobile platforms. Release availability should be checked for the current revision.
- **Decision to understand** — Evaluate source builds, CI artifacts, and published release delivery as separate milestones.
- **First check** — Create a task, reopen the app, and check it persists before testing notifications.
- **Next action** — Verify the repository Releases page and test an actual install before calling a build ready to share. [Workflow verification](workflow.md#verification)

## Purpose

A Flutter task and notes app for Android and iOS with local-first data and reminders.

## What I learned

- A successful CI build proves compilation. Validate the final install path and the user’s ability to obtain the exact artifact separately.
- Check Android and iOS behaviour in their actual environments when shipping platform-specific notifications.

Related lessons include [Verify the installed product separately from its build](../../06-Lessons/Verify%20the%20installed%20product%20separately%20from%20its%20build.md).

## Research and sources

Published source inspected for this project. [Taskee README](https://github.com/klein-sys/Taskee/blob/main/README.md)

## Skills and plugins

Use the checks in the workflow and the [skill routing guide](../../Codex/Skill%20Routing.md) when extending the project.
