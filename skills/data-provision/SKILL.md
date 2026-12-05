---
name: data-provision
description: Provision a new project's database and cache per the conventions profile and connect each environment to its own data - production to the protected production branch or instance, every preview to its own branch, staging to a staging branch, local machines to local containers and never to anything hosted. Uses the hosting marketplace integration or the provider directly, as the profile says; sets restore windows and preview compute limits; creates a dedicated production cache and reuses a shared non-production cache with key prefixes; moves connection values only through 0600 temp files; gives dashboard click-paths where no API exists. Neon, Supabase, PlanetScale, Postgres, SQLite/D1/Turso, Upstash, Redis. Use when the user says "add a database to the new project", "provision Neon for this app", "add Upstash Redis", "set up the staging database", or as phase 4 of new-project. Not for auditing or repairing an existing project's environment separation (environment-model, infra-audit).
---

# Data provision

Goal: from the first deploy, production data is reachable only by
production, every other environment has its own data, and no laptop or
agent shell holds a hosted connection string.

The model (which environment gets what, preview data policy, side effects)
is the **environment-model** skill's job; this skill creates the
resources for a new project. Read the reference for the profile's
providers only:

| Profile | Reference |
| --- | --- |
| `database.provider: neon` | [references/neon.md](references/neon.md) |
| `supabase` | [references/supabase.md](references/supabase.md) |
| `planetscale` | [references/planetscale.md](references/planetscale.md) |
| `postgres` (RDS, Cloud SQL, self-hosted, Fly/Render Postgres) | [references/postgres.md](references/postgres.md) |
| `sqlite` (SQLite, Turso/libSQL, Cloudflare D1) | [references/sqlite.md](references/sqlite.md) |
| `cache.provider: upstash` | [references/upstash.md](references/upstash.md) |
| `redis` (Redis Cloud, ElastiCache, self-hosted, Valkey) | [references/redis.md](references/redis.md) |

ORM wiring for Postgres (Prisma 7 config, Drizzle, shadow database for
`db:check`) is in [references/postgres.md](references/postgres.md#orm-wiring).

## Rules

- **Billable**: every create here can cost money. Show the plan line (name,
  region, plan, which environments connect) and get a yes per resource.
- **Exists first**: list before create (store/project/database names). A
  resource with the project's name that is already connected to this
  project is a resume; connected elsewhere is a clash: stop and ask.
- **Scopes**: connect hosted databases to Production and Preview (and the
  staging environment), never Development. Development scope flows into
  `.env.local` through `env pull` and from there into every agent command.
- **Values**: never on the command line, never printed, never in local
  files. `umask 077; t=$(mktemp -d)` → write → pipe into the CLI → `rm -rf "$t"`.
  Some provider CLIs print credentials in list/create output (Upstash does):
  filter with `jq` to names and ids before anything reaches the terminal.
- **Order**: preview/staging scopes first, production last; verify each
  before the next.
- **Dashboard-only settings** (for example Neon's "branch per preview" on a
  Vercel-managed connection) get numbered clicks and an evidence check,
  recorded as `manual` in the setup log until verified.

## Workflow

1. **Production resource** in the profile's region, named
   `naming.database` / `naming.cache`, through the marketplace or directly.
2. **Protection and retention**: protect the production branch or enable
   deletion protection; set the restore window (`history_retention_days`);
   cap preview compute (`preview_compute_min`). Point-in-time restore is not
   a backup: release-flow schedules an off-provider dump once there is data.
3. **Previews**: branch per preview where the provider supports it
   (schema + seed per the profile's `preview_data`), else the shared
   non-production database with a per-preview schema or prefix. Preview
   resources must be deleted with their branch.
4. **Staging** (tiers with staging): its own branch or database, schema-only
   or scrubbed, wired to the staging environment's variables.
5. **Cache**: dedicated production instance; previews and staging use the
   shared non-production instance with `CACHE_PREFIX` per environment (and
   the branch for previews) plus a TTL on preview keys.
6. **Local**: the project's own database on the shared local Postgres
   (`ensure-db`: one per checkout, `<name>_wt_<id>` per worktree; plus a
   `_shadow` database for Prisma's drift check), local Redis or the Upstash
   REST emulator. The setup task writes these into `.env.local`.
7. **Guard**: the local migrate/seed guard knows the production host
   (deny-list: add the endpoint to `PROD_DB_HOSTS`; allow-list: nothing to
   add). secrets-hygiene has both guards; the allow-list one is safer.
8. **Migrations on deploy** for the targets in
   `environments.migrate_on_deploy`; previews only after branch-per-preview
   is verified (`MIGRATE_ON_PREVIEW=1`). release-flow's `migrate-on-deploy.mjs`
   implements the decision.

## Verify

- Production, staging, a fresh preview and local each resolve to a
  different database host or branch (compare endpoint ids or hostnames,
  never full URLs).
- No data variable is scoped to Development on the host
  (`vercel env ls`, names and targets only).
- The guard refuses a fake hosted URL locally.
- project-doctor's `env`, `localdb`, `hosting` and `data` groups pass; the
  dashboard-only items it lists as MANUAL have evidence in the setup log.
