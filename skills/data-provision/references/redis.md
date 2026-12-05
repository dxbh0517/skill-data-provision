# Redis (Redis Cloud, ElastiCache, Memorystore, self-hosted, Valkey)

| Environment | Instance |
| --- | --- |
| production | its own instance or database, TLS, auth, no public access where the host allows private networking |
| staging, preview | a shared non-production instance with `CACHE_PREFIX=<name>:<env>:` (plus the branch for previews) and TTLs on preview keys; or Redis logical databases (`/1`, `/2`) when the provider allows them |
| local | shared local Redis (`redis://127.0.0.1:<port>`), prefix `<name>:local:` |

Provisioning is provider-specific (Redis Cloud: `rediscloud` API or
dashboard; AWS: `aws elasticache create-serverless-cache`; Fly:
`flyctl redis create` (Upstash-backed)). Whatever the route:

- `REDIS_URL` for production goes into the host's production scope from a
  0600 file; the non-production URL into preview/staging only.
- Set `maxmemory-policy` to `allkeys-lru` or `volatile-ttl` on the shared
  non-production instance so abandoned preview keys cannot exhaust it.
- BullMQ and other queues: separate queue names per environment
  (`<name>:<env>:<queue>`), never a preview worker on production queues.

Undo: delete the instance and the env variables.
