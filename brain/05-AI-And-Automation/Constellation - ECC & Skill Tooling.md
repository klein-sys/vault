---
type: constellation
planet: "[[05 Planet - AI & Automation]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - ecc-tooling
updated: 2026-12-04
---

# Constellation — ECC & Skill Tooling

**Orbiting Planet:** [[05 Planet - AI & Automation]]  
**Master Index:** [[Skills Inventory]]

ECC setup, recipes, hookify guardrails, config hygiene, skill compliance, and skill auditing orbiting AI & Automation.

## Stars in This Constellation (11)

- [[skills/ecc/configure-ecc/configure-ecc|configure-ecc]] (`ecc`) — Run the conversational ECC setup wizard inside the current harness: inventory the install, collect scope (user/project/local) and hook mode (off/minimal/standard/strict) in Claude Code, use Codex's native plugin lifecycle, or install the project surface under ./.kimi-code, then preview, apply, and verify. Use when installing, updating, reconfiguring, or repairing an ECC installation, changing hook profiles, or moving ECC between install scopes.
- [[skills/ecc/ecc-guide/ecc-guide|ecc-guide]] (`ecc`) — Answer questions about ECC by reading the live repo surface — agents, skills, commands, hooks, rules, install profiles, and docs — instead of memory. Use when the user asks what ECC includes, how to install or reset it, which skill or command fits a task, or how project onboarding works.
- [[skills/ecc/ecc-recipes/ecc-recipes|ecc-recipes]] (`ecc`) — Map a described workflow to the right ECC command group with run-order and stop condition, or browse all command-group recipe families read live from the commands directory. Advisory only — never executes. Use when asked which commands run a workflow, the command sequence for a task, or to list ECC pipelines; not for executing the task (route to the command itself), single-command docs (use ecc-guide), or prompt rewrites (use prompt-optimizer).
- [[skills/ecc/deepseek-harness-setup/deepseek-harness-setup|deepseek-harness-setup]] (`ecc`) — Install and operate Everything Claude Code (ECC) on the DeepSeek Harness (DSH): native skill roots (~/.dsh/skills, .agents/skills), the @deepseek-ai/dsh-hooks-claude-code bridge for command hooks, bare-insert patch mounting, generator usage, event-support limits, and update workflow. Use when setting up ECC on DeepSeek Harness, wiring ECC hooks into a DSH profile, or debugging why ECC skills or hooks do not appear in a DSH session.
- [[skills/ecc/config-gc/config-gc|config-gc]] (`ecc`) — Garbage collection for your Claude Code configuration. Periodically scans ~/.claude (skills, memory, hooks, permissions, MCP servers, caches) for redundant, stale, orphaned, or low-value items, then walks the user through a confirm-each-deletion cleanup. Use when the user says "clean up my config", "config GC", "too many skills", "audit my setup", "my .claude is bloated", or asks for a periodic config review.
- [[skills/ecc/hookify-rules/hookify-rules|hookify-rules]] (`ecc`) — Create and configure hookify rules — markdown files with YAML frontmatter that match bash, file, prompt, or stop events by regex or conditions and show warn/block messages to the agent. Use when creating a hookify rule, writing hook rule syntax, configuring hookify, or adding pattern guardrails such as blocking dangerous commands, .env edits, or debug code.
- [[skills/ecc/repo-scan/repo-scan|repo-scan]] (`ecc`) — Bootstrap pointer that installs the external repo-scan skill from a pinned, reviewable commit. Use when repo-scan must be installed before running its cross-stack source-code asset audit; this ECC pointer does not perform the audit itself.
- [[skills/ecc/skill-comply/skill-comply|skill-comply]] (`ecc`) — Visualize whether skills, rules, and agent definitions are actually followed — auto-generates scenarios at 3 prompt strictness levels, runs agents, classifies behavioral sequences, and reports compliance rates with full tool call timelines. Use when checking whether agents actually follow the skills, rules, and definitions they were given, rather than assuming they do. *(3 doc(s), 20 script/data file(s))*
- [[skills/ecc/skill-host-compat/skill-host-compat|skill-host-compat]] (`ecc`) — Lint ECC skills for Codex/Cursor-safe frontmatter and Claude-only substitutions before a skill PR.
- [[skills/ecc/skill-scout/skill-scout|skill-scout]] (`ecc`) — Search existing local, marketplace, GitHub, and web skill sources before creating a new skill. Use when the user wants to create, build, fork, or find a skill for a workflow.
- [[skills/ecc/skill-stocktake/skill-stocktake|skill-stocktake]] (`ecc`) — Use when auditing Claude skills and commands for quality. Supports Quick Scan (changed skills only) and Full Stocktake modes with sequential subagent batch evaluation. *(3 script/data file(s))*
