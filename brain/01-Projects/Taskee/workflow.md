---
type: workflow
planet: "[[01 Planet - Projects]]"
tags: [workflow, vault-audit]
updated: 2026-12-04
project-id: taskee
status: reviewed
---

# Taskee — Workflow

[[01 Planet - Projects]]

See the [project lessons and source evidence](Taskeelearned.md).

## Setup and run

Use Flutter tooling and an approved emulator or test device. Follow the upstream setup matched to the checkout. Check one task, one note, and persistence before moving to build and distribution.

- `flutter pub get`
- `flutter analyze`
- `flutter run`
- `flutter build apk --release`

## Verification

Create a task, reopen the app, and check it persists before testing notifications.

Verify the repository Releases page and test an actual install before calling a build ready to share.

Commands and checks here were taken from project evidence or described as next actions. The vault audit did not rerun the project.

## Relevant skills

Use [the routing guide](../../Codex/Skill%20Routing.md) to match the current deliverable and confirm installed availability.

<!-- github-repository-audit:start -->
## GitHub revision to use

The authenticated listing identifies a fork of `junaidjamel/Taskee`. The Android CI workflow exists in the fork. The release listing was empty at audit time, so separately check CI and published delivery when preparing a new build.

Build for an approved test environment and verify task persistence after relaunch. If sharing an Android build, verify its intended delivery link and install.

These commands and checks are documented or proposed. The audit inspected structure and source evidence without running repository deployments or install scripts. See the [repository register](../../99-System/GitHub%20Repository%20Register.md).
<!-- github-repository-audit:end -->
