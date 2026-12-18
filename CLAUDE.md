# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Arcade Vault: a platform for playing games online and competing for the highest scores. The project follows a spec-driven workflow (`/spec` and `/spec-impl`) using skills from `Klerith/fernando-skills` (installed via `npx skills@latest add Klerith/fernando-skills`). The codebase is currently the untouched Create Next App scaffold (`app/layout.tsx`, `app/page.tsx`).

## Commands

- `npm run dev` — dev server (http://localhost:3000)
- `npm run build` / `npm start` — production build / serve
- `npm run lint` — ESLint (flat config in `eslint.config.mjs`)
- No test runner is configured yet.

## Next.js version caveat

Next 16.5.3 + React 19.3.1 — newer than most training data, with breaking changes. Before writing Next.js code, read the relevant guide in `node_modules/next/dist/docs/` (see `AGENTS.md`). Notably, `next.config.ts` enables `cacheComponents` and `partialPrefetching` (affecting how dynamic/cached data is handled in the App Router) and `experimental.agentFeedback`.

## Architecture notes

- App Router only (`app/`); path alias `@/*` maps to the repo root.
- Tailwind CSS v4 is wired through Turbopack: `next.config.ts` has a `turbopack.rules` entry running `*.css` through `@tailwindcss/turbopack`; styles come from `@import "tailwindcss"` in `app/globals.css` (theme tokens in `@theme inline`, no tailwind config file).
- Layout components use the globally generated `LayoutProps<"/">` type (no import needed); fonts are Geist via `next/font/google`.
- `README.md` is written in Spanish, but per the user's global instructions, respond in English.
