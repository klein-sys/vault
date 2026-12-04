---
type: gallery
planet: "[[03 Planet - Design & Galleries]]"
read_by:
  - designer
  - builder
  - lead
status: active
tags:
  - gallery
  - workflow
  - references
  - ui
updated: 2026-12-04
---

# Gallery — Reference Pack Workflow

**Planet:** [[03 Planet - Design & Galleries]]  
**Read By:** `Designer`, `Builder`, `Lead`

> Implements the visual-reference strategy from [[2026-12-04 - Brain Architecture From Video]] and [[2026-12-04 - Applying Vault Density and Stack Defaults]] without turning `Assets/` into an unindexed screenshot dump.

## How to Organize `Assets/` Packs
Store curated UI, dashboard, HUD, and layout screenshots under `03-Design-And-Galleries/Assets/` grouped by **UI pattern** (not random dates):

```text
03-Design-And-Galleries/Assets/
├── Desktop-Workstations/   # Sidebars, inspectors, terminal panes, status cards
├── Onboarding-First5Min/   # Hero screens, empty states, 1-click wizards
├── Progression-And-HUD/    # Badges, rarity pills, modals, reward popups
└── Data-And-Tables/        # Logs, matrices, filters, detail drawers
```

## Pairing Every Pack With a Gallery Note
1. Create a matching `Gallery - <Pack Name>.md` note using [[Template - Visual Gallery]].
2. Embed each image (`![[Assets/Desktop-Workstations/example.png]]`) and fill out all four fields:
   - **Shows:** Focal point, exact layout grid, color accents, and button copy.
   - **Why it works:** The UX psychology (e.g., *color-coded status pills prevent scanning errors*).
   - **Avoid:** Elements that clash with your brand, DPI constraints, or accessibility.
   - **Linked:** Connect to the relevant rule or project orbit (e.g., [[Playbook - High-Craft UI and Feedback Polish]]).
3. **Target Density:** Aim for 5–15 high-signal annotated screens per pack rather than 500 unannotated screenshots so Antigravity can match your exact design taste in one pass.

## Why It Exists
Raw images alone cause AI agents to copy irrelevant clutter; structured packs teach both aesthetics and intent.

## Linked
- [[03 Planet - Design & Galleries]]
- [[Gallery - Visual Breakdown Guide]]
- [[Playbook - High-Craft UI and Feedback Polish]]
- [[2026-12-04 - Applying Vault Density and Stack Defaults]]
