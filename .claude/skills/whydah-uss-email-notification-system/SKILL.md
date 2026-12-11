---
name: whydah-uss-email-notification-system
description: Covers how UserStateService notifies inactive users by email — the AppSettings mail keys (MAIL_SUBJECT/MAIL_TEMPLATE/MAIL_DEFAULT_MESSAGE), the two send paths in WhydahClientModule that POST to UAS's /send_scheduled_email instead of sending SMTP directly, and UIResource's accesstoken-gated manual test-send form at GET/POST /. Use when touching NotifyOldUserModuleImpl, WhydahClientModule's mail methods, UIResource, home.ftl, or the email.* properties — not for deciding which users are old/inactive (that's the lifecycle/detection pipeline) and not for the generic outbound-HTTP-to-UAS client plumbing itself.
---

# USS Email Notification System

USS never opens an SMTP connection. Every notification — scheduled or manually
triggered from the admin UI — is a form-POST to **UAS**'s
`{uas_url}{activeApplicationTokenId}/send_scheduled_email`. UAS owns the actual
mail sending. This indirection is why `MailSettings` declares
`MAIL_SENDER`/`MAIL_HOST`/`MAIL_PORT`/`MAIL_USERNAME`/`MAIL_PASSWORD` but
`application.properties` leaves them all commented out — the comment there says
it outright: `### no need SMTP settings as we send thru UAS`.

## Config surface (`AppSettings` / `MailSettings`)

`src/main/java/net/whydah/uss/settings/MailSettings.java`, pulled into
`AppSettings` by interface inheritance:

| Field | Property key | Used for |
|---|---|---|
| `MAIL_SUBJECT` | `email.subject` | Subject line, sent on every POST to UAS |
| `MAIL_TEMPLATE` | `email.templateFilename` | UAS-side template filename; empty by default |
| `MAIL_DEFAULT_MESSAGE` | `email.defaultMessage` | Fallback HTML body, used when no template is configured |

Defaults live in `src/main/resources/uss/application.properties` (lines 13-24).
The comment there is the only documentation of the template contract:
`### go to UAS and add a template file under /templates/email, then set the
file name below` / `### for the template parameters, we support 3 params:
username, firstname, lastname`. The template itself is **not** part of this
repo — it must exist on the UAS side before `MAIL_TEMPLATE` is set.

**Gotcha — the "is a template configured" check is a length probe, not a null
check:** `NotifyOldUserModuleImpl.checkAndSendNotifications()` and
`UIResource.toHome()` both branch on
`AppSettings.MAIL_TEMPLATE != null && AppSettings.MAIL_TEMPLATE.length() > 4`.
A template filename of 4 characters or fewer (e.g. `"a.t"`) silently falls
through to the default-message path with no warning.

## Two send paths, and a third check that isn't the same as the other two

The `if (template configured) … else …` branch on `AppSettings.MAIL_TEMPLATE`
appears **twice**, independently: in `NotifyOldUserModuleImpl.checkAndSendNotifications()`
(the scheduled path) and in `UIResource.toHome()` (which decides whether to
pre-fill the form's `templatefilename` field or its default-message textarea).
If you change one, check the other.

`UIResource.sendTestingMail()` (the manual test *send*, as opposed to
`toHome()`'s form *display*) does **not** re-check `AppSettings.MAIL_TEMPLATE`
at all — it branches on `templatefilename != null`, the submitted form field:

```java
@FormParam("templatefilename") String templatefilename,
...
if(templatefilename!=null) {
    sent = service.getModuleWhydahClient().sendScheduledMail(...);
} else {
    ...
    sent = service.getModuleWhydahClient().sendScheduledMailWithAMessage(...);
}
```

Since `toHome()` only populates that field when the length-probe above passes,
in practice it tracks `AppSettings.MAIL_TEMPLATE` — but because it's a plain
form field, nothing stops a submitted request from carrying a different (or
blank, or stale) `templatefilename` than whatever `AppSettings.MAIL_TEMPLATE`
currently holds. Don't assume editing `email.templateFilename` alone changes
which branch a `POST /` test-send takes; it only changes what the form shows
on the next `GET /`.

### Path A — named template (`WhydahClientModule.sendScheduledMail`)

Used when `MAIL_TEMPLATE` is set. Builds a form body with:
- `subject` = `AppSettings.MAIL_SUBJECT`
- `templateName` = `AppSettings.MAIL_TEMPLATE`
- `templateParams` = a JSON string built via `FluentHashMap.map("username",
  username).with("firstname", firstName).with("lastname", lastName)`

and POSTs it (`application/x-www-form-urlencoded`, via
`HttpConnectionHelper.post`) to UAS's `/send_scheduled_email`. USS supplies
exactly three substitutable params — `username`, `firstname`, `lastname` — and
nothing else; the template on the UAS side can't reference any other field
from `OldUserEntity`.

### Path B — default message (`WhydahClientModule.sendScheduledMailWithAMessage`)

Used when no template is configured. **Important: despite the `${...}`
syntax, this body is not rendered by FreeMarker.** `FreeMarkerHelper`
(`src/main/java/net/whydah/uss/util/FreeMarkerHelper.java`) exists in this repo
and is used elsewhere (see below), but the default-message path does its own
hand-rolled substitution with plain `String.replace()`:

```java
// NotifyOldUserModuleImpl.checkAndSendNotifications()
String template = "<html><head></head><body>    <p>${msg}</p></body></html>";
template = template.replace("${msg}", AppSettings.MAIL_DEFAULT_MESSAGE)
        .replace("${firstname}", user.getFirstName())
        .replace("${lastname}", user.getLastName())
        .replace("${username}", user.getUsername());
```

Note the double substitution: `${firstname}`/`${lastname}`/`${username}`
inside `MAIL_DEFAULT_MESSAGE` itself get replaced first (as part of the outer
`${msg}` swap pulling in the whole string), then the outer template's own
`${firstname}` etc. placeholders get replaced again on the already-substituted
result. `UIResource.sendTestingMail()` has its own near-identical copy of this
same four-line replace chain (with `message` instead of
`AppSettings.MAIL_DEFAULT_MESSAGE`) — if you add a new placeholder, you likely
need it in both places. There's no escaping — a first/last name containing
`<` or `${...}`-looking text goes straight into the HTML body.

The resulting HTML string is passed to `sendScheduledMailWithAMessage(email,
message, timestamp)`, which POSTs `subject` + `emailMessage` (the full
pre-rendered HTML) to the same `/send_scheduled_email` endpoint — UAS gets no
template name on this path, just a finished body.

### Where FreeMarker actually is used

`FreeMarkerHelper.createBody(templateName, model)` only renders
`src/main/resources/templates/home.ftl` — the USS admin page itself (see
`UIResource.toHome()`), not any outbound email. Don't conflate the two: the
*admin UI* is FreeMarker-templated; the *default-message* notification body is
not.

## Scheduling and state

`NotifyOldUserModuleImpl.checkAndSendNotifications()` is invoked from
`APIServiceImpl.runDetectOldUserAndNotifySchedule()`, fixed-rate every 15 days,
right after `detectOldUsers()` in the same tick. It pulls candidates via
`OldUserRepository.findOldUsersForNotifyingOperation()` (`SELECT a FROM
OldUserEntity a WHERE a.notified IS false`), and on a successful send sets
`user.setNotified(true)` and persists it, then `Thread.sleep(30000)` before
the next user in the loop — a crude, single-threaded 30s-per-send rate limit
with no backoff or batching. On any exception per-user it just logs and moves
to the next one (`AppStateEntity.stats_number_of_mails_sent` is only
incremented for actual successes, tallied once after the whole loop).

(Picking *which* users are "old"/notifiable is `DetectOldUserModuleImpl`'s
job, not this skill's — see `old_user.setNotified(false)` there when a user
is (re)detected as old. This skill only covers what happens once a user is
already in the not-notified queue.)

## Manual test-send UI (`UIResource`)

`UIResource` (`src/main/java/net/whydah/uss/resource/UIResource.java`) serves
the whole app root:

- `GET /{path}` (regex excludes `api`/`health`) is `@StingraySecurityOverride`
  — it bypasses normal Stingray security filtering entirely. Access to the
  stats/test-send view is gated only by a query param `accesstoken` checked
  case-insensitively against the plain static `AppSettings.ACCESS_TOKEN`
  (`app.accessToken` property, default literally `TheAccessToken` in the repo
  default config) — not a real token/session, just a shared-secret string
  compare.
- When the token matches, `toHome()` renders `home.ftl` with app stats plus a
  pre-filled test form: `templateparams` defaults to
  `{"username":"9999999","firstname":"John","lastname":"Kenedy"}` (via
  `FluentHashMap`), and the form shows either a read-only `templatefilename`
  field (if `MAIL_TEMPLATE` is set) or an editable default-message textarea.
- `POST /` (`sendTestingMail`) re-checks the same `accesstoken` as a form
  field, parses `templateparams` JSON back into a `Map<String,String>` via
  `EntityUtils.mapFromJson`, and calls the exact same two
  `WhydahClientModule` methods described above — this is a live trigger, not
  a dry run; it really POSTs to UAS and really sends a message to whatever
  address is typed into the `email` field. There's no rate limit on this form
  beyond the shared accesstoken, and no CSRF protection.

If you need to manually verify the mail pipeline end-to-end against a live
UAS, this form is the fastest way in — but remember it talks to a real UAS
endpoint for whatever `whydah.useradminservice` is configured in
`application.properties`.

## Quick file map

| File | Role |
|---|---|
| `src/main/java/net/whydah/uss/settings/MailSettings.java` | Mail config keys |
| `src/main/java/net/whydah/uss/service/module/NotifyOldUserModuleImpl.java` | Scheduled send loop, branch logic, notified-flag update |
| `src/main/java/net/whydah/uss/service/module/WhydahClientModule.java` | `sendScheduledMail` / `sendScheduledMailWithAMessage` — the actual POST to UAS |
| `src/main/java/net/whydah/uss/resource/UIResource.java` | Admin page + manual test-send form (GET/POST `/`) |
| `src/main/resources/templates/home.ftl` | The admin page template (FreeMarker, UI only) |
| `src/main/resources/uss/application.properties` | `email.*` defaults and the template-file contract comment |
| `src/main/java/net/whydah/uss/repository/OldUserRepository.java` | `findOldUsersForNotifyingOperation()` query |
