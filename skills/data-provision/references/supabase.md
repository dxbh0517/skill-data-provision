# Supabase for a new project

| Step | Command | Fallback |
| --- | --- | --- |
| exists? | `supabase projects list -o json \| jq -r '.[].name' \| grep -x <name>` | |
| create (direct) | dashboard preferred: the CLI (`supabase projects create <name> --org-id <org> --region us-east-1 --db-password ...`) takes the database password as an argument, which lands in shell history and the process list. If you must use it, generate the password into a 0600 file, run it from a non-logging shell, and store the password in the password manager right away | Dashboard > New project (generate password, save it in the password manager) |
| create (Vercel marketplace) | `vercel integration add supabase --name <name> -e production -e preview --no-env-pull --scope S` | Vercel > Storage > Supabase |
| link repo | `supabase link --project-ref <ref>`; migrations in `supabase/migrations` | |
| branching (previews) | Supabase Branching via the GitHub integration: each PR gets a preview branch with migrations + `seed.sql` (paid feature; check the plan) | Project settings > Branching |
| staging | a persistent branch (`supabase branches create staging --persistent`) or a second project | |
| local | `supabase start` (its own containers) or the shared local Postgres with plain migrations | |
| env per environment | `SUPABASE_URL`, anon key (public), service role key (secret: production scope only, never in `NEXT_PUBLIC_*`) | |
| protection | PITR add-on for production (paid); daily backups on paid plans | Database > Backups |
| undo | `supabase projects delete <ref>` (deletes data) | Settings > General > Delete |

Auth redirect URLs must list each environment's URL (production domain,
preview wildcard, localhost), or previews log in to production.
