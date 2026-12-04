---
type: playbook
planet: "[[04 Planet - Product & UX]]"
read_by:
  - designer
  - builder
  - reviewer
status: active
tags:
  - playbook
  - ui
  - polish
  - accessibility
updated: 2026-12-04
---

# Playbook — High-Craft UI and Feedback Polish

**Planet:** [[04 Planet - Product & UX]]  
**Read By:** `Designer`, `Builder`, `Reviewer`

> Bridges [[03 Planet - Design & Galleries]] visual teardowns with concrete UI implementation standards.

## Rules for High-Craft Interfaces
1. **Zero Reading Tax:** Lead with visual weight, icons, and scannable status pills (`Passed`, `Warning`, `Blocked`) before paragraph text.
2. **One Primary Focal Action per View:** Make the main CTA unmistakable via contrast, size, and placement; demote secondary tools into quiet outlines or menus.
3. **Consistent Design Tokens & Crisp Assets:**
   - Pull spacing, palette, typography, and radii from centralized tokens (`theme_tokens.py` / CSS variables) rather than arbitrary hex/px values.
   - Use crisp vector SVGs or properly scaled assets — never blurry bitmaps or inconsistent raw unicode emojis in professional toolbars.
4. **Responsive & DPI-Safe Geometry:** Design containers to survive 125%–200% Windows DPI scaling and narrow mobile/split panes without text clipping or overflowing cards.
5. **Explicit All-State Coverage:** Every interactive flow must implement and style **Loading** (progress/skeleton), **Empty** (guided action), **Error** (clear cause + retry/fix per [[Pattern - API Error Envelope]]), and **Success** (confirmation + next step) states.

## Why It Exists
AI-generated UIs look generic when spacing, feedback states, and focal hierarchy are left unspecified. Concrete UI rules plus annotated galleries produce cohesive, shippable interfaces.

## Linked
- [[04 Planet - Product & UX]]
- [[Gallery - Visual Breakdown Guide]]
- [[Gallery - Reference Pack Workflow]]
- [[Pattern - API Error Envelope]]
