---
name: web-clone
description: Use when the user gives a base app/website idea, wants to clone an existing website or app, or provides screenshots/images of a site to recreate (e.g. "saya ingin membuat website voice recording", "clone website ini", "recreate this site from the screenshot") and it needs to become a refined idea, structured blueprint, per-tool prompts, and a chain of commands BEFORE any code is written.
---

# web-clone — Idea → Blueprint → Chain of Commands

## Overview
Turn a one-line idea, a reference URL, or a stack of screenshots into a complete build blueprint using free tools, then execute a known-good chain of commands. Never start coding from a raw idea — blueprint first, confirmation, then build.

## Toolbox (all free)
| Tool | Role | Feed it |
|------|------|---------|
| Google AI Studio (Gemini) | Research & reverse-engineering: analyze reference-app screenshots/URL, extract feature list & flows, generate copy | Screenshots or URL of the site to clone |
| Google Stitch | Generate UI screens from a text prompt or reference image; export HTML/CSS or to Figma | Design prompt from Phase 2, and/or reference screenshot |
| Figma (free) | Refine Stitch export, lock colors/spacing, screenshot each screen | Stitch export |
| Claude Code | Plan, build, test, review, deploy | Blueprint + `design/` screenshots |

Optional Claude Code plugins that strengthen the chain (skip any you don't have — the blueprint alone is enough): **ecc** (`/ecc:plan`, `/ecc:plan-prd`, `/ecc:feature-dev`, `/ecc:orch-build-mvp`), **superpowers** (brainstorming, TDD), **ui-ux-pro-max** (style/palette/font intelligence), **frontend-design**, **vercel** (deploy).

## Workflow

### Phase 1 — Extract (one round of questions, max 4)
Infer everything possible from the request first. Only ask what is still missing from:
1. **Output target**: website / mobile app / desktop / API — decides the stack
2. **Reference site** to clone (name/URL/screenshots) + which 3 features are core
3. **Users & scale**: just me / small group / public
4. **Design vibe**: match the clone / minimal / playful / premium

Skip any question whose answer is obvious from the request. **Never ask about tech stack** — decide it in Phase 2 and state the reasoning.

### Phase 1b — Clone from image (screenshot-only path)
When the input is screenshots/images (no site name or URL):
1. Save the images to `reference/` in the project folder.
2. Claude Code **reads them directly** (the Read tool handles PNG/JPG — do not route to AI Studio first) and extracts into the design spec: layout grid, component inventory, color palette as hex, closest Google Fonts match, spacing scale.
3. Ask only what an image cannot show: interactions/flows behind the screens, data source/backend, copy exactly vs improve.
4. Stitch: attach the same screenshot as image reference + a "recreate this screen, then …" prompt.
5. AI Studio only when there are many screens/flows to inventory (long-context multimodal); one or two screenshots never need it.

No image AND no reference site at all? Still fine: skip the AI Studio research step entirely — design the spec from the product type and build the blueprint from the refined idea alone.

### Phase 2 — Decide (reason, don't ask)
- **Stack defaults** (override only with a stated reason):
  website → Next.js + Tailwind, deploy Vercel · simple static → plain HTML/CSS/JS · mobile → Flutter · desktop → Tauri · script/tool → Python
- **Design**: derive style/palette/fonts from the reference (or product type when there is none); use `ui-ux-pro-max` / `frontend-design` if installed.
- **MVP scope**: max 3 core features in the first slice.

### Phase 3 — Blueprint (the deliverable)
Write `blueprint.md` in the project folder with exactly these sections:
1. **Refined idea** — one paragraph, sharper than the original request
2. **MVP scope** — 3 core features + explicit non-goals
3. **Stack & output type** — with one-line reasons
4. **Design spec** — style, palette, fonts, key screens list
5. **Prompt pack** — ready-to-paste, one per tool:
   - *AI Studio*: analyze reference site → feature/flow inventory (attach screenshots)
   - *Stitch*: one prompt per key screen (platform, style, mood, components)
   - *Claude Code*: build prompt referencing this blueprint + `design/` exports
6. **Context pack** — everything the user must collect before building (screenshots, Stitch/Figma exports, API keys, sample data) and the folder each item goes in
7. **Harness plan** — CLAUDE.md contents for the new project, skills/agents to chain, review gates
8. **Procedure** — numbered steps for the user with exact commands (see Phase 4)

### Phase 4 — Chain of commands (goes into blueprint §8)
Standard chain; adapt per project and per installed plugins:
1. AI Studio → run research prompt → save result as `research.md`
2. Stitch → run screen prompts → export → refine in Figma → screenshot each screen into `design/`
3. Claude Code → plan from the blueprint (`/ecc:plan-prd` or `/ecc:plan` if installed, otherwise a plain planning prompt) → wait for CONFIRM
4. Build → `/ecc:orch-build-mvp` or `/ecc:feature-dev` per feature (or plain build prompts)
5. After each feature → verify it runs end-to-end; before commit → code review
6. Web output → deploy (e.g. `/vercel:deploy`, then production when approved)
7. Close → update the project CLAUDE.md with learnings

## Rules
- **Blueprint before code. Always.** Show the blueprint and wait for explicit confirmation before executing the chain.
- Every prompt in the prompt pack must be **self-contained** — paste-able into the target tool with zero edits, all details filled in from the blueprint.
- Reply in the language the user used; keep code, prompts, and the blueprint in English.
- Only clone sites you have the right to recreate — respect copyright, trademarks, and brand assets; recreate structure and function, not someone else's logo, name, or proprietary content.

## Common mistakes
- Asking the user to choose a stack → decide it, state why, let them veto.
- Prompt pack with placeholders ("describe your app here") → fill everything in.
- Skipping the context pack → the build stalls later waiting for assets.
- Building all features at once → MVP slice first, then iterate per feature.
- Routing screenshots to AI Studio when Claude Code can read them directly → read the images, extract the design spec yourself.
