# skill-data-provision

Database and cache per environment: production protected, previews isolated, local stays local.

Part of [dxbh-skills](https://github.com/dxbh0517/dxbh-skills). Browse all skills at
[skills.dxbh.dev](https://skills.dxbh.dev).

## What it does

Provision a new project's database and cache per the conventions profile and connect each environment to its own data - production to the protected production branch or instance, every preview to its own branch, staging to a staging branch, local machines to local containers and never to anything hosted. Uses the hosting marketplace integration or the provider directly, as the profile says; sets restore windows and preview compute limits; creates a dedicated production cache and reuses a shared non-production cache with key prefixes; moves connection values only through 0600 temp files; gives dashboard click-paths where no API exists. Neon, Supabase, PlanetScale, Postgres, SQLite/D1/Turso, Upstash, Redis.

Goal: from the first deploy, production data is reachable only by production, every other environment has its own data, and no laptop or agent shell holds a hosted connection string.

## Install

```sh
# 1. skills CLI
npx skills add dxbh0517/skill-data-provision

# 2. hub installer
git clone https://github.com/dxbh0517/dxbh-skills && ./dxbh-skills/install.sh data-provision

# 3./4. manual: clone and symlink into your harness's skills folder
git clone https://github.com/dxbh0517/skill-data-provision
ln -s "$PWD/skill-data-provision/skills/data-provision" ~/.claude/skills/data-provision   # Claude Code
# or ~/.agents/skills/data-provision, ~/.cursor/skills/data-provision, ~/.codex/skills/data-provision
```

## Triggers

Use when the user says "add a database to the new project", "provision Neon for this app", "add Upstash Redis", "set up the staging database", or as phase 4 of new-project.

Not for auditing or repairing an existing project's environment separation (environment-model, infra-audit).

Works alongside [new-project](https://skills.dxbh.dev/skills/new-project), [environment-model](https://skills.dxbh.dev/skills/environment-model), [secrets-hygiene](https://skills.dxbh.dev/skills/secrets-hygiene), [release-flow](https://skills.dxbh.dev/skills/release-flow) if installed; it does not need them.

## Requirements

- `provider CLI or hosting CLI`
- `jq`
- Harnesses: Claude Code, Codex, Cursor, T3 Code.

## Privacy

Connection strings are set straight into the hosting provider's environments and never printed or written to local files; local `.env` files get local URLs only.

## Development

```sh
python3 tools/check_skill.py
bash tests/run.sh
```

## License

MIT
