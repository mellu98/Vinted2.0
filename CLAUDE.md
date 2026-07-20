# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## ⚠️ Not the Next.js you know

This project uses **Next.js 16.2.2** with React 19. APIs, conventions, and file structure may differ
from your training data (which likely predates this version). Before writing App Router code, data
fetching, config, or anything Next.js-specific, check `node_modules/next/dist/docs/` for the current
API and heed any deprecation notices there.

## Commands

- `npm run dev` — start the dev server (http://localhost:3000)
- `npm run build` — production build
- `npm run start` — run the production build
- `npm run lint` — ESLint (flat config in `eslint.config.mjs`, extends `next/core-web-vitals` + `next/typescript`)

There is no test runner configured in this repo.

## Architecture

**Gifter** — a Vinted-style app for giving away/finding free items, built with the Next.js App Router.

### Routing (`src/app`)

Two route groups under the App Router, both wrapping their own `layout.tsx`:
- `(auth)` — `login`, `register` (unauthenticated flows).
- `(main)` — the authenticated app shell: `home`, `search`, `categories`, `categories/[slug]`,
  `item/[id]`, `item/new`, `chat`, `chat/[id]`, `profile`, `profile/edit`, `profile/favorites`,
  `user/[id]`, `notifications`, `leaderboard`.

`src/components/layout/header.tsx` and `bottom-nav.tsx` provide the persistent app chrome used by the
`(main)` layout.

### Data layer — everything is mocked, client-side

There is no backend/API/database. All app data lives in `src/lib/mock-data.ts` (users, items,
categories, conversations, transactions, reviews, notifications) and is exported as static arrays/
constants (e.g. `CURRENT_USER`, `MOCK_ITEMS`, `MOCK_NOTIFICATIONS`).

App state is managed with **Zustand** stores in `src/lib/store.ts`, seeded directly from the mock
data:
- `useAuthStore` — current user / auth state
- `useItemsStore` — item list + favorites (a `Set<string>` of item IDs)
- `useNotificationStore` — notifications + unread count
- `useSearchStore` — search/filter state (`SearchFilters`)

When adding a feature that needs "persisted" data, extend a Zustand store and/or `mock-data.ts` rather
than introducing a real API layer, unless the task explicitly asks for backend integration.

`@tanstack/react-query` is a dependency but there's no live API to fetch from yet — check for existing
usage before assuming it's wired up anywhere.

### Domain model (`src/types/index.ts`)

Central source of truth for domain types: `User`, `Item`, `Category`, `Message`, `Conversation`,
`Transaction`, `Review`, `Notification`, `SearchFilters`, plus string-union enums (`ItemCondition`,
`ItemStatus`, `ListingType`, `TransactionStatus`, `NotificationType`, `BadgeType`). Human-readable
Italian labels for enums are exported as lookup maps (`ITEM_CONDITIONS`, `LISTING_TYPES`,
`TRANSACTION_STATUSES`) — **UI copy is in Italian**, follow that convention for new user-facing strings.

### UI components

- `src/components/ui/*` — shadcn/ui primitives (style `base-nova`, base color `neutral`, icon library
  `lucide-react`). Configured via `components.json`; import via the `@/components/ui` alias rather than
  hand-rolling primitives that shadcn already provides.
- `src/components/items/*` — domain components (`item-card`, `item-grid`).
- `src/components/layout/*` — header/bottom nav chrome.
- Path alias `@/*` → `src/*` (see `tsconfig.json`), matching the shadcn `components.json` aliases
  (`@/components`, `@/lib`, `@/hooks`, `@/components/ui`).

### Styling

Tailwind CSS v4 (`@tailwindcss/postcss`, no `tailwind.config` file — config lives in
`src/app/globals.css` via CSS variables), plus `tw-animate-css` and `class-variance-authority`/
`tailwind-merge` for variant/className composition (see `src/lib/utils.ts` for the `cn()` helper).

### Notable dependencies

- `zod` + `react-hook-form` + `@hookform/resolvers` — form validation.
- `zustand` — client state (see above).
- `next-themes` — light/dark theme.
- `sonner` — toasts, `vaul` — drawers, `embla-carousel-react` — carousels.

### Images

`next.config.ts` sets `images.unoptimized: true` — required since item/avatar images come from mock
data (external/placeholder URLs), not a configured image loader.
