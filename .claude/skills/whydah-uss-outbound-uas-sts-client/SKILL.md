---
name: whydah-uss-outbound-uas-sts-client
description: Documents WhydahClientModule (src/main/java/net/whydah/uss/service/module/WhydahClientModule.java) — USS's single outbound client to STS/UAS, its app+admin-user session bootstrap, and its three calls into UAS (fetchUsers, removeUser, sendScheduledMail/sendScheduledMailWithAMessage) built on HttpConnectionHelper. Use this when changing WhydahClientModule itself, its required whydah.* config keys, or any caller that goes through getModuleWhydahClient() (ImportUserModuleImpl, RemoveOldUserModuleImpl, NotifyOldUserModuleImpl, UIResource.sendTestingMail) — as opposed to the generic SDK session mechanics (whydah-sdk-development) or USS's own inbound API (whydah-uss-inbound-api-contract).
---

# WhydahClientModule: USS's outbound UAS/STS client

`WhydahClientModule` is the only place in USS that talks *out* to STS/UAS. One instance is
created eagerly as an `APIService` field (`APIService.java:33`,
`WhydahClientModule whydahClientModule = new WhydahClientModule(this);`) — every `APIService`
construction runs the constructor below immediately, before any module's business logic runs.

## Construction: fail-fast on seven config keys

The constructor (`WhydahClientModule.java:35-58`) reads seven `whydah.*` keys straight from
`ApplicationProperties` (not from the `WhydahSettings` interface constants that
`AppSettings`/other modules use — this class has its own parallel read of the same properties)
and `Objects.requireNonNull`s every one of them:

```
whydah.applicationid
whydah.applicationname
whydah.applicationsecret
whydah.useradminservice          (UAS base URL)
whydah.securitytokenservice      (STS base URL)
whydah.useradminservice.username (admin user credential)
whydah.useradminservice.password
```

Any missing key throws an `NPE` out of the `APIService` constructor at app startup — not at
first use. If USS fails to boot with an `NPE` pointing into `WhydahClientModule.<init>`, check
`application.properties` for a missing/typo'd `whydah.*` key before looking at STS/UAS
connectivity at all.

From these it builds `ApplicationCredential` (app identity) and `UserCredential` (admin user,
from `useradminservice.username`/`.password`) and gets the shared session via
`WhydahApplicationSession2.getInstance(sts_url, uas_url, myApplicationCredential)` — stored as
`was`. All three outbound calls below are methods on this one `was` plus a fresh admin-user
login per call (see next section).

## No caching of the admin user token — every call re-logs-in

`getAdminUserTokenId()` (line 61) does a full `WhydahUtil2.logOnUser(was, adminUserCredential)`
STS round trip every time it's called, and nothing in `WhydahClientModule` caches the result in
a field. Compare `was.getActiveApplicationTokenId()`, which the SDK session (`was`) manages/caches
itself — the admin *user* token has no equivalent here.

This means **`fetchUsers(page)` logs in as the admin user twice per call**, not once:

```java
if (getAdminUserTokenId() == null) { ... return null; }   // login #1, result discarded
...
HttpConnectionHelper.get(was.getUAS() + was.getActiveApplicationTokenId()
        + "/" + getAdminUserTokenId() + "/users/query/" + page + "/*")  // login #2, used in the URL
```

`removeUser` calls it once (its URL embeds the admin-user token like `fetchUsers` does). The two
`sendScheduledMail*` methods don't call it **at all** — their URL is built from
`was.getActiveApplicationTokenId()` only (see the no-admin-token note below), so they never log in
as the admin user. If UAS pagination feels slow, this doubled STS round trip inside the hot loop
(`ImportUserModuleImpl.doImport`, which calls `fetchUsers` once per page with a 10s sleep between
pages — see `AppSettings.TIME_WAIT_FOR_USER_FETCH_WITH_PAGINATION_FROM_UAS_IN_MILLISECONDS`) is the
first thing to fix, not STS itself.

`getAdminUserTokenId()` logs an error and returns `null` on a failed login (`userTokenXML == null
|| length() < 4`) — it never throws. Every caller below treats a `null` token/result as "nothing
to do this cycle," not as an exception to surface.

## The three outbound calls

All three go through `net.whydah.uss.util.HttpConnectionHelper` (a thin `HttpURLConnection`
wrapper, not Unirest — see the migration note below), whose `connect(...)` returns `null` on any
`IOException` (connection refused, timeout, etc.) instead of throwing or returning an empty
`Response`. **None of the three methods null-checks the `HttpConnectionHelper` result before
calling `.getContent()` / `.getResponseCode()` on it.** A network failure therefore surfaces as a
plain `NullPointerException` at that call site, with the real cause only visible in a *separate*
`HttpConnectionHelper` log line (`log.error("IOException", e)`, logger
`net.whydah.uss.util.HttpConnectionHelper`) a few lines earlier/later in the log — when debugging
a "NullPointerException" from any of these three, go find the `HttpConnectionHelper` IOException
log line first, don't assume the NPE itself is the root cause.

### `fetchUsers(int page)` → `GET {uas}/{appToken}/{adminUserToken}/users/query/{page}/*`

Returns `UASUserQueryResult` (Lombok `@Data`, `net.whydah.uss.model`) deserialized via
`EntityUtils.mapFromJson`, or `null` if the app token isn't ready yet
(`was.getActiveApplicationTokenId() == null`), the admin login fails, or the HTTP call/parse
throws (caught generically and logged `"unexpected error"`). Callers (`ImportUserModuleImpl.
doImport`) treat `null` as "stop this import cycle silently, retry next scheduled run" — it does
*not* retry within the same cycle.

### `removeUser(String id)` → `DELETE {uas}/{appToken}/{adminUserToken}/user/{id}`

Returns `true` only on HTTP `204`. There's no retry and no distinction between "UAS said no"
(e.g. `404`) and "we got a different success code" — both come back `false`. Its only caller,
`RemoveOldUserModuleImpl.checkOldUsersAndRemove`, short-circuits this entirely in test mode:
`api_service.isTestMode() || api_service.getModuleWhydahClient().removeUser(...)` — so `removeUser`
is **never actually invoked** when `testMode == true` (which `APIServiceTest` sets in
`@BeforeAll`). If you need to test `removeUser`'s own HTTP behavior, you have to call it directly
or temporarily flip `testMode`; the existing test suite exercises everything else around it but
not this call itself.

### `sendScheduledMail(...)` / `sendScheduledMailWithAMessage(...)` → `POST {uas}/{appToken}/send_scheduled_email`

Both build a `application/x-www-form-urlencoded` body via `HttpConnectionHelper.getURLParams(...)`
(note: no admin-user token in this URL, unlike the other two calls — only the app token). The
first takes structured name fields and composes `templateParams` as a JSON blob
(`subject=AppSettings.MAIL_SUBJECT`, `templateName=AppSettings.MAIL_TEMPLATE`); the second takes a
pre-rendered `emailMessage` string instead of a template name, for callers that already built the
HTML (see `NotifyOldUserModuleImpl`'s `${msg}`/`${firstname}`/... replace() template and
`UIResource`'s inline template). Both return `true` only on HTTP `200`.

**Caller-side gotcha, not in this file but directly gated by it:** `UIResource.sendTestingMail`
(`src/main/java/net/whydah/uss/resource/UIResource.java:106-139`) computes
`foundAccessToken = accesstoken.equalsIgnoreCase(AppSettings.ACCESS_TOKEN)` but only *uses* that
boolean later, when rendering the response (`toHome(foundAccessToken, model)`). It calls
`sendScheduledMail`/`sendScheduledMailWithAMessage` unconditionally beforehand — an unauthenticated
or wrong-token `POST /ui/` still triggers a real outbound email send through UAS. If you're asked
to lock down `UIResource`, this is the gap: the auth check exists but isn't a gate on the UAS call.

## Commented-out Unirest code — don't resurrect it

Every one of the three methods carries a large commented-out block using `Unirest.get/.delete/
.post(...)` above the live `HttpConnectionHelper` call (e.g. lines 81-83, 97-99, 108-120,
147-155). `pom.xml` still defines `<unirest-java.version>3.14.5</unirest-java.version>` as a
property, but nothing in `src/main` imports `Unirest` anymore — this is dead code left over from
a past HTTP-client migration *off* Unirest, not a documented fallback or a TODO to re-enable. If
you're fixing one of the three methods, delete the matching dead block rather than extending it,
and don't treat the leftover `pom.xml` version property as a hint to go back to Unirest.
