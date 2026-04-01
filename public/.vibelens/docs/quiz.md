<!-- vibelens format:1 -->
# Next Template -- Quiz Questions

Each question has four options. Only one is correct (marked with **bold**).

---

**1. What framework is this project built with?**
@ easy
- A) Create React App
- **B) Next.js**
- C) Vite
- D) Gatsby

? This question is about the core framework used in the template.

> Next.js 15 is the framework, as seen in package.json and the App Router directory structure under src/app/.

---

**2. What package manager does this project use?**
@ easy
- A) npm
- B) yarn
- **C) pnpm**
- D) bun

? Check the packageManager field in package.json.

> The packageManager field in package.json pins pnpm to version 9.15.9.

---

**3. Which directory contains the application pages?**
@ easy
- A) src/pages/
- **B) src/app/**
- C) pages/
- D) app/

? This relates to the Next.js routing convention used in this project.

> The project uses the Next.js App Router, which places pages under src/app/.

---

**4. What CSS preprocessor is used for styling?**
@ easy
- A) Less
- **B) Sass (SCSS)**
- C) Stylus
- D) PostCSS only

? Look at the file extensions of the stylesheets.

> The project uses .scss files and includes the sass dependency in package.json.

---

**5. What is the only client component in this project?**
@ easy
- A) layout.tsx
- B) page.tsx
- **C) DocBar.tsx**
- D) account/page.tsx

? Client components are marked with the 'use client' directive.

> DocBar.tsx is the only file with the 'use client' directive, needed because VibeLens uses browser APIs.

---

**6. What font family is used as the primary sans-serif font?**
@ easy
- A) Inter
- **B) Geist**
- C) Roboto
- D) Arial

? Check the font imports in layout.tsx.

> The layout imports Geist from next/font/google and applies it as --font-geist-sans.

---

**7. How is dark mode implemented in this project?**
@ easy
- A) A JavaScript theme toggle with React state
- B) A ThemeProvider context component
- **C) CSS prefers-color-scheme media query**
- D) A dark class on the HTML element

? Look at how color values change between light and dark in globals.scss.

> Dark mode uses the prefers-color-scheme media query in both globals.scss and page.module.scss with zero JavaScript.

---

**8. What is the minimum Node.js version required?**
@ easy
- A) 16.0.0
- B) 18.0.0
- **C) 20.9.0**
- D) 22.0.0

? Check the engines field in package.json.

> The engines field in package.json specifies node >= 20.9.0.

---

**9. What does the outputFileTracingRoot setting in next.config.ts do?**
@ medium
- A) Sets the output directory for the production build
- **B) Prevents Next.js from walking up the directory tree during builds**
- C) Configures the root path for static file serving
- D) Sets the base URL for API routes

? This setting is important for monorepo compatibility.

> Setting outputFileTracingRoot to the project directory prevents Next.js from finding a parent monorepo lockfile and including unrelated files.

---

**10. What ESLint config format does this project use?**
@ medium
- A) Legacy .eslintrc.json
- B) Legacy .eslintrc.js
- **C) Flat config (eslint.config.mjs)**
- D) Package.json eslintConfig field

? Look at the ESLint configuration filename.

> The project uses eslint.config.mjs, which is the ESLint 9 flat config format.

---

**11. What Prettier plugin is used for import sorting?**
@ medium
- A) prettier-plugin-organize-imports
- **B) @trivago/prettier-plugin-sort-imports**
- C) prettier-plugin-sort-imports
- D) eslint-plugin-import

? Check the plugins array in prettier.config.mjs.

> The prettier.config.mjs file includes @trivago/prettier-plugin-sort-imports in its plugins array.

---

**12. What is the purpose of CSS Modules in this project?**
@ medium
- A) To share styles globally across all components
- B) To load CSS asynchronously at runtime
- **C) To scope class names to the component that imports them**
- D) To compile CSS at runtime in the browser

? CSS Modules prevent style collisions between components.

> CSS Modules generate unique hashed class names at build time, ensuring styles from page.module.scss cannot leak to other components.

---

**13. Why does the ESLint config filter out react-hooks from the FlatCompat layer?**
@ medium
- A) The react-hooks plugin is not needed for server components
- **B) To avoid a plugin conflict with the explicit react-hooks registration below**
- C) React hooks rules are deprecated in ESLint 9
- D) The Next.js config does not include react-hooks

? Look at the .filter() call and the plugins object in the TypeScript files block.

> The compat layer loads react-hooks from next/core-web-vitals, which would conflict with the explicit plugin registration in the TypeScript config block.

---

**14. What value does the trailingComma option have in the Prettier config?**
@ medium
- A) none
- B) es5
- **C) all**
- D) always

? Check prettier.config.mjs for the trailingComma setting.

> The Prettier config sets trailingComma to 'all', which adds trailing commas everywhere including function parameters.

---

**15. What development bundler does the dev script use?**
@ medium
- A) webpack
- B) esbuild
- **C) Turbopack**
- D) Rollup

? Look at the flags passed to the next dev command in package.json.

> The dev script runs next dev --turbopack, enabling the Rust-based Turbopack bundler for faster hot module replacement.

---

**16. What is the TypeScript module resolution strategy set to?**
@ medium
- A) node
- B) classic
- **C) bundler**
- D) node16

? Check the moduleResolution field in tsconfig.json.

> The tsconfig.json sets moduleResolution to bundler, which is optimized for modern bundlers like Turbopack and webpack.

---

**17. Which of these files is excluded from Prettier formatting?**
@ medium
- A) TypeScript files
- **B) SCSS files**
- C) JavaScript files
- D) TSX files

? Check the .prettierignore file.

> The .prettierignore file lists *.css and *.scss, excluding all stylesheet files from Prettier formatting.

---

**18. What React version does this project use?**
@ medium
- A) React 17
- **B) React 19**
- C) React 18
- D) React 16

? Check the dependencies in package.json.

> The package.json lists react at ^19.0.0, meaning React 19.

---

**19. What does the isolatedModules TypeScript option ensure?**
@ medium
- **A) Each file can be independently transpiled without relying on other files**
- B) Each module runs in its own isolated scope at runtime
- C) Modules cannot import from each other
- D) TypeScript compiles each file into a separate output directory

? This setting affects how TypeScript processes individual files.

> Setting isolatedModules to true ensures every file can be processed independently by transpilers like Turbopack that do not perform full program analysis.

---

**20. What is the path alias configured in tsconfig.json?**
@ medium
- A) @components/* maps to src/components/*
- **B) @/* maps to src/***
- C) ~/* maps to src/*
- D) @app/* maps to src/app/*

? Check the paths field in tsconfig.json.

> The paths field maps @/* to ./src/*, so imports like @/app/DocBar resolve to src/app/DocBar.

---

**21. Why is eslint-config-prettier placed last in the ESLint config array?**
@ hard
- A) It needs to run after all other configs for performance reasons
- B) ESLint processes configs in reverse order
- **C) It disables formatting rules from earlier configs that would conflict with Prettier**
- D) It enables Prettier as an ESLint rule

? The ordering of configs in a flat config array matters because later configs override earlier ones.

> eslint-config-prettier disables all ESLint rules that conflict with Prettier. Placing it last ensures it overrides any formatting rules set by earlier config layers.

---

**22. What media query technique prevents sticky hover states on touch devices?**
@ hard
- A) @media (touch: none)
- **B) @media (hover: hover) and (pointer: fine)**
- C) @media (pointer: coarse)
- D) @media not (touchscreen)

? Look at the hover styles section in page.module.scss.

> The page.module.scss file wraps hover effects in @media (hover: hover) and (pointer: fine), which only applies on devices with a precise pointer like a mouse.

---

**23. Why does the tsconfig.json set noEmit to true?**
@ hard
- A) To prevent TypeScript from generating source maps
- B) To reduce the build output size
- **C) Because Next.js handles compilation and TypeScript only performs type checking**
- D) To disable the TypeScript compiler entirely

? Consider the division of responsibilities between TypeScript and Next.js.

> With noEmit true, the TypeScript compiler only checks types without producing output files. Next.js via Turbopack or webpack handles the actual JavaScript compilation.

---

**24. What does color-scheme: dark do in the dark mode media query in globals.scss?**
@ hard
- A) It changes the page background color
- **B) It tells the browser to render built-in UI elements like scrollbars in dark mode**
- C) It activates CSS custom properties for dark mode
- D) It overrides the user system preference

? This property affects browser-native UI elements, not custom styles.

> Setting color-scheme: dark on the html element instructs the browser to render native UI controls like scrollbars and form inputs in their dark variants.

---

**25. What problem does FlatCompat solve when extending next/core-web-vitals?**
@ hard
- A) It converts TypeScript ESLint configs to JavaScript
- **B) It bridges legacy eslintrc-style configs into the ESLint 9 flat config format**
- C) It merges multiple Next.js configurations into one
- D) It enables ESLint to read next.config.ts

? Next.js ESLint configs were written for the older eslintrc format.

> FlatCompat from @eslint/eslintrc converts legacy eslintrc-format configs like eslint-config-next into the flat config format required by ESLint 9.
