---
type: guide
planet: "[[05 Planet - AI & Automation]]"
tags: [guide, vault-audit]
updated: 2026-12-04
---

# Skill Routing

[[05 Planet - AI & Automation]]

Start with the requested deliverable and its next meaningful check. Look up the named skill in the [skill catalog](Skill%20Catalog.md), then use the current Codex skill list and available tools to confirm it is usable. Match by scope before preferring previous use.

| Work | Skill or capability to check | Access or fallback | Useful evidence |
| --- | --- | --- | --- |
| New project | project-kickoff | Vault/read access. Use the local brief if access is missing. | [Setup and sample](Project%20Kickoff%20Setup.md) |
| Browser gameplay or static site | Browser capability or Sites skill when the request names that workflow | Access to the served site or local artifact. Use existing test code when browser control is unavailable. | [Throw Food For Animals](../01-Projects/Throw%20Food%20For%20Animals/Throw%20Food%20For%20Animalslearned.md) |
| Visual walkthrough or deck | Presentations for decks and Canva skill for requested Canva work | Connected Canva tools if needed. Use the requested file workflow for offline delivery. | [Ashen Tangent](../01-Projects/Ashen%20Tangent/Ashen%20Tangentlearned.md) |
| Release or repository work | GitHub capability for authenticated repo operations | Verify read and write permission in the current repo. Local Git is useful for preparing a patch. | [Release verification](../06-Lessons/Verify%20the%20installed%20product%20separately%20from%20its%20build.md) |
| User interface check | Browser for web and computer use for supported native UI | Verify a visible UI or use test logs and record the gap. | [Slopefall](../01-Projects/Slopefall/Slopefalllearned.md) |

When a skill needs a connector, select it only if the requested task needs that connector. The available tool can change between projects or sessions.

<!-- github-repository-audit:start -->
## Reference projects from GitHub

| Task | Start with | Skill or capability to check | First acceptance check |
| --- | --- | --- | --- |
| Media editor with a separate export service | [Bratzify](../01-Projects/Bratzify/Bratzifylearned.md) and [preview and render lesson](../06-Lessons/Verify%20preview%20render%20and%20delivery%20separately.md) | Accessibility and responsive design guidance for the editor, plus browser verification for the actual flow. Confirm tool availability before choosing it. | Change one timed caption, render a small authorized input, and check that the downloaded output matches the preview. |
| Standalone browser lesson | [Cyber-Rail Defender](../01-Projects/Cyber-Rail%20Defender/Cyber-Rail%20Defenderlearned.md) | Game design and browser QA. Look for level progression, touch input, and accessible feedback in the [GitHub skill inventory](GitHub%20Skill%20Inventory.md). | Show a failed and successful action. Open the exact demo offline. |
| Small portfolio change | [Portfolio](../01-Projects/Portfolio/Portfoliolearned.md) | Design review if the layout changes. Use Browser checks for project links. | Follow the featured links at desktop and phone widths. |

A public skill source can inform a plan even before that skill is installed. Record its role and choose a currently available capability for execution.
<!-- github-repository-audit:end -->
