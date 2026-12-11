---
name: whydah-uss-config-and-secrets-gotchas
description: Documents which keys in src/main/resources/uss/application.properties are live secrets that get committed with real-looking values and must be rotated per environment (whydah.applicationsecret, whydah.useradminservice.username/.password, app.accessToken), which AppSettings fields silently fall back to a hardcoded Java default if their property line is ever dropped, and why leaving the H2 block uncommented instead of the Postgres block never fails at startup. Use this before editing, copying, or redacting application.properties for a new environment, before deleting/renaming a property key in it, or when a deploy "just works" against the wrong database or with the wrong secret and nothing in the logs says so.
---

# USS config and secrets gotchas (application.properties)

This is about the one file, `src/main/resources/uss/application.properties`, and the
specific way it fails *silently* rather than loudly. For what the auth mechanisms do, see
`whydah-uss-security-model-and-dead-scaffolding` / `whydah-uss-inbound-api-contract`; for
what the outbound client does with its config, see `whydah-uss-outbound-uas-sts-client`;
for migration-folder mechanics once a DB is chosen, see `whydah-uss-flyway-dual-db-migration`;
for threshold *tuning* and lifecycle consequences, see `whydah-uss-user-lifecycle-pipeline`.
None of those cover the deploy-time traps below. (Secret values below are deliberately not
reproduced here — refer to the live file by line number, not by the string checked into it.)

## 1. These are live, working values — not placeholders — and the test suite depends on them

Lines 29-34 hold, in order: `whydah.applicationid`, `whydah.applicationname`,
`whydah.applicationsecret`, `whydah.useradminservice` (URL), `.username`, `.password`.

`whydah.useradminservice.username`/`.password` (lines 33-34) reads like a toy/placeholder
pair, but it isn't one: there is no separate test-properties file anywhere under `src/test`
(confirmed — `find src/test -iname "*.properties"` returns nothing), and `APIServiceTest`
calls `MainApplication.initApp()` directly, which loads this exact file. So this literal
credential pair is real and currently working against `whydah.useradminservice`
(`https://whydahdev.cantara.no/useradminservice/`), exercised by CI every run. Don't "clean
up" values in this file as dummies, and don't assume a value that *looks* like a placeholder
here actually is one — check whether it's reachable before treating it as inert.

`app.accessToken` (line 10, literal value `TheAccessToken`) is the same trap in the other
direction: it looks like a placeholder precisely because the string reads like a sample
value, but it is the live shared secret gating every `/api/...` endpoint (update, delete,
GDPR lookup) in `APIResource` and the admin UI in `UIResource` — see
`whydah-uss-inbound-api-contract` for what it protects. Rotate it like any other secret
here; don't skip it because the string itself looks like a sample.

**Rotation gap no code catches:** `WhydahClientModule`'s constructor `Objects.requireNonNull`s
all seven `whydah.*` keys (see `whydah-uss-outbound-uas-sts-client`), so *omitting* one fails
loudly (NPE at startup). But nothing distinguishes "a real production secret" from "the
committed dev value" — both are just non-null strings. Copy-pasting this file into a new
environment without actually replacing `whydah.applicationsecret` /
`whydah.useradminservice.username` / `.password` boots cleanly and silently points that
environment's traffic at the dev UAS/STS instance with dev admin credentials.

## 2. `app.accessToken` has no such guard — omitting it doesn't crash, it locks everyone out forever

Unlike the seven `whydah.*` keys, `AppSettings.ACCESS_TOKEN` (`AppSettings.java:12`,
`MainApplication.instance.config().get("app.accessToken")`) has **no default and no
`requireNonNull`** anywhere. If `app.accessToken` is missing from a deployed properties file:

- `AppSettings.ACCESS_TOKEN` is `null`.
- Every check is `accesstoken.equalsIgnoreCase(AppSettings.ACCESS_TOKEN)` or
  `accesstoken != null && accesstoken.equalsIgnoreCase(...)` — a non-null path param compared
  against a `null` constant is always `false`.
- Result: `/api/{accesstoken}/update`, `/delete/{uid}`, `/user/{uid}` and the admin UI all
  return `403 FORBIDDEN` unconditionally. The service starts fine, `/health` is fine, nothing
  is logged — it just silently stops accepting any admin/API call, permanently, until someone
  notices and adds the key back. No startup check will ever catch this for you.

## 3. AppSettings fields with a hardcoded fallback that disagrees with the shipped value

Most `AppSettings`/`*Settings` fields read `config().get("key")` with **no** second argument —
if that key vanishes from the properties file, `config()` has to supply something (behavior
depends on the `no.cantara.config` library, not verified here — don't assume it's `null` for
every key), so treat any such field as unverified-safe if its property line disappears.
Three fields are different: they call the two-argument `config().get("key", "fallback")`
form, so the Java-level fallback is explicit and known:

```java
// AppSettings.java
int THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH = Integer.valueOf(MainApplication.instance.config()
        .get("app.threshold_for_detecting_old_users_in_month", "3"));   // shipped value: 23
int RECENT_LOGON_PERIOD_IN_DAY   = Integer.valueOf(... .get("app.recent_logon_period_in_day", "7"));   // shipped value: 7
int RECENT_DELETED_PERIOD_IN_DAY = Integer.valueOf(... .get("app.recent_deleted_period_in_day", "7")); // shipped value: 7
```

The last two match their shipped value, so dropping those lines today is a no-op. The first
one does **not**: `application.properties` ships `app.threshold_for_detecting_old_users_in_month=23`,
but the code's own fallback is `3`. CLAUDE.md's "`(default: 23)`" note for this setting is
describing the properties-file *value*, not the Java fallback — if that one line is ever lost
in a config edit, merge, or environment-specific override file, old-user detection silently
jumps from a 23-month window to a 3-month window. Nothing throws, nothing logs a warning; the
only symptom is users getting flagged/notified/removed roughly 20 months earlier than intended
(see `whydah-uss-user-lifecycle-pipeline` for what detection at 3 months actually triggers downstream).

## 4. `app.errorlevel` / `AppSettings.ERROR_LEVEL` — two unrelated things sharing one name

`AppSettings.java:13` has:

```java
int ERROR_LEVEL = 0;
```

This is a **hardcoded literal**, not read from config at all — unlike every other field in
this interface. It also has zero call sites anywhere outside its own declaration. Don't read
`app.errorlevel=0` in `application.properties` and assume changing it flows through
`AppSettings.ERROR_LEVEL`; it doesn't, because nothing reads that constant.

The property is actually consumed separately and directly in
`AppExceptionProvider.java:34`:

```java
String error_res = ExceptionConfig.handleSecurity(new ErrorMessage((AppException) root), config.get("app.errorlevel")).toString();
```

`ExceptionConfig` (`exception/ExceptionConfig.java`) maps `"0"` to `SHOW_ALL` (full developer
message + stack trace in the JSON response), `"1"` to no stack trace, `"2"` to no developer
message/stack trace at all. Its static field's own in-code comment says `//SET THE HIGHEST
SECURITY AS DEFAULT` and initializes to the safest option — but `handleSecurity` re-derives
`level` from the live config value on **every call**, so that safe default is overwritten
every time this path runs. The shipped `application.properties` sets `app.errorlevel=0`, i.e.
the least secure option, in the committed defaults.

As `whydah-uss-security-model-and-dead-scaffolding` documents, this branch is dead *today* —
nothing in `resource/` or `service/` ever throws an `AppException`, so
`AppExceptionProvider`'s `if (root instanceof AppException)` never actually fires, and
`handleSecurity` never runs. But `AppExceptionCode` already has four ready-made constants
(`COMMON_INTERNALEXCEPTION_500_9999`, etc.) sitting there for exactly this purpose. The first
`throw AppExceptionCode....` anyone adds goes live immediately against whatever
`app.errorlevel` is deployed — and the checked-in default is already the leakiest setting. If
you ever wire `AppException` into a live code path, set `app.errorlevel=2` in every deployed
properties file in the same change; don't rely on `ExceptionConfig`'s own "safe default"
comment to protect you, because the properties file overrides it on every request.

## 5. H2-default vs. the commented-out Postgres block — nothing forces the switch

Lines 38-48: an uncommented H2 block (`jdbc.driver=org.h2.Driver`,
`jdbc.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;...`, `jdbc.user=sa`, `jdbc.password=` empty)
followed by a fully commented-out Postgres block (`#jdbc.driver=org.postgresql.Driver` and
three more `#`-prefixed lines each reading `<to-be-set>`).

`FlywayService`'s constructor does `Objects.requireNonNull` on `JDBC_URL`/`JDBC_USER`/
`JDBC_PASSWORD` (sourced from these same keys via `HibernateJdbcSettings`) and, on any
exception, just logs and sets `hasError = true` — `MainApplication.main()` then `System.exit(1)`
if Flyway never becomes ready. That *is* a loud failure, but only for a genuinely missing
value. The H2 block as shipped is four fully-populated, non-null, syntactically valid
strings, so leaving it exactly as-is — i.e. never uncommenting the Postgres block — passes
every check in the codebase. The service boots, Flyway migrates cleanly against the H2
dialect (see `whydah-uss-flyway-dual-db-migration` for which migration folder that routes
to), and the API responds normally. The only symptom is that the H2 URL is an in-memory
database with `DB_CLOSE_DELAY=-1` — it lives exactly as long as the JVM process. Every
restart/redeploy silently starts from an empty schema, with no error anywhere, and every
`LOGIN_USER_STATUS`/`OLD_USER`/`DELETED_USER`/`APP_STATE` row accumulated since the last
restart is gone.

Note also that `jdbc.password=` for H2 is an **empty string**, not an absent key —
`Objects.requireNonNull("")` passes. The same guard would just as happily accept a blank
Postgres password if someone uncomments the block but leaves `jdbc.password=` empty instead
of filling in `<to-be-set>`; `requireNonNull` catches a missing key, not a blank value.

**Practical rule:** for any non-local deployment, confirm by eye (not by relying on a failed
startup) that the H2 block above is commented out *and* the Postgres block below it is
uncommented with real values — the absence of a startup error is not evidence this was done.

## Quick checklist before shipping a new environment's `application.properties`

- [ ] `whydah.applicationsecret`, `whydah.useradminservice.username`, `.password` — replaced
  with that environment's real values, not left as the committed dev values (which are real
  working credentials against the dev UAS/STS instance, not samples)
- [ ] `app.accessToken` — set to a real per-environment secret; confirm it's actually present
  (a missing key doesn't crash, it silently 403s every admin/API call forever)
- [ ] `app.threshold_for_detecting_old_users_in_month` — present and intentional; if dropped,
  the real fallback is `3`, not the `23` CLAUDE.md's "default" note implies
- [ ] H2 block commented out, Postgres block uncommented with real `jdbc.url`/`user`/
  `password` — verify by reading the file, since a forgotten switch starts up without error
  against a throwaway in-memory DB
- [ ] If anything in this change set adds a `throw AppExceptionCode....` / `new AppException(...)`
  for the first time, set `app.errorlevel=2` in the same change
