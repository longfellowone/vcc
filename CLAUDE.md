# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Astro project using the minimal starter template with Tailwind CSS v4 integrated. Astro is a modern web framework that ships zero JavaScript by default and supports multiple UI frameworks.

## Development Commands

| Command | Purpose |
|---------|---------|
| `npm install` | Install dependencies |
| `npm run dev` | Start dev server at `localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview production build locally |
| `npm run astro -- --help` | Get help with Astro CLI |
| `npm run astro check` | Check for type errors and issues |

## Project Structure

- `src/pages/` - File-based routing; each `.astro` or `.md` file becomes a route
- `src/components/` - Reusable Astro/React/Vue/Svelte/Preact components
- `src/styles/` - Global styles (includes `global.css` with Tailwind imports)
- `public/` - Static assets served as-is (images, fonts, etc.)
- `astro.config.mjs` - Astro configuration (includes Tailwind Vite plugin)
- `tsconfig.json` - TypeScript configuration (extends `astro/tsconfigs/strict`)

## Key Architecture Notes

- **File-based routing**: Pages in `src/pages/` automatically become routes (e.g., `src/pages/about.astro` → `/about`)
- **TypeScript**: Project uses Astro's strict TypeScript configuration
- **Tailwind CSS v4**: Configured via `@tailwindcss/vite` plugin; global styles imported in `src/styles/global.css`
- **Zero-config setup**: Minimal configuration; most defaults come from Astro

## VSCode Setup

- Recommended extension: `astro-build.astro-vscode`
- Debug configuration available for development server
