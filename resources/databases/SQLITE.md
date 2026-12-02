# SQLite

Patterns and best practices when using SQLite, especially in .NET apps (WPF/CLI).

## Index

- [File management](#file-management)
- [Schema and migration](#schema-and-migration)
- [Queries](#queries)
- [Saves and isolation](#saves-and-isolation)
- [Connection pooling](#connection-pooling)
- [Transactions](#transactions)
- [Encoding on Windows](#encoding-on-windows)
- [Seed data licensing](#seed-data-licensing)

## File management

- Add to `.gitignore`:
  - `*.db`, `*.sqlite`, `*.sqlite3` (runtime databases)
  - `*.db-wal`, `*.db-shm` (SQLite auxiliary files)
  - `bin/`, `obj/`, `.vs/`, `TestResults/`, `*.user`
- The database **must never** be versioned — only the schema *template* (DDL + seed).
- The template is a schema file, **not** a database with real data or absolute paths from your machine.

## Schema and migration

- Any change to columns/tables requires:
  - **Version detection** for the save (e.g., a `schema_version` table).
  - **Explicit migration** or a documented recreation step.
- Without this, old databases fail or silently read `NULL` values.
- Add **migration tests** — migrate from each previous version to the current one.
- Document in the `README` how to regenerate the template.

## Queries

- **Always parameterized** — even in local SQLite. The habit protects you if the model evolves to multi-user.
- Do not build `WHERE`/`ORDER BY` by concatenation.
- Prefer `LEFT JOIN` + explicit validation over `INNER JOIN` — `INNER JOIN` hides incomplete data.
- Validate attribute **limits** in the model or repository (avoids `NaN`, `Infinity`, negatives).

## Saves and isolation

- Each save in its own file/folder — **no shared writes** between saves.
- Opening one save must not affect or corrupt the others.
- **Save names** are user input → sanitize before using them as file names:
  - No `..`, no path separators, no `<>:"/\|?*`.
  - Resolve the path from the saves directory, never from raw input.
- When deleting a save:
  - Also remove auxiliary files (`*.db-wal`, `*.db-shm`, logs, thumbnails).
  - Handle the case where the file is in use by another process.
  - The confirmation should show the save **name**, not "this save".
- Batch deletion: show the number/list of saves to delete and report individual failures without stopping the batch halfway.

## Connection pooling

- Disabling pooling solves data visibility, but:
  - Increases I/O pressure (every operation opens/closes a connection).
  - Requires `using`/`Dispose` on **all** connections — otherwise file handles accumulate and the file stays locked.

## Transactions

- Multi-step operations (e.g., resetting standings at the start of a season, assigning suppliers) must run in an **explicit transaction**.
- A reset must not delete history — archive it or mark it as inactive.
- If it fails halfway, you must not be left with partial state.

## Encoding on Windows

- `.cs`, `.sql`, `.xaml` files in **UTF-8** (with or without BOM, according to convention) — ANSI/Windows-1252 corrupts accents.
- At CLI startup: `Console.OutputEncoding = Encoding.UTF8;` — otherwise accents come out wrong in the console.
- Quick check: `EF BB BF` at the start = UTF-8 **with** BOM; starting directly with the first character = UTF-8 **without** BOM. Both are valid UTF-8.
- Never translate SQL keywords, column names, or identifiers.

## Seed data licensing

- If the seed uses **real names** (teams, drivers, circuits, sponsors), confirm you have the rights to version them in a public repository.
- The safest solution is to use **fictional names** (e.g., "Coast Circuit" instead of "Silverstone").
- Approximate colors of real teams + real names can be sensitive; fictional names solve it.
