---
name: whydah-uss-inbound-api-contract
description: Documents the inbound contract of UserStateService's APIResource (/api/{accesstoken}/update, /delete/{uid}, /user/{uid}) — what STS and UAS actually call, the plain-string access-token comparison auth scheme, and the GDPR-relevant lookup endpoint. Use this when changing, calling, or debugging APIResource.java, AppSettings.ACCESS_TOKEN, or anything consuming USS as a receiving API (as opposed to USS acting as a Whydah client calling out to UAS/STS).
---

# USS inbound API contract (APIResource)

`src/main/java/net/whydah/uss/resource/APIResource.java` is USS's only inbound API surface
(`@Path("/api")`). It is called BY other Whydah services (STS, UAS) — this is the receiving
side of the integration, not USS acting as a client. Three endpoints matter; `GET /api/` just
redirects to `/health`.

## Auth: plain string equality, not a Whydah token

All three real endpoints take `accesstoken` as a **path segment**, not a header or Whydah SSO
token:

```java
if (accesstoken != null && accesstoken.equalsIgnoreCase(AppSettings.ACCESS_TOKEN)) { ... }
else { return Response.status(Status.FORBIDDEN).build(); }
```

- `AppSettings.ACCESS_TOKEN` (`src/main/java/net/whydah/uss/settings/AppSettings.java:12`) reads
  config key `app.accessToken`, default `TheAccessToken` in
  `src/main/resources/uss/application.properties:10`. It is a **shared secret string** configured
  per-environment, not a Whydah-issued/validated token — there's no call out to STS/UAS to check
  it, no expiry, no scope. Whoever has the string gets full access to all three endpoints.
- The comparison is `equalsIgnoreCase`, not constant-time — a minor timing-attack surface if this
  is ever exposed outside a trusted network.
- Caller's side of the same contract: `src/main/java/net/whydah/uss/util/LogonTimeReporter.java`
  builds the URL as `USS_URL + "/api/" + USS_ACCESSTOKEN + "/update"` — i.e. the token travels in
  the URL path and therefore in access logs and any proxy/CDN log. `LogonTimeReporter` is also
  the model for anyone else that needs to call `/update`: it's a batching client (queue, 30s poll,
  batch size 10) that POSTs a `List<UserIdentity>` — check it before writing a new caller rather
  than re-deriving the batching logic.
- The failure branches return bare `Status.FORBIDDEN` / `Status.NOT_FOUND` with no body — don't
  expect a JSON error payload to parse on the caller side.

Don't reuse the UI's token check as a reference: `UIResource.java` checks the *same*
`AppSettings.ACCESS_TOKEN` but as a query parameter (`accesstoken=...`) for browser links, not
for service-to-service calls. Same secret, different transport, different trust boundary.

## `POST /api/{accesstoken}/update` — STS reports a login

Called by STS (via `LogonTimeReporter` or equivalent) after a successful login. Body is a JSON
`List<UserIdentity>` (`net.whydah.sso.user.types.UserIdentity`, from the `whydah-sdk` dependency —
not USS's own entity).

`APIServiceImpl.updateUserLogonTimeFromSTS` (`src/main/java/net/whydah/uss/service/APIServiceImpl.java:82`)
does two things per user, not one:

1. If the uid is currently sitting in the **old-user** table (`OldUserRepository`, i.e. flagged
   as inactive by `DetectOldUserModule`), it is removed from there and
   `AppStateEntity.stats_number_of_old_users_comming_back` is incremented. A login is treated as
   proof-of-life that reverses old-user detection.
2. `LoginUserStatusEntity` (`src/main/java/net/whydah/uss/entity/LoginUserStatusEntity.java`) is
   upserted: `lastLoginTime = now()`, `oldLogonDetected = false`, creating the row (with
   `creationTime`) if this is the first login USS has ever seen for that uid.

So `creationTime` on `LoginUserStatusEntity` is **not** the user's real account-creation time —
it's "first login (or import) USS happened to observe." Don't treat it as an identity-system
timestamp when reading the GDPR endpoint below.

## `GET /api/{accesstoken}/user/{uid}` — GDPR "innsyn" access report

Feeds UserAdminWebApp's GDPR access report (the doc comment above the method literally says so).
Returns a flat JSON object: `{"uid", "creationTime", "lastLoginTime"}` (via
`EntityUtils.object_mapToJsonString`, `LinkedHashMap` so field order is stable). `404` if USS has
no `LoginUserStatusEntity` row for the uid at all (never saw a login/import for that user) — that
is a valid, expected response for this endpoint, not necessarily an error on the caller's side.

Given the caveat above, what this endpoint actually reports is "when USS first observed this
user" and "the last login STS told USS about" — if you're asked to make this report more accurate
for GDPR purposes, that distinction (first-login-seen vs. real account creation) is the thing to
get right, not the wiring.

## `DELETE /api/{accesstoken}/delete/{uid}` — reacting to a UAS deletion, not performing one

Despite the method name `deleteUserFromUAS`, this endpoint does **not** call out to UAS or delete
anything there. UAS calls USS here *after* UAS has already deleted the user, so USS can clean up
its own state. `APIServiceImpl.deleteUserLogonTimeFromUAS`
(`src/main/java/net/whydah/uss/service/APIServiceImpl.java:134`):

1. If a `LoginUserStatusEntity` row exists, copies its fields into a new `DeletedUserEntity`
   (`DeletedUserRepository`) with a fresh `creationTime = now()` (archive-insert time, yet another
   distinct timestamp from the entity's own `creationTime`/`registrationTime` fields — easy to
   conflate when debugging), then deletes the `LoginUserStatusEntity` row.
2. If a row exists in `OldUserRepository` for the same uid, deletes that too — independent of
   whether step 1 found anything (not an `else`).
3. Unconditionally decrements `AppStateEntity.stats_total_users_imported` and resets
   `importuser_page_index = 1` to force `ImportUserModule` to re-walk the full UAS user list on
   its next cycle.

Step 3 runs even if neither repository had a row for `uid` — calling this endpoint for an unknown
uid still decrements the imported-user counter and forces a full re-import pass. If you see
`stats_total_users_imported` drift negative or unexplained full re-import cycles, check for
repeated/duplicate delete calls for the same uid before suspecting the import logic itself.

## When touching this file

- `MainApplication.java` wires `APIResource` via `initAndRegisterJaxRsWsComponent(APIResource.class,
  this::createAPIResource)` — it's constructed with `(ApplicationProperties, APIService)`, where
  `APIService` is resolved from the app's DI container (`get(APIService.class)`), currently bound
  to `APIServiceImpl`. A new endpoint needs its logic added to the `APIService` abstract class and
  `APIServiceImpl`, not just `APIResource`.
- Integration tests for this contract live in `src/test/java/net/whydah/uss/APIServiceTest.java`
  (exercises `/delete/{uid}` via `HttpConnectionHelper.delete` and the `LogonTimeReporter` client) —
  run/extend these rather than hand-rolling a new HTTP test harness.
