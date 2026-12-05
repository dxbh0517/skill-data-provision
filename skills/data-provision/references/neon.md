# Neon for a new project

Branch layout, protection caveats and cleanup are in environment-model's
`db-neon` reference; this is the creation path.

## Through the Vercel marketplace (`provisioning: marketplace`)

Creates a Neon project in the Vercel-managed Neon organisation, billed by
Vercel, and injects `DATABASE_URL`, `DATABASE_URL_UNPOOLED`, `PG*`,
`POSTGRES_*` into the connected environments.

| Step | Command | Verify / fallback |
| --- | --- | --- |
| exists? | `vercel api /v1/storage/stores --scope S \| jq -r '.stores[].name' \| grep -x <name>` | |
| create + connect | in the linked folder: `vercel integration add neon --name <name> -m region=iad1 -e production -e preview --no-env-pull --scope S` (regions: `cle1 iad1 pdx1 fra1 lhr1 syd1 sin1 gru1`; `iad1` = AWS us-east-1). Without `-e` it connects **all** environments including Development, and without `--no-env-pull` it writes hosted URLs into `.env.local`. | `vercel env ls --format json \| jq -r '.envs[] \| select(.key=="DATABASE_URL") \| .target'` shows production and preview only. Dashboard: Storage > Create Database > Neon > region > Connect Project with Production + Preview |
| branch per preview | **dashboard only**: Storage > `<name>` > Projects > the project row > ... > edit connection (Deployments Configuration): Preview "Create database branch for deployment" ON, Development OFF > Save | after the next preview deploy, the Neon console (`vercel integration open neon <name>`) lists `preview/<git-branch>` under Branches |
| open console | `vercel integration open neon <name>` (SSO into the managed org) | |
| undo | `vercel integration resource remove <name> --scope S` (**deletes the database**) | |

## Neon API (both routes)

With an organisation API key in `NEON_API_KEY` (create it in the Neon
console > Organization settings > API keys; for the Vercel-managed org open
the console through `vercel integration open`). Read the key into the
environment from a password manager; never echo it.

```bash
api() { curl -sS -H "Authorization: Bearer $NEON_API_KEY" -H 'Content-Type: application/json' "https://console.neon.tech/api/v2$1" "${@:2}"; }
api /projects | jq -r '.projects[] | .id + "  " + .name'                         # find <project_id>
api /projects/<project_id>/branches | jq -r '.branches[] | .id + "  " + .name + "  protected=" + (.protected|tostring)'
api /projects/<project_id>/branches/<main_id> -X PATCH -d '{"branch":{"protected":true}}' | jq .branch.protected
api /projects/<project_id> -X PATCH -d '{"project":{"history_retention_seconds":604800,"default_endpoint_settings":{"autoscaling_limit_min_cu":0.25,"autoscaling_limit_max_cu":2}}}' | jq '.project.history_retention_seconds'
```

Console fallbacks: Branches > main > ... > Set as protected; Settings >
Instant restore (window); Settings > Compute (defaults for new branches).

## Staging branch

```bash
neonctl branches create --project-id <project_id> --name staging --parent main --schema-only
umask 077; t=$(mktemp -d)
neonctl connection-string staging --project-id <project_id> --pooled > "$t/u"
vercel env add DATABASE_URL staging --sensitive --project <p> --scope S < "$t/u"
neonctl connection-string staging --project-id <project_id> > "$t/u"
vercel env add DATABASE_URL_UNPOOLED staging --sensitive --project <p> --scope S < "$t/u"
rm -rf "$t"
```

`--schema-only` keeps production data out of staging (needs a recent
neonctl; console: New branch > "Schema only"). Seed staging with the seed
script. If the Vercel connection dialog lists the staging custom
environment, connecting it there is equivalent and keeps the variables
managed by the integration.

## Directly (`provisioning: direct`)

```bash
neonctl projects create --name <name> --region-id aws-us-east-1 --org-id <org> -o json | jq '{id: .project.id}'
neonctl branches create --project-id <id> --name staging --parent main --schema-only
```

Then the Neon GitHub/Vercel integration for previews, or a CI job that
creates `preview/<branch>` per PR and deletes it on close (Neon publishes
create/delete branch GitHub Actions). Set production variables from
`neonctl connection-string main --pooled` via a 0600 file.

## Guard

Production host prefix for a deny-list guard: the production endpoint id
(`ep-...`) from Branches > main > Computes, or
`api /projects/<id>/endpoints | jq -r '.endpoints[] | select(.branch_id=="<main_id>") | .id'`.
