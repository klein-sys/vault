---
type: stack-default
planet: "[[02 Planet - Engineering]]"
read_by:
  - architect
  - builder
  - reviewer
status: active
tags:
  - stack
  - backend
  - database
  - defaults
updated: 2026-12-04
---

# Stack — Web Backend and Database Defaults

**Planet:** [[02 Planet - Engineering]]  
**Read By:** `Architect`, `Builder`, `Reviewer`

> Universal server, API, and database defaults so new app/web projects inherit production-ready structure automatically without re-prompting.

## Default Architecture & Invariants
1. **Layered Boundaries:** Keep HTTP/route handlers thin (parse, validate, authorize, invoke service, map response). Business rules live in pure service modules; queries live in repository/data modules.
2. **Schema & Input Validation at the Edge:** Validate every incoming request payload, query param, and webhook signature against explicit schemas before touching the database. Reject unknown/unexpected fields on sensitive mutations.
3. **Database & Persistence Defaults:**
   - Always include `id`, `created_at`, and `updated_at` (UTC timestamps) on core domain entities; use soft-delete (`deleted_at`) or audit logs where user recovery or traceability matters.
   - Index foreign keys and frequent filter/sort columns upfront; avoid N+1 query loops by fetching batched relations.
   - Wrap multi-step state transitions in explicit database transactions; make webhook/job handlers idempotent via unique idempotency keys.
   - Follow [[Rule - Database Migration Safety]] for all schema changes.
4. **API & Resilience Defaults:**
   - Return structured errors via [[Pattern - API Error Envelope]].
   - Include a lightweight `/health` (or `/healthz`) check verifying app + DB reachability without leaking secrets.
   - Apply timeouts on all outbound HTTP/SDK calls, bounded retries with jitter only on idempotent reads/safe operations, and rate limits on auth/public mutation endpoints.
5. **Storage & File Uploads:**
   - Validate MIME type, magic bytes, and byte-size caps server-side; generate random storage keys rather than trusting user-supplied filenames.

## Why It Exists
Eliminates boilerplate drift across projects and ensures security, error consistency, migrations, and observability are built in from day one.

## Linked
- [[02 Planet - Engineering]]
- [[Rule - Database Migration Safety]]
- [[Rule - Auth and Secrets Hygiene]]
- [[Pattern - API Error Envelope]]
