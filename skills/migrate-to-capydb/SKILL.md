---
name: migrate-to-capydb
description: "Moves a project's Postgres database to CapyDB (managed Postgres, one isolated database per project) and proves the app runs on it: scans the repo, finds the real source, creates or links the project, moves schema and data, converts Supabase RLS or the Neon driver, removes stale env vars, compares checksums, cuts over and keeps a rollback. Use when asked to migrate to CapyDB from Supabase, Neon, RDS, Render, Railway, PlanetScale, local Docker or another Postgres host. For everyday work on a CapyDB database use capydb; for a risky change to one use capydb-safe-changes."
compatibility: "Needs the capydb CLI (written against 2.2.1), psql, and pg_dump and pg_restore for dump-based paths."
---

# Migrate to CapyDB

Move this project's Postgres database to CapyDB and leave the app running on it, verified.

CapyDB is plain Postgres. It has no PostgREST, auth service, file storage or realtime. If the app uses those from its current provider, they are separate pieces of work: say so at the start, and move the database first.

This workflow needs a shell with the project checked out and the `capydb` CLI installed, as in Claude Code. Without one, explain the plan and give the user the commands to run; do not try to move the data through the connector's SQL tools.

## Ground rules

- **Read-only until the plan is agreed.** Scan and probe freely. Creating a project (it may be billed), loading data, stopping the old database, changing deployed environments and decommissioning the source each need the user's go-ahead, unless their request already covers that step.
- Never write to, stop or delete the source without explicit permission. Take a fresh backup of it before cutover.
- Connection strings contain passwords. Keep them in env files or shell variables. Never print them in chat, commits or reports.
- Do not downgrade a language, tool or library. Refactor in place, with no parallel files or shims.
- Follow the project's rules on committing. If it has none, leave the changes uncommitted for review.
- If a step is blocked, finish the rest and report exactly what is left.
- The CLI changes. Run `capydb version` and check `--help` for a command before relying on a flag shown here.

## 0. Establish the facts

Probe; do not infer from an env file.

```bash
capydb doctor                                          # CLI, sign-in, link, env files
capydb migrate scan .                                  # offline: provider, auth, data layer, plan
capydb migrate scan . --source-url "$SRC_DIRECT"       # adds read-only probes of the live source
capydb migrate scan . --portfolio ..                   # sibling repos that use the same database
```

If the CLI is not signed in, ask the user to do it (see `capydb auth --help`). Then find the database the app really uses:

```bash
ls -la .env*          # every env file, not only .env
docker ps             # a local source is often a container
psql "$SRC_DIRECT" -c "select version();"
```

Record the Postgres major version, tables with exact `count(*)`, sequences (`select * from pg_sequences`), extensions (`select extname from pg_extension`), RLS policies, and every consumer: apps, workers, scripts, cron jobs, sibling repos.

**If the source is dead** (project deleted, host not found), stop and tell the user. The job becomes schema from the repo, with no data move and no rollback.

Present the plan: source and target versions, transport for the data, expected downtime, consumers to switch, separate workstreams, rollback.

## 1. Create or link the project

```bash
capydb regions
capydb create --name <name> --region <region> --source-url "$SRC_DIRECT"   # takes the source's major version
# or, for an existing project:
capydb link --project <slug>
```

Without `--source-url` or `--postgres-version`, the server's default major version is used, which may be older than the source. If the source is not reachable from here, pass `--postgres-version` yourself.

`--overwrite-env` replaces existing database variables. Before using it, keep a copy of the old values outside version control: the rollback needs them.

This writes `.capydb/project.json` (ids, no secrets) and puts connection strings in an env file, usually `.env.local`. There are two endpoints, and they are not interchangeable:

| Variable | Port | Use |
|---|---|---|
| `DATABASE_URL`, `DATABASE_POOL_URL` | 6432 | App traffic, through PgBouncer in transaction mode |
| `DATABASE_DIRECT_URL` | 5432 | Migrations, DDL, `pg_dump`, `pg_restore`, admin |

On the pooled endpoint, turn off the driver's prepared statements (`prepare: false` in postgres.js) and keep its pool small; use `max: 1` for serverless.

## 2. Remove env shadowing

This is the most common silent failure: an old `DATABASE_URL` in another file wins, and the app keeps using the old database while everything looks migrated.

1. Read the `ENV SHADOWING` warnings from `capydb migrate scan` and the matching check in `capydb doctor`.
2. List the variables by name, without values:
   ```bash
   grep -rnoE "^(export )?(DATABASE|POSTGRES|SUPABASE_DATABASE|DIRECT|PG)[A-Z_]*=" . --include=".env*" --exclude-dir=node_modules
   ```
3. Choose one file to own the database credentials and remove these variables from the others.
4. List every variable the database client reads, in order. In `SUPABASE_DATABASE_URL ?? DATABASE_URL`, the stale one wins. Remove the fallback.
5. Check scripts and configs that load env files themselves, such as `drizzle.config.ts` and seed scripts. dotenv does not overwrite a variable that is already set, so load the highest-priority file first:
   ```ts
   config({ path: ".env.local" });
   config({ path: ".env" });
   ```

`capydb doctor --fix` applies the mechanical fixes and asks before removing anything. Do not add `--yes` without the user's agreement.

## 3. Provider-specific code

**Neon driver.** Both commands can preview first:

```bash
capydb migrate codemod neon .            # dry run; add --write to apply
capydb migrate deps --dry-run            # package.json only, if the codemod is not used
```

Handle by hand the call sites the codemod reports but does not rewrite.

**Supabase RLS.** `auth.uid()`, `auth.jwt()` and the `anon` and `authenticated` roles do not exist on plain Postgres. Convert the policies from the live database, because migration folders drift:

```bash
capydb migrate rls --source-url "$SRC_DIRECT"      # add --uid-type text for non-uuid ids such as Clerk's
```

Read its report. The app must now set the session context that the report describes. If the browser queried Supabase directly, that access needs a server layer; raise it as a separate workstream before going on. Never turn RLS off to get past an error.

## 4. Move the schema

- **Schema managed in the repo** (Drizzle, Prisma, SQL migrations): preferred. Apply it with the project's own migration command over the **direct** URL. This leaves old provider defaults behind.
- **Schema only in the live database:** import schema and data together in step 5.

With drizzle-kit, set `schemaFilter: ["public"]`. Otherwise its diff can offer to drop objects that belong to preinstalled extensions. Read any generated `DROP` before applying it.

## 5. Move the data

Stop writes to the source first, or use the follow path. Always run the preflight:

```bash
capydb import preflight --project <slug> --source-url "$SRC_DIRECT"
```

| Situation | Command |
|---|---|
| Source reachable from the internet; schema and data together | `capydb import --project <slug> --source-url "$SRC_DIRECT" --wait` |
| Schema already applied; tables empty; source reachable from this machine, including local Docker | `capydb import --project <slug> --data-only --source-url "$SRC_DIRECT" --dry-run`, then without `--dry-run` |
| Dump file, or a local source with its schema | `pg_dump -Fc`, then `capydb import --project <slug> --file dump.dump --wait` |
| Supabase custom-format dump including RLS | `capydb import --project <slug> --from-supabase-dump <file> --dry-run`, then without it |
| Near-zero downtime; source has logical replication | `capydb import --follow`, watch `capydb import follow-status`, stop writers, then `capydb import cutover` |

- Use the provider's direct endpoint. Neon `-pooler` hosts and Supabase's transaction pooler on port 6543 are rejected. `--from <provider>` adjusts the URL and warns about that provider's traps.
- `--data-only` copies parents before children and needs empty target tables.
- `--recreate` and `--confirm` replace or load into the live target. Use them only after checking that the target holds nothing needed, and with the user's agreement.
- An abandoned follow import leaves a replication slot on the source, which fills its disk. Clean up with `capydb import follow-abort`.

Run `ANALYZE` afterwards. Permission warnings about shared catalogs such as `pg_authid` are harmless.

## 6. Validate

Compare the exact count and a content checksum for every table on both sides, with the same `TimeZone`, `DateStyle` and `extra_float_digits` settings:

```sql
select count(*), md5(string_agg(md5(t::text), '' order by t.id)) from <table> t;
```

Order by the real primary key. Column order must match on both sides; if it does not, list the columns. For very large tables, compare by key range.

Also check:

- sequences: `last_value` is not behind the highest id, or the next insert collides
- extensions, indexes, constraints, triggers and functions
- RLS: `capydb migrate verify-rls --source-url ... --target-url ... --contexts contexts.json`, including the anonymous caller
- `capydb db lint` for missing keys and indexes

Do not compare `n_live_tup`; it is an estimate. Count the source again after cutover to prove that writes really stopped.

## 7. Smoke test the app

Run the app's own queries through its own client on the **pooled** URL: a read, a join, an aggregate, and a write in a transaction that is rolled back.

Assert expected, non-empty values. Code that catches errors and returns `[]` makes a dead connection look like an empty database, so "it did not throw" proves nothing.

Then prove that nothing still depends on the old database. With permission, make a **local** source unreachable (for example, stop its container, keeping the volume) and load a page that shows real data. For a hosted source, use `capydb migrate verify` in the next step. Finish with the project's type check, lint and build.

## 8. Cut over

With the user's go-ahead:

1. Replace the database variables in every deployment target, CI secret and compose file, and remove the old provider's. `capydb env sync` can push them to Vercel or Netlify.
2. Switch all consumers of a shared database in the same step.
3. Redeploy and smoke test the deployed URL.
4. Watch the old database for connections that remain:
   ```bash
   capydb migrate verify --source-url "$SRC_DIRECT" --watch 5m
   ```
5. Keep the source recoverable for about two weeks. The user decides when to delete it.

**Rollback:** restore the saved variables and redeploy. Rows written to CapyDB after cutover are not in the old database; agree beforehand how they would be carried back.

## Report

What moved; the table of counts and checksums; what was verified and how; changes in the repo; what was left and why; separate workstreams; the exact rollback steps, without secrets. Show the output of anything that failed.
