---
type: constellation
planet: "[[06 Planet - Lessons]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - memory
updated: 2026-12-04
---

# Constellation — Memory & Learning Skills

**Orbiting Planet:** [[06 Planet - Lessons]]  
**Master Index:** [[Skills Inventory]]
**Cross-Links:** [[05 Planet - AI & Automation]]

Cross-session memory, continuous instinct learning, growth logs, context budgeting, and self-debugging orbiting Planet Lessons.

## Stars in This Constellation (10)

- [[skills/ecc/ck/ck|ck]] (`ecc`) — Persistent per-project memory for Claude Code (Context Keeper) driven by deterministic Node.js /ck commands: init, save, resume, info, list, forget, and v1-to-v2 migrate, plus a SessionStart hook that injects a compact project brief. Use when context must survive across sessions, saving session state with next steps and decisions, resuming where a previous session left off, or picking up a project without re-explaining it. *(9 script/data file(s))*
- [[skills/ecc/unified-memory/unified-memory|unified-memory]] (`ecc`) — Share durable, inspectable context and handoffs between Claude, Codex, Hermes, Cursor, OpenCode, and other agents through the local ECC Memory Vault. Use when an agent must save work state, transfer context, resume another agent's task, or search shared project knowledge.
- [[skills/ecc/continuous-learning/continuous-learning|continuous-learning]] (`ecc`) — [DEPRECATED - use continuous-learning-v2] Legacy v1 stop-hook skill extractor. v2 is a strict superset with instinct-based, project-scoped, hook-reliable learning. Do not invoke v1: when continuous learning, session learning, or pattern extraction is requested, route to continuous-learning-v2 instead. *(2 script/data file(s))*
- [[skills/ecc/continuous-learning-v2/continuous-learning-v2|continuous-learning-v2]] (`ecc`) — Instinct-based learning system that observes sessions via hooks, creates atomic instincts with confidence scoring, and evolves them into skills/commands/agents. v2.1 adds project-scoped instincts to prevent cross-project contamination. Use when capturing lessons from a session, managing instincts, or promoting them into skills, commands, or agents. *(1 doc(s), 10 script/data file(s))*
- [[skills/ecc/growth-log/growth-log|growth-log]] (`ecc`) — Write growth log entries that extract reusable patterns from completed work — root cause, transferable rule, and a recognizable signal — instead of diary-style event narration, with a 4-8 sentence template and merge-duplicates discipline. Use when capturing what was learned after a complex task, debugging session, failure, or rollback, when reviewing progress over a period, or when a delivery gate asks what was learned.
- [[skills/ecc/strategic-compact/strategic-compact|strategic-compact]] (`ecc`) — Suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction. Use when a session is approaching a context limit and a task phase is a natural place to compact.
- [[skills/ecc/context-budget/context-budget|context-budget]] (`ecc`) — Routes live context checks to the native Codex or Claude Code meter without scanning files, and performs a bounded static component audit only when explicitly requested. Use for context-budget requests about remaining capacity or installed context overhead.
- [[skills/ecc/iterative-retrieval/iterative-retrieval|iterative-retrieval]] (`ecc`) — Pattern for progressively refining context retrieval to solve the subagent context problem. Use when a subagent lacks the context it needs and retrieval must be refined across passes.
- [[skills/ecc/agent-self-evaluation/agent-self-evaluation|agent-self-evaluation]] (`ecc`) — Use after completing any non-trivial task. The agent self-rates its output on 5 axes — accuracy, completeness, clarity, actionability, conciseness — with concrete evidence per criterion. Produces a structured 1-5 scorecard with specific improvement suggestions. *(5 doc(s), 1 script/data file(s))*
- [[skills/ecc/agent-introspection-debugging/agent-introspection-debugging|agent-introspection-debugging]] (`ecc`) — Structured self-debugging workflow for AI agent failures using capture, diagnosis, contained recovery, and introspection reports. Use when an agent run fails and you need a reproducible diagnosis instead of a retry.
