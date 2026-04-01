<!-- vibelens format:1 -->
# What's In Your Toolbox

A plain-language glossary of every technology in this project, what it does, and why it was chosen.

## The Foundation

### JavaScript
**What it is:** The programming language that web browsers understand natively. Every interactive website on the internet runs JavaScript.

**What it does in this project:** JavaScript is the base language everything else compiles down to. Your React components, Next.js pages, and build scripts all ultimately become JavaScript that runs in the browser or on the server.

**Why this and not something else:** There is no alternative for browser code. JavaScript is the only language browsers execute directly, which makes it the universal language of web development.

**Learn more:** [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

### TypeScript
**What it is:** A superset of JavaScript that adds static type checking. You write TypeScript, and a compiler translates it to plain JavaScript.

**What it does in this project:** TypeScript catches bugs at development time by verifying that your functions receive the right types of data. It is configured in strict mode here, meaning it enforces the highest level of type safety.

**Why this and not something else:** Plain JavaScript lets type errors slip through silently until they crash at runtime. TypeScript surfaces those errors in your editor as you type, saving hours of debugging.

**Learn more:** [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)

### React
**What it is:** A JavaScript library for building user interfaces using reusable components. Created by Meta (Facebook).

**What it does in this project:** React is the rendering engine. Every page and piece of UI is a React component that describes what should appear on screen. When data changes, React efficiently updates only the parts of the page that need to change.

**Why this and not something else:** React has the largest ecosystem of any UI library, with extensive community support, rich tooling, and seamless integration with Next.js. Alternatives like Vue or Svelte are capable, but React's ecosystem is unmatched.

**Learn more:** [React Documentation](https://react.dev/)

### Next.js
**What it is:** A full-stack React framework that handles routing, server-side rendering, bundling, and deployment. Built by Vercel.

**What it does in this project:** Next.js provides the App Router for file-system-based routing, server components for performance, Turbopack for fast development builds, and optimized production output. It is the backbone of the entire application.

**Why this and not something else:** Next.js is the most popular React framework and the one recommended by the React team. It handles the complex infrastructure (routing, code splitting, server rendering) so you can focus on building features.

**Learn more:** [Next.js Documentation](https://nextjs.org/docs)

### Node.js
**What it is:** A runtime that lets you execute JavaScript outside of a web browser, typically on a server.

**What it does in this project:** Node.js runs the Next.js development server, the build process, and all the command-line tools (ESLint, Prettier). The project requires Node.js version 20.9.0 or higher.

**Why this and not something else:** Next.js is built on Node.js. Using Node also means your frontend and tooling share the same language (JavaScript/TypeScript), simplifying the development experience.

**Learn more:** [Node.js Documentation](https://nodejs.org/en/docs)

### pnpm
**What it is:** A fast, disk-efficient package manager for JavaScript projects. An alternative to npm and yarn.

**What it does in this project:** pnpm installs and manages all the project's dependencies. It is pinned to version 9.15.9 via the `packageManager` field in `package.json` to ensure everyone on the team uses the exact same version.

**Why this and not something else:** pnpm is faster than npm, uses less disk space by sharing packages across projects via hard links, and has first-class support for monorepo workspaces. It avoids the phantom dependency issues that npm allows.

**Learn more:** [pnpm Documentation](https://pnpm.io/)

## Styling

### Sass (SCSS)
**What it is:** A CSS preprocessor that extends CSS with features like variables, nesting, and mixins. SCSS is the syntax variant that looks like regular CSS.

**What it does in this project:** Sass compiles `.scss` files into standard CSS. The project uses it for the global stylesheet (`globals.scss`) and component-scoped styles (`page.module.scss`). It allows nesting selectors and using CSS custom properties for theming.

**Why this and not something else:** Sass adds just enough power on top of CSS to keep stylesheets organized without requiring a CSS-in-JS library or utility framework. It is well-supported by Next.js with zero configuration.

**Learn more:** [Sass Documentation](https://sass-lang.com/documentation/)

### CSS Modules
**What it is:** A pattern where CSS class names are automatically scoped to the component that imports them, preventing style collisions.

**What it does in this project:** Files named `*.module.scss` are treated as CSS Modules by Next.js. When you import `styles` from `page.module.scss`, each class name gets a unique hash so it cannot accidentally affect other components.

**Why this and not something else:** CSS Modules give you the isolation benefits of CSS-in-JS without the runtime overhead. They work naturally with SCSS and are built into Next.js.

**Learn more:** [Next.js CSS Modules](https://nextjs.org/docs/app/building-your-application/styling/css-modules)

### CSS Custom Properties
**What it is:** Native CSS variables (the `--variable-name` syntax) that can be read and updated anywhere in your stylesheets.

**What it does in this project:** Global design tokens like `--background` and `--foreground` are defined on `:root` and toggled between light and dark values using the `prefers-color-scheme` media query. This powers the automatic dark mode.

**Why this and not something else:** CSS custom properties are native to the browser, require no build step, and can be updated dynamically. They are the standard way to implement theming in modern CSS.

**Learn more:** [MDN Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)

### Google Fonts (Geist)
**What it is:** Next.js has a built-in font optimization system that self-hosts Google Fonts to avoid external network requests.

**What it does in this project:** The layout loads Geist (sans-serif) and Geist Mono (monospace) fonts via `next/font/google`. These are applied as CSS custom properties (`--font-geist-sans`, `--font-geist-mono`) on the `<body>` element.

**Why this and not something else:** Next.js font optimization eliminates layout shift by inlining font declarations at build time. Self-hosting also means no requests to Google's servers, improving both performance and privacy.

**Learn more:** [Next.js Font Optimization](https://nextjs.org/docs/app/building-your-application/optimizing/fonts)

## Code Quality

### ESLint
**What it is:** A static analysis tool that scans your code for common mistakes, potential bugs, and style violations.

**What it does in this project:** ESLint runs a comprehensive set of rules covering TypeScript correctness, React hooks usage, JSX accessibility, security patterns, and unused imports. It is configured using the modern flat config format (`eslint.config.mjs`).

**Why this and not something else:** ESLint is the standard JavaScript/TypeScript linter with the largest plugin ecosystem. No serious JavaScript project ships without it.

**Learn more:** [ESLint Documentation](https://eslint.org/docs/latest/)

### Prettier
**What it is:** An opinionated code formatter that automatically reformats your code to a consistent style.

**What it does in this project:** Prettier enforces single quotes, trailing commas, 80-character line width, and two-space indentation. The `@trivago/prettier-plugin-sort-imports` plugin also sorts and groups your import statements automatically.

**Why this and not something else:** Prettier eliminates all formatting debates. You write code however you like, and Prettier makes it consistent. It integrates with ESLint via `eslint-config-prettier` to avoid rule conflicts.

**Learn more:** [Prettier Documentation](https://prettier.io/docs/en/)

### eslint-plugin-jsx-a11y
**What it is:** An ESLint plugin that checks your JSX for accessibility issues.

**What it does in this project:** It warns about common accessibility mistakes like missing alt text on images, invalid anchor elements, and elements that receive click handlers without keyboard support.

**Why this and not something else:** Web accessibility is a legal requirement in many jurisdictions and a moral imperative everywhere. Automated checks catch the low-hanging fruit.

**Learn more:** [jsx-a11y GitHub](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)

### eslint-plugin-security
**What it is:** An ESLint plugin that detects common security anti-patterns in JavaScript code.

**What it does in this project:** It warns about dangerous patterns like `eval()` usage, non-literal regular expressions, non-literal `require()` calls, and potential timing attacks.

**Why this and not something else:** Security vulnerabilities are expensive to fix after deployment. Catching risky patterns at lint time is the cheapest possible defense.

**Learn more:** [eslint-plugin-security GitHub](https://github.com/eslint-community/eslint-plugin-security)

### eslint-plugin-unused-imports
**What it is:** An ESLint plugin that detects and can automatically remove unused import statements.

**What it does in this project:** It flags any import that is not referenced in the file. Combined with the `--fix` flag, it automatically cleans up dead imports when you run `pnpm lint:fix`.

**Why this and not something else:** Unused imports add visual noise and can increase bundle size if tree-shaking misses them. This plugin keeps files clean.

**Learn more:** [unused-imports GitHub](https://github.com/sweepline/eslint-plugin-unused-imports)

### VibeLens
**What it is:** A documentation and learning tool that embeds an interactive bar into your application.

**What it does in this project:** The `DocBar` component renders the VibeLens widget, which provides in-browser documentation including summaries, technical overviews, quizzes, and code reviews for the project.

**Why this and not something else:** VibeLens is purpose-built for project documentation and developer education, making it easy to onboard new team members or explore an unfamiliar codebase.

**Learn more:** [VibeLens on npm](https://www.npmjs.com/package/vibelens)

## Config Files Explained

### package.json
The project manifest. Lists every dependency, defines the available scripts (`dev`, `build`, `lint`, `format`), pins the pnpm version, and sets the minimum Node.js version.

### tsconfig.json
TypeScript compiler configuration. Enables strict mode, sets the compilation target to ES2017, uses bundler module resolution for Next.js compatibility, and defines the `@/*` path alias pointing to `src/`.

### next.config.ts
Next.js configuration. Currently sets `outputFileTracingRoot` to the project directory, which prevents Next.js from walking up the file system and picking up a parent monorepo's lockfile during builds.

### eslint.config.mjs
The ESLint flat configuration. Extends Next.js core web vitals and TypeScript recommended rules, adds plugins for accessibility, security, React hooks, and unused imports, and defines rule severities for the entire project.

### prettier.config.mjs
Prettier formatting configuration. Sets single quotes, trailing commas, 80-character print width, and configures the import sorting plugin with a specific group ordering (React first, then CSS, then third-party, then relative imports).

### .prettierignore
Tells Prettier which files to skip. Ignores build output, `node_modules`, the `.next` cache, CSS/SCSS files (to avoid conflicts with Sass), JSON files, and generated GraphQL types.
