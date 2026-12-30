---
title: Tech stack
updated: 2026-12-30
---

# Tech stack

Status: `decided` (owner approved) · `detected` (read from the code, not yet confirmed) ·
`proposed` (waiting for the owner).

ADR numbers refer to the [habit-tracking v1.0 design](../features/habit-tracking/v1.0/design.md#key-decisions).

## Applications

| App / service | Path | Kind | Skill |
|---|---|---|---|
| web | `.` (repository root) | Vite SPA, installable, no backend | `web-developer` |

## Frontend

| Concern | Choice | Version | Status | Decision |
|---|---|---|---|---|
| Framework and rendering | React, client-only, built with Vite | React 19, Vite 8 | decided | ADR-001 |
| Language | TypeScript, strict | 7 | decided | |
| Styling | Tailwind CSS (`@tailwindcss/vite`) | 4 | decided | |
| Components | shadcn/ui (on Radix), Lucide icons | shadcn CLI 4 | decided | |
| Routing | TanStack Router | 1 | decided | |
| Local database | IndexedDB through Dexie | 4 | decided | ADR-002 |
| Reading data in components | `useLiveQuery` (`dexie-react-hooks`) | 4 | decided | ADR-003 |
| Client state | URL search params, then `useState`; no store library | | decided | ADR-003 |
| Forms | React Hook Form | 7 | decided | |
| Validation | Zod | 4 | decided | ADR-006 |
| Charts | Recharts through shadcn/ui `chart`, lazy-loaded; heatmap is our own | 3 | decided | ADR-007 |
| Dates | Own small module on `YYYY-MM-DD` strings; `Intl` for display | | decided | ADR-005 |
| Offline and install | `vite-plugin-pwa` (Workbox) | 2 | decided | ADR-008 |

## Testing

| Level | Tool | Status |
|---|---|---|
| Unit | Vitest 5 with V8 coverage | decided |
| Component and data | Vitest, React Testing Library 16, `fake-indexeddb` 6 | decided |
| End to end | Playwright 1.66 on Chromium, Firefox and WebKit, against the production build | decided |
| Accessibility | `@axe-core/playwright` | decided |
| Performance | Playwright on Chromium, 4× CPU slowdown, reference data set | decided |

## Infrastructure and delivery

| Concern | Choice | Status | Decision |
|---|---|---|---|
| Package manager | npm, Node.js 22 | decided | |
| Lint and format | Biome 2 | decided | ADR-009 |
| Hosting | Cloudflare Pages (static files) | decided | ADR-010 |
| CI | GitHub Actions | decided | |

## Commands

Created by the setup task; run from the repository root.

| Check | Command |
|---|---|
| Install | `npm ci` |
| Dev server | `npm run dev` |
| Lint and format check | `npm run lint` |
| Type-check | `npm run typecheck` |
| Unit and component tests | `npm test` |
| Tests with coverage | `npm run test:coverage` |
| Build | `npm run build` |
| End-to-end tests | `npm run test:e2e` |
| Performance tests | `npm run test:perf` |

## Ruled out

| Technology | Reason | Decided |
|---|---|---|
| | | |

## Change log

| Date | Change | Decision |
|---|---|---|
| 2026-12-30 | First version, approved by the owner | habit-tracking v1.0 |
