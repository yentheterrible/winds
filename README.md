# Winds

Source for the Winds website. The frontend is built with React, TypeScript, Vite and Tailwind in a pnpm workspace. The underlying product is separate from this repo.

## Local development

```sh
corepack enable
pnpm install --frozen-lockfile
```

Set `PORT=3000` and `BASE_PATH=/` before running:

```sh
pnpm --filter @workspace/winds-site run dev
```

The site is in `artifacts/winds-site/`. The same environment variables are needed for its build.

```sh
pnpm --filter @workspace/winds-site run typecheck
pnpm --filter @workspace/winds-site run build
```

Vercel publishes `artifacts/winds-site/dist/public/`. Routing and build settings are in [vercel.json](vercel.json).
