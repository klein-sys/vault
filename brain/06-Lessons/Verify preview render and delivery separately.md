---
type: lesson
planet: "[[06 Planet - Lessons]]"
tags: [lesson, github-audit]
updated: 2026-12-05
---

# Verify preview, render, and delivery separately

[[06 Planet - Lessons]]

Test the user’s media path in stages. For Bratzify, a changed caption must appear in the browser preview, the renderer needs the same input and configuration, and the downloadable file must carry the change. Test the absent-renderer case while the user’s draft is still visible.

A static frontend can carry the editor, with runtime work handled by a separate service. Use that pattern when the output takes more resources or different access than the editor. A one-file offline demo has a different delivery requirement, so verify the artifact rather than assuming a hosted preview covers it. [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports)

Evidence includes [Bratzify](../01-Projects/Bratzify/Bratzifylearned.md) and [Cyber-Rail Defender’s offline artifact checks](../01-Projects/Cyber-Rail%20Defender/Cyber-Rail%20Defenderlearned.md).
