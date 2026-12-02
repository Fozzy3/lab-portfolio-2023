<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Portfolio 2023: An early Angular portfolio, replaced by personal-page"></p>

An early attempt at a personal portfolio, started by Carlos Mora in February 2023 with Angular 15. It never got past the navigation shell and was later replaced by [personal-page](https://github.com/Fozzy3/personal-page).

> **Status:** stopped in 2023. Kept as an archive; not maintained.

## What it does

- Splits the site into three lazy-loaded Angular modules: `web`, `gaming` and `applications`, each with a presentation page and a services or projects page.
- Has a collapsible sidebar built with Boxicons, with a search box and links to the six pages.
- The page bodies are still placeholders ("works!" text).
- The last two commits, by Hector Villa, moved the pages under `view/`, moved the first menu into `select-box/` and added the sidebar. The sidebar labels ("Hello Diet", "Workout Plan") come from a fitness template and were never adapted.

## Stack

Angular 15 · TypeScript · SCSS · Boxicons.

## Run it

Untested since 2023.

```bash
npm install
npm start      # ng serve, http://localhost:4200/
npm run build
```

The `Dockerfile` is an unfinished draft and does not build as written.

## Structure

```
src/app/
  navbar/        sidebar navigation
  select-box/    the first menu, declared but not used
  view/web/      presentation and projects pages
  view/gaming/   presentation and services pages
  view/applications/  presentation and services pages
  app-routing.module.ts  lazy routes, everything else goes to /web
```

## Credits

Carlos Mora, with restructuring and sidebar changes by Hector Villa.
