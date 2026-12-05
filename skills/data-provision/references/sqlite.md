# SQLite, Turso/libSQL, Cloudflare D1

| Provider | Production | Preview / staging | Local |
| --- | --- | --- | --- |
| SQLite file (single server, Fly volume) | file on a persistent volume, Litestream backup to object storage | separate file per preview app | `./data/dev.db`, git-ignored |
| Turso | `turso db create <name> --group <g>`; token `turso db tokens create <name>` into a 0600 file, then the host's production env | `turso db create <name>-preview-<branch> --from-db <name>-seed` (schema + seed parent, not production) | `turso dev` or a local file |
| Cloudflare D1 | `wrangler d1 create <name>-prod`; binding in `wrangler.jsonc` `[env.production]` | `wrangler d1 create <name>-preview` bound in `[env.preview]` | `wrangler d1 ... --local` |

Migrations: `wrangler d1 migrations apply <db> --env <env>` from the deploy
job; Turso/libSQL with Drizzle (`drizzle-kit migrate`). No branching, so
`database.preview` is effectively "own database per preview" or a shared
preview database.

Undo: `turso db destroy <name>`, `wrangler d1 delete <name>`.
