# GitHub Design Evidence: Montte-erp/montte-nx

Source: https://github.com/Montte-erp/montte-nx
Read method: git-clone
Local clone method: git clone
Ref: default branch
Repository paths discovered: 780
Snapshot files written: 47

## Intake Status

- This-device intake was used through local git or GitHub CLI.

## README (README.md)

```md
# Montte

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)

**Montte** é a camada de billing e operacao financeira que falta no SaaS brasileiro: recorrencia, cobranca, financeiro, fiscal, estado do cliente e automacao AI-native em uma mesma plataforma.

Mentalmente o produto segue a tese **Autumn + Rillet para o Brasil**:

- o lado **Autumn** inspira as primitivas dev-facing de billing: cliente, contrato, servico/produto, preco, assinatura, uso, entitlement, invoice e customer state;
- o lado **Rillet** inspira o financeiro/ops AI-native: conciliacao continua, inbox operacional, evidencias, auditoria e fechamento assistido;
- o diferencial brasileiro é integrar isso com PIX/boleto, fiscal, CNPJ, Open Finance e workflows locais sem empurrar o founder para um ERP por fora.

O app ainda esta em beta privado. Hoje a superficie ativa e o dashboard web com caixa/financeiro, cartoes, relacionamentos, inbox, relatorios, configuracoes, API keys, workflows e Montte AI. Billing, contratos, pagamentos, fiscal e Open Finance sao direcao de produto/roadmap, nao modulos ativos completos no workspace atual.

> **Status:** beta privado, sem garantia de estabilidade. Espere mudancas de schema, rotas e fluxos.

---

## Primeiros passos

### Requisitos

- [Bun](https://bun.sh/) >= 1.x
- [Node.js](https://nodejs.org/) >= 22.12
- [Docker](https://docs.docker.com/get-docker/) ou [Podman](https://podman.io/) com Compose

### Setup

```bash
git clone https://github.com/Montte-erp/montte-nx.git
cd montte-nx
bun install
bun run setup
```

Depois do setup inicial, use:

```bash
bun dev
```

`bun dev` roda `scripts/dev-init.ts`, garante `apps/web/.env.local`, instala dependencias quando necessario, tenta subir os containers locais, aplica o schema com `db:push` e inicia `web`, `worker` e `landing` em paralelo.

Para abrir o app desktop local via Tauri, use:

```bash
bun run dev:desktop
```

`bun run dev:desktop` roda o mesmo bootstrap, inicia `worker` e `landing`, e troca o `web:dev` por `web:desktop:dev`. O Tauri abre o shell desktop e sobe o runtime web em `http://localhost:3000`.

- App web: `http://localhost:3000`
- Landing Astro: `http://localhost:3001`
- Worker DBOS: processo separado em `apps/wo
...
```

## Source Evidence Inventory

### Product docs and manifests

Use these to understand product purpose, dependency stack, scripts, and public naming.

- core/utils/README.md -> `context/github/Montte-erp-montte-nx/files/core/utils/README.md` (source)
- core/utils/package.json -> `context/github/Montte-erp-montte-nx/files/core/utils/package.json` (source)
- packages/ui/README.md -> `context/github/Montte-erp-montte-nx/files/packages/ui/README.md` (source)
- packages/ui/package.json -> `context/github/Montte-erp-montte-nx/files/packages/ui/package.json` (source)
- apps/web/README.md -> `context/github/Montte-erp-montte-nx/files/apps/web/README.md` (source)
- apps/worker/README.md -> `context/github/Montte-erp-montte-nx/files/apps/worker/README.md` (source)
- core/authentication/README.md -> `context/github/Montte-erp-montte-nx/files/core/authentication/README.md` (source)
- core/database/README.md -> `context/github/Montte-erp-montte-nx/files/core/database/README.md` (source)
- core/environment/README.md -> `context/github/Montte-erp-montte-nx/files/core/environment/README.md` (source)
- core/notifications/README.md -> `context/github/Montte-erp-montte-nx/files/core/notifications/README.md` (source)
- core/posthog/README.md -> `context/github/Montte-erp-montte-nx/files/core/posthog/README.md` (source)

### Brand assets and icons

Preserve source build/runtime paths: files under `build/` should be copied back into root `build/` with their original filenames, while non-build logos, avatars, or wordmarks can be copied into `assets/`. Reflect the preserved files in `preview/brand-assets.html`.

- apps/landing/public/favicon.svg -> `context/github/Montte-erp-montte-nx/files/apps/landing/public/favicon.svg` (source)
- apps/web/public/favicon.svg -> `context/github/Montte-erp-montte-nx/files/apps/web/public/favicon.svg` (source)
- apps/web/public/logo.png -> `context/github/Montte-erp-montte-nx/files/apps/web/public/logo.png` (binary asset)

### Theme, tokens, and styling

Extract concrete color, typography, spacing, radius, shadow, and theme-variable values from these files.

- tooling/css/src/styles/globals.css -> `context/github/Montte-erp-montte-nx/files/tooling/css/src/styles/globals.css` (source)

### App shell and navigation

Use these to recreate the product frame, navigation density, sidebars, window chrome, and layout rhythm.

- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/chat/-layout/chat-layout.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/chat/layout/chat-layout.tsx` (source)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-layout.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-layout.tsx` (source)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-sidebar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-sidebar.tsx` (source)
- apps/landing/src/components/navbar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/landing/src/components/navbar.tsx` (source)
- packages/ui/src/components/sidebar.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/sidebar.tsx` (source)

### Reusable components

Use these to derive buttons, inputs, cards, dialogs, avatars, selectors, menus, and feedback states.

- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-settings/ui/session-details-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/settings/ui/session-details-form.tsx` (source)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/organization/-members/invite-members-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/organization/members/invite-members-form.tsx` (source)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/project/-api-keys/create-api-key-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/project/api-keys/create-api-key-form.tsx` (source)
- apps/web/src/components/bank-logo-avatar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/bank-logo-avatar.tsx` (source)
- apps/web/src/components/blocks/feature-stage-badge.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/blocks/feature-stage-badge.tsx` (source)
- apps/web/src/components/blocks/quick-access-card.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/blocks/quick-access-card.tsx` (source)
- apps/web/src/components/credit-card-brand-avatar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/credit-card-brand-avatar.tsx` (source)
- apps/web/src/components/export-button/export-button.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/export-button/export-button.tsx` (source)
- packages/ui/src/components/alert-dialog.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/alert-dialog.tsx` (source)
- packages/ui/src/components/avatar.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/avatar.tsx` (source)
- packages/ui/src/components/badge.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/badge.tsx` (source)
- packages/ui/src/components/button.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/button.tsx` (source)
- packages/ui/src/components/card.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/card.tsx` (source)
- packages/ui/src/components/context-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/context-menu.tsx` (source)
- packages/ui/src/components/dialog.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/dialog.tsx` (source)
- packages/ui/src/components/dropdown-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/dropdown-menu.tsx` (source)
- packages/ui/src/components/input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/input.tsx` (source)
- packages/ui/src/components/money-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/money-input.tsx` (source)
- packages/ui/src/components/navigation-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/navigation-menu.tsx` (source)
- packages/ui/src/components/number-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/number-input.tsx` (source)
- packages/ui/src/components/password-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/password-input.tsx` (source)
- packages/ui/src/components/search-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/search-input.tsx` (source)
- packages/ui/src/components/table.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/table.tsx` (source)
- packages/ui/src/components/tabs.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/tabs.tsx` (source)
- packages/ui/src/hooks/use-toast.ts -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/hooks/use-toast.ts` (source)
- packages/ui/src/lib/theme-provider.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/lib/theme-provider.tsx` (source)

### Other design evidence

Inspect these only after the primary design evidence above has been used.

- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-mobile-nav.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-mobile-nav.tsx` (source)


## Files Inspected

- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-settings/ui/session-details-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/settings/ui/session-details-form.tsx` (5575 bytes, git-clone)
- core/utils/README.md -> `context/github/Montte-erp-montte-nx/files/core/utils/README.md` (1132 bytes, git-clone)
- core/utils/package.json -> `context/github/Montte-erp-montte-nx/files/core/utils/package.json` (877 bytes, git-clone)
- packages/ui/README.md -> `context/github/Montte-erp-montte-nx/files/packages/ui/README.md` (1256 bytes, git-clone)
- packages/ui/package.json -> `context/github/Montte-erp-montte-nx/files/packages/ui/package.json` (3216 bytes, git-clone)
- tooling/css/src/styles/globals.css -> `context/github/Montte-erp-montte-nx/files/tooling/css/src/styles/globals.css` (8744 bytes, git-clone)
- apps/landing/public/favicon.svg -> `context/github/Montte-erp-montte-nx/files/apps/landing/public/favicon.svg` (489 bytes, git-clone)
- apps/web/public/favicon.svg -> `context/github/Montte-erp-montte-nx/files/apps/web/public/favicon.svg` (489 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/chat/-layout/chat-layout.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/chat/layout/chat-layout.tsx` (3305 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-layout.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-layout.tsx` (3234 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-mobile-nav.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-mobile-nav.tsx` (2740 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-sidebar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-sidebar.tsx` (6771 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/organization/-members/invite-members-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/organization/members/invite-members-form.tsx` (6229 bytes, git-clone)
- apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/project/-api-keys/create-api-key-form.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/project/api-keys/create-api-key-form.tsx` (7296 bytes, git-clone)
- apps/web/public/logo.png -> `context/github/Montte-erp-montte-nx/files/apps/web/public/logo.png` (19350 bytes, git-clone, binary asset)
- apps/landing/src/components/navbar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/landing/src/components/navbar.tsx` (1602 bytes, git-clone)
- apps/web/src/components/bank-logo-avatar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/bank-logo-avatar.tsx` (2265 bytes, git-clone)
- apps/web/src/components/blocks/feature-stage-badge.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/blocks/feature-stage-badge.tsx` (3080 bytes, git-clone)
- apps/web/src/components/blocks/quick-access-card.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/blocks/quick-access-card.tsx` (1638 bytes, git-clone)
- apps/web/src/components/credit-card-brand-avatar.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/credit-card-brand-avatar.tsx` (1912 bytes, git-clone)
- apps/web/src/components/export-button/export-button.tsx -> `context/github/Montte-erp-montte-nx/files/apps/web/src/components/export-button/export-button.tsx` (3373 bytes, git-clone)
- packages/ui/src/components/alert-dialog.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/alert-dialog.tsx` (4162 bytes, git-clone)
- packages/ui/src/components/avatar.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/avatar.tsx` (3124 bytes, git-clone)
- packages/ui/src/components/badge.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/badge.tsx` (1895 bytes, git-clone)
- packages/ui/src/components/button.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/button.tsx` (3114 bytes, git-clone)
- packages/ui/src/components/card.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/card.tsx` (2162 bytes, git-clone)
- packages/ui/src/components/context-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/context-menu.tsx` (8723 bytes, git-clone)
- packages/ui/src/components/dialog.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/dialog.tsx` (4634 bytes, git-clone)
- packages/ui/src/components/dropdown-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/dropdown-menu.tsx` (8899 bytes, git-clone)
- packages/ui/src/components/input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/input.tsx` (1159 bytes, git-clone)
- packages/ui/src/components/money-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/money-input.tsx` (2997 bytes, git-clone)
- packages/ui/src/components/navigation-menu.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/navigation-menu.tsx` (6968 bytes, git-clone)
- packages/ui/src/components/number-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/number-input.tsx` (3013 bytes, git-clone)
- packages/ui/src/components/password-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/password-input.tsx` (1663 bytes, git-clone)
- packages/ui/src/components/search-input.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/search-input.tsx` (590 bytes, git-clone)
- packages/ui/src/components/sidebar.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/sidebar.tsx` (30045 bytes, git-clone)
- packages/ui/src/components/table.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/table.tsx` (2710 bytes, git-clone)
- packages/ui/src/components/tabs.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/components/tabs.tsx` (4155 bytes, git-clone)
- packages/ui/src/hooks/use-toast.ts -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/hooks/use-toast.ts` (3495 bytes, git-clone)
- packages/ui/src/lib/theme-provider.tsx -> `context/github/Montte-erp-montte-nx/files/packages/ui/src/lib/theme-provider.tsx` (3708 bytes, git-clone)
- apps/web/README.md -> `context/github/Montte-erp-montte-nx/files/apps/web/README.md` (5533 bytes, git-clone)
- apps/worker/README.md -> `context/github/Montte-erp-montte-nx/files/apps/worker/README.md` (1392 bytes, git-clone)
- core/authentication/README.md -> `context/github/Montte-erp-montte-nx/files/core/authentication/README.md` (1089 bytes, git-clone)
- core/database/README.md -> `context/github/Montte-erp-montte-nx/files/core/database/README.md` (2558 bytes, git-clone)
- core/environment/README.md -> `context/github/Montte-erp-montte-nx/files/core/environment/README.md` (1103 bytes, git-clone)
- core/notifications/README.md -> `context/github/Montte-erp-montte-nx/files/core/notifications/README.md` (709 bytes, git-clone)
- core/posthog/README.md -> `context/github/Montte-erp-montte-nx/files/core/posthog/README.md` (1196 bytes, git-clone)

## Binary Assets Preserved

- apps/web/public/logo.png -> `context/github/Montte-erp-montte-nx/files/apps/web/public/logo.png`

## Design-Relevant Excerpts

### apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-settings/ui/session-details-form.tsx

```tsx
import { Badge } from "@packages/ui/components/badge";
import {
   CredenzaBody,
   CredenzaDescription,
   CredenzaHeader,
   CredenzaTitle,
} from "@packages/ui/components/credenza";
import {
   Item,
   ItemActions,
   ItemContent,
   ItemDescription,
   ItemGroup,
   ItemMedia,
   ItemTitle,
} from "@packages/ui/components/item";
import { Separator } from "@packages/ui/components/separator";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { ArrowRight, CheckCircle2, Monitor, Trash2 } from "lucide-react";
import { useCallback, useMemo } from "react";
import { toast } from "@packages/ui/hooks/use-toast";
import { useAlertDialog } from "@/hooks/use-alert-dialog";
import { useCredenza } from "@/hooks/use-credenza";
import { orpc } from "@/integrations/orpc/client";
import { formatDate } from "@/utils/date";

interface SessionDetailsFormProps {
   session: {
      id: string;
      token: string;
      userAgent: string | null;
      ipAddress: string | null;
      createdAt: Date;
      updatedAt: Date;
   };
   currentSessionId: string | null;
}

export function SessionDetailsForm({
   session,
   currentSessionId,
}: SessionDetailsFormProps) {
   const queryClient = useQueryClient();
   const { openAlertDialog } = useAlertDialog();
   const { closeCredenza } = useCredenza();

   const revokeSessionMutation = useMutation(
      orpc.session.revokeSessionByToken.mutationOptions({
         onSuccess: () => {
            toast.success("Sessão encerrada");
            closeCredenza();
            queryClient.invalidateQueries({
               queryKey: orpc.session.listSessions.queryKey({}),
            });
         },
         onError: () => {
            toast.error("Falha ao encerrar sessão");
         },
      }),
   );

   const handleDelete = useCallback(async () => {
      await revokeSessionMutation.mutateAsync({ token: session.token });
   }, [session, revokeSessionMutation]);

   const handleRevokeClick = useCallback(() => {
      openAlertDialog({
         actionLabel: "Encerrar Esta Sessão",
         cancelLabel: "Cancelar",
         description: "Esta ação não pode ser desfeita.",
         onAction: handleDelete,
         title: "Confirmar Exclusão",
         variant: "destructive",
      });
   }, [openAlertDialog, handleDelete]);

   const sessionDetails = useMemo(() => {
      return [
         {
            isCurrent
...
```

### core/utils/README.md

```
# @core/utils

Small shared pure utilities for code used across packages or domain modules.

This package is intentionally subpath-only. Do not add a root barrel export.

## Exports

| Export    | Purpose                                      |
| --------- | -------------------------------------------- |
| `./dates` | Minimal shared date predicates               |
| `./hash`  | Stable hashes for workflow and job IDs       |
| `./text`  | Shared text transforms such as organization slugs |

## Rules

- Add helpers only when at least two packages or modules need the same pure behavior.
- Keep domain helpers in the owning module.
- Keep UI helpers in the app or package that renders the UI.
- Use official stack libraries directly when they already express the intent clearly.
- Do not depend on logger, db, redis, PostHog, auth, or other infrastructure packages.
- Do not add logging redaction helpers here; request and oRPC logs use evlog redaction.

## Usage

```typescript
import { isIsoDateString } from "@core/utils/dates";
import { sha256Hash } from "@core/utils/hash";
import { createSlug } from "@core/utils/text";
```

```

### core/utils/package.json

```json
{
   "name": "@core/utils",
   "version": "0.28.0",
   "private": true,
   "license": "Apache-2.0",
   "files": [
      "dist"
   ],
   "type": "module",
   "exports": {
      "./dates": {
         "types": "./dist/dates.d.ts",
         "default": "./dist/dates.js"
      },
      "./hash": {
         "types": "./dist/hash.d.ts",
         "default": "./dist/hash.js"
      },
      "./text": {
         "types": "./dist/text.d.ts",
         "default": "./dist/text.js"
      }
   },
   "scripts": {
      "build": "tsc --build",
      "check": "oxlint ./src",
      "format": "oxfmt --write ./src",
      "format:check": "oxfmt --check ./src",
      "test": "vitest run",
      "typecheck": "tsgo"
   },
   "dependencies": {
      "dayjs": "catalog:ui"
   },
   "devDependencies": {
      "@tooling/typescript": "workspace:*",
      "typescript": "catalog:development"
   }
}

```

### packages/ui/README.md

```
# @packages/ui

Shared component library, hooks, and styling built on Radix, Tailwind, and CVA.

## Exports

| Export             | Purpose                                                            |
| ------------------ | ------------------------------------------------------------------ |
| `./components/*`   | Radix-based primitives (Button, Dialog, Credenza, DataTable, etc.) |
| `./blocks/*`       | Composite UI blocks                                                |
| `./hooks/*`        | SSR-safe hooks (`useMediaQuery`, `useIsMobile`, `useLocalStorage`) |
| `./lib/*`          | Utility functions (`cn`, formatters)                               |
| `./postcss.config` | PostCSS configuration                                              |

## Usage

```typescript
import { Button } from "@packages/ui/components/button";
import { DataTable } from "@packages/ui/components/data-table";
import { useIsMobile } from "@packages/ui/hooks/use-mobile";
```

## How It Works

Provides the full design system for the Montte frontend. Components are built on Radix UI with Tailwind CSS styling and CVA variants. Includes SSR-safe wrappers for browser APIs, data visualization (Recharts), markdown rendering, motion animations, and responsive patterns.

```

### packages/ui/package.json

```json
{
   "name": "@packages/ui",
   "version": "0.12.0",
   "private": true,
   "license": "Apache-2.0",
   "files": [
      "dist"
   ],
   "type": "module",
   "exports": {
      "./blocks/*": {
         "types": "./dist/blocks/*.d.ts",
         "default": "./dist/blocks/*.js"
      },
      "./components/*": {
         "types": "./dist/components/*.d.ts",
         "default": "./dist/components/*.js"
      },
      "./hooks/*": {
         "types": "./dist/hooks/*.d.ts",
         "default": "./dist/hooks/*.js"
      },
      "./lib/*": {
         "types": "./dist/lib/*.d.ts",
         "default": "./dist/lib/*.js"
      },
      "./postcss.config": "./postcss.config.mjs"
   },
   "scripts": {
      "build": "tsc --build",
      "check": "oxlint ./src",
      "typecheck": "tsgo"
   },
   "dependencies": {
      "@better-upload/client": "^3.0.19",
      "@dnd-kit/core": "^6.3.1",
      "@dnd-kit/modifiers": "^9.0.0",
      "@dnd-kit/sortable": "^10.0.0",
      "@dnd-kit/utilities": "^3.2.2",
      "@emoji-mart/data": "1.2.1",
      "@f-o-t/money": "catalog:fot",
      "@faker-js/faker": "^10.3.0",
      "@maskito/kit": "catalog:ui",
      "@maskito/react": "catalog:ui",
      "@stepperize/react": "catalog:ui",
      "@tanstack/react-form": "catalog:tanstack",
      "@tanstack/react-router": "catalog:tanstack",
      "@tanstack/react-table": "catalog:tanstack",
      "@tanstack/react-virtual": "catalog:tanstack",
      "@udecode/cn": "^52.0.11",
      "@xyflow/react": "catalog:ui",
      "ai": "6.0.97",
      "class-variance-authority": "catalog:ui",
      "clsx": "catalog:ui",
      "cmdk": "^1.1.1",
      "color": "catalog:ui",
      "dayjs": "catalog:ui",
      "dedent": "1.0.0",
      "embla-carousel-autoplay": "catalog:ui",
      "embla-carousel-react": "catalog:ui",
      "foxact": "catalog:ui",
      "input-otp": "catalog:ui",
      "lodash": "^4.17.23",
      "lowlight": "^3.3.0",
      "lucide-react": "^1.14.0",
      "motion": "^12.38.0",
      "radix-ui": "^1.4.3",
      "react": "catalog:react",
      "react-day-picker": "^9.13.2",
      "react-dom": "catalog:react",
      "react-dropzone": "^15.0.0",
      "react-error-boundary": "catalog:react",
      "react-lite-youtube-embed": "3.3.1",
      "react-markdown": "catalog:ui",
      "react-player": "3.3.1",
      "react-textarea-autosize": "^8.5.9",
      "recharts": "catalog:ui",
      "remark-gfm": "^
...
```

### tooling/css/src/styles/globals.css

```css
@import "https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400..700;1,400..700&family=Sora:wght@100..800&display=swap";
@import "tailwindcss";
@import "tw-animate-css";
@import "tw-shimmer";
@plugin "@tailwindcss/typography";
@plugin "tailwind-scrollbar-hide";
@source "../../../../node_modules/streamdown/dist/*.js";
@source "../../../../node_modules/@assistant-ui/react-streamdown/node_modules/streamdown/dist/*.js";
@source "../../../../apps/**/*.{astro,ts,tsx}";
@source "../../../../packages/**/*.{ts,tsx}";

@custom-variant dark (&:is(.dark *));

:root {
   --background: oklch(0.9751 0.0127 244.2507);
   --foreground: oklch(0.3729 0.0306 259.7328);
   --card: oklch(1 0 0);
   --card-foreground: oklch(0.3729 0.0306 259.7328);
   --popover: oklch(1 0 0);
   --popover-foreground: oklch(0.3729 0.0306 259.7328);
   --primary: oklch(0.7227 0.192 149.5793);
   --primary-foreground: oklch(1 0 0);
   --secondary: oklch(0.9514 0.025 236.8242);
   --secondary-foreground: oklch(0.4461 0.0263 256.8018);
   --muted: oklch(0.967 0.0029 264.5419);
   --muted-foreground: oklch(0.551 0.0234 264.3637);
   --accent: oklch(0.9505 0.0507 163.0508);
   --accent-foreground: oklch(0.3729 0.0306 259.7328);
   --destructive: oklch(0.6368 0.2078 25.3313);
   --destructive-foreground: oklch(1 0 0);
   --border: oklch(0.9276 0.0058 264.5313);
   --input: oklch(0.9276 0.0058 264.5313);
   --ring: oklch(0.7227 0.192 149.5793);
   --chart-1: oklch(0.7227 0.192 149.5793);
   --chart-2: oklch(0.65 0.19 250);
   --chart-3: oklch(0.72 0.2 55);
   --chart-4: oklch(0.65 0.21 340);
   --chart-5: oklch(0.6 0.21 285);
   --chart-6: oklch(0.68 0.18 185);
   --chart-7: oklch(0.65 0.22 25);
   --chart-8: oklch(0.78 0.17 85);
   --chart-9: oklch(0.62 0.19 215);
   --chart-10: oklch(0.68 0.2 310);
   --income: oklch(0.7227 0.192 142);
   --expense: var(--destructive);
   --sidebar: oklch(0.9514 0.025 236.8242);
   --sidebar-foreground: oklch(0.3729 0.0306 259.7328);
   --sidebar-primary: oklch(0.7227 0.192 149.5793);
   --sidebar-primary-foreground: oklch(1 0 0);
   --sidebar-accent: oklch(0.9505 0.0507 163.0508);
   --sidebar-accent-foreground: oklch(0.3729 0.0306 259.7328);
   --sidebar-border: oklch(0.9276 0.0058 264.5313);
   --sidebar-ring: oklch(0.7227 0.192 149.5793);
   --font-sans: Sora, ui-sans-serif, system-ui, -apple-system, sans-serif;
   --font-serif: "Lora", ui-serif, "Georgia", se
...
```

### apps/landing/public/favicon.svg

```
<svg width="1987" height="1278" viewBox="0 0 1987 1278" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M455.313 377.152L0.812988 1275.15L904.813 1276.15L455.313 377.152Z" fill="#0C5343" stroke="#0C5448"/>
<path d="M1613.81 1276.15L995.313 1276.65L681.813 656.152L682.313 655.152L994.313 1.15186L1614.81 1276.15H1613.81Z" fill="#42B46E" stroke="#42B46E"/>
<path d="M1394.81 655.152L1533.31 376.652L1985.8 1276.15H1701.81L1394.81 655.152Z" fill="#379255" stroke="#379255"/>
</svg>

```

### apps/web/public/favicon.svg

```
<svg width="1987" height="1278" viewBox="0 0 1987 1278" fill="none" xmlns="http://www.w3.org/2000/svg">
<path d="M455.313 377.152L0.812988 1275.15L904.813 1276.15L455.313 377.152Z" fill="#0C5343" stroke="#0C5448"/>
<path d="M1613.81 1276.15L995.313 1276.65L681.813 656.152L682.313 655.152L994.313 1.15186L1614.81 1276.15H1613.81Z" fill="#42B46E" stroke="#42B46E"/>
<path d="M1394.81 655.152L1533.31 376.652L1985.8 1276.15H1701.81L1394.81 655.152Z" fill="#379255" stroke="#379255"/>
</svg>

```

### apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/chat/-layout/chat-layout.tsx

```tsx
import { Button } from "@packages/ui/components/button";
import {
   SheetDescription,
   SheetHeader,
   SheetTitle,
} from "@packages/ui/components/sheet";
import {
   Sidebar,
   SidebarContent,
   SidebarHeader,
   SidebarInset,
   SidebarManager,
   SidebarProvider,
} from "@packages/ui/components/sidebar";
import { useMediaQuery } from "foxact/use-media-query";
import { Menu } from "lucide-react";
import type * as React from "react";
import { useSheet } from "@/hooks/use-sheet";
import { RouteTransition } from "@/components/route-transition";
import { ThreadList } from "../../../-montte-ai/thread-list";

const CHAT_SIDEBAR_STYLE = {
   "--sidebar-width": "16rem",
   "--sidebar": "var(--muted)",
   "--sidebar-foreground": "var(--text-foreground)",
} as React.CSSProperties;

interface ChatLayoutProps {
   children: React.ReactNode;
}

export function ChatLayout({ children }: ChatLayoutProps) {
   const isMobile = useMediaQuery("(max-width: 767px)", false);

   if (isMobile) return <ChatLayoutMobile>{children}</ChatLayoutMobile>;
   return <ChatLayoutDesktop>{children}</ChatLayoutDesktop>;
}

function ChatLayoutDesktop({ children }: ChatLayoutProps) {
   return (
      <SidebarProvider
         className="!absolute !inset-0 !min-h-0 !h-full"
         style={CHAT_SIDEBAR_STYLE}
      >
         <SidebarManager name="chat">
            <Sidebar className="border-r" collapsible="none">
               <SidebarHeader className="p-4 pb-2">
                  <span className="text-sm font-medium">Conversas</span>
               </SidebarHeader>
               <SidebarContent>
                  <ThreadList />
               </SidebarContent>
            </Sidebar>
         </SidebarManager>
         <SidebarInset className="flex-1 overflow-hidden">
            <main className="flex h-full px-4 py-2">
               <div className="mx-auto flex h-full w-full max-w-5xl">
                  <RouteTransition>{children}</RouteTransition>
               </div>
            </main>
         </SidebarInset>
      </SidebarProvider>
   );
}

function ChatLayoutMobile({ children }: ChatLayoutProps) {
   const { openSheet } = useSheet();

   return (
      <div className="flex h-full flex-col gap-4">
         <Button
            className="w-fit gap-2"
            onClick={() =>
               openSheet({
                  renderChildren: () => <MobileSidebarBody />,
         
...
```

### apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-layout.tsx

```tsx
import { Button } from "@packages/ui/components/button";
import { SearchInput } from "@packages/ui/components/search-input";
import {
   Sidebar,
   SidebarContent,
   SidebarHeader,
   SidebarInset,
   SidebarManager,
   SidebarProvider,
} from "@packages/ui/components/sidebar";
import { useMediaQuery } from "foxact/use-media-query";
import { Link, useMatches } from "@tanstack/react-router";
import { ChevronLeft } from "lucide-react";
import type * as React from "react";
import { Route } from "@/routes/_authenticated/$slug/$teamSlug/_dashboard/settings";
import { RouteTransition } from "@/components/route-transition";
import { useDashboardSlugs } from "@/hooks/use-dashboard-slugs";
import { SettingsMobileNav } from "./settings-mobile-nav";
import { SettingsSidebar } from "./settings-sidebar";

const SETTINGS_SIDEBAR_STYLE = {
   "--sidebar-width": "16rem",
   "--sidebar": "var(--muted)",
   "--sidebar-foreground": "var(--text-foreground)",
} as React.CSSProperties;

interface SettingsLayoutProps {
   children: React.ReactNode;
}

export function SettingsLayout({ children }: SettingsLayoutProps) {
   const isMobile = useMediaQuery("(max-width: 767px)", false);
   const matches = useMatches();
   const isIndexRoute = matches.at(-1)?.routeId.endsWith("/settings/");
   const { slug, teamSlug } = useDashboardSlugs();
   const { q } = Route.useSearch();
   const navigate = Route.useNavigate();

   if (isMobile && isIndexRoute) return <SettingsMobileNav />;

   if (isMobile) {
      return (
         <div className="flex h-full flex-col gap-4">
            <Button asChild className="w-fit" variant="ghost">
               <Link params={{ slug, teamSlug }} to="/$slug/$teamSlug/settings">
                  <ChevronLeft className="size-4" />
                  Configurações
               </Link>
            </Button>
            <div className="flex-1">
               <RouteTransition>{children}</RouteTransition>
            </div>
         </div>
      );
   }

   return (
      <SidebarProvider
         className="!absolute !inset-0 !min-h-0 !h-full border-l border-white/10 bg-sidebar shadow-xl"
         style={SETTINGS_SIDEBAR_STYLE}
      >
         <SidebarManager name="settings">
            <Sidebar className="border-r" collapsible="none">
               <SidebarHeader className="p-4">
                  <SearchInput
                     onChange={(e) =>
       
...
```

### apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-mobile-nav.tsx

```tsx
import { SearchInput } from "@packages/ui/components/search-input";
import { useNavigate } from "@tanstack/react-router";
import { QuickAccessCard } from "@/components/blocks/quick-access-card";
import { useDashboardSlugs } from "@/hooks/use-dashboard-slugs";
import { Route } from "@/routes/_authenticated/$slug/$teamSlug/_dashboard/settings";
import {
   type SettingsNavItemDef,
   settingsNavSections,
} from "./settings-nav-items";

function flattenItems(items: SettingsNavItemDef[]): SettingsNavItemDef[] {
   return items.flatMap((item) => item.children ?? [item]);
}

export function SettingsMobileNav() {
   const { slug, teamSlug } = useDashboardSlugs();
   const navigate = useNavigate();
   const { q } = Route.useSearch();
   const setQ = Route.useNavigate();

   const query = q.toLowerCase();

   return (
      <div className="flex flex-col gap-4">
         <SearchInput
            onChange={(e) =>
               setQ({
                  search: (prev) => ({ ...prev, q: e.target.value }),
                  replace: true,
               })
            }
            placeholder="Pesquisar configurações..."
            value={q}
         />

         {settingsNavSections
            .filter((section) => section.id !== "organization")
            .map((section) => {
               const filtered = flattenItems(section.items).filter(
                  (item) => !query || item.title.toLowerCase().includes(query),
               );

               if (filtered.length === 0) return null;

               return (
                  <div className="flex flex-col gap-2" key={section.id}>
                     <h2 className="px-2 text-sm font-semibold uppercase tracking-wider text-muted-foreground">
                        {section.label}
                     </h2>
                     <div className="grid gap-2">
                        {filtered.map((item) => (
                           <QuickAccessCard
                              description=""
                              icon={
                                 item.icon ? (
                                    <item.icon className="size-4" />
                                 ) : undefined
                              }
                              key={item.id}
                              onClick={() =>
                                 navigate({
                                    params: { slug, teamSlug
...
```

### apps/web/src/routes/_authenticated/$slug/$teamSlug/_dashboard/settings/-layout/settings-sidebar.tsx

```tsx
import {
   Collapsible,
   CollapsibleContent,
   CollapsibleTrigger,
} from "@packages/ui/components/collapsible";
import {
   SidebarGroup,
   SidebarGroupContent,
   SidebarMenu,
   SidebarMenuButton,
   SidebarMenuItem,
   SidebarMenuSub,
   SidebarMenuSubButton,
   SidebarMenuSubItem,
} from "@packages/ui/components/sidebar";
import { cn } from "@packages/ui/lib/utils";
import { Link, useMatchRoute } from "@tanstack/react-router";
import { ChevronDown, ChevronRight, ExternalLink } from "lucide-react";
import { useDashboardSlugs } from "@/hooks/use-dashboard-slugs";
import {
   setSectionOpen,
   useIsSectionOpen,
} from "@/routes/_authenticated/$slug/$teamSlug/-layout/hooks/use-sidebar-store";
import {
   type SettingsNavItemDef,
   type SettingsNavSection,
   settingsNavSections,
} from "./settings-nav-items";

function matchesSearch(item: SettingsNavItemDef, query: string): boolean {
   const q = query.toLowerCase();
   if (item.title.toLowerCase().includes(q)) return true;
   return Boolean(
      item.children?.some((child) => child.title.toLowerCase().includes(q)),
   );
}

function filterSection(
   section: SettingsNavSection,
   query: string,
): SettingsNavSection {
   if (!query) return section;
   return {
      ...section,
      items: section.items.filter((item) => matchesSearch(item, query)),
   };
}

function useIsHrefActive() {
   const matchRoute = useMatchRoute();
   const { slug, teamSlug } = useDashboardSlugs();
   return (href: string) =>
      Boolean(matchRoute({ to: href, params: { slug, teamSlug } }));
}

function NavItemWithChildren({ item }: { item: SettingsNavItemDef }) {
   const { slug, teamSlug } = useDashboardSlugs();
   const isActive = useIsHrefActive();
   const sectionId = `settings:item:${item.id}`;
   const isUserOpen = useIsSectionOpen(sectionId, false);

   const visibleChildren = item.children;
   if (!visibleChildren || visibleChildren.length === 0) return null;

   const isChildActive = visibleChildren.some((child) => isActive(child.href));
   const isExpanded = isUserOpen || isChildActive;

   return (
      <Collapsible
         onOpenChange={(open) => setSectionOpen(sectionId, open)}
         open={isExpanded}
      >
         <SidebarMenuItem>
            <CollapsibleTrigger asChild>
               <SidebarMenuButton
                  className={cn(isChildActive && "text-primary")}
               >
       
...
```


## Package Files Materialized

- `source_examples/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/chat/layout/chat-layout.tsx`
- `source_examples/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-layout.tsx`
- `source_examples/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/layout/settings-sidebar.tsx`
- `source_examples/apps/landing/src/components/navbar.tsx`
- `source_examples/packages/ui/src/components/sidebar.tsx`
- `source_examples/apps/web/src/routes/_authenticated/slug/teamSlug/_dashboard/settings/settings/ui/session-details-form.tsx`

## Next Design-System Work

- Use these source paths and snapshots as evidence before writing `DESIGN.md`.
- Convert the inventory above into a Claude Design-style package: `README.md`, `SKILL.md`, `colors_and_type.css`, `preview/colors-*`, `preview/typography-specimens.html`, `preview/spacing-*`, `preview/components-*`, `preview/brand-assets.html`, `ui_kits/app/`, and preserved `assets/`, `build/`, or `fonts/` when evidence exists.
- `ui_kits/app/index.html` must be a browser-reviewable component entry: load `../../colors_and_type.css`, load or import at least three files from `ui_kits/app/components/`, and mount the composed UI through ReactDOM/Babel or compiled browser-ready JavaScript. Do not duplicate a static HTML mock when modular component files exist.
- `ui_kits/app/components/App.jsx` (or equivalent app shell) must compose source-backed role components such as Sidebar, AssistantsList, ChatArea, InputBar, and MessageBubble, not merely list their filenames.
- Claude-style UI-kit entry skeleton for direct JSX kits:
  - `<script src="https://unpkg.com/react@18.3.1/umd/react.development.js"></script>`
  - `<script src="https://unpkg.com/react-dom@18.3.1/umd/react-dom.development.js"></script>`
  - `<script src="https://unpkg.com/@babel/standalone@7.29.0/babel.min.js"></script>`
  - `<link rel="stylesheet" href="../../colors_and_type.css">`
  - `<div id="root"></div>`
  - Load role components from `components/*.jsx` with `<script type="text/babel" src="components/ComponentName.jsx"></script>`.
  - Mount with `const { App } = window; const root = ReactDOM.createRoot(document.getElementById("root")); root.render(<App />);`.
- Preserve at least three high-signal source examples outside `context/` under `source_examples/` when reusable component snapshots exist, so future agents can compare generated components against original source structure.
- When a captured asset path begins with `build/`, copy the snapshot back into a root `build/` path with its original filename, such as `context/.../files/build/icon.png` -> `build/icon.png`. Do not satisfy build/runtime icon evidence by only renaming those files into `assets/`.
- Make `preview/brand-assets.html` visibly load preserved asset files from `assets/` or `build/`; do not redraw captured logos/icons as inline placeholders.
- Extract concrete colors, typography, spacing, radius, component behavior, assets, and product tone only when supported by inspected files.
- If evidence is missing or ambiguous, mark that uncertainty instead of inventing tokens.
