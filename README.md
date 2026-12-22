# Ya Wali Digital Solutions (Muhammad Digital Solution)

TanStack Start + React 19 + Tailwind v4 website, exported from Lovable.

## Run locally
    npm install   (or: bun install)
    npm run dev

## Notes
- src/routeTree.gen.ts is generated automatically by the TanStack router plugin on first `dev`/`build`.
- Logo and mascot images are stored in Lovable's asset store
  (see src/assets/*.asset.json). Download them from Lovable and replace
  `logo.url` / `mascot.url` imports with local image files (e.g. src/assets/logo.png).
- public/favicon.png is not included here either; add your own favicon.
- Unused shadcn/ui components were left out. Add any you need with: npx shadcn@latest add <name>
