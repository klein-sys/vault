---
type: pattern
planet: "[[02 Planet - Engineering]]"
read_by:
  - architect
  - builder
  - designer
  - reviewer
status: active
tags:
  - pattern
  - engineering
  - api
  - error-handling
updated: 2026-12-04
---

# Pattern — API Error Envelope

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Designer`, `Reviewer`

## Pattern
Every backend endpoint and CLI/service boundary returns failures in one predictable shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable explanation with next step.",
    "details": { "field": "email" },
    "request_id": "req_01J..."
  }
}
```

### Rules
1. Map failures explicitly to stable machine-readable `code` constants and accurate HTTP status codes (`400`/`422` validation, `401` unauthenticated, `403` forbidden, `404` missing, `409` conflict, `429` rate-limited, `500` unexpected internal failure).
2. Never swallow exceptions silently (`except Exception: pass`) or return HTTP `200` with an error body.
3. Never expose raw SQL errors, stack traces, or internal file paths in external `message` fields — log full diagnostics internally keyed by `request_id`.
4. Pair client UI states with the error `code` so retryable failures show a concrete action (`Retry`, `Re-authenticate`, `Check input`).

## Why It Exists
Ad-hoc error strings force frontend and test code into brittle string matching and hide root causes during production incidents.

## Linked
- [[02 Planet - Engineering]]
- [[Stack - Web Backend and Database Defaults]]
- [[Playbook - High-Craft UI and Feedback Polish]]
