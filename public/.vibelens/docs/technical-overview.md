<!-- vibelens format:1 -->
# Next Template -- Technical Overview

A comprehensive technical reference for the Next.js 15 App Router template with SCSS modules, strict TypeScript, and production-grade code quality tooling.

## Contents

- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Frontend](#frontend)
  - [Components](#components)
  - [Routing](#routing)
  - [Fonts](#fonts)
- [Styling](#styling)
  - [Global Styles](#global-styles)
  - [CSS Modules](#css-modules)
  - [Dark Mode](#dark-mode)
- [Configuration](#configuration)
  - [TypeScript](#typescript-configuration)
  - [ESLint](#eslint-configuration)
  - [Prettier](#prettier-configuration)
  - [Next.js](#nextjs-configuration)
- [Development Workflow](#development-workflow)
- [Deployment](#deployment)

## Architecture

The project follows the Next.js App Router architecture, where the file system defines both routes and rendering boundaries.

```
                    Request
                       |
                       v
              +------------------+
              |    Next.js 15    |
              |   App Router     |
              +------------------+
                       |
          +------------+------------+
          |                         |
    Server Components         Client Components
    (layout, pages)           (DocBar only)
          |                         |
          v                         v
   +-------------+          +-------------+
   | HTML + CSS  |          |  Hydrated   |
   | (no JS)     |          |  Widget     |
   +-------------+          +-------------+
          |                         |
          +------------+------------+
                       |
                       v
              +------------------+
              |   Browser        |
              |   CSS handles    |
              |   dark mode      |
              +------------------+
```

The rendering model is server-first. All pages and the root layout are React Server Components, meaning they execute on the server and send only HTML to the browser. The single client component (`DocBar.tsx`) hydrates in the browser to power the interactive VibeLens widget.

Styling is split into two layers: global SCSS for design tokens and resets, and SCSS Modules for component-scoped styles. Dark mode is handled entirely through CSS media queries with zero JavaScript involvement.

## Project Structure

```
template-next-js/
|-- src/
|   `-- app/                    # App Router directory
|       |-- layout.tsx          # Root layout (fonts, nav, global styles)
|       |-- page.tsx            # Home page (/)
|       |-- page.module.scss    # Scoped styles for the home page
|       |-- globals.scss        # Global design tokens and resets
|       |-- DocBar.tsx          # Client component for VibeLens widget
|       `-- account/
|           `-- page.tsx        # Account page (/account)
|-- public/
|   `-- .vibelens/              # VibeLens documentation files
|-- package.json                # Dependencies, scripts, engine constraints
|-- tsconfig.json               # TypeScript compiler options
|-- next.config.ts              # Next.js framework configuration
|-- eslint.config.mjs           # ESLint flat configuration
|-- prettier.config.mjs         # Prettier formatting rules
`-- .prettierignore             # Files excluded from Prettier
```

## Frontend

### Components

The template ships with four components, each serving a distinct role in the architecture.

**RootLayout** (`layout.tsx`) -- The root layout is a React Server Component that wraps every page. It loads the Geist and Geist Mono fonts via [next/font/google](https://nextjs.org/docs/app/building-your-application/optimizing/fonts), applies font CSS custom properties to the `<body>` element, renders a `<nav>` with a link to the account page, and mounts the DocBar. The layout also imports `globals.scss`, which applies to the entire application.

**Home** (`page.tsx`) -- A minimal server component that renders a heading and placeholder paragraph. It serves the root URL (`/`). As a server component, it contributes zero JavaScript to the client bundle.

**AccountPage** (`account/page.tsx`) -- Another minimal server component at the `/account` route. Demonstrates nested routing via the App Router's file-system convention.

**DocBar** (`DocBar.tsx`) -- The only client component in the project, marked with the `'use client'` directive. It imports the [VibeLens](https://www.npmjs.com/package/vibelens) library and its stylesheet, then renders the `<VibeLens>` widget with the application name "Next Template". This component must be a client component because VibeLens uses browser APIs for its interactive documentation panel.

### Routing

Routing uses the [Next.js App Router](https://nextjs.org/docs/app/building-your-application/routing) file-system convention:

| File Path | URL | Component |
|---|---|---|
| `src/app/page.tsx` | `/` | Home |
| `src/app/account/page.tsx` | `/account` | AccountPage |
| `src/app/layout.tsx` | (all routes) | RootLayout wrapper |

To add a new route, create a directory under `src/app/` with a `page.tsx` file. For example, `src/app/settings/page.tsx` would automatically serve `/settings`.

The root layout wraps all pages, providing consistent navigation, font loading, and the DocBar across every route. Nested layouts can be added by placing a `layout.tsx` file in any route directory.

### Fonts

The project uses [next/font/google](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to load two fonts:

- **Geist** (sans-serif) -- Applied as `--font-geist-sans`
- **Geist Mono** (monospace) -- Applied as `--font-geist-mono`

Next.js automatically self-hosts these fonts at build time, inlining the `@font-face` declarations to eliminate external network requests and prevent layout shift (CLS). The font CSS variables are set on the `<body>` element and referenced in stylesheets.

## Styling

### Global Styles

The `globals.scss` file ([Sass documentation](https://sass-lang.com/documentation/)) establishes the design foundation:

- **CSS custom properties** on `:root` for `--background` (#ffffff) and `--foreground` (#171717)
- **Universal reset** using `* { box-sizing: border-box; padding: 0; margin: 0; }`
- **Body defaults** with font-family set to the Geist variable font, anti-aliased text rendering, and overflow-x hidden
- **Link reset** inheriting color and removing text decoration
- **Dark mode override** on `:root` swapping background to #0a0a0a and foreground to #ededed

### CSS Modules

Component-scoped styles use [CSS Modules](https://nextjs.org/docs/app/building-your-application/styling/css-modules) with the `.module.scss` extension. The `page.module.scss` file demonstrates the pattern:

- Local CSS custom properties (`--gray-rgb`, `--button-primary-hover`) defined within the `.page` class
- Grid layout using `grid-template-rows` for a header/main/footer structure
- Responsive breakpoints at 600px adjusting padding, font sizes, and flex direction
- Hover states gated behind `@media (hover: hover) and (pointer: fine)` to avoid sticky hover on touch devices
- Dark mode overrides for both the page tokens and logo inversion

When you import a module (`import styles from './page.module.scss'`), Next.js generates unique class names at build time, ensuring styles never leak between components.

### Dark Mode

Dark mode is implemented as a pure CSS solution using the [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme) media query at two levels:

1. **Global:** `globals.scss` overrides `--background` and `--foreground` and sets `color-scheme: dark` on `<html>`
2. **Component:** `page.module.scss` overrides local tokens like `--gray-rgb` and `--button-primary-hover`

This approach has zero JavaScript cost, no theme flash on page load, and works even with JavaScript disabled.

## Configuration

### TypeScript Configuration

The `tsconfig.json` uses settings optimized for Next.js App Router development. See the [TypeScript documentation](https://www.typescriptlang.org/tsconfig) for details on each option.

| Option | Value | Purpose |
|---|---|---|
| `strict` | `true` | Enables all strict type checks (noImplicitAny, strictNullChecks, etc.) |
| `target` | `ES2017` | Output JavaScript compatible with modern browsers |
| `module` | `esnext` | Use ES module syntax |
| `moduleResolution` | `bundler` | Resolution strategy optimized for bundlers like Turbopack/webpack |
| `jsx` | `preserve` | Let Next.js handle JSX transformation |
| `noEmit` | `true` | TypeScript only checks types; Next.js handles compilation |
| `incremental` | `true` | Cache type-check results for faster subsequent checks |
| `isolatedModules` | `true` | Ensure each file can be independently transpiled |
| `skipLibCheck` | `true` | Skip type checking of `.d.ts` files for faster builds |
| `paths.@/*` | `./src/*` | Path alias so `@/app/DocBar` resolves to `src/app/DocBar` |

The `include` array covers `next-env.d.ts` (Next.js type declarations), all `.ts`/`.tsx` files, and `.next/types/**/*.ts` (generated route types).

### ESLint Configuration

The flat config in `eslint.config.mjs` uses [ESLint 9](https://eslint.org/docs/latest/use/configure/configuration-files-new) format and composes multiple layers. See the [ESLint rules reference](https://eslint.org/docs/latest/rules/) for rule details.

| Layer | Source | What It Covers |
|---|---|---|
| Ignores | Inline config | `node_modules`, `.next`, `out`, `build`, `*.d.ts` |
| Next.js | `next/core-web-vitals`, `next/typescript` via FlatCompat | Core web vitals, image optimization, link usage |
| General JS | Inline rules | `curly`, `no-console` (warn, allow error/warn/info), `no-var`, `prefer-const`, `object-shorthand` |
| Security | `eslint-plugin-security` | eval detection, non-literal fs/regexp/require, timing attacks |
| Unused imports | `eslint-plugin-unused-imports` | Dead import detection and auto-removal |
| TypeScript | `typescript-eslint` with project reference | Type-aware rules: no-floating-promises, no-misused-promises, consistent-type-imports |
| React | `eslint-plugin-react` + `react-hooks` | Rules of hooks, exhaustive deps, jsx-curly-brace-presence |
| Accessibility | `eslint-plugin-jsx-a11y` | anchor-is-valid, no-autofocus |
| Test overrides | File pattern matching | Relaxed rules for test files (any allowed, console allowed) |
| Prettier compat | `eslint-config-prettier` (last) | Disables all formatting rules that conflict with Prettier |

### Prettier Configuration

The `prettier.config.mjs` file defines formatting rules applied by [Prettier](https://prettier.io/docs/en/options.html).

| Option | Value | Effect |
|---|---|---|
| `printWidth` | 80 | Wrap lines at 80 characters |
| `tabWidth` | 2 | Two-space indentation |
| `useTabs` | `false` | Spaces, not tabs |
| `semi` | `true` | Always add semicolons |
| `singleQuote` | `true` | Use single quotes for strings |
| `jsxSingleQuote` | `true` | Use single quotes in JSX attributes |
| `trailingComma` | `all` | Trailing commas everywhere (including function params) |
| `bracketSpacing` | `true` | Spaces inside object braces: `{ key: value }` |
| `arrowParens` | `always` | Always parenthesize arrow function params: `(x) => x` |
| `importOrder` | Custom groups | React first, then CSS, third-party, parent, local |
| `plugins` | `@trivago/prettier-plugin-sort-imports` | Automatic import sorting and grouping |

JSON files use `json5` parser with double quotes and no trailing commas. YAML files use single quotes.

The `.prettierignore` excludes build output, `node_modules`, `.next`, `public/`, CSS/SCSS files, JSON files, and generated GraphQL types.

### Next.js Configuration

The `next.config.ts` file ([Next.js config reference](https://nextjs.org/docs/app/api-reference/config/next-config-js)) contains a single setting:

- **`outputFileTracingRoot`**: Set to the project directory via `path.dirname(fileURLToPath(import.meta.url))`. This prevents Next.js from walking up the directory tree during builds, which is essential when the template lives inside a monorepo with a parent lockfile.

## Development Workflow

The project provides five npm scripts for daily development:

| Command | What It Does |
|---|---|
| `pnpm dev` | Starts the Next.js dev server with [Turbopack](https://turbo.build/pack/docs) for fast HMR |
| `pnpm build` | Creates an optimized production build |
| `pnpm start` | Serves the production build locally |
| `pnpm lint` | Runs `next lint` (ESLint check) |
| `pnpm lint:fix` | Runs ESLint with `--fix` to auto-correct fixable issues |
| `pnpm format` | Runs Prettier to format all files |
| `pnpm format:check` | Checks if all files match Prettier formatting (CI-friendly) |

A typical development flow:

1. Run `pnpm dev` to start the development server
2. Edit components in `src/app/` -- Turbopack provides near-instant hot module replacement
3. Run `pnpm lint:fix` to auto-fix lint issues (unused imports, formatting conflicts)
4. Run `pnpm format` to ensure consistent formatting
5. Run `pnpm build` to verify the production build succeeds before committing

## Deployment

The template is deployment-ready for multiple platforms:

**Vercel** (recommended) -- Connect the repository to [Vercel](https://vercel.com/docs) and it will auto-detect the Next.js framework. No additional configuration is needed. The `pnpm` package manager is detected automatically from the `packageManager` field.

**Docker / Node.js hosting** -- Run `pnpm build` to produce the `.next` output directory, then `pnpm start` to serve it. The `outputFileTracingRoot` setting ensures clean builds even in containerized monorepo environments.

**Static export** -- If server-side features are not needed, add `output: 'export'` to `next.config.ts` to generate a fully static site in the `out/` directory. See the [Next.js static exports guide](https://nextjs.org/docs/app/building-your-application/deploying/static-exports).

The minimum Node.js version is 20.9.0, as specified in the `engines` field of `package.json`.
