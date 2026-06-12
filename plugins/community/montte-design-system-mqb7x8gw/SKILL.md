# Montte Design System

> Canonical rules document. Workspace title: *linear like, good design Design System*.
> Inspected source evidence (GitHub `Montte-erp/montte-nx` + local code + uploaded brand docs)
> proves the real product name is **Montte**; this document uses it.
>
> Category: Product / Operational SaaS dashboard · Surface: web (responsive) + dark mode
> Source of truth for color, type, spacing, components, motion, voice, and anti-patterns.
> Tokens are mirrored verbatim in [`colors_and_type.css`](./colors_and_type.css).

---

## 1. Product context & visual theme

**Creative North Star: "Painel Operacional Brasileiro" (Brazilian Operational Panel).**

Montte is the billing/recurrence layer missing from Brazilian SaaS — subscription, metered
usage, invoicing and customer state delivered so a founder doesn't have to assemble an ERP on
the side. The internal scope ruler is **Autumn + Rillet**: a dev-facing billing primitive
(`customers.state` aggregating subscription, usage, invoices, payment status) fused with a
founder/ops-facing financial intelligence surface (auto-categorization, reconciliation,
operational dashboards).

The product is primarily an **authenticated dashboard application**: transactions, bank
accounts, cards, categories, **Centros de Custo**, inbox, reports, settings, API keys, and
**Montte AI**. The landing page may be more expressive but must still show concrete product and
operation.

**It should feel:** a trustworthy workplace for operating money, clients, services, charges and
pending items. Contained, clear, utilitarian. Calm surfaces, text strong enough to guide
scanning, and one green primary reserved for action, progress and confidence.

**Key characteristics**
- Work interface with controlled density.
- Green primary reserved for action, positive state, operational highlight.
- Tables and filters are decision surfaces, not decoration.
- pt-BR is the native language of the experience, not a translation.
- Dark mode is functional, not a personality change.

---

## 2. Color

Cool, low-chroma neutrals paired with one vivid operational green and a supporting chart/category
palette. All values are OKLCh and live as tokens in `colors_and_type.css`.

### Primary
- **Verde Operação** `oklch(0.7227 0.192 149.5793)` — primary actions, focus, positive
  indicators, revenue, progress. On dense screens it should occupy little space to keep authority.
- **Verde Noturno** `oklch(0.7729 0.1535 163.2231)` — dark-mode primary, lifted luminosity.

### Secondary / support
- **Azul Névoa** `oklch(0.9514 0.025 236.8242)` — sidebar layer, support areas, navigation
  separation (`--secondary`, `--sidebar`).
- **Menta Suave** `oklch(0.9505 0.0507 163.0508)` — hover, light selection, auxiliary states
  that don't deserve primary weight (`--accent`).

### Tertiary (charts & categories)
- **Azul de Métrica** `oklch(0.65 0.19 250)` — chart series, comparison.
- **Âmbar de Atenção** `oklch(0.72 0.2 55)` — warnings, due dates, items needing review (not error).
- **Violeta de Segmento** `oklch(0.6 0.21 285)` — secondary categories, never a dominant brand color.
- Extended chart ramp `--chart-1 … --chart-10` for multi-series data.

### Neutral
- **Fundo Frio** `oklch(0.9751 0.0127 244.2507)` — main light background.
- **Texto Ardósia** `oklch(0.3729 0.0306 259.7328)` — primary text / titles (light).
- **Superfície Branca** `oklch(1 0 0)` — cards, popovers, content areas needing clean separation.
- **Linha Fria** `oklch(0.9276 0.0058 264.5313)` — borders, dividers, input outlines.
- **Noite Azulada** `oklch(0.2077 0.0398 265.7549)` — dark-mode main background.

### Semantic
- `--destructive oklch(0.6368 0.2078 25.3313)` — errors, destructive actions.
- `--income oklch(0.7227 0.192 142)` / `--expense → --destructive` — money direction.
- `--ring` mirrors primary for focus.

### Named rules
- **The One Operational Accent Rule.** Green = action, progress, or positive state. Never use
  green as decorative texture across the whole screen.
- **The Money Status Rule.** Revenue, expense, pending and ignored never rely on color alone.
  Combine color with text, icon, position, or status.

---

## 3. Typography

- **Display / Headline / Body / Label:** **Sora** (`--font-sans`), fallback system-ui.
- **Editorial / landing serif:** **Lora** (`--font-serif`) — landing/editorial only.
- **Mono:** `ui-monospace` for codes, routes, keys, technical values, tabular numerics.

The real **Sora** variable font is preserved at `fonts/Sora-VariableFont_wght.ttf` and bound in
`colors_and_type.css` via `@font-face`, so previews and UI kits render the brand typeface offline.
**Lora** loads from Google Fonts via `@import` (no local file). Sora gives a technical-yet-human
voice without reading corporate.

### Hierarchy
| Role | Weight | Size | Line-height | Use |
|------|--------|------|-------------|-----|
| Display | 600 | 3–6rem | 1 | Landing / hero only |
| Headline | 600 | 1.5–2.25rem | 1.15 | Page titles, landing blocks, important empty states |
| Title | 600 | 1–1.25rem | 1.25 | Panel/card/sheet/form-section titles |
| Body | 400 | 1rem | 1.5 | Reading text, descriptions, form content (65–75ch for prose) |
| Label | 500 | 0.875rem | 1.25 | Buttons, fields, tabs, filters, compact headers |

### Named rules
- **The Dashboard Type Rule.** Inside the app, oversized titles shrink the work area. Use a
  compact scale and contrast by weight.
- **The Serif Boundary Rule.** Lora is allowed on editorial/landing surfaces with clear intent.
  In the authenticated dashboard, use Sora.

---

## 4. Spacing, radius & elevation

- **Spacing base** `--spacing: 0.25rem` (Tailwind 4-step rhythm). App padding is mostly `p-4`;
  shared cards use `p-6`.
- **Radius** from `--radius: 0.8rem` → `sm` (calc −4px), `md` (−2px), `lg` (0.8rem), `xl` (+4px).
  Buttons/inputs/badges use `md`; cards use `lg`; large shell frames use `xl`.
- **Elevation — low depth.** Separation comes first from borders, tonal backgrounds and radius.
  Shadow appears for overlapping/hover/sheets/popovers/landing mockups.
  - **Subtle Surface** `0px 4px 8px -1px hsl(0 0% 0% / 0.05)` — inputs, outline buttons.
  - **Raised Surface** (`--shadow-sm`) — cards needing lift off a near layer.
  - **Overlay Surface** (`--shadow-2xl`, 0.25 alpha) — sheets, large popovers, mockups.
- **The Flat First Rule.** A static surface holds itself with layout, border and tone. Use shadow
  for overlap or state change.
- **The Light Elevation Rule.** In light mode depth is *not* a white inner highlight — on a white
  card it's invisible. It's a **crisp 1px tonal edge** (`0 0 0 1px #000/4%`, replacing the muddy grey
  border) + a faint top highlight + a **tight contact shadow under a soft ambient** (two layers, e.g.
  `0 1px 2px` + `0 2px 4px`). Shadows are slightly cool (hue ~255) to sit with Montte's cool neutrals,
  never pure black. Keep alphas low (4–10%); this is still a low-depth system. Baked into the `:root`
  `--shadow-*` tokens — reuse them.
- **The Dark Elevation Rule.** In dark mode a soft black blur on the flat canvas reads as mud.
  Depth comes from a **top-light hairline + a crisp 1px edge**, not a glow. Every dark surface layers:
  `inset 0 1px 0 #fff/2–3%` (light catches the top edge) + `inset 0 0 0 1px #fff/2–3%` (subtle bevel)
  + `0 0 0 1px #000/25%` (crisp outer edge that separates it from the canvas). Raised surfaces add a
  soft black ambient stack (`0 2/2 → 8/8 #000/10%`) *on top of* that hairline — never instead of it.
  These are baked into the `.dark` `--shadow-*` tokens in `colors_and_type.css`; reuse them, don't
  hand-roll a one-off `box-shadow`. The light theme keeps its plain low-alpha black drops.

---

## 5. Layout & composition

- **App shell:** left **Sidebar** layer (`--sidebar`/Azul Névoa), main content rounded over it
  (`rounded-xl`). Optional right **Context Panel** (a tool, never a modal — keeps the main task
  visible). Global actions and **Montte AI** may live in the shell footer.
- **Headers:** authenticated pages use `DefaultHeader` / `PageHeader` with actions aligned to the top.
- **Chat (Montte AI):** dedicated sidebar (`Conversas` thread list, `--sidebar: var(--muted)`) +
  centered conversation column (`max-w-5xl`). On mobile the thread list moves into a left sheet.
- **Density:** legible density. Tables, filters, batch actions and panels may be dense as long as
  hierarchy lets the eye scan fast.
- **Responsive:** redesign for small screens (mobile sheets/nav), never a squeezed desktop. Verify
  no horizontal scroll at 360 / 390 / 430 / 768 / 1024 / 1280 / 1440 / 1920.

---

## 6. Components

Real implementations live in `source_examples/packages-ui/` and `packages/ui/src/components/`.

### Buttons (`source_examples/packages-ui/button.tsx`)
- Shape `rounded-md`. Variants: **default** (primary green), **destructive**, **outline**
  (border + `shadow-xs`, hover `accent`), **secondary** (Azul Névoa), **ghost** (color on hover
  only), **link**. Sizes: `xs/sm/default/lg` + `icon`, `icon-xs/sm/lg` (24/32/36/40px).
- Hover lowers background opacity (`/90`); focus = `ring-[3px]` on `ring/50`. Icons 16px, `gap-2`.
  Icon-only buttons carry a tooltip when the icon isn't obvious.

### Badges / chips (`source_examples/packages-ui/badge.tsx`)
- `rounded-md`, compact, tonal background or subtle border. Variants default/secondary/destructive/
  outline/**success** (`emerald/15` tint). Removable filters need clear affordance + pt-BR labels.

### Cards / containers (`source_examples/packages-ui/card.tsx`)
- `rounded-lg`, `bg-card`, thin `border`, `shadow-sm` default; `shadow-xl` only for overlays/landing.
  Slots: Header / Title / Description / Action / Content / Footer (`px-6`, `gap-6`). No colored side
  band as a signature; no cards inside cards.

### Inputs / fields (`source_examples/packages-ui/input.tsx`)
- Height 36px (`h-9`), `border-input`, transparent bg, `rounded-md`, `shadow-xs`. Focus =
  `border-ring` + `ring-[3px]` on `ring/50`. Error = `destructive` border/ring; disabled lowers
  opacity and blocks events.

### Navigation (`source_examples/packages-ui/sidebar.tsx`, `settings-sidebar.tsx`)
- Sidebar groups are collapsible; active item = `bg-primary/10 text-primary rounded-lg`. Section
  labels are uppercase, tracked, `text-sidebar-foreground/70`. Danger items use `text-destructive`.

### Data tables (`source_examples/packages-ui/table.tsx`)
- Compact rows, explicit selection, batch actions, URL-persisted filters. Short headers aligned by
  data type; pinned columns use an inset shadow. Empty/Loading use skeletons + an Empty component —
  never a lone spinner in the main area.

### Sheets & dialogs
- Form flows use `useSheet`; destructive confirmation uses `useAlertDialog`; other interrupting
  modal flows use `useCredenza`. Don't hide critical actions in modals when an inline action or
  sheet works better.

### Product-specific modules (evidenced)
- **Montte AI** thread list + conversation column + composer.
- **Centro de Custo** tags; **transactions** table with income/expense direction; bank-account and
  credit-card avatars (`source_examples/blocks/bank-logo-avatar.tsx`); **quick-access cards**
  (`source_examples/blocks/quick-access-card.tsx`); **feature stage badges**
  (`source_examples/blocks/feature-stage-badge.tsx`).

---

## 7. Motion & interaction

- Short, purposeful transitions **150–250ms** to communicate state (hover, open/close, selection).
- Components animate `color` and `box-shadow` (`transition-[color,box-shadow]`) on focus/hover.
- Motion communicates state, never decorates. Respect `prefers-reduced-motion` on animated surfaces.
- Focus is always visible: `ring-[3px]` on `ring/50`; keyboard navigation and explicit labels
  everywhere. Target WCAG 2.2 AA contrast.

---

## 8. Voice & brand

- All product copy in **pt-BR**, simple and operational — terms Brazilian teams actually use.
  Avoids startup hype, inflated promises, and imported financial jargon when Portuguese is clearer.
- Personality: **operational** (says what must be done), **trustworthy** (handles money, clients,
  permissions clearly), **direct**.
- Fixed terminology: tags are always shown as **Centro de Custo**. AI assistant is **Montte AI**.
- Brand mark: green triangular "M" peaks (`assets/favicon.svg`, greens `#0C5343 #379255 #42B46E`)
  + `assets/logo.png`.

---

## 9. Anti-patterns (do not generate)

- ❌ Dashboards turned into grids of decorative cards.
- ❌ Gradient on text; glassmorphism as an app default.
- ❌ Colored left/side bands on cards, lists, or alerts.
- ❌ Cards inside cards.
- ❌ A second visual vocabulary for buttons, inputs, or tables.
- ❌ Serif in labels, buttons, tables, or authenticated navigation.
- ❌ Critical actions hidden in modals when inline/sheet is better.
- ❌ Green used as full-screen decorative texture (breaks the One Operational Accent Rule).
- ❌ Money state shown by color alone (breaks the Money Status Rule).
- ❌ Generic bloated-ERP menus, blue-and-gold "fintech" reflex, AI-hype landing with no product,
  English/auto-translated terms, or an AI chatbot detached from real data, permissions and actions.

## Provenance

Formalized by Open Design from candidate 02ae9de2-4b81-4a45-9330-f092238122e9.
