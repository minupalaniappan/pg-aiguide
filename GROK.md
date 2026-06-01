# GROK.md

This file provides guidance to Grok (and other AI coding agents such as Claude Code,
Cursor, Copilot, Codex, and Gemini CLI) when working with code in this repository.

## Repository Overview

pg-aiguide gives AI agents deep, version-aware PostgreSQL expertise. It ships two things:

- **Agent skills** under [`skills/`](./skills/): curated, opinionated PostgreSQL
  best-practice bundles (table design, indexing, pgvector, PostGIS, TimescaleDB
  hypertables, hybrid search). Each is a self-contained `skills/<name>/SKILL.md` with
  supporting `references/`.
- **An MCP server** (TypeScript / Bun, under [`src/`](./src/)) that provides
  version-aware semantic search over the official PostgreSQL, PostGIS, and TimescaleDB
  manuals. See [`CLAUDE.md`](./CLAUDE.md) and [`DEVELOPMENT.md`](./DEVELOPMENT.md) for the
  server build/run workflow and code-style guidelines.

## How Grok consumes this repo

Grok has **no auto-trigger hooks**, so skills do not activate themselves. On every user
message, route explicitly:

1. Match the request against the routing table below.
2. Open the matching `skills/<name>/SKILL.md` and follow it, reading the files it
   references (under `skills/<name>/references/`) on demand.
3. Because the skill folders ship in this repo, read the full skill content rather than
   relying on the summarized triggers here.

If the PostgreSQL/PostGIS/TimescaleDB manual is relevant and the MCP server is wired up,
also use its semantic-search tools for version-specific documentation lookups.

## Skill routing table

| If the request is about... | Open this skill |
|---|---|
| General PostgreSQL work (any of the below, or unsure which applies) | [`skills/postgres/SKILL.md`](./skills/postgres/SKILL.md) |
| Designing/modifying tables, data types, constraints, indexes, JSONB, partitioning, RLS | [`skills/design-postgres-tables/SKILL.md`](./skills/design-postgres-tables/SKILL.md) |
| Spatial/geographic data, geometry types, coordinate systems, spatial indexing (PostGIS) | [`skills/design-postgis-tables/SKILL.md`](./skills/design-postgis-tables/SKILL.md) |
| Vector embeddings, semantic/similarity search, HNSW/IVFFlat, RAG (pgvector) | [`skills/pgvector-semantic-search/SKILL.md`](./skills/pgvector-semantic-search/SKILL.md) |
| Hybrid search: BM25 keyword + vector, Reciprocal Rank Fusion (pg_textsearch) | [`skills/postgres-hybrid-text-search/SKILL.md`](./skills/postgres-hybrid-text-search/SKILL.md) |
| Creating/configuring TimescaleDB hypertables, compression, retention, continuous aggregates | [`skills/setup-timescaledb-hypertables/SKILL.md`](./skills/setup-timescaledb-hypertables/SKILL.md) |
| Analyzing an existing DB to find tables worth converting to hypertables | [`skills/find-hypertable-candidates/SKILL.md`](./skills/find-hypertable-candidates/SKILL.md) |
| Migrating identified tables to hypertables (in-place or blue-green) | [`skills/migrate-postgres-tables-to-hypertables/SKILL.md`](./skills/migrate-postgres-tables-to-hypertables/SKILL.md) |

When in doubt, start with `skills/postgres/SKILL.md`. It is the umbrella skill and points
to the specialized skills above.

## Load it (pick one)

**A. Project root (auto-load).** grok-cli auto-loads `./GROK.md` from the directory you
open. Launch the TUI in this repo, or copy `GROK.md` into your project root.

**B. Global config (loads everywhere).** Add this file to `~/.grok/settings.json`:

```json
{
  "instructions": [
    "/path/to/pg-aiguide/GROK.md"
  ]
}
```

**C. API/SDK.** Concatenate this `GROK.md` into your system prompt.

## Notes for agents editing this repo

- Server build/test commands and code-style rules live in [`CLAUDE.md`](./CLAUDE.md).
  Run `./bun run check` before committing server changes.
- Skill authoring conventions: keep `SKILL.md` focused with specific trigger
  descriptions, push detail into `references/`, and use `kebab-case` skill directory
  names. Validate with `bun run scripts/validate-skills.ts`.
