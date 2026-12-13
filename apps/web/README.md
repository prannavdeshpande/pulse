# Pulse web dashboard

This folder contains the Next.js 14 frontend, built with React, TypeScript, Tailwind CSS, and Lucide icons.

## Folders

- [`app/`](app/README.md) — App Router layout, page, and global styles.

## Files

- [`package.json`](package.json) — Frontend scripts and direct dependencies.
- [`package-lock.json`](package-lock.json) — Exact npm dependency resolution used by `npm ci`.
- [`next.config.mjs`](next.config.mjs) — Next.js configuration, including React strict mode.
- [`postcss.config.js`](postcss.config.js) — Registers Tailwind CSS and Autoprefixer with PostCSS.
- [`tailwind.config.ts`](tailwind.config.ts) — Tailwind content paths, dark mode, and project theme extensions.
- [`tsconfig.json`](tsconfig.json) — TypeScript compiler settings, strict checking, and `@/*` path alias.
- [`next-env.d.ts`](next-env.d.ts) — Next.js-generated TypeScript references.

Run `npm ci` followed by `npm run dev` from this folder to start the development server. The dashboard currently displays static sample metrics/targets; its development-token button calls the API at `http://localhost:8080`.
