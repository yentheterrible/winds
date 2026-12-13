# Winds

Website source for the Winds project. The site presents product information, feature sections, community resources, access information and pricing.

Built with React, TypeScript, Vite and Tailwind CSS in a pnpm workspace.

## Local development

Install dependencies from the repository root using Node.js and pnpm:

```sh
corepack enable
pnpm install --frozen-lockfile
```

Set `PORT=3000` and `BASE_PATH=/` in the environment, then run:

```sh
pnpm --filter @workspace/winds-site run dev
```

For the frontend type check and build:

```sh
pnpm --filter @workspace/winds-site run typecheck
pnpm --filter @workspace/winds-site run build
```

The build requires the same environment variables.

## Structure

| Path | Purpose |
| :--- | :--- |
| `artifacts/winds-site/` | Website, layout and feature sections. |
| `artifacts/api-server/` | API workspace. |
| `artifacts/mockup-sandbox/` | UI experiments. |
| `lib/` | Shared packages. |
| `vercel.json` | Production build and routing configuration. |

## Deployment

Vercel installs dependencies with the frozen pnpm lockfile, builds the Winds frontend, and publishes `artifacts/winds-site/dist/public/`. Single-page application routes are rewritten to `index.html`.

Website content is separate from the underlying product implementation.
