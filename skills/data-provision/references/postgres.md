# Plain Postgres, and ORM wiring for any Postgres

## Contents

- [Provisioning without branching](#provisioning-without-branching)
- [Local database per checkout](#local-database-per-checkout)
- [ORM wiring](#orm-wiring)

## Provisioning without branching

RDS, Cloud SQL, Azure, self-hosted, Fly or Render Postgres:

| Environment | Database |
| --- | --- |
| production | its own instance or database, deletion protection on, automated backups on, a role with only the app's grants |
| staging | separate database (another instance on paid plans, or another database on a non-production instance) |
| preview | one shared `<name>_nonprod` database with a schema per preview (`SET search_path`/Prisma `?schema=pr_<n>`), created and dropped by CI; or one database per preview if creation is cheap |
| local | shared local Postgres, own database per checkout |

Create roles and databases with `psql` from a machine that is allowed to
reach the instance (never the laptop for production; use the provider's
console or a one-off CI job). Pass connection strings through 0600 files.

## Local database per checkout

The profile's `local_services.scripts.ensure_db` (or project-bootstrap's
`ensure-db.sh` copied into the repo) creates `<name>` on the shared local
Postgres, `<name>_wt_<id>` per git worktree (cloned from the main one when
idle), and `<name>_shadow` with `--shadow`. The setup task writes the URL
into `.env.local` and refuses hosted hosts. Database names come from the
folder name with non-alphanumerics replaced by `_` (`acme-notes` →
`acme_notes`).

## ORM wiring

### Prisma 7

- `prisma.config.ts` holds the URLs (not `schema.prisma`). Load
  `.env.local` first, like Next.js and mise do, and read with
  `process.env` (Prisma's `env()` throws when unset, which breaks
  `prisma generate` in CI):

  ```ts
  import { config } from "dotenv";
  import { defineConfig } from "prisma/config";
  config({ path: [".env.local", ".env"], quiet: true });
  export default defineConfig({
    schema: "prisma/schema.prisma",
    migrations: { path: "prisma/migrations", seed: "tsx prisma/seed.ts" },
    datasource: {
      url: process.env.DATABASE_URL ?? "",
      ...(process.env.SHADOW_DATABASE_URL ? { shadowDatabaseUrl: process.env.SHADOW_DATABASE_URL } : {}),
    },
  });
  ```
- Driver adapter: `@prisma/adapter-pg` + `pg`; the client is generated in
  `postinstall` so CI can typecheck.
- Pin `prisma`, `@prisma/client` and `@prisma/adapter-pg` to the same exact
  version (`pnpm add -D prisma@7.x.y`): Prisma's npm `latest` tag has pointed
  at a major-version release candidate, and a bare `pnpm add -D prisma`
  then mixes a pre-release CLI with a stable client.
- `db:check` = `prisma migrate diff --from-migrations prisma/migrations --to-schema prisma/schema.prisma --exit-code`,
  which needs a **shadow database** it wipes each run: a local
  `<name>_shadow`, never a hosted one.
- Migrations on deploy use the direct URL (`DATABASE_URL_UNPOOLED` or
  `DIRECT_URL`), not the pooled one.
- pnpm 10: add `prisma`, `@prisma/engines` and `@prisma/client` to
  `pnpm.onlyBuiltDependencies` if install scripts are needed.

### Drizzle

`drizzle.config.ts` reads `DATABASE_URL`; `db:migrate` = `drizzle-kit
generate`, `db:deploy` = `drizzle-kit migrate`, `db:check` = `drizzle-kit
check` (no shadow database needed).

### Scripts

Every script that migrates, seeds or resets runs the guard first:
`"db:migrate": "tsx scripts/guard-db.ts && prisma migrate dev"`. The
contract names (`db:migrate`, `db:deploy`, `db:seed`, `db:reset`,
`db:check`) are project-bootstrap's.
