# Upstash Redis (and QStash) for a new project

Layout: one dedicated database per app for production, named after the app;
one shared non-production database (profile `cache.nonprod_resource`) for
every app's previews and staging, with `CACHE_PREFIX` per environment and
the git branch appended for previews in code. Local: Redis or the Upstash
REST emulator from the shared local services. environment-model's
cache-and-queues reference explains why the prefix and TTL are not optional.

**The Upstash CLI prints passwords** in `redis list`, `redis get` and
`redis create` output. Always pipe through `jq` and select names and ids,
or write single fields to 0600 files.

## Direct (`provisioning: direct`)

```bash
upstash redis list | jq -r '.[] | .database_name + "  " + .primary_region'          # exists? (names only)
upstash redis create --name <name> --region us-east-1 | jq '{database_id, database_name, endpoint}'
umask 077; t=$(mktemp -d)
id=$(upstash redis list | jq -r '.[] | select(.database_name=="<name>") | .database_id')
upstash redis get --db-id "$id" | jq -r '"https://" + .endpoint' > "$t/u"
upstash redis get --db-id "$id" | jq -r .rest_token > "$t/k"
vercel env add UPSTASH_REDIS_REST_URL production --no-sensitive --project <p> --scope S < "$t/u"
vercel env add UPSTASH_REDIS_REST_TOKEN production --sensitive --project <p> --scope S < "$t/k"
printf '%s' '<name>:production:' > "$t/p"; vercel env add CACHE_PREFIX production --no-sensitive --project <p> --scope S < "$t/p"
rm -rf "$t"
```

Shared non-production: same, with the `nonprod` database's id, for
`preview` and `staging`, and `CACHE_PREFIX` = `<name>:preview:` /
`<name>:staging:`. Create the shared database once per account, not per
project (`upstash redis create --name nonprod --region us-east-1`).

Optional: `upstash redis update-budget --db-id <id> ...` for a monthly cap
on pay-as-you-go databases; `enable-eviction` on the shared non-production
database so stale preview keys cannot fill it.

Console fallback: console.upstash.com > Redis > Create database (name,
region); Details > REST API: copy URL and token into the host's env for the
right environment only.

Undo: `upstash redis delete --db-id <id>` and remove the env variables.

## Through the Vercel marketplace (`provisioning: marketplace`)

`vercel integration add upstash/upstash-kv --name <name> -m primaryRegion=iad1 -e production --no-env-pull --scope S`
for production. For the shared non-production database:
`vercel integration resource connect <nonprod> <project> --scope S`, then
untick Production and Development in the connection dialog (environment
selection may only be available in the dashboard: Storage > `<nonprod>` >
Projects > Connect Project). Add `CACHE_PREFIX` per environment as above.

## Code

```ts
// src/lib/cache.ts
import { Redis } from "@upstash/redis";
export const redis = Redis.fromEnv();
const branch = process.env.VERCEL_ENV === "preview" ? `${process.env.VERCEL_GIT_COMMIT_REF ?? "unknown"}:` : "";
export const key = (k: string) => `${process.env.CACHE_PREFIX ?? "local:"}${branch}${k}`;
export const previewTtl = process.env.VERCEL_ENV === "preview" ? 7 * 24 * 3600 : undefined;
```

Rate limiters (`@upstash/ratelimit`) take a `prefix` option: pass
`key("ratelimit")` so preview traffic never shares buckets with production.

Locally `.env.local` points `UPSTASH_REDIS_REST_URL` at the REST emulator
(for example `http://127.0.0.1:8079`, token `dev`).

## QStash

One QStash project per account; separate signing keys are not available per
environment, so previews should use the local QStash dev server
(`npx @upstash/qstash-cli dev`) or skip publishing (`QSTASH_TOKEN` unset in
Preview). Never point preview callbacks at production URLs.
