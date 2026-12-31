# Winds – Replit workspace

The Winds frontend is in `artifacts/winds-site/`. See [README.md](README.md) for local setup and build commands.

- Run `pnpm --filter @workspace/winds-site run dev` for the frontend.
- Set `PORT=3000` and `BASE_PATH=/` for development and builds.
- Run `pnpm run typecheck` for workspace-wide checks.

## Shared scaffold

The workspace includes an Express API server, a UI sandbox, OpenAPI client packages, and PostgreSQL/Drizzle utilities inherited from the Replit template. They are separate from the frontend instructions above.

- `pnpm --filter @workspace/api-server run dev` starts the API server on port 5000.
- `pnpm --filter @workspace/api-spec run codegen` regenerates client types from the API spec.
- `pnpm --filter @workspace/db run push` updates the development DB schema. Database commands need `DATABASE_URL`.

Do not commit database credentials.
