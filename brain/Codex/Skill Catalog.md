---
type: catalog
planet: "[[05 Planet - AI & Automation]]"
tags: [catalog, vault-audit]
updated: 2026-12-04
---

# Codex Skill Catalog

[[05 Planet - AI & Automation]]

This inventory is based on readable fingerprints from user, system, installed plugin, app cache, and project scopes. Versions label the observed package. The current session must confirm a skill can run. Descriptions carry the scope and any visible trigger clues. See the upstream package for prerequisites.

- [project-kickoff](Skills/project-kickoff/SKILL.md) — Vault-owned, source included.
- [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills)
- [Skill routing](Skill%20Routing.md)

- [Licensed exports and checks](Exports.md)

## Observed use

Skill Creator was used to author the kickoff skill. The kickoff skill was loaded directly for the sample. Historical chat-specific usage is included in the local edition.

## Inventory

| Skill | Source | Version | Discovery evidence | Export | Scope |
| --- | --- | --- | --- | --- | --- |
| access-protected-vercel-deployment | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Access and test Vercel deployments protected by Vercel Authentication, SSO, or Deployment Protection. Use when curl, agent-browser,… |
| agentbuff-presentation | Codex user | — | User | [Snapshot](Exports/agentbuff-presentation/SKILL.md) | Create stunning presentations and deliver them in any format — an interactive HTML deck, PDF, PNG/JPG images, or PPTX (PowerPoint) — with… |
| ai-gateway | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel AI Gateway guidance for setup, model discovery, authentication, routing, fallbacks, virtual models, evaluation models, BYOK,… |
| ai-sdk | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel AI SDK expert guidance. Use when building AI-powered features — chat interfaces, text generation, structured output, tool calling,… |
| artifact-template-analytics-dashboard | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Analytics Dashboard template and its retained reference file. Use when the user selects or names Analytics… |
| artifact-template-business-review | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Business Review template and its retained reference file. Use when the user selects or names Business… |
| artifact-template-design-report | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Design Report template and its retained reference file. Use when the user selects or names Design Report.… |
| artifact-template-experiment-analysis | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Experiment Analysis template and its retained reference file. Use when the user selects or names Experiment… |
| artifact-template-financial-budget | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Financial Budget template and its retained reference file. Use when the user selects or names Financial… |
| artifact-template-investment-committee-memo | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Investment Committee Memo template and its retained reference file. Use when the user selects or names… |
| artifact-template-legal-memorandum | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Legal Memorandum template and its retained reference file. Use when the user selects or names Legal Memorandum.… |
| artifact-template-market-trends-report | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Market Trends Report template and its retained reference file. Use when the user selects or names Market… |
| artifact-template-minimal-letterhead | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Minimal Letterhead template and its retained reference file. Use when the user selects or names Minimal… |
| artifact-template-operating-calendar | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Operating Calendar template and its retained reference file. Use when the user selects or names Operating… |
| artifact-template-operating-review | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Operating Review template and its retained reference file. Use when the user selects or names Operating… |
| artifact-template-project-kickoff | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Project Kickoff template and its retained reference file. Use when the user selects or names Project… |
| artifact-template-project-tracker | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Project Tracker template and its retained reference file. Use when the user selects or names Project… |
| artifact-template-sales-pipeline | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Sales Pipeline template and its retained reference file. Use when the user selects or names Sales Pipeline.… |
| artifact-template-simple-dark-mode | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Simple Dark Mode template and its retained reference file. Use when the user selects or names Simple Dark… |
| artifact-template-simple-light-mode | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Simple Light Mode template and its retained reference file. Use when the user selects or names Simple Light… |
| artifact-template-strategy-memorandum | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the Strategy Memorandum template and its retained reference file. Use when the user selects or names Strategy… |
| artifact-template-system-design | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a document using the System Design template and its retained reference file. Use when the user selects or names System Design.… |
| artifact-template-team-alignment | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a presentation using the Team Alignment template and its retained reference file. Use when the user selects or names Team Alignment.… |
| artifact-template-three-statement-forecast | openai-templates@openai-curated-remote | 0.1.1 | Cache only | Catalog only | Create a spreadsheet using the Three-Statement Forecast template and its retained reference file. Use when the user selects or names… |
| auth | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Authentication integration guidance — Clerk (native Vercel Marketplace), Better Auth, Descope, and Auth0 setup for Next.js applications,… |
| bootstrap | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Project bootstrapping orchestrator for repos that depend on Vercel-linked resources (databases, auth, and managed integrations). Use when… |
| build-agents | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Default guidance for building AI agents. Use for generic requests to build, create, scaffold, design, architect, or implement an AI agent,… |
| canva-agent-guide | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Start here for any Canva task. Explains how to discover the Canva MCP tools and skills available in the current session, which tool to use… |
| canva-autofill | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Populate Canva Brand Templates (or existing Canva designs) with structured data through the Canva MCP autofill flow - find a template with… |
| canva-brand-check | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Check a Canva design against a brand kit and report where it diverges — off-palette colors, non-brand fonts, logo misuse, and off-tone… |
| canva-bulk-create | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Bulk-create Canva designs from tabular data using a brand template with autofill fields, producing one design per row. Use when users say… |
| canva-cli | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Use the Canva CLI (canva api) for Canva REST API workflows with |
| canva-create-flyer | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Create a new single-page flyer in Canva from a brief. Collects the facts the flyer must carry, settles paper size and brand starting point,… |
| canva-design-feedback | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Read a Canva design and return structured, actionable design feedback — visual hierarchy, copy/messaging, layout & spacing, consistency,… |
| canva-edit-design | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Make edits to an existing Canva design — change or fix text, replace/insert/delete images and videos, reformat text (size, weight, style,… |
| canva-implement-feedback | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Implement reviewer feedback on a Canva design. Reads all comment threads, synthesises what reviewers want, makes the clear-cut changes… |
| canva-instagram-post | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Create editable Instagram posts, Stories and carousels in Canva, or build a coordinated social media campaign from a design, website,… |
| canva-product-ad | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Create an editable ecommerce product ad in Canva from the user's own product image. Takes product details from a message, a CSV or… |
| canva-resize-for-social-media | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Resize existing Canva artwork for TikTok, Instagram, LinkedIn, Facebook, YouTube, Pinterest, X or custom dimensions. Use when users ask for… |
| canva-social-media-campaign | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Create a coordinated, editable Instagram campaign in Canva from user-provided brand references, public websites, images or existing… |
| canva-thumbnail-maker | canva@openai-curated-remote | 17.0.4 | Active app surface | Catalog only | Create editable Canva YouTube thumbnails from a user's video or stills. When browser tools are available, research top thumbnails from the… |
| cdn-caching | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Debug Vercel CDN caching — cache hit rate, stale content, revalidation behavior, ISR + PPR, per-request cache reasons (cacheReason) and PPR… |
| chat-sdk | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Chat SDK expert guidance. Use when building multi-platform chat bots — Slack, Telegram, Microsoft Teams, Discord, Google Chat,… |
| cloud-desktop | cloud-environment@openai-curated-remote | 0.2.6 | Active app surface | Catalog only | Open an app in shared Chrome, test a user flow, inspect a Linux window, capture the screen, or hand control to the user. Diagnose missing… |
| cloud-environment-runtime | cloud-environment@openai-curated-remote | 0.2.6 | Active app surface | Catalog only | Use when a task needs guidance on denied GitHub pushes, workspace files, tools, setup, SSH, network access, or service previews on a… |
| computer-use | computer-use@openai-bundled | 26.1120.50957 | Installed plugin | Catalog only | Control Windows apps from ChatGPT |
| create-a-backend | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Backend architecture guidance. Use when planning, building, or migrating an API or backend; choosing between Functions, Services,… |
| create-pet | work-pets@openai-curated-remote | 0.1.6 | Active app surface | Catalog only | Create, repair, validate, preview, upload, or activate an animated v2 pet in ChatGPT Work mode from a character idea, brand cue, or… |
| create-plugin | plugin-creator@openai-curated-remote | 0.1.28 | Active app surface | Catalog only | Create local or cloud plugins. Use when the user asks to build an app, tool, integration, or plugin within ChatGPT or Codex, not a… |
| create-statusline | Codex system | — | System | Catalog only | Build and enable a custom MCP statusline for the Codex CLI. Use when someone wants a provider that displays information in the terminal… |
| custom-metrics | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Emit and query Vercel Custom Metrics. Use when instrumenting application or business measurements in Vercel Functions, using metric() from… |
| deployments-cicd | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel deployment and CI/CD expert guidance. Use when deploying, promoting, rolling back, inspecting deployments, building with --prebuilt,… |
| documents | documents@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Create, edit, redline, and comment on .docx, Word, and Google Docs-targeted document artifacts inside the container, with a strict… |
| domains | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Search, register, connect, transfer, and renew domain names on Vercel using the CLI or Domains Registrar API. Use for domain availability… |
| env-vars | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel environment variable expert guidance. Use when working with .env files, vercel env commands, Secret or Config variable types, OIDC… |
| eve | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | eve framework guidance for durable AI agents and agent-powered applications. Use when creating, editing, or debugging an eve project, when… |
| excel-live-control | spreadsheets@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Control an open or active Microsoft Excel workbook through the ChatGPT add-in or connected session. Use when the user tags the Microsoft… |
| figma-3d-transforms | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Add or edit 3D transforms — depth, perspective, z-axis rotation, tilt, isometric, and parallax looks that flat 2D rotation cannot express.… |
| figma-code-connect | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Creates and maintains Figma Code Connect template files that map Figma components to code snippets. Use when the user mentions Code… |
| figma-code-workflows | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Import existing local projects, HTML files, or GitHub repos into Figma as editable Design layers, runnable Code Layers, or standalone… |
| figma-create-new-file | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Always use this skill when the user wants to create a new Figma Design, FigJam, or Slides file. You MUST invoke this skill BEFORE every… |
| figma-design-to-code | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | MANDATORY prerequisite — you MUST invoke this skill BEFORE calling the get_design_context Figma MCP tool. You MUST trigger this skill… |
| figma-generate-design | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layout into Figma.… |
| figma-generate-diagram | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | MANDATORY prerequisite — load this skill BEFORE every generate_diagram tool call. NEVER call generate_diagram directly without loading this… |
| figma-generate-library | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Build or update a professional-grade design system in Figma from a codebase. Use when the user wants to create variables/tokens, build… |
| figma-generative-plugins | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | MANDATORY prerequisite — load this skill before calling create_generative_plugin or update_generative_plugin. Use when the user asks to… |
| figma-implement-motion | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion from a Figma design —… |
| figma-shaders | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | MANDATORY prerequisite — load this skill before calling create_shader or update_shader. Use when the user asks to create, author, change,… |
| figma-spec | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | This skill is required to create, read, edit, review, or comment on Figma specs. You must read it when working on a PRD, brief, RFC or any… |
| figma-swiftui | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | SwiftUI ↔ Figma translation. Use whenever the user mentions Swift, SwiftUI, iOS, iPhone, or iPad — in EITHER direction — translating a… |
| figma-use | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | MANDATORY prerequisite — you MUST invoke this skill BEFORE every use_figma tool call. NEVER call use_figma directly without loading this… |
| figma-use-figjam | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Use this skill to create, edit, or inspect a FigJam board. It covers working with board content, managing pages, and adding, replacing, or… |
| figma-use-motion | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Motion / animation context for the use_figma MCP tool — animating Figma nodes via manual keyframes, animation styles, easing, and timeline… |
| figma-use-slides | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Use this skill to create, edit, or inspect a Figma Slides deck. It covers building decks from scratch or from existing Design frames,… |
| figma-weave-workflows | figma@openai-curated-remote | 25.0.0 | Active app surface | Catalog only | Use BEFORE building, editing or wiring up a Figma Weave workflow graph or AI pipeline with the weave_ MCP tools. Carries the DAG,… |
| find-skills | Agent user | — | User | [Snapshot](Exports/find-skills/SKILL.md) | Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that… |
| flags-sdk | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Set up and use feature flags and A/B tests with the Flags SDK (flags npm package) and Vercel Flags. Use when installing or configuring the… |
| imagegen | Codex system | — | System | Catalog only | Generate or edit raster images when the task benefits from AI-created bitmap visuals such as photos, illustrations, textures, sprites,… |
| is-agentic | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Score how ready a website, domain, or public MCP endpoint is for AI agents using Is Agentic, and read or act on the resulting report. Use… |
| knowledge-update | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Corrects outdated LLM knowledge about the Vercel platform and introduces new products. Injected at session start. |
| maintain-space | pages@openai-curated-remote | 0.1.42 | Active app surface | Catalog only | Keep existing ChatGPT Pages or a Space current from new evidence, including scheduled Page upkeep and hosted Auto update runs. For a direct… |
| manage-schedules | pages@openai-curated-remote | 0.1.42 | Active app surface | Catalog only | Review a ChatGPT Space page and its schedules, recommend useful recurring work, and create, update, or remove scheduled automations. |
| marketplace | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Marketplace expert guidance — discovering, installing, and managing third-party integrations via the vercel integration CLI. Use… |
| microfrontends | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Guide for building, configuring, and deploying microfrontends on Vercel. Use this skill when the user mentions microfrontends, multi-zones,… |
| openai-docs | Codex system | — | System | Catalog only | API first-timers, Codex/Work Q&A. If the user already has an OpenAI API integration, skip this skill for API questions and use the… |
| organize-space | pages@openai-curated-remote | 0.1.42 | Active app surface | Catalog only | Organize existing ChatGPT Pages and Space structure when the user requests changes to that structure. Do not use for ordinary chat drafts… |
| page-comments | pages@openai-curated-remote | 0.1.42 | Active app surface | Catalog only | Use for tasks sent from a Page comment or requests to reply to an existing discussion on a text Page, slide or workbook. Answer in the… |
| pdf | pdf@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Read, create, inspect, render, and verify PDF files where visual layout matters, including fillable AcroForms. Use Poppler rendering plus… |
| pets | work-pets@openai-curated-remote | 0.1.6 | Active app surface | Catalog only | List, inspect, select, download, or delete animated pets in ChatGPT Work mode. Use for an explicit pet in ChatGPT or established ChatGPT… |
| plugin-management | plugin-management@openai-curated-remote | 0.1.0 | Active app surface | Catalog only | Discover and suggest relevant plugins, inspect app permissions and dependencies, and manage plugin connections or removal. Use when the… |
| ppt-master | Codex user | — | User | [Snapshot](Exports/ppt-master/SKILL.md) | See the source documentation for scope and prerequisites. |
| prepare-plugin-submission | plugin-creator@openai-curated-remote | 0.1.28 | Active app surface | Catalog only | Guide a user through preparing an existing plugin for public submission, including review and publication metadata, listing, examples,… |
| Presentations | presentations@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Read, create or edit presentations. Default to Spaces; follow the routing rules for PowerPoint/PPT/PPTX, Google Slides, templates and… |
| presenton | Codex user | — | User | Catalog only | Skill for creating new PPTX, PDF, and PNG files with Presenton. Use this skill whenever a user asks for a PowerPoint, presentation, slide… |
| queues | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Queues guidance — durable topics with at-least-once delivery, independent consumer groups, retries, delays, and idempotency keys via… |
| react-best-practices | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | React best-practices reviewer for TSX files. Triggers after editing multiple TSX components to run a condensed quality checklist covering… |
| review-agent | Codex system | — | System | Catalog only | Perform a read-only, defect-first review of a specified code change and return every actionable finding. Use when another agent delegates… |
| routing-middleware | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Routing Middleware guidance — request interception before cache, rewrites, redirects, personalization. Works with any framework.… |
| runtime-cache | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Runtime Cache API guidance — ephemeral per-region key-value cache with tag-based invalidation. Shared across Functions, Routing… |
| sites | sites@openai-curated-remote | 1.2.2-relay | Active app surface | Catalog only | Use Sites when the user wants a website built for them (including a landing page, portfolio, dashboard, portal, tracker, hub, game, event… |
| sites-remix | sites@openai-curated-remote | 1.2.2-relay | Active app surface | Catalog only | Remix a Site built with the Sites plugin into a new Site. Use when the user has identified the source Site and asks to remix it. |
| skill-creator | Codex system | — | System | Catalog only | Create or update a Codex skill with appropriately scoped instructions and any needed supporting resources. |
| skill-installer | Codex system | — | System | Catalog only | Install Codex skills into $CODEX_HOME/skills from a curated list or a GitHub repo path. Use when a user asks to list installable skills,… |
| Spreadsheets | spreadsheets@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Use skill when user requests to create, modify, analyze, visualize, or work with spreadsheet files (.xlsx, .xls, .csv, .tsv) or Google… |
| template-creator | template-creator@openai-primary-runtime | 26.1123.11515 | Installed plugin | Catalog only | Create or update a reusable personal Codex artifact-template skill. Use when the user invokes $template-creator or asks in natural language… |
| update-pet | work-pets@openai-curated-remote | 0.1.6 | Active app surface | Catalog only | Inspect, validate, preview, repair, or update a custom pet in ChatGPT Work mode, including its name, description, or sprite sheet. Use for… |
| update-plugin | plugin-creator@openai-curated-remote | 0.1.28 | Active app surface | Catalog only | Inspect, edit, or extend custom plugins the user owns or has permission to edit. Use when the user asks to change a plugin's instructions,… |
| vercel-agent | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Agent guidance — dashboard and Slack chat, code review, production investigation, approved actions, and product installation. Use… |
| vercel-cli | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel CLI expert guidance. Use when deploying, managing environment variables, linking projects, viewing logs, querying metrics, managing… |
| vercel-connect | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Connect expert guidance for securely obtaining scoped credentials for third-party services on behalf of apps or users. Use when… |
| vercel-firewall | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Firewall expert guidance — automatic DDoS mitigation, the Vercel WAF (custom rules, IP blocking, managed rulesets, rate limiting),… |
| vercel-functions | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Functions expert guidance — Node.js/Bun/Python runtimes, Fluid Compute, long-duration (30 min) functions, large functions (5 GB… |
| vercel-sandbox | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Sandbox guidance — ephemeral Firecracker microVMs for running untrusted code safely. Supports AI agents, code generation, and… |
| vercel-services | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Configure and troubleshoot Vercel Services for multiple frontends and backends in one project. Use when composing a polyglot or… |
| vercel-storage | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel storage expert guidance — Blob, Global Config (formerly Edge Config), and Marketplace storage (Neon Postgres, Upstash Redis). Use… |
| verification | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Full-story verification — infers what the user is building, then verifies the complete flow end-to-end: browser → API → data → response.… |
| visualize | visualize@openai-bundled | 1.0.114 | Installed plugin | Catalog only | Create visualizations and interactive tools directly in conversation. Proactively use to show how something works; explore 'what happens… |
| visualize | visualize@openai-curated-remote | 1.0.109 | Active app surface | Catalog only | Create visualizations and interactive tools directly in conversation. Proactively use to show how something works; explore 'what happens… |
| workflow | vercel@openai-curated-remote | 0.54.1 | Active app surface | Catalog only | Vercel Workflow SDK expert guidance. Use when building durable workflows, long-running tasks, API routes or agents that need pause/resume,… |
| write-page | pages@openai-curated-remote | 0.1.42 | Active app surface | Catalog only | Create or edit requested Page/Space content, or use for prose you have already decided to save as a standalone Markdown file, only if the… |

<!-- github-repository-audit:start -->
## GitHub source catalog

The [GitHub Skill Inventory](GitHub%20Skill%20Inventory.md) compares repository copies with vault exports. Use it to find new versions and pinned sources. Use this catalog for earlier Codex installation and historical usage evidence.
<!-- github-repository-audit:end -->
