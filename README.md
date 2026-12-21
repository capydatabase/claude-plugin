# CapyDB for Claude

Managed Postgres for your agent. This plugin connects Claude to [CapyDB](https://capydb.dev) and
teaches it the workflows that keep your data safe: create a database and wire its connection
string into your app, branch a preview to try a change, checkpoint before risky SQL, and restore
without touching production.

It works in Claude on the web, desktop and mobile, in Cowork, and in Claude Code.

## What's inside

- **The CapyDB connector** (`.mcp.json`): the remote MCP server at `https://mcp.capydb.dev/mcp`,
  with tools for projects, connection strings, SQL, schema, preview databases, backups,
  restore points, imports, observability and jobs.
- **Skills**
  - `capydb` - set up and work with a CapyDB database: create, connect, query, preview, back up.
  - `capydb-safe-changes` - the rehearse, checkpoint, change, verify loop for migrations and
    destructive SQL, and how to undo a change.
  - `capydb-ephemeral` - a throwaway Postgres database with no account, deleted after 72 hours
    unless you keep it.
  - `migrate-to-capydb` - move a project's Postgres database to CapyDB from Supabase, Neon, RDS,
    Docker or another host, check it with row counts and checksums, cut over and keep a rollback.
    It uses the `capydb` CLI, so it needs Claude Code or another client with a shell.

## Use it

Install the plugin, then connect the CapyDB connector from the plugin's **Connectors** tab (in
Claude Code it connects directly; run `/mcp` to sign in). Ask for what you need:

- "Create a Postgres database for this app and put the connection string in `.env`."
- "Give me a throwaway database to run the test suite against."
- "Add a `status` column to orders and backfill it - safely."
- "Why is the dashboard query slow?"
- "Move this project's database from Supabase to CapyDB."

Throwaway databases work before you sign in. The first time a tool needs your account, Claude
asks you to sign in to CapyDB in your browser, where you choose the workspace it may use. You need
a CapyDB account with an active plan to create lasting databases; new accounts start with a free
month.

## Safety

- Tools declare whether they only read or can change data, so Claude asks before anything
  destructive. Reading SQL (`query_sql`, and `query_preview_sql` on a preview) runs in a
  read-only transaction; changing SQL is a separate tool (`execute_sql`, `execute_preview_sql`).
- CapyDB refuses an `UPDATE` or `DELETE` without `WHERE` and any `TRUNCATE`.
- Restoring over a production database is not available to the connector at all: restores go
  into a preview database that you promote yourself.
- The connection is an agent API key limited to project, backup and read-only organization
  access. It cannot manage API keys or change your organization, it expires after 90 days, and you
  can revoke it at any time under **Settings → API keys** in the CapyDB dashboard.

## Data

The plugin itself contains only instructions and the connector's address; it ships no code and
stores nothing. The `migrate-to-capydb` skill has Claude run the `capydb` CLI and Postgres tools
on your machine, which connect to your old database and to CapyDB. Tool calls go from Claude to CapyDB at `mcp.capydb.dev`, which
forwards them to the CapyDB API (`api.capydb.dev`) with your connection's key. Queries run
against your own database and their results return to your conversation. The connector sends nothing to any
other service. CapyDB records API activity and SQL statements in your project's audit trail and
SQL history, as it does for the dashboard and CLI. See the
[privacy policy](https://capydb.dev/privacy).

## Support

Documentation: [docs.capydb.dev](https://docs.capydb.dev/docs/guides/integrations/claude) ·
Email: hello@capydb.dev

## License

Copyright (C) 2026 capydatabase.

LGPL-3.0-only. See [LICENSE](LICENSE) for the GNU Lesser General Public License, version 3, and
[COPYING](COPYING) for the GNU General Public License it builds on. Versions up to 1.0.0 were
released under the MIT license.
