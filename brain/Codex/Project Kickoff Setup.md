---
type: guide
planet: "[[05 Planet - AI & Automation]]"
tags: [guide, vault-audit]
updated: 2026-12-04
---

# Project Kickoff Setup

[[05 Planet - AI & Automation]]

1. Clone the vault or use a trusted local copy. Set `SOLAR_BRAIN_PATH` to the absolute path of the repository or its `brain` folder in the environment used to launch Codex. A path declared in your global guidance or an authorized GitHub connector can also be used.
2. Copy the `project-kickoff` folder from [the saved skill](Skills/project-kickoff/SKILL.md) to your user skill directory (`~/.agents/skills/project-kickoff/`) or to `.agents/skills/` in a single repository. Keep prior skill files if a same-name skill already exists and compare before replacing.
3. Merge this instruction into your global `~/.codex/AGENTS.md` or add it to your project template.

> When I ask to start a new project, use the `project-kickoff` skill. Read `Codex/Start Here.md` from the accessible Solar System vault before selecting workflows. Preserve project-specific guidance.

4. Start a fresh Codex task and ask “Start a new project for a browser game where players align two sides of a bridge. Draft the kickoff files.”

Inspect the resulting brief, workflow, selected skills, and source links. This setup applies on receipt of a new-project request. See [global Codex guidance](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [skill discovery](https://learn.chatgpt.com/docs/build-skills).
