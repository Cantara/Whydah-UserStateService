---
name: whydah-uss-flyway-dual-db-migration
description: Explains USS's hand-rolled DatabaseMigrationHelper (not cantara-stingray's generic SQL module) and its dual Flyway migration-folder layout, where db/migration/h2 and db/migration/postgres have already diverged in file count. Use this when adding, editing, or debugging a schema migration in Whydah-UserStateService, or when a migration appears to run but the schema doesn't change.
---

# USS Flyway dual-DB migration layout

USS does **not** use `cantara-stingray`'s generic SQL/Flyway module. It rolls its own
tiny wrapper, `DatabaseMigrationHelper`
(`src/main/java/net/whydah/uss/util/DatabaseMigrationHelper.java`), constructed once
by `FlywayService` (`src/main/java/net/whydah/uss/service/FlywayService.java`) and
wired up in `MainApplication.init(FlywayService.class, () -> new FlywayService(config()))`.

## How the dialect is picked

```java
String location = "db/migration/h2";
if (!this.dbUrl.startsWith("jdbc:h2")) {
    location = "db/migration/postgres";
}
```

Branching is a single string-prefix check on the JDBC URL — nothing else. There is no
third dialect and no fallback: anything whose URL doesn't start with `jdbc:h2` goes to
`db/migration/postgres`. The default dev URL (`src/main/resources/uss/application.properties`,
`jdbc.url`) is an in-memory H2 DB, so local/test runs exercise the `h2` folder; real
deployments exercise `postgres`.

## The two folders have already diverged — and not just in content, in *shape*

- `src/main/resources/db/migration/h2/` — **one file**: `V1_0_0__ddl.sql`, which contains
  the full, already-cumulative schema (`LOGIN_USER_STATUS`, `APP_STATE` with
  `last_updated` inline, `OLD_USER`, `DELETED_USER`, all indexes).
- `src/main/resources/db/migration/postgres/` — **three files**:
  `V1_0_0__ddl.sql` (original tables, `APP_STATE` *without* `last_updated`,
  no `DELETED_USER`), `V1_0_1__ddl.sql` (adds `DELETED_USER`), `V1_0_2__ddl.sql`
  (`ALTER TABLE APP_STATE ADD last_updated TIMESTAMP`).

In other words, h2's single baseline file already encodes the end-state that Postgres
reaches only after three incremental versions. This isn't an oversight to "fix" by
adding `V1_0_1`/`V1_0_2` files to h2 — it works today because H2 here is a fresh
in-memory DB (`DB_CLOSE_DELAY=-1`) recreated every run, so it has no migration history
to reconcile; Postgres is a real, persistent DB where Flyway must replay history
incrementally.

**The concrete gotcha this skill exists for:** when you add a new column/table, you
must make *two* separate edits that look nothing alike:
1. Add a new incremental `postgres/V1_0_3__<desc>.sql` (never edit an already-applied
   Postgres migration file — see checksum note below).
2. Fold the same DDL directly into the existing `h2/V1_0_0__ddl.sql` baseline file
   (there is no `h2/V1_0_3` — h2 has no migration history to preserve).

Forgetting step 2 means local dev/tests (which run against H2) silently diverge from
what will actually land in Postgres production — tests can pass against a schema that
doesn't match what ships.

## `flyway.repair()` runs on every single startup, before `migrate()`

```java
flyway.repair();
flyway.migrate();
```

`repair()` rewrites the schema history table's checksums to match whatever is
currently on disk, and removes failed-migration entries. Because it runs
unconditionally before every `migrate()`, if someone edits the SQL inside an
**already-applied** Postgres migration file post-release, Flyway will not fail loudly
on checksum mismatch the way it would with a bare `migrate()` — `repair()` will just
quietly rewrite the recorded checksum to match the edited file first. Treat already-applied
versioned migration files as immutable; ship schema changes as new `Vx` files, not edits
to old ones, even though `repair()` would let you get away with it.

## Failures are swallowed, not propagated

`upgradeDatabase()` catches `FlywayException` and only logs it — it never rethrows.
`FlywayService`'s own constructor wraps the whole thing in a try/catch too, but since
the exception never escapes `upgradeDatabase()`, that outer catch is dead for Flyway
failures: `FlywayService.isReady()` can return `true` even when migration never
succeeded. **Don't trust `isReady()`/`hasError()` to detect a bad migration — check the
logs** (`DatabaseMigrationHelper` logs "Database upgrade failed using {dbUrl}" at
`error` level) or query the DB directly.

## Other details worth knowing

- `.baselineOnMigrate(true)` is set, so Flyway will auto-baseline against a non-empty
  schema with no history table instead of failing — relevant if you're pointing this at
  a hand-created or pre-Flyway Postgres schema.
- The Flyway history table is named **`schema_version`** (`.table("schema_version")`),
  not Flyway's default `flyway_schema_history`. Look for that name when inspecting a
  Postgres DB by hand.
- Migration filenames follow `V<major>_<minor>_<patch>__<description>.sql`
  (underscores, not dots, in the version segment) — match that exactly or Flyway won't
  pick the file up.
