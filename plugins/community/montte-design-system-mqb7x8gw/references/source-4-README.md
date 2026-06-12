# Montte AI Workspace — Applied UI Kit

A runnable, token-driven example interface assembled from the Montte design system. It models the
**Montte AI** workspace: app shell navigation, a conversation rail, and a chat surface where the
assistant renders real product data (a money table) inline — never a chatbot detached from the data.

## How to run

Open `index.html` in a browser (or serve the project root and visit
`ui_kits/app/index.html`). It loads React 18, ReactDOM, and Babel standalone, links the token layer
`../../colors_and_type.css`, then loads each component from `components/` and renders the composed
`App` into `#root`. No build step.

## Structure

```
ui_kits/app/
├── index.html              # runnable entry: tokens + React/Babel + component composition styles
├── README.md               # this file
└── components/
    ├── App.jsx             # shell: composes Sidebar + ThreadList + ChatArea, light/dark toggle
    ├── Sidebar.jsx         # app navigation layer (Operação / Assistente groups)
    ├── ThreadList.jsx      # "Conversas" conversation rail (list/rail role)
    ├── ChatArea.jsx        # centered conversation column + composer, holds message state
    ├── MessageBubble.jsx   # one message; also exports MoneyTable (inline data module)
    └── InputBar.jsx        # Montte AI composer — type/send, Enter-to-send, suggestion chips
```

Every component file assigns its export to `window.<Name>` / `globalThis.<Name>` so `index.html`
can compose them directly from JSX with no bundler.

## Usage workflow

1. Bind the system: keep `<link rel="stylesheet" href="../../colors_and_type.css">` first so all
   `var(--…)` tokens resolve.
2. Compose roles in `App.jsx`. Add new product surfaces (transactions table, settings sheet) as new
   component files that read the same tokens and expose a `window` global.
3. Style with tokens only — no new color/spacing vocabulary. Reuse `--primary`, `--card`,
   `--border`, `--radius-*`, `--shadow-*`, `--font-sans`/`--font-mono`.

## Design notes (per DESIGN.md)

- **One operational accent.** Green appears only on the send button, active nav, primary actions —
  never as a wash.
- **Money status never by color alone.** `MoneyTable` pairs a tinted amount with a sign (`+`) and an
  explicit status label (Vencido / Pendente / Pago).
- **Low depth.** Surfaces separate by border + tone; shadow is reserved for the active thread,
  cards, and the focused composer.
- **Compact type.** Sora throughout; mono + tabular-nums for money, keys, and timestamps. No serif
  in the authenticated app.
- **Dark mode is functional.** The toggle flips `.dark` on `<html>`; tokens do the rest.
- **pt-BR copy.** All visible strings in Brazilian Portuguese; tags are **Centro de Custo**.

## Source basis

Modeled on captured Montte source:
`source_examples/apps/web/.../chat/layout/chat-layout.tsx` (thread rail + centered column),
`source_examples/packages-ui/sidebar.tsx` and `settings-sidebar.tsx` (nav patterns),
`button.tsx` / `input.tsx` / `badge.tsx` / `card.tsx` / `table.tsx` (component shapes), and the
token layer from `tooling/css/src/styles/globals.css`.
