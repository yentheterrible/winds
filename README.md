# Winds

The Winds website, built with React, TypeScript, Vite and Tailwind. This repository contains the site, not the product itself.

## Local development

The workspace currently targets Linux x64; its workspace configuration excludes native binaries for several other platforms.

```sh
corepack enable
pnpm install --frozen-lockfile
```

```sh
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/winds-site run dev
```

The frontend is in `artifacts/winds-site/`.

```sh
pnpm --filter @workspace/winds-site run typecheck
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/winds-site run build
```

GitHub Actions checks the frontend build and types. Vercel publishes `artifacts/winds-site/dist/public/`. Routing and build settings are in [vercel.json](vercel.json).

The other workspace packages are inherited from the original Replit scaffold.
