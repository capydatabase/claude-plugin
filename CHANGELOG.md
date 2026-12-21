# Changelog

All notable changes to the CapyDB plugin for Claude are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[SemVer](https://semver.org/).

## [Unreleased]

### Added

- `migrate-to-capydb` skill: moves a project's Postgres database to CapyDB from another host with the
  `capydb` CLI (written against 2.2.1), covering schema, data, Supabase RLS, the Neon driver, stale
  env vars, validation, cutover and rollback. It needs a client with a shell, such as Claude Code.

## [1.1.0] - 2026-11-24

Needs the CapyDB connector at `@capydb/mcp` 3.0.0 or newer: the skills name its preview SQL tools.

### Added

- `privacyPolicyUrl` in the plugin manifest (`https://capydb.dev/privacy`).
- The `capydb` skill mentions the Postgres 19 readings of `get_observability` (plan-cache counts,
  lock waits, autovacuum priority) and the REPACK fix schema lint gives for bloat on 19.

### Changed

- **The `capydb-safe-changes` checkpoint works on every plan.** It pinned a point-in-time restore
  point, which Vibe cannot restore; on Vibe the skill now takes a backup, waits for it, and pins a
  `backup` restore point to its key. The `capydb` skill says point-in-time restores need Ship or
  Business.
- **The license is `LGPL-3.0-only` (was MIT).** `LICENSE` holds the GNU Lesser General Public
  License, version 3, and `COPYING` the GNU General Public License it builds on. Version 1.0.0
  stays under the MIT license.
- Both skills run SQL on a preview through the connector's two preview tools: `query_preview_sql`
  to read (a read-only transaction) and `execute_preview_sql` to change it. They told the agent to
  use the preview's connection string, which the connector cannot open. The connector's single
  `run_preview_sql` tool, which both read and wrote, was removed in `@capydb/mcp` 3.0.0.
- Both skills say that a `429` is the rate limit (wait, retry once, then stop), and
  `capydb-safe-changes` notes that `execute_sql` refuses `DO` and `CALL`.
- The README no longer states a tool count for the connector (it said fifty; the server has
  seventy). It names what the tools cover instead.

## [1.0.0] - 2026-09-26

### Added

- The CapyDB connector: the remote MCP server at `https://mcp.capydb.dev/mcp`, signed in with
  OAuth through the CapyDB dashboard.
- Skills: `capydb` (set up and work with a database), `capydb-safe-changes` (rehearse,
  checkpoint, change, verify, undo) and `capydb-ephemeral` (throwaway databases with no account).
