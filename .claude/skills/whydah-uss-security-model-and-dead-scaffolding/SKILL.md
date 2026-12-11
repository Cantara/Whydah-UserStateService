---
name: whydah-uss-security-model-and-dead-scaffolding
description: Explains USS's three non-interoperating auth mechanisms (the @StingraySecurityOverride full-bypass on UIResource's catch-all GET, the plain-string accesstoken compare on APIResource/UIResource, and the full Whydah app+user-token flow used only for USS's own outbound calls) and lists the scaffolding (AESUtil, HazelcastMapHelper, resilience4j, the whole exception/ package) that is in the pom/codebase but has zero call sites outside its own files. Use this before adding a new endpoint (to pick the right auth scheme instead of copying the nearest one blindly) or before trusting CLAUDE.md's "Hazelcast (distributed caching)" / "Resilience4j (circuit breakers)" tech-stack lines as describing live behavior.
---

# USS security model and dead scaffolding

USS has **three separate, non-interoperating auth mechanisms** live in the same small
codebase, plus a pile of dependencies/classes that look wired in but are not called from
anywhere outside their own file. Both facts matter for the same reason: nothing here
generalizes from "it's in the code" or "it's in CLAUDE.md" to "it runs."

## The three auth mechanisms — do not reuse the wrong one

### 1. `@StingraySecurityOverride` — full bypass, not an auth check

`UIResource.getInformation` (`src/main/java/net/whydah/uss/resource/UIResource.java:45-48`):

```java
@GET
@Path("/{path: (?!api|health).*}")
@StingraySecurityOverride
public Response getInformation(...)
```

This is the catch-all for every GET that isn't `/api/...` or `/health` (home page, static
assets under `public/`). `@StingraySecurityOverride` is defined in
`no.cantara.stingray.security.application` (stingray-application-security module) and is
consumed by `StingraySecurityFilter.filter()`:

```java
StingraySecurityOverride securityOverride = resourceMethod.getDeclaredAnnotation(StingraySecurityOverride.class);
if (securityOverride != null) {
    ...
    return; // access granted, no authentication or access-check needed
}
```

So this annotation doesn't mean "USS checks something else" — it means **Stingray's whole
authentication/access-manager pipeline is skipped for this method**, unconditionally. The
`accesstoken` query-param check inside `getInformation`/`toHome` is USS's *own* ad-hoc gate
on top of an already-unauthenticated endpoint, not a replacement auth check enforced by the
framework. If you add a new method under this same catch-all path (or copy
`@StingraySecurityOverride` onto a new resource method to "match the pattern"), you are
opting that method out of Stingray security entirely — know that before copying it.

### 2. Plain-string `accesstoken` compare — a shared secret, not a token

`APIResource` (all three real endpoints) and `UIResource` (`toHome`/`sendTestingMail`) both
gate on the same `AppSettings.ACCESS_TOKEN` (`app.accessToken` config key) via
`accesstoken.equalsIgnoreCase(AppSettings.ACCESS_TOKEN)`. This is detailed per-endpoint in
the `whydah-uss-inbound-api-contract` skill — don't duplicate that here. The point for this
skill: it is a case-insensitive string compare against one shared static value, with **no
relationship at all** to the Whydah SSO token model used elsewhere in the ecosystem (STS
tokens, app tokens, user tokens). Seeing "token" in the parameter name does not mean it was
issued or validated by STS.

### 3. Whydah app+user token flow — real SSO, but outbound-only

`WhydahClientModule` (`src/main/java/net/whydah/uss/service/module/WhydahClientModule.java`)
is the one place USS actually speaks the real Whydah auth protocol — and only for calls
*USS makes out to UAS*, never for calls coming in:

- Constructs `ApplicationCredential` (`whydah.applicationid`/`applicationname`/`applicationsecret`)
  and a `WhydahApplicationSession2` (`was`) — this is the app-level identity.
- `adminUserCredential` (`whydah.useradminservice.username`/`.password`) is a *user*
  credential layered on top of the app session.
- `getAdminUserTokenId()` calls `WhydahUtil2.logOnUser(was, adminUserCredential)` to mint a
  fresh admin user-token for each privileged call (`fetchUsers`, `removeUser`).
- `fetchUsers`/`removeUser` build URLs as
  `was.getUAS() + was.getActiveApplicationTokenId() + "/" + getAdminUserTokenId() + "/..."` —
  both the app token and the user token travel in the URL path.

If you're adding a new call *into* UAS/STS, model it on this class (app session + admin
user-token), not on the `accesstoken` string compare above — they solve different problems
and are not interchangeable. Conversely, nothing in `APIResource`/`UIResource` validates an
*incoming* request with this flow — inbound and outbound auth are fully disjoint here.

## Dead scaffolding — present in the pom/codebase, zero live call sites

Confirmed by grep across `src/main/java` and `src/test/java`: each of the following has no
reference outside its own file (or, for the exception package, outside files that only
reference each other):

- **`util/AESUtil.java`** — AES encrypt/decrypt helper (`Cipher`, `PBEKeySpec`, etc.). Not
  imported anywhere else in the module.
- **`util/HazelcastMapHelper.java`** — wraps `HazelcastInstance`/`IMap`/`AwsConfig` for
  distributed maps. Not imported anywhere else; `Hazelcast.newHazelcastInstance()` in its
  static initializer never actually runs because nothing constructs/loads this class.
- **`resilience4j-circuitbreaker` (pom.xml, two dependency declarations around lines
  371-388)** — no `CircuitBreaker`/`io.github.resilience4j` import anywhere in
  `src/main/java` or `src/test/java`.
- **The entire `exception/` package** — `AppException`, `AppExceptionCode`, `ErrorMessage`,
  `ExceptionConfig`. `AppExceptionProvider` (`provider/AppExceptionProvider.java`) *is*
  registered in `MainApplication.doInit()` as the app's generic JAX-RS
  `ExceptionMapper<Throwable>`, so it does run for any unhandled exception — but only its
  `else` branch (generic `ErrorMessage` with code `9999` and the stack trace) is reachable,
  because nothing in `resource/` or `service/` ever throws or constructs an `AppException`
  (the four constants in `AppExceptionCode` — `COMMON_INTERNALEXCEPTION_500_9999`,
  `COMMON_BADREQUESTEXCEPTION_400_9998`, `COMMON_IDNOTFOUNDEXCEPTION_400_9999`,
  `COMMON_UNAUTHORIZED_401_9999` — have no call sites at all). So the structured
  status/code/link error-response path this package was built for is scaffolding; only the
  generic catch-all fallback inside the same provider is live.

**Don't trust CLAUDE.md's tech-stack list at face value**: it currently lists "Hazelcast
(distributed caching)" and "Resilience4j (circuit breakers)" as part of the stack. Both are
real pom dependencies, but neither is wired into any Stingray component or called from live
code — they describe scaffolding, not running behavior. If you're relying on CLAUDE.md to
decide whether USS has a circuit breaker or a distributed cache before you change something
near a UAS/STS call, re-verify with grep first; this was confirmed directly in the code
during this scoping pass, not inferred from the docs.

## Practical takeaway

Before adding a new endpoint or outbound call, pick the auth mechanism that matches what
you're building, don't copy the nearest annotation/compare:

| Situation | Use |
|---|---|
| New inbound endpoint called by another Whydah service | the `accesstoken` string compare (see `whydah-uss-inbound-api-contract`) |
| New public/UI-facing GET with no real secret to protect | `@StingraySecurityOverride` only if you mean "no auth at all" |
| New outbound call to UAS/STS needing a privileged user context | `WhydahClientModule`'s app+admin-user-token pattern |
| Reaching for AES, Hazelcast, resilience4j, or `AppException`/`ErrorMessage` | check this skill first — these have no runtime wiring today; adding a real call site is a bigger change than it looks (circuit-breaker/cache semantics, or a new mapped-exception type) |
