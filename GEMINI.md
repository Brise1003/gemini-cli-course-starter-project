# FoodSmash - Gemini CLI Starter Project

This project is a Nuxt 3 application designed as a playground for learning and demonstrating the capabilities of the Gemini CLI. It allows users to browse and "smash" together different food items to find unique combinations.

## Project Overview

- **Framework:** [Nuxt 3](https://nuxt.com/) (Vue.js 3)
- **Language:** TypeScript
- **Styling:** Vanilla CSS (global styles in `app/assets/css/main.css`)
- **Icons:** [Lucide Vue Next](https://lucide.dev/guide/packages/lucide-vue-next)
- **Testing:** [Vitest](https://vitest.dev/) with [@nuxt/test-utils](https://nuxt.com/docs/getting-started/testing)

## Key Directories

- `app/`: The main application source code.
  - `pages/`: File-based routing for the application (e.g., `index.vue`, `create.vue`).
  - `layouts/`: Shared page layouts (e.g., `default.vue`).
  - `assets/css/`: Global CSS styles.
- `test/`: Test suites, primarily using Vitest.
  - `nuxt/`: Integration tests for Nuxt components and pages.
- `public/`: Static assets like favicon and robots.txt.

## Building and Running

- **Install dependencies:**
  ```bash
  npm install
  ```
- **Run development server:**
  ```bash
  npm run dev
  ```
  The app will be available at `http://localhost:3000`.
- **Run tests:**
  ```bash
  npm run test
  ```
- **Build for production:**
  ```bash
  npm run build
  ```
- **Preview production build:**
  ```bash
  npm run preview
  ```

## Development Conventions

- **Components:** Use the `<script setup lang="ts">` syntax for all Vue components.
- **Styling:** Prefer using the utility and component classes defined in `app/assets/css/main.css`.
- **Testing:** Add tests for new pages or complex components in the `test/nuxt/` directory. Use `mountSuspended` from `@nuxt/test-utils/runtime` for component testing.
- **Routing:** Follow Nuxt's file-based routing by adding `.vue` files to the `app/pages/` directory.
- **Aditional coding preferences:**

- Do not use semicolons for any JavaScript/TypeScript.
- Do not use Tailwind classes in component templates.
- Keep project dependencies minimal.
- Use relative imports and NOT a path alias.