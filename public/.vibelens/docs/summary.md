<!-- vibelens format:1 -->
# Next Template

A minimal, production-ready Next.js starter with App Router, SCSS styling, and strict code quality tooling baked in from day one.

## Overview

Next Template is a lean starting point for building modern web applications with Next.js 15 and React 19. Rather than shipping a bloated boilerplate packed with features you might never use, it focuses on getting the fundamentals right: a clean project structure, sensible TypeScript defaults, and an opinionated code quality pipeline that catches problems before they reach production.

The template uses the Next.js App Router exclusively, which means your pages are defined as React Server Components by default and client interactivity is opt-in. Styling is handled through SCSS modules and a global stylesheet that sets up CSS custom properties for theming, including automatic dark mode support via the `prefers-color-scheme` media query. The result is a project that looks polished out of the box while remaining easy to customize.

Under the hood, ESLint and Prettier work together to enforce consistent code style. The ESLint configuration is comprehensive, pulling in plugins for TypeScript, React hooks, accessibility, security, and unused imports. Prettier handles formatting with an import-sorting plugin that keeps your import blocks organized automatically. Together, these tools mean you spend less time debating style and more time building features.

## Key Features

### App Router Architecture
Built on the Next.js 15 App Router with file-system-based routing. Pages live in `src/app/` and are React Server Components by default, giving you automatic code splitting and streaming out of the box.

### SCSS Module Styling
Combines global SCSS for design tokens and resets with scoped SCSS modules for component-level styles. CSS custom properties power a light/dark theme that responds to the user's system preference.

### Strict TypeScript
TypeScript is configured in strict mode with bundler-style module resolution. Path aliases (`@/*`) point to `src/`, keeping imports clean as the project grows.

### Comprehensive Linting
A flat ESLint config layers Next.js core web vitals checks, TypeScript-aware rules, React hooks validation, JSX accessibility audits, and security pattern detection into a single pipeline.

### Automatic Import Sorting
Prettier's import sorting plugin organizes imports into logical groups (React, third-party, relative) and removes unused imports on save, keeping files tidy without manual effort.

### VibeLens Integration
Ships with the VibeLens documentation bar, providing interactive project documentation directly in the browser during development and beyond.

## How It Works

### 1. Clone and Install
Pull down the template repository and run `pnpm install`. The `pnpm` package manager is pinned to version 9.15.9 via the `packageManager` field, ensuring consistent installs across machines.

### 2. Start the Dev Server
Run `pnpm dev` to launch the Next.js development server with Turbopack, the Rust-based bundler that delivers near-instant hot module replacement as you edit files.

### 3. Build Your Pages
Add new routes by creating folders and `page.tsx` files inside `src/app/`. The template includes a home page and an account page as examples of the file-system routing pattern.

### 4. Style with SCSS
Write global design tokens in `globals.scss` and component-scoped styles in `*.module.scss` files. The Sass preprocessor is included as a dependency, so SCSS works immediately.

### 5. Ship It
Run `pnpm build` to produce an optimized production build, then `pnpm start` to serve it. The project is ready for deployment on Vercel, Docker, or any Node.js hosting platform.

## Use Cases

### Standalone Web Applications
Use this as the foundation for a new web app when you want a clean, well-configured starting point without the overhead of a full-stack framework.

### Monorepo Frontend Package
Drop this into a pnpm workspace as the `packages/web` directory. The `outputFileTracingRoot` setting in `next.config.ts` is already configured to handle parent lockfiles gracefully.

### Prototyping and Proof of Concepts
The minimal footprint makes it ideal for quickly spinning up a prototype. You get TypeScript safety, styling, and linting without spending time on setup.

## Built With

Next.js 15, React 19, TypeScript, SCSS modules, ESLint 9 with flat config, Prettier with import sorting, and pnpm for package management.
