# note.sql

Minimal SQLite conventions for personal knowledge formats.

English | [日本語](README.ja.md)

Licensed under the [GNU General Public License v3.0](LICENSE).

## What is note.sql?

note.sql is a set of shared conventions for using SQLite as a foundation for personal knowledge.

Tasks, notes, ideas, journals — the digital notebook that holds them has no portable, durable, open common standard. Each note tool stores its data in its own format, leaving a gap.

note.sql defines a set of conventions to fill this gap. It specifies only the foundation — the minimum shape of a note table, naming rules — and leaves concrete expression to each format (a set of DDL representing a particular methodology, e.g. `zettelkasten`, `evergreen`). On this shared foundation, multiple formats can coexist in the same SQLite file, and tools work across formats.

note.sql is not a library, CLI, or application — it is the conventions themselves. Anyone can publish a format or build tooling on top of it.

## Why SQLite?

The traces of your thinking deserve a longer life than any app. Whatever app is discontinued, whatever service shuts down, they should remain in your hands.

SQL is a mature open standard with decades of history. Pulling fragments together with views, noticing patterns through aggregation, returning to the past through search — the vocabulary for flipping through your records, recalling them, and reconnecting them is all there in the standard.

SQLite implements that SQL as a single file, readable and writable in any environment — the de facto standard.

The same motivation might seem satisfied by a pile of files like Markdown. But each file is an independent document, with no shared way to bind them together. How tags and relationships are expressed is left to loose conventions — frontmatter keys, folder structures — that depend on each file and the user's discipline, and there is no way to distribute that convention itself so that another tool can apply it consistently. note.sql puts that role on the SQLite schema. A format is a DDL — a distributable artifact — that takes effect as structure the moment the database is opened, and aggregation and cross-cutting search come built in as SQL.

---

## Conventions at a Glance

A SQLite database that contains at least one note table (Convention 1) is a note.sql file.

The conventions are divided into two parts: data conventions and published-format conventions.

The data conventions apply to every note and property in a note.sql file.

1. A note table has `id`, `title`, `body`, `created_at`, and `updated_at` (Convention 1)
2. A choice table has `id` and `label` (Convention 2)
3. A junction table has one reference column named `owner`, which points at the note that has the property, and one that points at the choice or the other note (Convention 2)
4. No two properties of the notes in one note table share a name, including properties recorded in junction tables (Convention 2)
5. A single-value reference column is nullable and has no `DEFAULT` (Convention 2)
6. A reference to a note or a choice declares `REFERENCES` and `ON DELETE` (Convention 3)
7. A column holding a timestamp is named with the suffix `_at`, one holding a date with `_date`, and its value is stored in the fixed form (Convention 4)
8. A column added to a note table, choice table, or junction table, beyond the columns the conventions define, is nullable or has a `DEFAULT` (Convention 5)

You may publish a format you create. A format you publish must satisfy the following published-format conventions in addition to the data conventions.

9. Has at least one note table (Convention 6)
10. References only tables of the same format (Convention 6)
11. Prefixes its table and view names with the format name (Convention 7)

The smallest format satisfies the conventions with this single table.

```sql
CREATE TABLE IF NOT EXISTS basic_note (
    id         TEXT PRIMARY KEY NOT NULL,
    title      TEXT,
    body       TEXT NOT NULL,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
);
```

---

## Data Conventions

Table and column names in these conventions are compared the way SQLite compares identifiers: ASCII letters are compared without regard to case, and other characters are compared as they are. This applies to the columns that note tables and choice tables must have, to the tables that references point at, to property names, and to the name endings of timestamp and date columns (Convention 4). For example, a table with the columns `ID`, `Title`, `Body`, `Created_At`, and `Updated_At` is a note table.

### 1. Note Table

The central concept of note.sql is the note table. Any table that has at least the following columns is a note table.

```sql
id         TEXT PRIMARY KEY NOT NULL  -- UUID recommended
title      TEXT                       -- nullable
body       TEXT NOT NULL
created_at TEXT NOT NULL              -- UTC timestamp (Convention 4)
updated_at TEXT NOT NULL              -- UTC timestamp (Convention 4)
```

`body` is the note's content and is required. `title` is an optional heading: many notes — quick captures, journal entries, fleeting notes — are body only, and giving a note a heading is itself an act of curation that not every methodology has.

How note tables are used is up to you. For Zettelkasten, for example, a single note table with links managed in a separate table is valid, as is a separate note table for each note type (literature note, permanent note, etc.).

### 2. Properties

Every item of a note other than `id`, `title`, `body`, `created_at`, and `updated_at` is a property. A property is recorded either in a column of the note table or in a junction table, described below. It is one of three kinds:

| Kind | How it is stored |
|---|---|
| Value | Text, a number, a timestamp, and so on, recorded as is in a column of the note table |
| Choice | A reference to a row of a choice table |
| Relation | A reference to a row of a note table, that is, another note |

#### Choice Tables

A choice table holds the vocabulary of values, such as tags, statuses, or moods. Any table that has at least the following columns is a choice table.

```sql
id    TEXT PRIMARY KEY NOT NULL  -- UUID recommended
label TEXT NOT NULL              -- human-readable display value
```

`label` is the one string that even a tool unaware of the format can always show for the row (the tag text, a status name).

A table that matches the shapes of both a note table and a choice table is treated as a note table.

#### How References Are Held

A choice or a relation records its target in a column. This column is called a reference column. A reference column declares its target per Convention 3. Reference columns are held in one of two ways:

- Single-value — the note table holds the reference column. Each note has zero or one value. A single-value reference column must be nullable and must not have a `DEFAULT`. A missing value is always NULL. A `DEFAULT` that points at a particular row would point at nothing once that row is deleted.

  e.g. on `todo_task`: `status TEXT REFERENCES todo_status(id) ON DELETE SET NULL`

- Multi-value — a separate table records each pair of a note and a target, one pair per row. This table is called a junction table. A junction table holds one reference column that points at the note that has the property and one that points at the choice or the other note. The one that points at the note that has the property must be named `owner`. Each note can have any number of values.

  e.g. `todo_task_tag(owner, tag)`

#### Property Names

A property's name is the name of the column that records it. For a value, that is its column; for a choice or a relation, its reference column. The name is used as is, without any change.

No two properties of the notes in one note table may share a name, including properties recorded in junction tables.

| Property | Column that gives the name | Example |
|---|---|---|
| Value | The column of the note table that records the value | `todo_task.due_at` → `due_at` |
| Single-value choice or relation | The reference column of the note table | `todo_task.status` → `status` |
| Multi-value choice or relation | The reference column of the junction table other than `owner` | `todo_task_tag.tag` → `tag` |

Whether single-value or multi-value, a relation property belongs only to the note that holds the reference. The referenced note gets no property. For example, suppose `todo_project` is also a note table. Then `todo_task_project(owner, project)` gives the property `project` to the task that `owner` points at, and gives projects nothing. The same holds when a junction table links a note table to itself. For example, `todo_task_blocker(owner, blocker)` gives the task that `owner` points at the property `blocker`, which holds the tasks to finish before it.

To find the notes that reference a given note, follow the reference column in reverse. For example, the tasks waiting for a given task to be done are the `owner` of the rows in `todo_task_blocker` whose `blocker` points at that task.

#### Duplicates

note.sql does not forbid duplicate data in columns other than the primary key. To forbid duplicates, add your own constraints. For example, add `UNIQUE` on `label` to forbid duplicate vocabulary, or a primary key of `(owner, tag)` on a junction table so that a note carries each tag at most once.

#### Other Tables

Tables that do not match the shapes of Conventions 1 and 2 are neither note tables nor choice tables. Apart from Convention 3, note.sql places no restrictions on them.

### 3. Declared References

Any column, in any table, that references a note table or a choice table must declare both:

- its target, with `REFERENCES`
- what should happen when the referenced row is deleted, with `ON DELETE` (`CASCADE`, `SET NULL`, `RESTRICT`, ...)

Declaring the target lets even a tool unaware of the format find which columns hold choice and relation properties.

```sql
-- Junction table: when a note or a tag is deleted, so is the link between them
owner TEXT NOT NULL REFERENCES todo_task(id) ON DELETE CASCADE,
tag   TEXT NOT NULL REFERENCES todo_tag(id)  ON DELETE CASCADE,

-- Single-value: when a status is deleted, the task goes back to having none
status TEXT REFERENCES todo_status(id) ON DELETE SET NULL
```

Anything that modifies the database must respect the declared intent: when it deletes a referenced row, the result must be what is declared. How it achieves this — through the database's foreign key enforcement or by handling it itself — is not prescribed.

### 4. Timestamps and Dates

On note tables, choice tables, and the junction tables of Convention 2, a column whose name ends in `_at` holds a timestamp, and one whose name ends in `_date` holds a date. A column that holds a timestamp or a date must be named with one of these suffixes and store its value in the following fixed-width form.

| Suffix | Meaning | Form | Example |
|---|---|---|---|
| `_at` | UTC timestamp | `YYYY-MM-DDTHH:MM:SSZ` | `2026-11-25T10:00:00Z` |
| `_date` | Date | `YYYY-MM-DD` | `2026-11-25` |

The width is fixed so that string order matches chronological order. In SQLite, `strftime('%Y-%m-%dT%H:%M:%SZ', 'now')` produces a timestamp and `date('now')` a date.

`created_at` and `updated_at` on note tables follow this convention too.

- `created_at` is when the note was created.
- `updated_at` is when the note's title, body, or property values (including multi-value choices and relations) were last written. It does not include changes that `ON DELETE` (Convention 3) makes to property values when a referenced row is deleted, so that deleting a referenced row satisfies the conventions without rewriting the notes that reference it. Changing the contents of a referenced row (such as a choice table's `label`) does not change `updated_at`, because the property value, the referenced `id`, stays the same.

### 5. Extensibility

- Note tables, choice tables, and junction tables may have columns beyond those defined in Conventions 1 and 2. Each added column must be nullable or carry a `DEFAULT`. Then a tool that knows only the columns the conventions define can still add rows. A single-value reference column, however, must be nullable (Convention 2)
- Anything not defined by note.sql is up to you

---

## Published-Format Conventions

### 6. Formats

A format is a set of DDL representing a particular methodology. A format satisfies the data conventions, and in addition:

- It must have at least one note table.
- It may include tables beyond note tables, such as tags, links, or settings. Because multiple formats can coexist in a single SQLite database, all table and view names must follow the prefix rule in Convention 7 to prevent name collisions.
- Its references must point only at tables of the same format. A reference across formats would create a dependency between them.

### 7. Prefixes and Naming

Table names and view names must be prefixed with the format name. Because SQL identifiers do not allow hyphens, the prefix uses underscores even when the format name contains hyphens (e.g. the format `cornell-notes` uses the prefix `cornell_notes`).

```
<format>_<table>      -- e.g. zettelkasten_note, evergreen_note
<format>_<view>_view  -- e.g. zettelkasten_graph_view (views are recommended, not required)
```

To keep names consistent, the following style is recommended.

- The part after the prefix uses the singular form (e.g. `..._note`, `..._task`, `..._tag` — not `..._notes`).
- A choice or relation property is named after its reference column, as is (Convention 2). So give a reference column a plain name such as `status` rather than `status_id`, e.g. `status` on `todo_task` and `tag` in the junction table `todo_task_tag` (both become property names of tasks). For a relation, give it a name that tells the role of the note it points at, e.g. `blocker` in `todo_task_blocker`.

### 8. Re-applicable format.sql

A `format.sql` is the complete, current definition of a format. It is recommended that it also be safe to re-apply to a database that already holds data — running it again converges the database on the current definition instead of failing or destroying anything.

- Tables and indexes use `CREATE ... IF NOT EXISTS`, so re-applying is a no-op for what already exists
- Views are dropped and recreated (`DROP VIEW IF EXISTS` then `CREATE VIEW`), so they always end up at the current definition

Views hold no state, so re-applying `format.sql` is itself the mechanism for updating them. This removes stale views from a format's concerns entirely, and leaves transforming existing tables as the only thing a migration has to do. How that transformation is carried out is outside note.sql.

### 9. Version Declaration

It is recommended that a format have a `<format>_meta` table: a single-row table holding at least `schema_version INTEGER NOT NULL`, which declares the format's current version.

```sql
id             INTEGER PRIMARY KEY CHECK (id = 1)  -- one row only
schema_version INTEGER NOT NULL
```

Further metadata is held as additional columns (nullable or with a `DEFAULT`, per Convention 5). The single row can be enforced with a constraint such as the `CHECK (id = 1)` above.

Because note.sql assumes multiple formats coexist in one database, a database-global marker such as `PRAGMA user_version` cannot serve this purpose: the version has to be held per format, which means a prefixed table (Conventions 6 and 7). Even a tool unaware of the format can then detect its version with a single query.

Advance `schema_version` for backward-compatible changes. Dropping or renaming an existing table or column, or changing a column's type, is a breaking change and is published under a distinct name.

---

## Publishing a Format

1. Prepare a DDL file (`format.sql`) that satisfies note.sql.
2. Prepare a `spec.md` describing the design intent.
3. Publish both in any repository.

The format name becomes the table prefix (Convention 7), so choose a name distinctive enough to avoid colliding with other formats in the same database. The same applies when a breaking change is published under a distinct name (Convention 9). note.sql prescribes no versioning scheme beyond that.

---

## What note.sql Intentionally Leaves Out

These are excluded to keep note.sql minimal and methodology-agnostic.

- How CRUD operations should be implemented
- Migration between versions of a format (only how a version is declared is defined — Convention 9)
- Any obligation to provide views
- How a particular methodology must be expressed
- Hints about UI or presentation

## Examples

- [`basic`](examples/basic/format.sql) — a minimal format with only the required columns.
- [`todo`](examples/todo/format.sql) — a simple todo format with status, due date, and tags.
- [`diary`](examples/diary/format.sql) — a simple diary format with one entry per date and tags.
