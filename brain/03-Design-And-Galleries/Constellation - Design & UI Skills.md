---
type: constellation
planet: "[[03 Planet - Design & Galleries]]"
inventory: "[[Skills Inventory]]"
tags:
  - constellation
  - skills
  - design
updated: 2026-12-04
---

# Constellation — Design & UI Skills

**Orbiting Planet:** [[03 Planet - Design & Galleries]]  
**Master Index:** [[Skills Inventory]]
**Cross-Links:** [[04 Planet - Product & UX]], [[05 Planet - AI & Automation]]

Interactive UI canvases, browser visual QA, generative UI widgets, and UI panel navigation orbiting Design & Galleries.

## Stars in This Constellation (5)

- [[skills/ecc/ui-canvas/ui-canvas|ui-canvas]] (`ecc`) — Preview a UI component mockup in a local browser canvas where the human directly edits it (move, resize, edit text, delete, restyle), switches mobile/desktop/custom viewports, tests it, chats with you, and clicks Save and Finish. You then turn the exported edited markup into the production component. Use before committing or rebuilding a feature just to check a visual change.
- [[skills/ecc/plan-canvas/plan-canvas|plan-canvas]] (`ecc`) — Open plans and HTML artifacts in a local browser canvas where the human annotates elements, chats, and approves or requests changes without leaving the page. Use when presenting a plan for review, or when feedback like "move this, change that" is easier pointed at than typed.
- [[skills/ecc/browser-qa/browser-qa|browser-qa]] (`ecc`) — Run automated post-deploy UI verification with a browser automation MCP (claude-in-chrome, Playwright, or Puppeteer): console-error and Core Web Vitals smoke checks, form and auth-flow interaction tests, screenshot visual regression across three breakpoints, and axe-core accessibility audits ending in a SHIP / DO-NOT-SHIP verdict. Use when testing a deployed feature on staging or preview, before shipping frontend changes, reviewing a frontend PR, or checking responsive layout and accessibility.
- [[skills/builtin/generative_ui/generative_ui|generative_ui]] (`builtin`) — How to render rich interactive HTML widgets inline in the chat or as standalone artifacts. Use this skill when you want to show the user diagrams, data visualizations, interactive controls, educational walkthroughs, or any rich visual content beyond plain text and markdown.
- [[skills/builtin/ui-plugin-navigation/ui-plugin-navigation|ui-plugin-navigation]] (`builtin`) — Discover UI plugin panels relevant to the current task and surface a one-click pill in chat to open (toggle) them in the side pane. Use when a running UI plugin's panel would help with what the user is doing, or right after the user enables a new UI plugin pane and a shortcut to open it is handy.
