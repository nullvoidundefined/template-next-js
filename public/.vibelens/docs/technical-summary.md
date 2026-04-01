<!-- vibelens format:1 -->
# Next Template -- Technical Summary

A minimal Next.js 15 App Router starter template with SCSS modules, strict TypeScript, and a comprehensive linting and formatting pipeline.

## Architecture

Next Template follows the standard Next.js App Router architecture with a `src/app` directory structure. All pages are React Server Components by default, with client-side interactivity explicitly opted into via the `'use client'` directive. The project is intentionally thin -- it provides routing scaffolding, global styling foundations, and code quality tooling without imposing any state management, data fetching, or authentication opinions.

The rendering model is server-first. The root layout (`layout.tsx`) is a server component that loads fonts, applies global styles, and renders navigation. Individual pages like the home and account pages are also server components. The only client component is `DocBar.tsx`, which wraps the VibeLens widget and must run in the browser because it relies on DOM APIs.

Styling follows a two-layer approach: a global SCSS file establishes design tokens as CSS custom properties and resets browser defaults, while SCSS modules provide component-scoped styles with auto-generated unique class names. Dark mode is handled entirely through CSS with the `prefers-color-scheme` media query -- no JavaScript theme toggling is needed.

## Stack

| Technology | Version | Role |
|---|---|---|
| Next.js | 15.5.14 | Framework (App Router, Turbopack dev server) |
| React | 19.x | UI rendering |
| TypeScript | 5.x | Type safety |
| Sass | 1.86+ | SCSS compilation |
| ESLint | 9.x | Static analysis (flat config) |
| Prettier | 3.5+ | Code formatting |
| @trivago/prettier-plugin-sort-imports | 5.2+ | Import organization |
| pnpm | 9.15.9 | Package management |
| Node.js | >=20.9.0 | Runtime |
| VibeLens | 2.0+ | In-browser documentation |

## Key Patterns

### Server Components by Default

Every component in this project is a React Server Component unless explicitly marked with `'use client'`. Server components run only on the server during rendering, which means they never add to the client-side JavaScript bundle. This is a fundamental architectural choice in the Next.js App Router -- it optimizes performance by default and forces developers to be intentional about what runs in the browser.

The only client component is `DocBar.tsx`, which imports the VibeLens library. This component needs browser APIs to render its interactive widget, so the `'use client'` directive is required. Every other component, including the root layout, remains on the server.

### File-System Routing

Routes are defined by the directory structure under `src/app/`. A `page.tsx` file at `src/app/page.tsx` serves the root URL (`/`), and `src/app/account/page.tsx` serves `/account`. The `layout.tsx` file wraps all pages with shared UI (navigation, fonts, the DocBar). This convention eliminates the need for a separate routing configuration -- the file system is the router.

Adding a new route is as simple as creating a new directory with a `page.tsx` file. Nested layouts, loading states, and error boundaries can be added following the same file-system conventions documented in the Next.js App Router specification.

### CSS Custom Property Theming

The global stylesheet defines a minimal set of design tokens as CSS custom properties on `:root`:

- `--background` and `--foreground` control the base colors
- `--font-geist-sans` and `--font-geist-mono` are set by Next.js font optimization

A `@media (prefers-color-scheme: dark)` block overrides the color tokens for dark mode. This approach means theming is pure CSS with zero JavaScript, zero hydration cost, and zero flash of incorrect theme on page load.

The page module extends this with additional local tokens (`--gray-rgb`, `--button-primary-hover`) that are also toggled by the dark mode media query.

### Flat ESLint Configuration

The project uses ESLint 9's flat config format rather than the legacy `.eslintrc` format. The configuration is a single `eslint.config.mjs` file that composes multiple rule sets:

1. **Next.js rules** via `next/core-web-vitals` and `next/typescript` (loaded through `FlatCompat` for backward compatibility)
2. **TypeScript rules** via `typescript-eslint` with type-aware checking enabled (connected to `tsconfig.json`)
3. **React and hooks rules** via explicit plugin registration (avoiding conflicts with the Next.js compat layer)
4. **Accessibility rules** via `jsx-a11y`
5. **Security rules** via `eslint-plugin-security`
6. **Import hygiene** via `unused-imports`

Test files get relaxed rules (no `any` warnings, console allowed) through a dedicated config block that targets test file patterns.

### Monorepo-Aware Configuration

The `next.config.ts` file sets `outputFileTracingRoot` to the project directory using `import.meta.url`. This is a subtle but important setting: when this template lives inside a monorepo (e.g., as `packages/web` in a pnpm workspace), Next.js's build-time file tracing would normally walk up the directory tree and find the root lockfile, potentially including files from sibling packages. Pinning the tracing root to the project directory prevents this.

The `packageManager` field in `package.json` similarly ensures that pnpm version 9.15.9 is used regardless of what other projects in a workspace might prefer.

### Prettier and ESLint Coordination

Prettier and ESLint are configured to work together without conflicts. The `eslint-config-prettier` package is included as the last item in the ESLint config array, which disables any ESLint rules that would conflict with Prettier's formatting. This means ESLint handles logic and correctness rules while Prettier handles all formatting decisions.

The `.prettierignore` file excludes CSS, SCSS, and JSON files from Prettier formatting to avoid conflicts with Sass compilation and to preserve intentional JSON formatting.

## Data Flow

1. **Request arrives** -- Next.js receives an HTTP request and matches it to a route in `src/app/`.
2. **Server rendering** -- The matched `page.tsx` and its parent `layout.tsx` render on the server as React Server Components, producing HTML.
3. **Font injection** -- Next.js injects optimized font declarations for Geist and Geist Mono into the HTML `<head>`, preventing layout shift.
4. **Style application** -- Global SCSS (compiled to CSS at build time) applies the base theme. SCSS module classes are resolved to unique hashed names.
5. **Client hydration** -- Only client components (the DocBar) hydrate in the browser. Server components send zero JavaScript to the client.
6. **Theme resolution** -- The browser applies light or dark color tokens based on the user's OS preference, with no JavaScript involvement.

## Decisions

- **SCSS over Tailwind or CSS-in-JS:** SCSS modules provide scoped styling without runtime overhead or utility class proliferation. They are natively supported by Next.js and require no additional configuration beyond the `sass` dependency.
- **Flat ESLint config over legacy `.eslintrc`:** The flat config format is the future of ESLint (legacy format is deprecated in ESLint 9). Adopting it now avoids a future migration.
- **`prefers-color-scheme` over JavaScript theme toggling:** Pure CSS dark mode eliminates theme flash on page load and works even if JavaScript is disabled. A JavaScript toggle can be added later if manual theme switching is needed.
- **Turbopack for development:** The `--turbopack` flag in the dev script enables the Rust-based bundler, which is significantly faster than webpack for hot module replacement during development.
- **Pinned pnpm version:** The `packageManager` field ensures deterministic installs. Every developer and CI environment uses the exact same pnpm version, eliminating "works on my machine" lockfile discrepancies.
