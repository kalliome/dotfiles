# Migrations

Kind: gate

Question: are the migrations valid, what does each one do, and how risky is
it to run them in production?

Read the "Migrations" section of the profile first: directory, tool, database
engine and version, large tables, and the test run commands.

## Enumerate

List every migration file that `files.txt` adds or changes: schema
migrations, data migrations, backfill scripts, seed changes that run in
production, and schema definition files that the tool turns into migrations.

One item per **operation**, not per file: each statement or builder call that
changes schema or data (create/alter/drop table, column, index, constraint,
type, enum; insert/update/delete; raw SQL blocks). Read raw SQL strings and
called helper functions; do not judge a file by its name.

Also list, as items of class `invalid` when they apply:

- a changed migration that the base branch already has (an edited old
  migration does not run again),
- a new migration that sorts before a migration on the current tip of the
  base branch (see `meta.md`; not the merge-base), or a duplicate version or
  name,
- a `down` or rollback that does not reverse the `up`,
- syntax or operations that the engine and version in the profile do not
  support,
- a schema file change without the migration that the tool needs, or the
  reverse.

No migration files: no items, and the line says so.

## Judge

For each operation answer four questions in `evidence`:

1. **Rewrite** — does it rewrite the table or rebuild an index over all rows?
2. **Lock** — which lock, and is it held for the length of a scan, a rewrite
   or a backfill? (For example: adding a nullable column takes a short
   exclusive lock; a plain `CREATE INDEX` blocks writes for the build.)
3. **Data** — can it lose or change stored data? Is it reversible?
4. **Old code** — does the code of the base branch still work after this
   operation ran, and does the new code work before it ran? (Deploy order.)

| class | meaning | failure |
| --- | --- | --- |
| `none` | New table, new nullable column without default work, new index on a new table. No rewrite, short lock, no data change, old code works. | no |
| `low` | Safe by the answers above but not trivial: concurrent index, new column with a constant default on an engine that does not rewrite, additive enum value, new constraint as not-valid, drop of a function, trigger, view, type or index that nothing on the base commit uses. | no |
| `medium` | Works, but can hurt: blocking index build, constraint validation scan, backfill in one transaction, anything on a table in the large-tables list that scans it. | yes |
| `high` | Drop or rename of a table or column, type change, NOT NULL on an existing column without a safe path, delete or overwrite of data, anything old code breaks on, anything that is not reversible. | yes |
| `invalid` | See the list in Enumerate, or the test run failed. | yes |
| `unknown` | Cannot tell what the operation does (dynamic SQL, unresolved helper). | unknown |

Drop, rename, type change, NOT NULL without a default and backfill are never
`none`. If you are between two classes, take the higher one.

## Test run

Decide after the static read:

- **Skip** the run when every item is `none` and no file contains raw SQL.
  The line says `not executed (risk none)`.
- **Run** in every other case, if all of these are true: the profile says
  `Test run allowed: yes` and has the commands, `meta.md` says the tree is
  the working directory, and the database host in the commands is local
  (`localhost`, `127.0.0.1`, a local socket or a local container).
- If a condition is not true: do not run. The line says
  `not executed (<reason>)`. The missing run is a gap — unless every item is
  `none` or `low`.

Limits (not gaps): production state (which migrations are deployed, table
sizes that the profile does not list) and objects that exist only in
production. If the repository's own documents require a manual check before
this kind of operation, quote the rule in `evidence` of that item.

How to run:

1. Database name: `pr_gate_<slug>_<4 random hex>`. Export it as `PR_GATE_DB`.
   Never use any other database name. Never use the development database,
   also not "just to read".
2. Run the profile's create command, then its migrate command against
   `PR_GATE_DB`. This applies every migration up to the PR head on an empty
   database; the order rule in Enumerate makes that equal to "base, then the
   PR migrations".
3. If the profile has a rollback command, roll back the PR migrations and
   apply them again.
4. Always run the profile's drop command at the end, also after a failure.
   Confirm that the database is gone.

A command that fails makes one `invalid` item with the error text as
evidence (first lines only). A run that passes changes no class: it proves
that the migrations apply, not that they are fast in production.

## Line

- No items: `No migrations.`
- Otherwise: `<n> file(s), executed|not executed (<reason>). <what>. <answers>.`
  - `<what>`: one plain sentence per file for one or two files (`Adds nullable
    column reports.export_format`); for more, one sentence for the group and
    the highest class (`5 files: 3 new tables, 2 new indexes; highest risk low`).
  - `<answers>`: the worst answer to each of the four questions, in words:
    `No rewrite, short lock, no data change, old code works`.
- Item `summary`: `<operation>  <class>: <reason>`.
