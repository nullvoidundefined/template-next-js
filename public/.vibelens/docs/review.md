<!-- vibelens format:1 -->
# Next Template -- Code Review

## Executive Summary

This is a well-structured Next.js 15 starter template that gets the fundamentals right. The code quality tooling is comprehensive, the styling approach is clean, and the project is monorepo-aware out of the box. There are a few minor improvements to consider, but nothing that would block production use. Overall, this is a solid foundation for building Next.js applications.

## Severity Legend

| Severity | Meaning |
|---|---|
| CRITICAL | Security vulnerability or data loss risk. Must fix before shipping. |
| HIGH | Bug or significant issue that affects functionality. Fix soon. |
| MEDIUM | Code quality issue or missing best practice. Fix when convenient. |
| LOW | Nitpick, suggestion, or minor improvement. Nice to have. |
| INFO | Observation or recommendation. No action required. |

## Findings

### Unused Page Module Styles -- LOW

The file `page.module.scss` contains an extensive set of styles (`.page`, `.main`, `.ctas`, `.footer`, etc.) but `page.tsx` does not import or use the module at all. The home page renders a plain `<div>` with an `<h1>` and `<p>` without referencing any CSS module classes. This means the SCSS module is dead code that ships with the project but has no effect.

**Recommendation:** Either import and use the module styles in `page.tsx`, or remove `page.module.scss` to avoid confusion. If keeping it as a reference example, add a comment at the top explaining its purpose.

### Missing Favicon and Metadata Assets -- LOW

The `layout.tsx` defines metadata with a title and description, which is good. However, there is no favicon, Open Graph image, or other metadata assets configured. For a template that others will build on, having a placeholder favicon and a complete metadata setup would reduce the "first things to set up" list for users.

**Recommendation:** Add a `src/app/favicon.ico` or `src/app/icon.tsx` and consider adding an `opengraph-image` convention file.

### Navigation Lacks Styling -- LOW

The `<nav>` element in `layout.tsx` contains a bare `<Link>` to `/account` with no CSS classes or styling. While this is clearly placeholder navigation, it could be confusing for developers who expect the template to look complete out of the box.

**Recommendation:** Either add minimal styling to the nav or add a comment indicating it is a placeholder to be replaced.

### Broad .prettierignore Exclusions -- MEDIUM

The `.prettierignore` file excludes all `*.css` and `*.scss` files from Prettier formatting. While this avoids potential conflicts between Prettier and Sass, Prettier does support CSS and SCSS formatting well. Excluding all stylesheets means formatting inconsistencies in those files will not be caught by `pnpm format:check` in CI.

**Recommendation:** Consider removing the `*.css` and `*.scss` exclusions, or at minimum document why they are excluded (e.g., if Prettier's CSS formatting conflicts with a specific Sass pattern being used).

### ESLint FlatCompat Bridge -- INFO

The ESLint configuration uses `FlatCompat` from `@eslint/eslintrc` to bridge the legacy Next.js ESLint config (`next/core-web-vitals`, `next/typescript`) into the flat config format. This works correctly but adds a dependency that can be removed once `eslint-config-next` ships native flat config support. The `.filter()` call to remove the `react-hooks` plugin from the compat layer (to avoid conflicts with the explicit plugin registration below) is a smart workaround.

### No Error or Loading Boundaries -- LOW

The App Router supports `error.tsx`, `loading.tsx`, and `not-found.tsx` convention files for handling error states, loading states, and 404 pages respectively. None of these are present in the template. While not strictly necessary for a starter, they are common enough that including placeholder versions would save setup time.

**Recommendation:** Consider adding minimal `error.tsx`, `loading.tsx`, and `not-found.tsx` files as starting points.

### TypeScript Target vs. Engine Requirement Mismatch -- INFO

The `tsconfig.json` targets `ES2017`, which is conservative given that the `engines` field requires Node.js >= 20.9.0 (which supports up to ES2023+). The target is appropriate for browser compatibility, but it is worth noting that newer syntax features like optional chaining and nullish coalescing are available in ES2020+ and could be targeted if only modern browsers are supported. Since Next.js handles the actual compilation (and `noEmit` is true), this setting primarily affects type checking behavior rather than output.

## What's Done Well

- **Comprehensive ESLint configuration.** The flat config is thorough, layering Next.js, TypeScript, React hooks, accessibility, and security rules with appropriate severity levels. Test files get sensibly relaxed rules. The `eslint-config-prettier` integration at the end prevents formatting conflicts.

- **Monorepo-ready from the start.** The `outputFileTracingRoot` setting in `next.config.ts` and the pinned `packageManager` field in `package.json` show thoughtful preparation for monorepo usage. Many templates break when placed inside a workspace; this one handles it gracefully.

- **Clean separation of global and scoped styles.** The two-layer SCSS approach (global tokens + CSS Modules) is the right architecture. CSS custom properties for theming are native, performant, and work without JavaScript.

- **Pure CSS dark mode.** Using `prefers-color-scheme` at both the global and component level avoids the theme flash problem that JavaScript-based solutions often suffer from. It also works with JavaScript disabled.

- **Smart import sorting.** The Prettier import sorting plugin with a clear group hierarchy (React, CSS, third-party, relative) keeps imports consistently organized across the project without manual effort.

## Recommendations

1. **Clean up or connect the page module styles.** Either wire `page.module.scss` into `page.tsx` to demonstrate the CSS Modules pattern in action, or remove the file. Currently it is an orphaned asset.

2. **Add App Router convention files.** Include minimal `error.tsx`, `loading.tsx`, and `not-found.tsx` files to demonstrate the error and loading boundary patterns. Even placeholder versions help developers understand the available conventions.

3. **Revisit the .prettierignore exclusions.** The broad exclusion of CSS and SCSS files means formatting drift in stylesheets will not be caught. If there is a specific conflict with Sass, document it; otherwise, let Prettier format stylesheets.

4. **Add a basic `<head>` metadata setup.** Include a favicon and consider adding Open Graph metadata defaults. These are among the first things developers add to a new project.

5. **Consider adding a minimal README or setup script.** While the project is self-explanatory to experienced Next.js developers, a brief "getting started" section in the repo would help newcomers hit the ground running.
