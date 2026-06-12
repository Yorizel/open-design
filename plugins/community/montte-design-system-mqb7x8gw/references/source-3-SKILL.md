---
name: montte-design-system
description: Brazilian operational/billing dashboard design system (Montte). Use when generating any Montte surface — dashboards, tables, forms, sidebars, landing blocks, or Montte AI chat — to apply the real tokens (Verde Operação accent, Sora/Lora type, low-depth elevation, light + functional dark mode) and pt-BR operational voice instead of generic defaults.
user-invocable: true
---

# Montte Design System — Skill

Apply the Montte product's visual system to any new artifact. Montte is the billing/recurrence layer
for Brazilian SaaS: an operational dashboard + Montte AI, contained and utilitarian, with one green
accent reserved for action.

## What's inside

- `DESIGN.md` — canonical rules (context, color, type, spacing/elevation, layout, components, motion,
  voice, anti-patterns).
- `colors_and_type.css` — reusable token layer: light `:root` + `.dark`. Sora is bound via local
  `@font-face` (`fonts/Sora-VariableFont_wght.ttf`); Lora loads via Google Fonts `@import`.
- `preview/` — 10 focused review cards (colors, themes, spacing, radius, shadows, buttons, inputs,
  brand assets) listed in README's Preview Manifest.
- `source_examples/` — real Montte source (`packages-ui/` primitives, chat/settings layouts, blocks).
- `ui_kits/app/` — runnable Montte AI workspace (React + tokens) composing Sidebar, ThreadList,
  ChatArea, MessageBubble, InputBar.
- `assets/` + `build/` — preserved brand files (logo.png, favicon.svg, mark).
- `PROVENANCE.md` — source → token/asset/component traceability.

## Source context

Extracted from `github.com/Montte-erp/montte-nx` (read via `git-clone`) + local
`/home/yorizel/Documents/montte-nx` + uploaded brand docs (`globals.css`, `DESIGN.md`, `PRODUCT.md`,
`AGENTS.md`). Stack: Nx monorepo, Bun, TanStack Start, oRPC, Drizzle, PostgreSQL. Product language is
pt-BR. Tags are always **Centro de Custo**; the assistant is **Montte AI**.

## When to use

- Building any Montte dashboard, table, filter, form, sheet, sidebar, or settings surface.
- Designing Montte AI chat / assistant surfaces bound to product data.
- Producing a Montte landing block or marketing page (Lora allowed here).
- Any time you'd otherwise invent colors, fonts, or spacing for a Montte-flavored product.

## How to use

1. Read `README.md` for product context + package map.
2. Read `DESIGN.md` for the rules, then bind `colors_and_type.css` (`:root` + `.dark`).
3. Open `preview/` cards to see the tokens rendered; treat them as visual truth.
4. Reuse component shapes from `source_examples/` and composition from `ui_kits/app/`.
5. Check `assets/` + `build/` for the real logo/mark; reference them, don't redraw.
6. Validate against `DESIGN.md §9` anti-patterns before shipping.

Read order for agents: `README.md` → `DESIGN.md` → `colors_and_type.css` → `preview/` →
`source_examples/` → `assets/` + `build/` → `ui_kits/app/`.

## Design system highlights

- **Color.** Cool low-chroma neutrals + one Verde Operação accent `oklch(0.7227 0.192 149.5793)`
  (Verde Noturno in dark). One Operational Accent Rule + Money Status Rule (never color alone).
- **Type.** Sora for all UI (display→label, compact scale, contrast by weight); Lora serif for
  landing/editorial only; mono + tabular-nums for money/keys.
- **Spacing & elevation.** Base 0.25rem, app `p-4` / card `p-6`; radius from `0.8rem`; flat-first,
  low-depth shadows for overlap/hover/sheets only.
- **Layout.** Sidebar layer + rounded content; right context panel (not a modal); Montte AI thread
  rail + centered column; dense-but-legible tables with URL-persisted filters.
- **Motion.** 150–250ms, state-communicating, `prefers-reduced-motion` respected, always-visible 3px
  focus ring.
- **Voice.** pt-BR, operational, direct; **Centro de Custo**, **Montte AI**; no startup hype.
