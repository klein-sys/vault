---
type: playbook
planet: "[[05 Planet - AI & Automation]]"
read_by:
  - lead
  - architect
  - builder
  - reviewer
status: active
tags:
  - playbook
  - ai
  - vault
  - automation
updated: 2026-12-04
---

# Playbook — AI Vault Population and Maintenance

**Planet:** [[05 Planet - AI & Automation]]  
**Read By:** `All Agents`

> Applies the *"let your AI research and build your vault"* pattern from [[2026-12-04 - Applying Vault Density and Stack Defaults]] while keeping context tight and clean.

## How to Grow the Vault With Antigravity
1. **Seed Stack Defaults On Demand:** When adopting a new framework or runtime (e.g., FastAPI, Next.js, Roblox Luau, Flutter), ask Antigravity to research official docs/best practices and write a concise `Stack - <Tech> Defaults.md` in [[02 Planet - Engineering]].
2. **Teardown Visuals Together:** Paste or drop screenshots into `03-Design-And-Galleries/Assets/` and ask Antigravity to generate the `Shows / Why it works / Avoid / Linked` gallery teardown via [[Template - Visual Gallery]].
3. **Keep Cross-Project Access Global:** The global `solar-brain` skill (`~/.gemini/config/skills/solar-brain/SKILL.md`) lets any workspace consult this vault via progressive disclosure without pasting vault files into chat.

## Hygiene Rules (Preventing Vault Rot)
1. **Atomic Notes Only:** Keep each `Rule`, `Pattern`, or `Playbook` focused on one topic (~30–120 lines) so just-in-time reads stay fast and cheap.
2. **Never Orphan or Duplicate:** Every note requires YAML frontmatter (`type`, `planet`, `tags`), a `[[wikilink]]` from its Planet hub, and a unique filename.
3. **Promote Repeatable Stars, Merge Duplicate Lessons:**
   - When a spark in [[07 Planet - Stars & Ideas]] proves useful across 2+ tasks, promote it into a `Rule` or `Stack` note.
   - When similar bugs recur in [[06 Planet - Lessons]], distill them into one concrete rule in [[02 Planet - Engineering]] or [[04 Planet - Product & UX]].

## Why It Exists
Unchecked AI-generated notes turn a knowledge base into noisy bloat; disciplined atomic capture makes the brain sharper and cheaper in tokens over time.

## Linked
- [[05 Planet - AI & Automation]]
- [[Rule - Just-In-Time Brain Retrieval]]
- [[Agent Routing]]
- [[2026-12-04 - Applying Vault Density and Stack Defaults]]
