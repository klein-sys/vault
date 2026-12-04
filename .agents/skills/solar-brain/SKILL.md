---
name: solar-brain
description: >-
  Use this skill proactively across any workspace when consulting the shared Solar
  System Obsidian vault (C:\Users\JOHNSON\Downloads\brain\brain) for engineering
  defaults, design galleries, UX playbooks, project orbits, or past lessons before
  acting, or when capturing new lessons, ideas (stars), rules, or categories
  (planets) back into the vault.
---

# Solar Brain — Shared Knowledge Retrieval & Capture

Operates the shared Solar System Obsidian vault at `C:\Users\JOHNSON\Downloads\brain\brain` across **all** projects and repositories so every Antigravity session reuses proven rules, stack defaults, visual galleries, and past bug lessons without bloating context.

## Vault Layout

- **Root:** `C:\Users\JOHNSON\Downloads\brain\brain`
- **Sun (Core):** `00-Sun/00 Start Here.md`, `00-Sun/Global Rules.md`, `00-Sun/Agent Routing.md`
- **Planets (Categories):**
  - `01-Projects/01 Planet - Projects.md` — Active & past project orbits
  - `02-Engineering/02 Planet - Engineering.md` — Stack defaults, coding rules, checklists
  - `03-Design-And-Galleries/03 Planet - Design & Galleries.md` — Annotated UI/visual references (`Assets/` + `Shows / Why it works / Avoid`)
  - `04-Product-And-UX/04 Planet - Product & UX.md` — First-5-minutes, core loops, retention, viral hooks
  - `05-AI-And-Automation/05 Planet - AI & Automation.md` — Retrieval rules, vault maintenance, evals
  - `06-Lessons/06 Planet - Lessons.md` — Dated root-cause lessons and transferable rules
  - `07-Stars-And-Ideas/07 Planet - Stars & Ideas.md` — Sparks, snippets, tools, experiments
- **Templates:** `99-System/Templates/`

## Workflow

### 1. Orient & Retrieve (Just-In-Time, Before Planning or Coding)
1. **Never load the whole vault.** Read `00-Sun/00 Start Here.md`, `00-Sun/Global Rules.md`, and `00-Sun/Agent Routing.md` as needed to pick your role slice.
2. Read only the **1–3 matching Planet hubs** plus specific `Rule - *`, `Stack - *`, `Pattern - *`, `Playbook - *`, `Gallery - *`, `Project - *`, or recent `06-Lessons/` notes relevant to the active task.
3. For backend, database, or desktop architecture work, pull the matching `Stack - *` and `Rule - *` notes from `02-Engineering/` so defaults apply automatically without re-prompting.
4. For UI/UX or frontend work, inspect `03-Design-And-Galleries/` notes (and embedded images in `03-Design-And-Galleries/Assets/`) plus `04-Product-And-UX/` playbooks, paying close attention to `Shows`, `Why it works`, and `Avoid`.

### 2. Apply & Verify
1. Follow concrete thresholds, invariants, and checklists in the retrieved notes.
2. Verify code, UI, and tests against those rules before declaring completion (`Checklist - Pre-Ship Verification.md`).

### 3. Capture & Link Back (After Finishing or Learning Something New)
1. **New bug fix / gotcha / transferable insight:** Create `06-Lessons/YYYY-MM-DD - <Short Title>.md` following `99-System/Templates/Template - Lesson.md`, then add a bullet linking to it at the top of `06-Lessons/06 Planet - Lessons.md`.
2. **New UI/visual reference:** Drop screenshots into `03-Design-And-Galleries/Assets/` and annotate them via `99-System/Templates/Template - Visual Gallery.md` (`Shows`, `Why it works`, `Avoid`, `Linked`).
3. **Loose idea / tool / snippet:** Create `07-Stars-And-Ideas/Star - <Title>.md` following `99-System/Templates/Template - Star.md` and link it to relevant Planets.
4. **New category outgrowing Stars:** Create `<NN>-<Category>/<NN> Planet - <Category>.md` using `99-System/Templates/Template - Planet.md`, link it from `00-Sun/00 Start Here.md`, and add a color group in `.obsidian/graph.json`.
5. **Always commit & push to GitHub:** Whenever you update any file in `C:\Users\JOHNSON\Downloads\brain`, commit with a clear message and push to `origin main` (`https://github.com/klein-sys/vault.git`) using non-interactive flags (`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`) so it never hangs on missing auth.

## Validation
- Every new Markdown note must include YAML frontmatter (`type`, `planet`, `tags`, and `updated` or `date`) and at least one valid `[[wikilink]]` to an existing Planet or Sun note (no orphans).
- Link new notes from their parent Planet hub (`02 Planet - ...`, `06 Planet - ...`, etc.).
- Confirm no duplicate note filenames exist across the vault that would make `[[wikilinks]]` ambiguous.
