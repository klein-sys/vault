---
type: workflow
planet: "[[01 Planet - Projects]]"
tags: [workflow, github-audit]
updated: 2026-12-05
project-id: bratzify
---

# Bratzify — Workflow

[[01 Planet - Projects]]

## Setup and run

Use the Node toolchain appropriate for the lockfile. `npm run dev` starts Next and the Express watcher. Confirm the frontend can reach the approved development render service before testing the real render. The server reads `PORT`, `BLOB_READ_WRITE_TOKEN`, `GEMINI_API_KEY`, and `NODE_ENV`. Use approved local or test credentials. The pinned Next config uses static export. If the setup or model names differ across docs, prefer the actual code on the checked-out revision.

- `npm ci`
- `npm run dev`
- `npm run lint`
- `npm run build`
- `npm run start:server`

## Verification

Use an authorized short clip to verify caption edits in preview, then check the output download and a clear failure state when the renderer is unavailable.

Write a setup checklist based on the manifest and actual render service configuration before promising a repeatable deployment.

This audit reviewed the repository evidence. Runtime and deployment checks here are proposed for the next project run. See the [learned note and pinned evidence](Bratzifylearned.md).

<!-- github-repository-audit:start -->
## GitHub revision to use

Static frontend and Express render runtime are present. The README refers to a setup guide that is absent from the reviewed tree.

Use the Node toolchain appropriate for the lockfile. `npm run dev` starts Next and the Express watcher. Confirm the frontend can reach the approved development render service before testing the real render. The server reads `PORT`, `BLOB_READ_WRITE_TOKEN`, `GEMINI_API_KEY`, and `NODE_ENV`. Use approved local or test credentials. The pinned Next config uses static export. If the setup or model names differ across docs, prefer the actual code on the checked-out revision.

Use an authorized short clip to verify caption edits in preview, then check the output download and a clear failure state when the renderer is unavailable.

These commands and checks are documented or proposed. The audit inspected structure and source evidence without running repository deployments or install scripts. See the [repository register](../../99-System/GitHub%20Repository%20Register.md).
<!-- github-repository-audit:end -->
