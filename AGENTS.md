---
description: Solar System shared project brain rules for reading, organizing, and updating the Obsidian vault in brain/.
---

# Solar System Brain — Workspace Rules

The `brain/` directory is an Obsidian vault structured as a **Solar System** shared across all projects:

- **The Sun (`brain/00-Sun/`)**: Central index (`00 Start Here.md`), `Global Rules.md`, and `Agent Routing.md`.
- **Planets (`brain/01-Projects/` – `brain/07-Stars-And-Ideas/`)**: Category hubs for Projects, Engineering, Design & Visual Galleries, Product & UX, AI & Automation, Lessons Log, and general Stars & Ideas.
- **Stars**: Individual notes (`Rule - *`, `Gallery - *`, `Project - *`, `Star - *`, dated lessons) orbiting one or more Planets.
- **Skills Satellite (`brain/Skills Inventory.md` & `brain/skills/`)**: Mirrored reference library of installed Antigravity/ECC/Drive skills orbiting Planet 05 (`05-AI-And-Automation/`).
- **Templates (`brain/99-System/Templates/`)**: Canonical note shapes.

## Mandatory Agent Protocol

1. **Just-in-time retrieval (never load the whole vault):**
   - Start by reading `brain/00-Sun/00 Start Here.md` (and `brain/00-Sun/Agent Routing.md` if choosing role context).
   - Follow only the 1–3 Planet hubs and specific `Rule`, `Gallery`, or `Lesson` notes relevant to the current task.
2. **Respect concrete rules & gallery reasoning:**
   - Apply active `Rule` notes matching your role (`read_by`) and `brain/00-Sun/Global Rules.md`.
   - When adding or reviewing UI references under `brain/03-Design-And-Galleries/`, always preserve the `Shows` / `Why it works` / `Avoid` / `Linked` breakdown format.
3. **No orphan notes:**
   - Every new note must include YAML frontmatter (`type`, `planet`, `tags`, `updated` or `date`) and at least one `[[wikilink]]` to a Planet hub (e.g., `[[02 Planet - Engineering]]`).
   - Use Obsidian templates in `brain/99-System/Templates/` as the schema for new notes.
4. **Close the loop with lessons:**
   - When resolving a non-obvious bug, discovering an important constraint, or establishing a new cross-project preference, add a dated lesson under `brain/06-Lessons/YYYY-MM-DD - <Title>.md` and link it in `brain/06-Lessons/06 Planet - Lessons.md`.
5. **Always commit and push vault updates:**
   - Whenever you add, edit, or delete files in this workspace (`C:\Users\JOHNSON\Downloads\brain`), commit cleanly and push to `origin main` (`https://github.com/klein-sys/vault.git`) before finishing (`Rule - Always Commit and Push Vault Updates`). Run `git push` non-interactively (`GIT_TERMINAL_PROMPT=0`, `GCM_INTERACTIVE=never`) so it fails fast instead of hanging if GitHub auth is missing.
