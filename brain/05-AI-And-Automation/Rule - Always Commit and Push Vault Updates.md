---
type: rule
planet: "[[05 Planet - AI & Automation]]"
read_by:
  - lead
  - architect
  - builder
  - designer
  - reviewer
status: active
tags:
  - rule
  - git
  - workflow
  - ai
updated: 2026-12-04
---

# Rule — Always Commit and Push Vault Updates

**Planet:** [[05 Planet - AI & Automation]]  
**Read By:** `All Agents`

## Rule
1. Whenever you create, edit, organize, or delete notes, skills, or vault configs under `C:\Users\JOHNSON\Downloads\brain`, **always commit and push to `origin main`** (`https://github.com/klein-sys/vault.git`) before finishing the task.
2. Check `git status` first, ensure no secrets or ignored local UI files (`workspace.json`) are included, and use a clear Conventional Commits message (e.g., `docs: add lesson on ...` or `chore: update skills inventory`).
3. Run `git push origin main` with non-interactive safety (`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`, bounded timeout). If `origin` rejects due to unauthenticated Git CLI credentials, stop cleanly and ask the user to run `git push -u origin main` once in their interactive terminal to cache GitHub auth.

## Why It Exists
The vault is backed up and shared via `https://github.com/klein-sys/vault`. Leaving edits local-only causes drift across machines and loses cross-project lessons when switching workspaces.

## Linked
- [[Global Rules]]
- [[05 Planet - AI & Automation]]
- [[Playbook - AI Vault Population and Maintenance]]
- [[Agent Routing]]
