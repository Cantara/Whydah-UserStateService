---
name: whydah-uss-user-lifecycle-pipeline
description: Documents USS's user lifecycle state machine — LOGIN_USER_STATUS -> OLD_USER -> removed/DELETED_USER — driven by the four scheduled modules (ImportUserModule, DetectOldUserModule, NotifyOldUserModule, RemoveOldUserModule), the AppSettings thresholds that gate each transition, and the AppStateEntity counters that track it. Use when changing how/when a user is detected as old, notified, or removed, when tuning the threshold config values, or when debugging why a user wasn't detected/notified/removed/archived as expected.
---

# USS User Lifecycle Pipeline

The core domain logic of Whydah-UserStateService: three entities, four scheduled
modules, and a handful of `AppSettings` thresholds that together decide when a user
is "old" and when they get removed.

## The three entity tables

| Entity | Table | Key fields |
|---|---|---|
| `LoginUserStatusEntity` (`entity/LoginUserStatusEntity.java`) | `LOGIN_USER_STATUS` | `lastLoginTime`, `oldLogonDetected` (boolean), `creationTime` |
| `OldUserEntity` (`entity/OldUserEntity.java`) | `OLD_USER` | `lastLoginTime`, `notified` (boolean) |
| `DeletedUserEntity` (`entity/DeletedUserEntity.java`) | `DELETED_USER` | `registrationTime`, `creationTime` (archive record) |

A user lives in `LOGIN_USER_STATUS` from import. When flagged old it gets a mirror row
in `OLD_USER` (the `LOGIN_USER_STATUS` row is *not* deleted at this point — only
`oldLogonDetected` is set true). `OLD_USER` rows are either resurrected (user logs in
again) or eventually hard-deleted by the removal module.

## The four scheduled modules (wired in `APIServiceImpl.initialize()`)

Only run when `!testMode`. Each gets its own single-thread `ScheduledExecutorService`
(`Executors.newScheduledThreadPool(1)`), so the three schedules below run concurrently
with each other but modules within a schedule run sequentially:

```java
// APIServiceImpl.java
runImportUserSchedule();              // every 24h,  initial delay 0
runDetectOldUserAndNotifySchedule();   // every 15 days, initial delay 0
runRemoveOldUserSchedule();            // every 1 day,  initial delay 0
```

- `runImportUserSchedule` -> `ImportUserModuleImpl.importUsers()`
- `runDetectOldUserAndNotifySchedule` -> `DetectOldUserModuleImpl.detectOldUsers()`
  **then** `NotifyOldUserModuleImpl.checkAndSendNotifications()`, same tick, same thread.
- `runRemoveOldUserSchedule` -> `RemoveOldUserModuleImpl.checkOldUsersAndRemove()`

Detect+Notify run together every 15 days; Remove runs daily and independently checks
*every* not-yet-removed `OLD_USER` row against the removal threshold each time it
fires, so removal isn't locked to the 15-day cadence — it's whichever daily tick first
sees a row cross the threshold.

### ImportUserModule (`service/module/ImportUserModuleImpl.java`)

- Guarded by an instance boolean `isRunning` (not `AtomicBoolean` — fine today because
  it's only ever invoked from one scheduler thread, but not safe if that ever changes).
- Paginates through `api_service.getModuleWhydahClient().fetchUsers(page)`, recursing
  (`doImport(++page)`) with a `Thread.sleep(AppSettings.TIME_WAIT_FOR_USER_FETCH_WITH_PAGINATION_FROM_UAS_IN_MILLISECONDS)`
  (10s) between pages, stopping when `page > totalItems / pageSize`.
- Resumes from `AppStateEntity.importuser_page_index`, so a crash mid-import restarts
  near where it left off rather than from page 1 — except `deleteUserLogonTimeFromUAS`
  (see below) explicitly resets this to `1` "to force populating all users" after any
  single-user delete, which means one GDPR delete call re-walks the *entire* UAS user
  list on the next import tick.
- **New users are seeded with `lastLoginTime = LocalDateTime.now().minusMonths(3)`**,
  not `now()`. That `3` is a Java literal in `ImportUserModuleImpl` itself, unrelated to
  `AppSettings.THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH` (whose own code-level fallback
  also happens to be `"3"`, but the shipped `application.properties` overrides it to
  `23` — see `whydah-uss-config-and-secrets-gotchas`). With the threshold actually
  configured at 23 months, a freshly-imported user starts 20 months short of the old-user
  boundary, not sitting on it — this only lines up to "flagged old on the very next Detect
  run" if `app.threshold_for_detecting_old_users_in_month` is ever dropped or overridden
  down to its 3-month code fallback.

### DetectOldUserModule (`service/module/DetectOldUserModuleImpl.java`)

Query (`LoginUserStatusRepository.detectOldUsers`):
```java
"SELECT a FROM LoginUserStatusEntity a WHERE a.lastLoginTime <= :thedate AND a.oldLogonDetected = false"
```
with `thedate = now().minusMonths(AppSettings.THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH)`.

For each match: sets `oldLogonDetected = true` on the `LOGIN_USER_STATUS` row (kept, not
deleted), creates a corresponding `OldUserEntity` with `notified = false`, and
`updateAll`s both repositories. Bumps `AppStateEntity.stats_number_of_old_users_detected`.

### NotifyOldUserModule (`service/module/NotifyOldUserModuleImpl.java`)

Query (`OldUserRepository.findOldUsersForNotifyingOperation`): `notified IS false`.
Sends via `AppSettings.MAIL_TEMPLATE` if set (len > 4) else an inline fallback HTML
template with `${msg}`/`${firstname}`/`${lastname}`/`${username}` substitution. On
successful send: `notified = true`, then a flat **`Thread.sleep(30000)`** (30s) between
every single email — this module runs on the same scheduler thread as
`DetectOldUserModuleImpl`, so a batch of N old users on a 15-day tick blocks that
thread for `N * 30s` before the next scheduled run can be queued. Bumps
`stats_number_of_mails_sent`.

### RemoveOldUserModule (`service/module/RemoveOldUserModuleImpl.java`)

Query (`OldUserRepository.findOldUsersForDeleteOperation`):
```java
"SELECT a FROM OldUserEntity a WHERE a.notified IS true AND a.lastLoginTime <= :oldDate"
```
with `oldDate = now().minusMonths(AppSettings.THRESHOLD_FOR_OLD_USER_REMOVAL_IN_MONTH)`.

Two things to know before touching this:

1. **`lastLoginTime` on the `OLD_USER` row is never refreshed after it's first copied
   in by DetectOldUserModule.** So the removal threshold is measured from the same
   stale login time as the detection threshold, not from detection time or notify
   time. Combined with `THRESHOLD_FOR_OLD_USER_REMOVAL_IN_MONTH =
   THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH + 1` (hardcoded `+1` in `AppSettings`,
   not independently configurable), a user becomes removable exactly 1 month after
   they became detectable as old — removal is *not* "1 month after notified", it's "1
   month after the original detection threshold" regardless of when notification
   actually went out.
2. **This path does not write `DELETED_USER`.** It calls
   `api_service.getModuleWhydahClient().removeUser(user.getId())` (skipped entirely if
   `api_service.isTestMode()`), then on success hard-deletes the row from both
   `LOGIN_USER_STATUS` and `OLD_USER` via `deleteAllById`. No `DeletedUserEntity` is
   ever created here — that table is only populated by the *separate*,
   externally-triggered `APIServiceImpl.deleteUserLogonTimeFromUAS(uid)`
   (`DELETE /{accesstoken}/delete/{uid}` in `resource/APIResource.java`), which is a
   different deletion flow: it archives into `DELETED_USER` and cleans up
   `LOGIN_USER_STATUS`/`OLD_USER` locally, but does **not** call Whydah's `removeUser`
   — the caller (e.g. UAS, on its own delete) is assumed to already be the source of
   truth for the actual removal. If you're asked "why isn't an old-user removal
   showing up in DELETED_USER / `getNumberOfRecentDeletedUsers()`", this is why: the
   scheduled pipeline and the DELETED_USER archive are two unrelated code paths that
   happen to touch the same tables.

Bumps `stats_number_of_old_users_removed` by `affected_uids.size()`.

## AppSettings thresholds (`settings/AppSettings.java`)

```java
int THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH = config("app.threshold_for_detecting_old_users_in_month", "3");
int THRESHOLD_FOR_OLD_USER_REMOVAL_IN_MONTH  = THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH + 1; // not its own config key
int RECENT_LOGON_PERIOD_IN_DAY   = config("app.recent_logon_period_in_day", "7");
int RECENT_DELETED_PERIOD_IN_DAY = config("app.recent_deleted_period_in_day", "7");
```

`RECENT_LOGON_PERIOD_IN_DAY` / `RECENT_DELETED_PERIOD_IN_DAY` are **not** used by any
of the four pipeline modules — they only back the UI/reporting counters
(`APIServiceImpl.getNumberOfRecentLogins()` /`getNumberOfRecentDeletedUsers()`, shown
in `resource/UIResource.java`). Don't confuse them with the pipeline's own detection
window; changing them has zero effect on detect/notify/remove behavior.

## AppStateEntity — the pipeline's running counters (`entity/AppStateEntity.java`)

One singleton row (`APP_STATE` table) that every module reads-modifies-writes on each
run — there's no optimistic locking visible here, so two modules racing on the same
tick (they don't currently, since each has its own executor and the counters are only
updated at the end of a run) would otherwise clobber each other's counts:

| Field | Written by |
|---|---|
| `importuser_page_index` | ImportUserModule (progress); reset to `1` by `deleteUserLogonTimeFromUAS` |
| `stats_total_users_imported` | ImportUserModule |
| `stats_number_of_old_users_detected` | DetectOldUserModule |
| `stats_number_of_mails_sent` | NotifyOldUserModule |
| `stats_number_of_old_users_removed` | RemoveOldUserModule |
| `stats_number_of_old_users_comming_back` | `APIServiceImpl.updateUserLogonTimeFromSTS` (not one of the four modules — fires when STS reports a login for a uid that still has an `OLD_USER` row, deleting that row and incrementing this counter) |

## Quick debugging checklist

- User not detected as old? Check `LOGIN_USER_STATUS.oldLogonDetected` and
  `lastLoginTime` against `THRESHOLD_FOR_OLD_USER_DETECTION_IN_MONTH` — remember newly
  imported users start 3 months in the past, not at import time.
- Detected but never notified? Check `OLD_USER.notified` — `NotifyOldUserModuleImpl`
  only requeues on the next 15-day tick, and a slow mail provider (30s/send, no
  timeout visible) can starve a large batch before it finishes.
- Notified but never removed? Check `OLD_USER.lastLoginTime` against
  `THRESHOLD_FOR_OLD_USER_REMOVAL_IN_MONTH` (detection threshold + 1 month) — it is
  not relative to when `notified` was set.
- Expecting a `DELETED_USER` row for a user the scheduled pipeline removed? It won't
  be there — only `deleteUserLogonTimeFromUAS` (the `/delete/{uid}` endpoint) archives
  to `DELETED_USER`.
