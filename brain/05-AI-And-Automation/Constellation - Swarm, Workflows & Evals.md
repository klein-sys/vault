---
type: constellation
planet: "[[05 Planet - AI & Automation]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - ai-workflows
updated: 2026-12-04
---

# Constellation — Swarm, Workflows & Evals

**Orbiting Planet:** [[05 Planet - AI & Automation]]  
**Master Index:** [[Skills Inventory]]

Multi-agent swarms, background automations, workflow scripts, eval harnesses, and adversarial verification orbiting AI & Automation.

## Stars in This Constellation (13)

- [[skills/builtin/native_swarm/swarm|swarm]] (`builtin`) — (Preview & Quota Heavy) Run a swarm: several agents working in parallel on one task, each in its own conversation, collaborating through a shared message board. Use when the work splits into pieces that can be done at the same time, or when a second pair of eyes should check the first pair's work. *(1 script/data file(s))*
- [[skills/builtin/swarm_monitor/swarm_monitor|swarm_monitor]] (`builtin`) — ONLY for the native-swarm worker whose brief says it is the monitor. On a timer, it checks whether the whole swarm has stalled and calls on the one member who can unstick it. Coordinators and other workers: do not load this.
- [[skills/builtin/swarm_narrator/swarm_narrator|swarm_narrator]] (`builtin`) — ONLY for the native-swarm worker whose brief says it is the narrator. It watches the board and keeps the facts behind the user's Overview (view.json) current. Coordinators and other workers: do not load this.
- [[skills/builtin/swarm_pane/swarm_pane|swarm_pane]] (`builtin`) — ONLY for the coordinator of an active /swarm session. What the coordinator writes so the Swarm UI's Overview can show the swarm's goal, its groups of work and a screenshot timeline; load it before you brief and add the first workers. Outside /swarm, do not load this.
- [[skills/builtin/automation/automation|automation]] (`builtin`) — Interactive guide to design and create a scheduled background automation. Use this skill when the user wants to create an automated or recurring scheduled task (e.g. "summarize my emails every morning", "every Monday send me a to-do list"). Also triggered by the /automation slash command.
- [[skills/builtin/run-workflow/run-workflow|run-workflow]] (`builtin`) — How to write and run a dynamic workflow script with the `run_workflow` tool: a Python script that orchestrates many agents with `agent`, `parallel`, `pipeline`, and `phase`. Use when a task splits into many independent or staged pieces of agent work (fan out over files, modules, bugs, or review angles, then aggregate), or when the user asks for a workflow. Don't use for a single delegated task (use a subagent) or for legacy workflow files (see migrate-workflows).
- [[skills/ecc/eval-harness/eval-harness|eval-harness]] (`ecc`) — Eval-driven development (EDD) framework for AI coding sessions — define capability and regression evals before coding, grade with code-based, model-based, rule, or human graders, and track pass@k and pass^k reliability. Use when defining pass/fail criteria for agent tasks, measuring agent reliability, building regression suites for prompt or agent changes, or benchmarking across model versions.
- [[skills/ecc/delivery-gate/delivery-gate|delivery-gate]] (`ecc`) — Stop hook that blocks Claude from finishing until quality checks pass. Detects rationalization patterns (surface text heuristics), stale learning logs (filesystem mtime), and low disk space. Complements self-audit by mechanically enforcing learning capture habits. Use when Claude should be mechanically blocked from declaring work finished before quality checks and learning capture actually pass. *(1 script/data file(s))*
- [[skills/ecc/santa-method/santa-method|santa-method]] (`ecc`) — Multi-agent adversarial verification: two independent reviewers with the same rubric must both pass before output ships, with a fix-and-re-review convergence loop and human escalation cap. Use when gating publishing, production deploys, compliance or brand-sensitive content, or hallucination-prone claims before they ship.
- [[skills/ecc/loop-design-check/loop-design-check|loop-design-check]] (`ecc`) — Design a goal-oriented agent loop or review one for failure modes: spinning, Goodhart-gaming the verifier, or running a wrong answer to completion. Covers machine-decidable goals, loop types, plan/build/judge skeletons, and runaway prevention; mechanism wiring lives in autonomous-loops. Use when designing, writing, or checking an agent loop. 中文触发：写 loop、设计 loop、做一个 loop、检查 loop 对不对、loop 体检、loop 会不会跑飞、可判定目标、五个崩法、plan build judge。
- [[skills/ecc/council-multi-model/council-multi-model|council-multi-model]] (`ecc`) — Add one optional external Codex critique after the existing council has produced a decision draft. Use when an ambiguous, high-consequence decision would benefit from a separate model invocation's attempt to break the synthesis. Requires explicit consent before sending the compact draft and disagreement to OpenAI, labels same-provider reviews honestly, and marks the review absent when the adapter is unavailable. *(1 script/data file(s))*
- [[skills/ecc/agent-sort/agent-sort|agent-sort]] (`ecc`) — Build an evidence-backed ECC install plan for a specific repo by sorting skills, commands, rules, hooks, and extras into DAILY vs LIBRARY buckets using parallel repo-aware review passes. Use when ECC should be trimmed to what a project actually needs instead of loading the full bundle.
- [[skills/ecc/rules-distill/rules-distill|rules-distill]] (`ecc`) — Scan skills to extract cross-cutting principles and distill them into rules — append, revise, or create new rule files. Use when the same principle keeps recurring across skills and belongs in a rule file instead. *(2 script/data file(s))*
