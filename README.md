# Soe Aung · Portfolio

A responsive frontend developer portfolio built with Nuxt. It presents professional experience, projects, and case studies with light and dark themes.

## Stack

- [Nuxt](https://nuxt.com/) 4, [Vue](https://vuejs.org/) 3, and TypeScript
- [UnoCSS](https://unocss.dev/) for utility styles, icons, and web fonts
- [PrimeVue](https://primevue.org/) 4 with the Aura theme
- [Nuxt Image](https://image.nuxt.com/) and [Nuxt Color Mode](https://color-mode.nuxtjs.org/)
- [Vitest](https://vitest.dev/) and Nuxt Test Utils for testing

## Getting started

Use Node.js 22 to match the CI workflow. Install dependencies and start the development server.

```bash
npm ci --legacy-peer-deps
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the production application |
| `npm run preview` | Preview the production build |
| `npm run generate` | Generate a static site |
| `npm run lint` | Run ESLint |
| `npm run typecheck` | Check TypeScript and Vue types |
| `npm run test` | Run Vitest |

GitHub Actions runs lint, type checking, and a production build on pushes and pull requests targeting `main`.

## Project structure

```text
pages/              File-based routes, including /works and project detail pages
components/         Project cards and case study components
layouts/            Shared navigation and theme toggle
utils/worksData.ts  Portfolio project data and case study content
assets/css/         Global styles
public/images/      Portfolio screenshots and other images
tests/              Component, page, and data tests
```

To update a project, edit its entry in `utils/worksData.ts`. Project slugs are used for the `/works/[slug]` routes.
