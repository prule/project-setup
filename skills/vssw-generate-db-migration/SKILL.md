---
name: vssw-generate-db-migration
description: >
  Generates a zero-downtime Postgres migration in the project's own migration
  tool: Supabase CLI migrations (with Row Level Security) or Flyway for a Spring
  Boot service. Use this skill when asked to create, modify, or drop database
  tables, columns, indexes or constraints.
---

# Generate DB Migration Skill

Full rules: `docs/rules/rules/data.md` and, for Row Level Security, `docs/rules/rules/security.md`.

## 1. Find the stack first

| The repo has | Tool | New file |
|---|---|---|
| `supabase/` | Supabase CLI | `supabase migration new <name>` → `supabase/migrations/<timestamp>_<name>.sql` |
| Flyway in the Gradle build | Flyway | `src/main/resources/db/migration/V<timestamp>__<name>.sql` |

Neither: ask. Never write Flyway files in a Supabase project, or the reverse.

## 2. Naming and standard columns
- Tables `snake_case` and plural (`user_accounts`); columns `snake_case`.
- Every new table: `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`.
- An offline-first app's client generates the `id` as a UUIDv7 and sends it; the default is only a fallback.
- A table for an aggregate behind a Spring REST API also has `version BIGINT NOT NULL DEFAULT 0`, checked and incremented on each update (the `ETag`).
- Give every column its real constraints: `NOT NULL`, foreign keys, `CHECK`, `UNIQUE`. Index every foreign key and every column a query filters or sorts on.
- Money is an integer in minor units or `NUMERIC`, never a float, with its currency in a column beside it. A date with no time is `DATE`.
- `DEFAULT now()` sets `updated_at` only on insert. Say what keeps it current: a `BEFORE UPDATE` trigger (Supabase), or the repository setting it on save (Spring).

## 3. Supabase: Row Level Security in the same migration
Every new table enables RLS and gets its policies in the migration that creates it — never "later". This is the whole security model (`docs/rules/rules/security.md`).

```sql
alter table public.notes enable row level security;
create policy "owners read their notes" on public.notes
  for select using (auth.uid() = owner_id);
```

Write a test per policy proving another user cannot read or write the row.

Schema changes only ever go through migration files, never the dashboard.

## 4. Zero downtime: expand, then contract
The old code keeps running while the migration applies, so a migration must work with both versions.

- **Rename, retype or drop a column:** three deployments. (1) Add the new column; the code writes both and still reads the old one. (2) A migration backfills existing rows from the old column; the code then reads the new one. (3) A later migration drops the old column. Never switch reads before the backfill: rows written before the new column existed would read as empty.
- **Add a `NOT NULL` column:** add it nullable or with a default, backfill, then add `NOT NULL` in a later migration.
- **Add an index on a live table:** `CREATE INDEX CONCURRENTLY`. It cannot run in a transaction: in Flyway, put it alone in a migration with `-- flyway:executeInTransaction=false` on line 1; in Supabase, alone in its own migration file.
- **Add a foreign key or check:** `ADD CONSTRAINT … NOT VALID`, then `VALIDATE CONSTRAINT` in a later migration, so the table is not locked while every row is checked.

## 5. Permissions and generated code
- The migration runs as its own user. Grant the app's user only the tables and verbs it uses; it never runs DDL.
- Regenerate and commit in the same change: `supabase gen types typescript` for Supabase, the jOOQ classes for Flyway if the project commits them.
- CI applies migrations. Never run one by hand against a shared environment.

## 6. Migrations are immutable
Never edit a migration that has been merged or applied: Flyway checksums it and Supabase records it, so an edit breaks every environment that ran it. Correct a mistake with a new migration. Forward-only: no undo scripts.

## Smells
A foreign key with no index, a Flyway file under `supabase/`, a table without `enable row level security`, `DROP COLUMN` in the same release as the code change, `CREATE INDEX` without `CONCURRENTLY` on a populated table, an edited applied migration, `updated_at` that never changes.
