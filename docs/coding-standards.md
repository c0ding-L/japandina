# Coding Standards — Japandina

> Technical conventions only. Business rules never live here: they come from the
> grilling and the accepted specs in `docs/specs/`. Lines marked **(provisional)**
> are not decided yet; the foundation spec (`/architect`, gate G3) confirms or
> replaces them, and this file is updated in the same change.

## TypeScript

- Strict mode enabled
- No `any` types - use proper typing or `unknown`
- Define interfaces for all props, API responses, and data models
- Use type inference where obvious, explicit types where helpful

## React

- Functional components only (no class components)
- Use hooks for state and side effects
- Keep components focused - one job per component
- Extract reusable logic into custom hooks

## Next.js

- Server components by default
- Only use `'use client'` when needed (interactivity, hooks, browser APIs)
- Use Server Actions for form submissions and simple mutations
- Use API routes when you need:
  - Webhooks (payment providers, messaging, etc.)
  - File uploads with progress tracking
  - Long-running operations
  - Specific HTTP status codes or headers
  - Endpoints for future mobile/CLI clients
  - Third-party integrations
- Otherwise, fetch data directly in server components
- Dynamic routes for detail and listing pages (product, category, seller)

## Mobile-first and performance

From the build plan's non-functional requirements (weak mobile networks, target
under 3 s):

- Design and check at phone width first (360-390 px), then tablet and desktop
- Images through `next/image`, sized and lazy-loaded; never ship an original upload
- Keep client JavaScript small: no client component where a server component works

## Tailwind CSS v4

**CRITICAL**: We are using Tailwind CSS v4, which uses CSS-based configuration.

- **DO NOT** create `tailwind.config.ts` or `tailwind.config.js` files (those are for v3)
- All theme configuration must be done in CSS using the `@theme` directive in `src/app/globals.css`
- Use CSS custom properties for colors, spacing, etc.
- No JavaScript-based config allowed

Example v4 configuration:

```css
@import "tailwindcss";

@theme {
  --color-primary: oklch(50% 0.2 250);
}
```

## File Organization

- Components: `src/components/[feature]/ComponentName.tsx`
- Pages: `src/app/[route]/page.tsx`
- Server Actions: `src/actions/[feature].ts`
- Database queries: `src/lib/db/[feature].ts`
- Types: `src/types/[feature].ts`
- Lib/Utils: `src/lib/[utility].ts`
- Values not decided yet (fees, thresholds, zones…): `src/config/*.ts`, each one
  commented `// PROVISIONAL — not a business rule, see docs/specs/…`

## Naming

- Components: PascalCase (`ProductCard.tsx`)
- Files: Match component name or kebab-case
- Functions: camelCase
- Constants: SCREAMING_SNAKE_CASE
- Types/Interfaces: PascalCase (no prefix)
- Code and identifiers in English; user-facing text in French by default

## Styling

- Tailwind CSS for all styling
- Use shadcn/ui components where applicable. After every `shadcn add`, check the
  generated files: the registry has been seen importing `cn` from an unrelated npm
  package instead of `@/lib/utils`
- No inline styles
- **(provisional)** Light mode first (white background, thin-bordered cards, orange
  accent), dark mode not planned for the first version

## Money

- **(provisional)** Amounts in FCFA (XOF, no minor unit) are stored and computed
  as integers, never as floats
- Format for display with `Intl.NumberFormat("fr-SN")`, in one shared helper

## Database

- **(provisional)** PostgreSQL with Prisma ORM for all database operations
- Always use `prisma migrate dev` for schema changes (not `db push`)
- Run `prisma migrate status` before committing to verify migrations are in sync
- Production deployments must run `prisma migrate deploy` before the app starts
- A migration on a database that holds data follows the G-Irr rules in `AGENTS.md`
  (full backup first; rehearsal on a throwaway copy when destructive)
- A seed that deletes rows never runs against a database that holds real data

## Data Fetching

- Server components fetch directly through `src/lib/db/`
- Client components use Server Actions
- Validate all inputs with Zod

## Error Handling

- Use try/catch in Server Actions
- Return `{ success, data, error }` pattern from actions
- Display user-friendly error messages via toast

## Testing

- Use Vitest, and run it with `npm test`
- Test server actions and utilities only, not components
- Put tests next to the code: `src/lib/format.test.ts`, `src/actions/cart.test.ts`
- Unit tests mock auth, the database client and `next/navigation`; they never reach
  a real service
- **Business rules and invariants** (stock, prices, fees, order states) are written
  test first (TDD, see `AGENTS.md`) and are also tested against a throwaway
  database, never the development one
- Cover the happy path and the error cases
- Only write tests for logic that can really break, not just to raise a number
- End-to-end tests with Playwright (`npm run test:e2e`), installed with the walking
  skeleton, in `e2e/`. Projects: mobile Chromium and mobile WebKit (iPhone) first,
  desktop Chromium second. They run against a throwaway database, in CI on every
  push to `develop`, and must be green before `/finish-milestone`

## Code Quality

- No commented-out code unless specified
- No unused imports or variables
- Keep functions under 50 lines when possible
