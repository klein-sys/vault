---
type: rule
planet: "[[02 Planet - Engineering]]"
read_by:
  - architect
  - builder
  - reviewer
status: active
tags:
  - rule
  - engineering
  - security
  - auth
updated: 2026-12-04
---

# Rule — Auth and Secrets Hygiene

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Reviewer`

## Rule
1. Never hardcode API keys, OAuth tokens, signing certificates, or passwords in source files, tests, fixtures, or vault notes. Read secrets exclusively from environment variables or OS credential stores.
2. Commit `.env.example` with placeholder keys only; verify `.env`, `*.pem`, `*.key`, `*.p12`, and local token caches are ignored by `.gitignore` before any commit.
3. Redact or omit `Authorization`, `Cookie`, token strings, and private keys from logs, crash reports, and error responses.
4. Enforce authorization and ownership checks server-side (or at the OS/privilege boundary) on every protected mutation, never only in UI visibility.

## Why It Exists
Agents frequently paste sample credentials or print full request headers while debugging, turning a quick test into a leaked secret or broken access control boundary.

## Linked
- [[02 Planet - Engineering]]
- [[Global Rules]]
- [[Checklist - Pre-Ship Verification]]
