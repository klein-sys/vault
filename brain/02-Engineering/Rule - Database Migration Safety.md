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
  - database
  - migrations
updated: 2026-12-04
---

# Rule — Database Migration Safety

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Reviewer`

## Rule
1. Never rewrite or delete an already-applied migration file. Always create a new forward migration (and a corresponding rollback/down script or recovery plan).
2. Apply schema changes using the **expand-then-contract** pattern: add nullable/defaulted columns or new tables first, deploy code that writes both/reads safely, backfill, then drop deprecated columns in a later step.
3. Require an explicit verified backup/snapshot before any destructive DDL (`DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, or lossy type narrowing).
4. Use parameterized queries or bound ORM expressions everywhere; prohibit string-concatenated SQL even for admin or internal scripts.

## Why It Exists
In-place edits to old migrations break team/prod state tracking, and unguarded column drops or renames cause zero-downtime deployment crashes and irreversible data loss.

## Linked
- [[02 Planet - Engineering]]
- [[Stack - Web Backend and Database Defaults]]
- [[Global Rules]]
