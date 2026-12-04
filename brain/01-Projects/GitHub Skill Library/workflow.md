---
type: workflow
planet: "[[01 Planet - Projects]]"
tags: [workflow, github-audit]
updated: 2026-12-05
project-id: github-skill-library
---

# GitHub Skill Library — Workflow

[[01 Planet - Projects]]

## Setup and run

Inspect the category README, the skill entry point, and any references or scripts it loads. Review the validator before execution. The root README describes category and full-library structural checks. Install only the reviewed packages needed for the current project, following the selected agent client’s documented discovery paths.

- `python scripts/validate_all.py`

## Verification

Compare one skill entry point and its support-file fingerprint against the vault’s versioned exports.

When updating a category, check the exported package and attribution in addition to the name and lockfile.

This audit reviewed the repository evidence. Runtime and deployment checks here are proposed for the next project run. See the [learned note and pinned evidence](GitHub%20Skill%20Librarylearned.md).

<!-- github-repository-audit:start -->
## GitHub revision to use

The public source includes software-development guidance, a FlashDock mirror, and a vendored Matt Pocock collection.

Inspect the category README, the skill entry point, and any references or scripts it loads. Review the validator before execution. The root README describes category and full-library structural checks. Install only the reviewed packages needed for the current project, following the selected agent client’s documented discovery paths.

Compare one skill entry point and its support-file fingerprint against the vault’s versioned exports.

These commands and checks are documented or proposed. The audit inspected structure and source evidence without running repository deployments or install scripts. See the [repository register](../../99-System/GitHub%20Repository%20Register.md).
<!-- github-repository-audit:end -->
