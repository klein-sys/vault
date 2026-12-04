---
type: constellation
planet: "[[07 Planet - Stars & Ideas]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - platform
updated: 2026-12-04
---

# Constellation — Platform & Integrations

**Orbiting Planet:** [[07 Planet - Stars & Ideas]]  
**Master Index:** [[Skills Inventory]]
**Cross-Links:** [[05 Planet - AI & Automation]]

Antigravity guides, customization docs, plugin authoring, MCP apps, migrations, GitHub, and Google Drive orbiting Stars & Ideas.

## Stars in This Constellation (9)

- [[skills/builtin/agy-customizations/agy-customizations|agy-customizations]] (`builtin`) — Comprehensive guide and reference for the Antigravity Customization System. Use to explain how customizations work, their loading priority, discovery mechanisms, and to guide the creation of skills, rules, plugins, hooks, and MCP servers. *(6 doc(s))*
- [[skills/builtin/antigravity_guide/antigravity-guide|antigravity-guide]] (`builtin`) — Provides a comprehensive guide, quick reference, and sitemap for Google Antigravity (AGY), including the Antigravity CLI (agy), Antigravity 2.0, Antigravity IDE, Python SDK, slash commands, keybindings, and customizations (skills, rules, MCP, sidecars). Activate this skill when the user asks questions about how to use, configure, or customize Antigravity, AGY, the agy CLI, the Antigravity IDE, or Antigravity 2.0. *(4 doc(s))*
- [[skills/builtin/plugin/plugin|plugin]] (`builtin`) — How to manage and create plugins — namespaced bundles of skills, agents, rules, MCP servers and hooks that install, enable and disable as a single unit. Use this skill when the user wants to enable, disable, install or uninstall a plugin, when they want to create a new plugin, or when a new customization should be packaged into a plugin rather than left loose. Also triggered by the /plugin slash command. Don't use for the underlying customization system itself — discovery roots, loading priority, or authoring a standalone skill, agent, rule, hook or MCP server outside a plugin; see the customizations guide skill for those.
- [[skills/builtin/mcp-app-development/mcp-app-development|mcp-app-development]] (`builtin`) — Build, package, and debug MCP Apps for Antigravity: MCP server tools whose results render as interactive UI in the conversation, in the side pane, or full-page from the sidebar. Use when adding a UI to an MCP tool, building or theming the app itself, packaging it as a plugin, or debugging an app that doesn't render or behave as expected.
- [[skills/builtin/migrate-agent-settings/migrate-agent-settings|migrate-agent-settings]] (`builtin`) — Migrates the user's MCP servers, skills, slash commands, subagents, and instruction files from other coding agents (Claude Code, Codex, Cursor, Gemini CLI) into one new Antigravity plugin. Use when the user wants to bring over, import, or migrate their setup or config from another agent or tool. Don't use for installing Marketplace plugins or authoring a new plugin from scratch (use the plugin skill).
- [[skills/builtin/migrate-workflows/migrate-workflows|migrate-workflows]] (`builtin`) — Automatically migrate legacy workflows to modern skills across global and workspace configurations. Scans for existing workflows, creates target SKILL.md files, and safely archives old workflow files.
- [[skills/builtin/conversations/conversations|conversations]] (`builtin`) — Manage local Antigravity conversations programmatically over HTTP+JSON: create a new conversation (with an optional initial prompt), list conversations, read conversation metadata and run state, rename, archive, pin, star, tag, or group conversations, and delete conversations. Use when the user asks to list, rename, pin, star, archive, delete, or start conversations, including the current one, or when a script, plugin, or automation needs to manage conversations outside of subagent tool calls.
- [[skills/builtin/permissioned-github/permissioned-github|permissioned-github]] (`builtin`) — Guidelines for interacting with GitHub and request permissions from the user when commands fail due to restrictions in the agent environment.
- [[skills/gdrive/gdrive/gdrive|gdrive]] (`gdrive`) — Browse, search, and manage Google Drive files and folders. Use when the user shares a drive.google.com URL, asks what is in a folder, wants a file found, downloaded, uploaded, updated in place, moved, copied, or renamed, wants a Google file exported to PDF, Markdown, or CSV, wants comments read or added, or wants sharing and permissions checked or changed. Don't use for editing the contents of a Doc, Sheet, or Slides deck. *(2 script/data file(s))*
