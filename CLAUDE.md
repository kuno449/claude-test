# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm start` — run the dev server (`ng serve`) at `http://localhost:4200/` with live reload.
- `npm run build` — production build via `@angular/build:application` (output: `dist/`, default config is `production`).
- `npm run watch` — incremental development build with `--watch`.
- `npm test` — Karma + Jasmine test runner (`ng test`). Use `ng test --include='**/app.spec.ts'` (or a similar glob) to run a single spec file; use Jasmine's `fdescribe` / `fit` to focus a single suite or test.
- `ng generate <schematic> <name>` — scaffold components/directives/pipes/services. Component selector prefix is `app` (see `angular.json`).

There is no lint script configured. End-to-end testing (`ng e2e`) has no framework wired up by default.

## Architecture

Angular 20 application bootstrapped as a **standalone-component, zoneless, signals-based** app — there are no `NgModule`s.

- **Bootstrap chain:** `src/main.ts` → `bootstrapApplication(App, appConfig)` → `src/app/app.config.ts` registers providers (`provideRouter(routes)`, `provideZonelessChangeDetection()`, `provideBrowserGlobalErrorListeners()`) → `src/app/app.ts` is the root `App` component, which hosts `<router-outlet>` and is rendered into `<app-root>` in `src/index.html`.
- **Routing:** declared in `src/app/app.routes.ts` as a flat `Routes` array (currently empty). Add new routes here; lazy-load with `loadComponent` for standalone components.
- **Change detection:** zoneless (`provideZonelessChangeDetection()`), so Zone.js is **not** patching async APIs. State that drives the view must go through signals (`signal`, `computed`, `effect`) or explicit `ChangeDetectorRef.markForCheck()` — plain mutation of class fields will not trigger re-render.
- **Build pipeline:** uses the new `@angular/build` builders (not the legacy `@angular-devkit/build-angular`). Static assets are served from `public/` (mounted at the web root), global styles from `src/styles.css`. Production budgets: 500 kB warn / 1 MB error initial bundle; 4 kB / 8 kB per component style.
- **TypeScript:** `strict` plus `noImplicitOverride`, `noPropertyAccessFromIndexSignature`, `noImplicitReturns`, `noFallthroughCasesInSwitch`. Angular compiler runs with `strictTemplates` and `strictInjectionParameters` — template type errors are build errors.
- **Formatting:** Prettier config lives inline in `package.json` (100-col, single quotes, Angular parser for `*.html`). No separate `.prettierrc`.