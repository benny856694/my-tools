# Pickfun Tools Web

A Vue 3 SPA for managing and pushing firmware to devices, backed by [Convex](https://convex.dev). Includes a VLESS URL modifier utility and SN (serial number) management.

## Features

- **固件推送 (Firmware Push)** — select a firmware and target devices from registered sources to push upgrades; supports SN input with autocomplete.
- **固件管理 (Firmware Management)** — CRUD for firmware records (`name`, `md5`, `size`, `fileName`, `remark`) and download sources.
- **SN 管理 (SN Management)** — CRUD for serial numbers with remarks; server-side paginated firmware update logs with SN filter and delete.
- **VLESS URL Modifier** — parse/modify VLESS share links with IP geolocation lookup (via ipinfo.io).
- Responsive mobile layout with hamburger menu; dark mode; Naive UI (`zhCN` locale).

## Tech Stack

- **Frontend**: Vue 3 + TypeScript + Vite, Naive UI, Tailwind CSS 4, Pinia (persisted), Vue Router, FontAwesome
- **Backend**: Convex (queries/mutations, auto-generated client bindings via `convex-vue`)
- **Testing**: Vitest (unit) + Cypress with Cucumber/BDD (E2E)

## Getting Started

```bash
npm install
```

Create a `.env.local` file (gitignored):

```
VITE_CONVEX_URL=<your-convex-deployment-url>
VITE_IPINFO_TOKEN=<ipinfo.io-api-token>
```

- `VITE_CONVEX_URL` — consumed by the `convex-vue` plugin in `src/main.ts`.
- `VITE_IPINFO_TOKEN` — used by the VLESS URL geolocation feature in `src/utils/utils.ts`.

Then run the dev server:

```bash
npm run dev        # http://localhost:1337
```

## Commands

```bash
npm run dev              # Vite dev server
npm run build            # Type-check (vue-tsc) then production build to docs/
npm run deploy           # npx convex deploy --cmd 'npm run build' — pushes Convex backend + builds frontend
npm run serve            # Preview production build locally

npm run validate:types   # Type-check only
npm run test             # Vitest unit tests
npm run test:watch       # Vitest watch mode
npm run coverage         # Vitest with coverage (80% thresholds)

npm run test:e2e         # Cypress E2E interactive
npm run test:e2e:headless # Cypress E2E headless
npm run test:e2e:setup   # First-time E2E setup

npm run lint             # ESLint --fix on src/
npm run format           # Prettier format all files
```

## Architecture

### Frontend (`src/`)

- **Routes** (lazy-loaded): `/` (HelloWorld demo), `/vlessmod`, `/firmware` (push), `/firmman` (firmware CRUD, hidden from sidebar — Ctrl+Click the header title), `/snman` (SN management).
- **State**: single Pinia store persisted to localStorage via `pinia-plugin-persistedstate`.
- **Theme**: custom Naive UI `GlobalThemeOverrides` green/blue palette (`src/lib/theme.ts`), applied in `App.vue`.
- Path alias `@/` → `src/`.

### Backend (Convex, `convex/`)

Tables in `convex/schema.ts`:

| Table | Fields |
|-------|--------|
| `firmwares` | `name, md5, size, fileName, remark?` |
| `sources` | `name, baseUrl` |
| `serialNumbers` | `sn, remark?` |
| `firmwareUpdateLogs` | `sn, upgradeResult, targetFirmware?` (indexed by `sn`) |

API in `convex/pet.ts`:

| Type | Name | Purpose |
|------|------|---------|
| mutation | `addFirmware` / `updateFirmware` / `removeFirmware` | Firmware CRUD |
| query | `getFirmwares` | List all firmwares |
| query | `getSources` | List download sources |
| query | `getSerialNumbers` | List SNs |
| mutation | `addSerialNumber` / `updateSerialNumber` / `removeSerialNumber` | SN CRUD |
| query | `getFirmwareUpdateLogs` | Server-side paginated logs with SN filter |
| mutation | `addFirmwareUpgradeLog` / `deleteFirmwareUpdateLog` | Log create/delete |

Vue components use `useConvexQuery` / `useConvexMutation` from `convex-vue`. `convex/_generated/` is auto-generated — never edit it directly.

## Deployment

```bash
npm run deploy
```

This runs `npx convex deploy -y --cmd "npm run build"`, which pushes the Convex backend and builds the frontend as part of the deploy.

> Note: GitHub Pages deployment was retired — `docs/` build output is gitignored and the Vite base path is `/`.
