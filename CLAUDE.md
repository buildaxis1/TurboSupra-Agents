# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A **Next.js 16 App Router** application with React 19, TypeScript 5, and Tailwind CSS v4.

## Development Commands

### Package Management
- `npm install` - Install dependencies
- `npm ci` - Install dependencies for CI/CD

### Build Commands
- `npm run build` - Build for production
- `npm run dev` - Start development server (Next.js)
- `npm start` - Start production server (after build)

### Code Quality Commands
- `npm run lint` - Run ESLint (eslint-config-next with core-web-vitals + typescript rules)
- `npx tsc --noEmit` - Run TypeScript type checking

## Technology Stack

- **Next.js 16** - React framework with App Router, SSR/SSG
- **React 19** - UI library
- **TypeScript 5** - Static type checking (strict mode enabled)
- **Tailwind CSS v4** - Utility-first CSS (via `@tailwindcss/postcss`)
- **ESLint 9** - Linting with `eslint-config-next` (Core Web Vitals + TypeScript rules)

## Project Structure

```
app/                # Next.js App Router pages and layouts
├── layout.tsx      # Root layout
├── page.tsx        # Home page
└── globals.css     # Global styles
public/             # Static assets
next.config.ts      # Next.js configuration
tsconfig.json       # TypeScript configuration (strict, noEmit)
eslint.config.mjs   # ESLint flat config
postcss.config.mjs  # PostCSS config (Tailwind v4)
```

## TypeScript Guidelines

- `strict: true` is enabled in `tsconfig.json`
- `moduleResolution: "bundler"` — use for Next.js compatibility
- Path alias `@/*` maps to the project root
- Avoid `any` — use `unknown` when type is truly unknown
- Prefer interfaces over types for object shapes

## Next.js App Router Conventions

- All routes live in `app/` using file-system routing
- Use `layout.tsx` for shared UI, `page.tsx` for route pages
- Server Components by default; add `"use client"` only when needed (event handlers, hooks, browser APIs)
- Use `next/image` for optimized images, `next/link` for navigation
- Environment variables: prefix with `NEXT_PUBLIC_` for client-side access

## Code Quality Standards

- ESLint enforces Core Web Vitals rules and Next.js TypeScript best practices
- No Prettier configured — do not add Prettier formatting steps
- No test framework configured — do not assume Jest/Vitest/Playwright are available

## Security Guidelines

- Sanitize user inputs
- Use HTTPS for API calls
- Store sensitive data in environment variables (`.env.local`)
- Run `npm audit` to check for vulnerabilities

## Development Workflow

### Before Starting
1. `npm install`
2. Copy `.env.local.example` to `.env.local` if it exists
3. `npm run dev` to start the dev server

### Before Committing
1. `npm run lint` — fix any ESLint errors
2. `npx tsc --noEmit` — fix any TypeScript errors
3. `npm run build` — verify the production build succeeds
