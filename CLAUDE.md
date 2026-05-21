# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — Next.js dev server with Turbopack
- `npm run build` — production build
- `npm run start` — serve production build
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + TS)
- `npm run typecheck` — `tsc --noEmit`
- `npm run format` — Prettier on `**/*.{ts,tsx}`

No test runner configured.

## Architecture

Next.js 16 App Router + React 19 template wired up as a shadcn/ui workspace. Components ship into this repo (not imported from a package) via the shadcn CLI:

```bash
npx shadcn@latest add <component>
```

shadcn config in `components.json`:
- style `radix-nova`, RSC enabled, TSX, base color `neutral`, CSS variables on
- icon lib `lucide`
- aliases: `@/components`, `@/components/ui`, `@/lib`, `@/lib/utils`, `@/hooks`

TS path alias `@/* -> ./*` (root-relative). Tailwind v4 with PostCSS; tokens live in `app/globals.css` (no `tailwind.config`). Prettier uses `prettier-plugin-tailwindcss` with `tailwindFunctions: ["cn", "cva"]` — class strings inside `cn(...)` and `cva(...)` get sorted.

Component pattern (see [components/ui/button.tsx](components/ui/button.tsx)): `cva` for variants, `data-slot` / `data-variant` / `data-size` attrs for styling hooks, `asChild` prop via `radix-ui` `Slot.Root`, classes merged through `cn` (= `twMerge(clsx(...))` in [lib/utils.ts](lib/utils.ts)). Follow this shape when adding new UI primitives.

Theming via `next-themes` in [components/theme-provider.tsx](components/theme-provider.tsx): `attribute="class"`, `defaultTheme="system"`, `enableSystem`. Includes a global `d` hotkey that toggles light/dark (skipped when typing in inputs/contenteditable). Root layout wires Geist (heading), Inter (sans), Geist Mono (mono) as CSS vars `--font-heading` / `--font-sans` / `--font-mono`.

## Conventions

- Prettier: no semicolons, double quotes, 2-space, trailing comma `es5`, 80 col
- Generated shadcn components land in `components/ui/` — keep them editable in place (don't re-wrap into separate abstraction layers)
