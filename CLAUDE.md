# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio site (Spanish-language content) built from a Figma Make export, based on the Figma community template "Free UX/UI Design Portfolio". React 18 + Vite 6 + Tailwind CSS v4, deployed to GitHub Pages.

## Commands

```bash
npm install        # install deps
npm run dev        # Vite dev server
npm run build      # production build to dist/
npm run preview    # serve the built dist/
```

There is no test suite, linter, or `tsconfig.json`; `npm run build` (Vite/esbuild) is the only check, and it strips types without type-checking.

## Deployment

`.github/workflows/deploy.yml` builds and deploys `dist/` to GitHub Pages on every push to `main`. CI rebuilds from source, so the committed `dist/` folder is not what gets deployed. `vite.config.ts` uses `base: '/'`; changing the hosting path (e.g. a project-pages subpath) requires updating `base`.

## Architecture

- Entry: `src/main.tsx` → `src/app/App.tsx` (`RouterProvider`) → `src/app/routes.ts` (`createBrowserRouter` from `react-router` v7).
- Routes: `/` → `pages/Home.tsx`, which stacks the section components (`Navigation`, `Hero`, `About`, `Projects`, `Skills`, `Contact`, `Footer`) on a single page; `/success` → `pages/Success.tsx`.
- In-page navigation uses anchor IDs on `<section>`s (e.g. `id="contacto"`); `src/styles/index.css` sets smooth scrolling and `scroll-margin-top: 80px` to clear the fixed nav.
- Contact form (`components/Contact.tsx`) POSTs via `fetch` to Formspree (`action` attribute on the form) and navigates to `/success` on success.
- `src/app/components/ui/` is a shadcn/ui-style library (Radix + `class-variance-authority` + `cn` from `ui/utils.ts`). Most of it is unused Figma Make scaffolding; the page sections are written with plain Tailwind classes. `components/figma/ImageWithFallback.tsx` is used by `Projects`.
- Animations use `motion` (`import { motion } from 'motion/react'`); icons use `lucide-react`.
- Import alias `@` → `src/`.

## Styling

- Tailwind v4 is configured in CSS, not a JS config: `src/styles/tailwind.css` (`@import 'tailwindcss' source(none)` + `@source` glob), and design tokens (CSS variables, `.dark` variant) in `src/styles/theme.css`. Use token classes like `bg-background`, `text-foreground`, `text-muted-foreground`, `bg-primary`.
- `postcss.config.mjs` is intentionally empty — the `@tailwindcss/vite` plugin handles PostCSS.

## Constraints from the Figma Make template

- `vite.config.ts`: the React and Tailwind plugins must both stay, and never add `.css`, `.tsx`, or `.ts` to `assetsInclude`.
- `guidelines/Guidelines.md` is the Figma Make AI guidelines file; it currently contains only the commented-out template.
