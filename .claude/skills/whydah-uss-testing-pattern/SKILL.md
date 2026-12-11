---
name: whydah-uss-testing-pattern
description: Explains how APIServiceTest bootstraps the full Stingray app with an H2 in-memory DB and testMode, how per-test cleanup and the single-row AppState work, and why two tests are @Disabled for a live whydahdev.cantara.no dependency. Use this when writing a new test in src/test/java/net/whydah/uss/APIServiceTest.java (or a new test class for this service), when a test fails only sometimes, or when deciding whether a new module needs to call out to Whydah during tests.
---

# UserStateService test bootstrap and the whydahdev dependency

There is exactly one test class in this repo: `src/test/java/net/whydah/uss/APIServiceTest.java`.
It encodes a bootstrap/teardown order and an external-dependency workaround that aren't obvious
from reading any single test method — read this before adding test #2.

## Bootstrap: real app, not a mock

`@BeforeAll` calls `MainApplication.initApp()`, the same static factory `main()` uses in
production. It builds `ApplicationProperties` from `hibernate.properties` +
`application.properties`, constructs `MainApplication`, and calls `application.init().start()` —
this actually starts the embedded Jersey server on `server.port` (8777 per
`src/main/resources/uss/application.properties`). There is no lighter-weight test bootstrap.

`application.properties` already points `jdbc.url` at
`jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;...` — H2 in-memory is the checked-in default DB for this
service, not something swapped in only for tests.

After getting the `APIService` singleton via `app.get(APIService.class)`, the test calls
`service.setTestMode(true)`. Note what this does and doesn't do:

- `APIServiceImpl.initialize()` (which starts the import/detect/notify/remove background
  schedulers via `ScheduledExecutorService`) is gated by `if(!testMode)` — but the test never
  calls `initialize()` at all, so this gate is mostly belt-and-suspenders for this test class.
- The gate that actually matters at test time is in `RemoveOldUserModuleImpl.checkOldUsersAndRemove()`:
  ```java
  if(api_service.isTestMode() || api_service.getModuleWhydahClient().removeUser(user.getId())) {
  ```
  `testMode` short-circuits the call to `WhydahClientModule.removeUser()`, which otherwise makes a
  real HTTP call to UAS. This is why `testRemoveOldUser_module` can run un-disabled against H2
  alone with no network dependency.

If you add a new module that calls `getModuleWhydahClient()` on a path that can run during tests,
check `api_service.isTestMode()` the same way before anything else, mirroring
`RemoveOldUserModuleImpl`.

## Per-test cleanup, not per-class

`@BeforeEach` calls `deleteAll()` on three repositories — `LoginUserStatusRepository`,
`AppStateRepository`, `OldUserRepository` — so every test method starts from an empty H2 schema.
There's no `deleteAll()` for `DeletedUserRepository` in `before()`, even though
`testSimulateDeletionFromUAS` writes to it; if you add a second test that touches
`DeletedUserEntity`, you likely need to add that cleanup yourself.

`AppStateRepository` is a single-row table (fixed id
`470c02cc-2615-4004-8335-1f4565c9feac` in `AppStateRepository.java`). `AppStateRepository.get()`
auto-inserts that row if missing, so after `deleteAll()` wipes it, the next `get()` call
(e.g. `service.getRepositoryAppState().get().getStats_total_users_imported() == 0`) recreates it
with fresh zeroed stats — this is why asserting `== 0` right after cleanup works without any
explicit re-seeding.

`@AfterAll` closes the same three repositories the `@BeforeEach` cleans
(`getRepositoryLoginUserStatus().close()`, `getRepositoryAppState().close()`,
`getRepositoryOldUser().close()`). `DeletedUserRepository` is in neither list, even though
`testSimulateDeletionFromUAS` writes to it via `getRepositoryDeletedUser()` — if you add a new
repository, decide deliberately whether it needs both a `@BeforeEach` cleanup and an `@AfterAll`
close, rather than assuming the existing three are exhaustive.

## The `@Disabled` flaky-external-dependency pattern

Two tests are disabled, each for a different reason — don't treat them as equivalent:

- `testImportUser_module` — `@Disabled("will enable back if https://whydahdev.cantara.no/ is
  working again")`. `ImportUserModule.importUsers()` goes through `WhydahClientModule`, which
  talks to the real `whydahdev.cantara.no` UAS. There is no `testMode` short-circuit for this path
  (unlike `RemoveOldUserModuleImpl`), so this test is disabled outright rather than made
  conditional.
- `testNotifyOldUser_module` — `@Disabled("It is working for now :) Don't spam
  misterhuydo@gmail.com")`. Different reason entirely: this one works, but sends a real email via
  UAS to a real address every time it runs, so it stays off to avoid spamming that inbox.

If a live `whydahdev.cantara.no` outage is the actual blocker for a new test (not an existing
pattern you're following), disable with a comment in the same style
(`@Disabled("will enable back if ... is working again")`) so the next person knows it's an infra
flake, not a real regression — and check whether `isTestMode()` can be threaded through instead,
the way `RemoveOldUserModuleImpl` does, so the test can stay enabled.

## Mocking `WhydahClientModule` instead of using `testMode`

`APIServiceTest` has a commented-out alternative to the `testMode` flag, left in place as a
template, in `@BeforeAll`:

```java
app.init(APIService.class, () -> new APIServiceImpl() {
    public net.whydah.uss.service.module.WhydahClientModule getModuleWhydahClient() {
        return new WhydahClientModule(this) {
            @Override
            public boolean removeUser(String id) {
                //assume we call UAS to remove the user successfully
                return true;
            }
        };
    };
});
```

This re-registers `APIService` in the Stingray app's DI container with an anonymous subclass that
overrides `getModuleWhydahClient()` to return a stubbed `WhydahClientModule` — useful when you need
a *specific* fake response (e.g. simulate a UAS failure) rather than just skipping the call via
`testMode`. Note `WhydahClientModule`'s own constructor still runs even in this override (it
requires `whydah.applicationid`, `whydah.applicationsecret`, etc. to be non-null via
`Objects.requireNonNull` — see `WhydahClientModule(APIService service)`), so this pattern only
works if `application.properties` still has valid-looking (not necessarily reachable) Whydah
config values.

## Tests that hit the local embedded server, not an external one

`testSimulateDeletionFromUAS` and `testReceivingReportFromSTS` call
`HttpConnectionHelper`/`LogonTimeReporter` against `AppSettings.MY_URI` — this is the service's
*own* embedded Jersey server started by `initApp()`, on `localhost:8777`, not
`whydahdev.cantara.no`. Don't confuse these with the two `@Disabled` tests above: they're
un-disabled on purpose because they have no real external dependency, just a local HTTP round
trip (and in `testReceivingReportFromSTS`'s case, a hardcoded `Thread.sleep(10000)` waiting for
async processing — a timing assumption worth keeping in mind if that test ever becomes flaky).
