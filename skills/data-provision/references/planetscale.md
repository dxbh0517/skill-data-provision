# PlanetScale for a new project (MySQL/Vitess or Postgres)

| Step | Command | Fallback |
| --- | --- | --- |
| exists? | `pscale database list --org <org> -f json \| jq -r '.[].name' \| grep -x <name>` | |
| create | `pscale database create <name> --org <org> --region us-east` (Postgres: `--engine postgresql`) | Dashboard > New database |
| production branch | `pscale branch promote <name> main --org <org>` then enable safe migrations (MySQL: deploy requests only) | Branch > Settings |
| previews / dev | `pscale branch create <name> pr-<n> --from main`; schema changes go through deploy requests (`pscale deploy-request create`) | |
| credentials | `pscale password create <name> <branch> <label> -f json \| jq -r '.connection_strings.general' > "$t/u"` (0600 file), then into the host's env for that environment | Branch > Connect |
| local | local MySQL/Postgres container (or `pscale connect` proxy to a dev branch, never `main`) | |
| undo | `pscale branch delete`, `pscale database delete <name>` | |

MySQL/Vitess: no foreign keys by default; Prisma needs `relationMode = "prisma"`.
