# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start development server (http://localhost:3000)
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

## Architecture

This is a **Next.js 16 App Router** project using TypeScript and Tailwind CSS v4.

- `app/` — App Router directory. `layout.tsx` is the root layout (sets up Geist fonts and metadata); `page.tsx` is the home route (`/`).
- `app/globals.css` — Global styles; imports Tailwind via `@import` and defines CSS custom properties for light/dark theming (`--background`, `--foreground`).
- `public/` — Static assets served at the root path.
- Path alias `@/*` maps to the project root (configured in `tsconfig.json`).

**Key versions:** Next.js 16, React 19, Tailwind CSS v4 (via `@tailwindcss/postcss`), TypeScript 5 with strict mode.
