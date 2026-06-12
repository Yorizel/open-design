# Montte Design System

A reusable Open Design design-system package extracted from the **Montte** product
(`Montte-erp/montte-nx`). Use it to generate on-brand Montte surfaces — dashboards, tables, forms,
landing blocks, and Montte AI experiences — without re-deriving tokens or guessing the visual system.

> Workspace title: *linear like, good design Design System*. The inspected source proves the product
> is **Montte**; this package uses that name. See [`PROVENANCE.md`](./PROVENANCE.md).

---

## Product Overview

**Montte is the billing & recurrence layer missing from Brazilian SaaS** — subscription, metered
usage, invoicing and customer state in one operational product, so a founder doesn't assemble an ERP
on the side. Internal scope ruler: **Autumn + Rillet** (a dev-facing billing primitive where
`customers.state` aggregates subscription, usage, invoices and payment status, fused with a
founder/ops-facing financial-intelligence surface — auto-categorization, reconciliation, operational
dashboards). The product **provides** subscription and metered-usage billing, invoicing,
reconciliation, and an AI assistant, and **features** a token-driven theme with light + dark mode.
*(Source: `assets_PRODUCT.md`, `assets_AGENTS.md`.)*

**Primary UI surfaces** *(evidenced in `apps/web` + `packages/ui`)*:
- **Authenticated dashboard** — transactions, bank accounts, cards, categories, **Centros de Custo**,
  inbox, reports, settings, API keys.
- **Montte AI** — a chat assistant bound to real product data, permissions and actions
  (`chat-layout.tsx`: thread rail + centered conversation column).
- **Settings** — collapsible sidebar navigation, member invites, API-key creation, session details.
- **Landing** (Astro, `apps/landing`) — more expressive, but still shows concrete product.

**Core capabilities evidenced by source**: shared `@packages/ui` component library (button, input,
badge, card, sidebar, table, dialog, dropdown, tabs, money/number/password/search inputs), a
token-driven theme with light + functional dark mode (`tooling/css/src/styles/globals.css`), and a
pt-BR-native operational voice. Stack per `AGENTS.md`: Nx monorepo, Bun, TanStack Start (SSR), oRPC,
TanStack Query, Drizzle ORM, PostgreSQL/ParadeDB.

**Source references**
- GitHub repository: `https://github.com/Montte-erp/montte-nx` (read via `git-clone`).
- Local code folder: `/home/yorizel/Documents/montte-nx`.
- Uploaded brand docs: `globals.css`, `DESIGN.md`, `PRODUCT.md`, `AGENTS.md`.
- Captured evidence: `context/github/…`, `context/local-code/…`.

---

## Package contents

```
DESIGN.md              Canonical rules: context, color, type, spacing, layout, components, motion, voice, anti-patterns
colors_and_type.css    Reusable token layer (light + .dark); Sora via local @font-face, Lora via @import
README.md              This guide
SKILL.md               Agent-usable skill entry (frontmatter + reuse sections)
PROVENANCE.md          Source → token/asset/component traceability
assets/                Real brand files: logo.png, favicon.svg, landing-favicon.svg
build/                 Preserved runtime app icon (logo.png) + mark (icon.svg), original filenames
preview/               Focused review cards (see Preview Manifest)
source_examples/       High-signal original Montte source (packages-ui/*, app shell, blocks)
fonts/                 Real Sora variable font (Sora-VariableFont_wght.ttf) + README
ui_kits/app/           Runnable applied interface — Montte AI workspace (React + tokens)
context/               Intake evidence notes + file snapshots (do not edit)
```

> `fonts/` ships the real **Sora** variable font, bound in `colors_and_type.css` via `@font-face`
> so the package renders the brand typeface offline. **Lora** (serif) still loads from Google Fonts
> via `@import` — no local file was provided.

---

## Preview Manifest

Each card loads `../colors_and_type.css` and is reviewable in the **Design System** tab.

| Path | What to inspect | Demonstrates |
|------|-----------------|--------------|
| `preview/colors-primary.html` | Operational accent + brand colors | `--primary` (Verde Operação), Verde Noturno, `--secondary`, `--accent`, `--destructive`, `--income` |
| `preview/colors-theme-light.html` | Light surfaces, text, lines + sample card | `--background`, `--card`, `--muted`, `--foreground`, `--border`, primary button |
| `preview/colors-theme-dark.html` | Functional dark mode | `.dark` tokens, Verde Noturno primary, overlay shadow |
| `preview/typography-specimens.html` | Type ramp specimens | Sora display→label, mono tabular-nums, Lora serif (landing) |
| `preview/spacing-tokens.html` | Spacing rhythm | `--spacing` 0.25rem base, p-4 / p-6 usage |
| `preview/spacing-radius.html` | Corner radii | `--radius-sm/md/lg/xl` from `--radius: 0.8rem` |
| `preview/spacing-shadows.html` | Elevation vocabulary | `--shadow-xs/sm/md/2xl`, flat-first rule |
| `preview/components-buttons.html` | Buttons + badges | `button.tsx` variants/sizes, `badge.tsx` variants incl. success |
| `preview/components-inputs.html` | Inputs + field states | `input.tsx` default/focus/error/disabled, 3px ring |
| `preview/brand-assets.html` | Preserved brand files (real `<img>`/`<object>`/`url()`) | `assets/logo.png`, `assets/favicon.svg`, `build/`, brand greens |

---

## Reuse workflow

1. **Read first.** `DESIGN.md` (rules) → `colors_and_type.css` (tokens) → `preview/` (visual truth) →
   `source_examples/` + `ui_kits/app/` (real component shapes).
2. **Bind tokens.** Link `colors_and_type.css` (or paste its `:root`/`.dark` blocks) before any
   layout. Reference `var(--…)`; never hardcode hex.
3. **Match components.** Reuse the shapes in `source_examples/packages-ui/` and the composition in
   `ui_kits/app/`. Don't introduce a second vocabulary for buttons, inputs, or tables.
4. **Honor named rules.** One operational accent (green sparingly); money status never by color
   alone; flat-first elevation; Sora in-app, Lora landing-only; pt-BR copy with **Centro de Custo**.
5. **Check anti-patterns.** Review `DESIGN.md §9` before shipping.

To extend the applied kit, add a component under `ui_kits/app/components/`, expose it as
`window.<Name>`, and compose it in `App.jsx`.
