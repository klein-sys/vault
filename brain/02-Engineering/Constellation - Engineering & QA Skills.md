---
type: constellation
planet: "[[02 Planet - Engineering]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - engineering
updated: 2026-12-04
---

# Constellation — Engineering & QA Skills

**Orbiting Planet:** [[02 Planet - Engineering]]  
**Master Index:** [[Skills Inventory]]
**Cross-Links:** [[05 Planet - AI & Automation]]

Architecture, code tours, testing, verification, code health, and git workflow skills orbiting Planet Engineering.

## Stars in This Constellation (18)

- [[skills/ecc/architecture-decision-records/architecture-decision-records|architecture-decision-records]] (`ecc`) — Capture architectural decisions as numbered ADR markdown files in docs/adr/ with context, alternatives considered, consequences, and an index README. Use when the user says 'record this decision' or 'ADR this', chooses between frameworks or databases, discusses trade-offs, or asks why the codebase is shaped this way.
- [[skills/ecc/code-tour/code-tour|code-tour]] (`ecc`) — Create CodeTour `.tour` files — persona-targeted, step-by-step walkthroughs with real file and line anchors. Use for onboarding tours, architecture walkthroughs, PR tours, RCA tours, and structured "explain how this works" requests. Use when the user asks for a code tour, onboarding walkthrough, PR tour, or an explanation of how a subsystem works.
- [[skills/ecc/codebase-onboarding/codebase-onboarding|codebase-onboarding]] (`ecc`) — Analyze an unfamiliar codebase and generate a structured onboarding guide with architecture map, key entry points, conventions, and a starter CLAUDE.md. Use when joining a new project or setting up Claude Code for the first time in a repo.
- [[skills/ecc/inherit-legacy-style/inherit-legacy-style|inherit-legacy-style]] (`ecc`) — Prevent AI style drift on legacy projects by scanning the codebase for implicit conventions, resolving conflicts with the operator one at a time, and writing an enforceable .ai-style-rules.md (Golden Files, naming rules, DONTs) plus an optional CLAUDE.md hook. Use when onboarding an AI agent onto a hand-written legacy codebase or extracting a project's unwritten coding rules.
- [[skills/ecc/living-docs-governance/living-docs-governance|living-docs-governance]] (`ecc`) — Keep a long-lived project's documentation from rotting by assigning existing project docs clear constitution, map, status, and history roles, then wiring the active agent harness to those canonical sources. Use in the maintain phase when docs drift from code, agents lose context between sessions, or intentional removals keep being recreated. Prefer adopting the repository's current docs structure over creating new root files. 中文触发：文档治理、活文档、项目状态追踪、防文档漂移、项目地图、健康仪表盘、删除区、长期项目治理
- [[skills/ecc/tdd-workflow/tdd-workflow|tdd-workflow]] (`ecc`) — Test-driven development workflow: write a failing test first, watch it fail, implement the smallest change to green, then refactor with 80%+ coverage across unit, integration, and E2E tests. Use when writing a new feature, fixing a bug, refactoring, or when told to write failing tests first.
- [[skills/ecc/verification-loop/verification-loop|verification-loop]] (`ecc`) — Run a six-phase verification of a Claude Code session's work — build, type check, lint, tests with coverage, security grep, and diff review — then produce a PASS/FAIL verification report. Use when verifying work after completing a feature or refactor, before creating a PR, or when quality gates must pass.
- [[skills/ecc/e2e-testing/e2e-testing|e2e-testing]] (`ecc`) — Playwright E2E testing patterns, Page Object Model, configuration, CI/CD integration, artifact management, and flaky test strategies. Use when writing Playwright tests, structuring page objects, or fixing flaky E2E runs in CI.
- [[skills/ecc/ai-regression-testing/ai-regression-testing|ai-regression-testing]] (`ecc`) — Regression testing strategies for AI-assisted development. Sandbox-mode API testing without database dependencies, automated bug-check workflows, and patterns to catch AI blind spots where the same model writes and reviews code. Use when adding regression coverage to AI-assisted code, or when the same model both wrote and reviewed a change.
- [[skills/ecc/windows-desktop-e2e/windows-desktop-e2e|windows-desktop-e2e]] (`ecc`) — E2E testing for Windows native desktop apps (WPF, WinForms, Win32/MFC, Qt) using pywinauto and Windows UI Automation. Use when writing E2E tests for a Windows native desktop app with pywinauto or UI Automation.
- [[skills/ecc/click-path-audit/click-path-audit|click-path-audit]] (`ecc`) — Trace every user-facing button/touchpoint through its full state change sequence to find bugs where functions individually work but cancel each other out, produce wrong final state, or leave the UI in an inconsistent state. Use when: systematic debugging found no bugs but users report broken buttons, or after any major refactor touching shared state stores.
- [[skills/ecc/codehealth-mcp/codehealth-mcp|codehealth-mcp]] (`ecc`) — Real-time structural Code Health via CodeScene MCP — review before edits, verify score deltas after changes, gate commits and PRs. Use when reviewing code quality, refactoring, checking if AI changes degraded a file, or before commit/PR.
- [[skills/ecc/production-audit/production-audit|production-audit]] (`ecc`) — Local-evidence production readiness audit for shipped apps, pre-launch reviews, post-merge checks, and "what breaks in prod?" questions without sending repo data to an external audit service. Use when auditing production readiness before launch, after a merge, or when asked what breaks in prod.
- [[skills/ecc/brownfield-retrospective/brownfield-retrospective|brownfield-retrospective]] (`ecc`) — Run the ECC engineering process retroactively against an existing project slice. Audit current state, reconstruct past decisions, produce a four-axis gap register (thinking, coding practice, missing features, technology selection), then execute fixes forward through the plan-TDD-review pipeline. Use when adopting ECC mid-project, taking over an inherited codebase, or asking what was missed and what would have been built differently from day one.
- [[skills/ecc/plankton-code-quality/plankton-code-quality|plankton-code-quality]] (`ecc`) — Write-time code quality enforcement using Plankton — auto-formatting, linting, and Claude-powered fixes on every file edit via hooks. Use when setting up write-time formatting, linting, or auto-fix hooks on file edits.
- [[skills/ecc/error-handling/error-handling|error-handling]] (`ecc`) — Patterns for robust error handling across TypeScript, Python, and Go. Covers typed errors, error boundaries, retries, circuit breakers, and user-facing error messages. Use when designing error types, retries, circuit breakers, or user-facing failure messages in TypeScript, Python, or Go.
- [[skills/ecc/git-workflow/git-workflow|git-workflow]] (`ecc`) — Git workflow patterns including branching strategies, commit conventions, keeping history clean and readable, tidying local commits before merging, merge vs rebase, conflict resolution, and collaborative development best practices for teams of all sizes. Use when choosing a branching strategy, writing commit conventions, cleaning up history before a pull request, deciding merge versus rebase, or resolving conflicts.
- [[skills/ecc/conventional-commit-review/conventional-commit-review|conventional-commit-review]] (`ecc`) — Reviews staged changes and drafts a Conventional Commits-compliant commit message with the right type, scope, and length. Use before committing, or when the user asks to write, fix, or review a commit message.
