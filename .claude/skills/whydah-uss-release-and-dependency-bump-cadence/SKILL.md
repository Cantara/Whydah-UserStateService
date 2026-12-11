---
name: whydah-uss-release-and-dependency-bump-cadence
description: Explains why Whydah-UserStateService's git log is dominated by paired Jenkins maven-release-plugin commits and renovate[bot] dependency-bump PRs (version scheme 1.20.x), how to tell those apart from the handful of real human commits buried among them, and how .github/workflows/sign-kcp.yml re-signs knowledge.yaml on pushes to main. Use this when asked to "check recent changes", "what changed lately", summarize history, or review the commit log of this repo — the raw log will otherwise look far busier than the actual engineering activity.
---

# USS release & dependency-bump cadence

This repo looks very active in `git log` but almost all of that volume is two
automated patterns, not human work. Reading the last 150 commits (as of
2026-12, HEAD at `17414ca`, pom at `1.20.24-SNAPSHOT`) found **1** real
feature commit, a handful of real fixes, and the rest split between
Jenkins release-plugin noise and Renovate dependency bumps.

## Pattern 1: every merge to main triggers an immediate release

The log is a near-perfect alternating chain:

```
<some commit merged to main>
[maven-release-plugin] prepare release vX.Y.Z
[maven-release-plugin] prepare for next development iteration
<next commit merged to main>
[maven-release-plugin] prepare release vX.Y.(Z+1)
...
```

Both release-plugin commits are authored by
`Jenkins <jenkins@ip-172-31-26-66.eu-central-1.compute.internal>` — this is a
Jenkins job, not a person, running `mvn release:prepare` right after each
merge. Every one of these pairs is a no-op from a code-review perspective:
it only bumps `pom.xml`'s `<version>` and creates a `vX.Y.Z` tag
(`tagNameFormat` is `v@{project.version}`, set in the `maven-release-plugin`
block in `pom.xml`). Version scheme is `1.20.x` (groupId `net.whydah.uss`,
artifactId `UserStateService`); tags go back to at least `v1.20.5`.

**Filter them out by author, not by grepping "prepare release" alone** — the
subject text is stable enough (`^\[maven-release-plugin\]`) but checking the
author catches any future git host that squashes/rewords these.

## Pattern 2: renovate[bot] dependency PRs

The other dominant commit type is Renovate, author
`renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>`, using
conventional-commit subjects: `fix(deps): update ...` for runtime deps,
`chore(deps): update ...` for build-plugin deps. Config is
`renovate.json`, which extends the shared `local>cantara/Cantara-Renovate-Config`
plus two repo-specific overrides worth knowing before you second-guess a
missing bump:

- `maven-surefire-plugin` version bumps are disabled entirely.
- `org.hibernate*` **major**-version bumps are disabled (minor/patch still
  flow), because `hibernate-core` and `hibernate-hikaricp` share internal
  SPI and must move in lockstep — the comment in `renovate.json` explicitly
  warns that a 6.6/7.4 split is a runtime `NoClassDefFoundError`.

That hibernate rule exists because Renovate kept hurting itself on it: PRs
`#404`, `#411`, `#412`, `#413`, `#415` are all the *same* Renovate proposal —
"replace dependency org.hibernate:hibernate-hikaricp with
org.hibernate.orm:hibernate-hikaricp" — reopened five times before a human
(`misterhuydo`) landed the real fix by hand in `9856bab`
("pin hibernate-hikaricp to hibernate-core version (was 7.4.5 vs 6.6.44)").
That's the kind of thing this skill means by "real commit buried in the
noise": a one-line subject that looks like routine dep churn but is actually
the fix for churn the bot couldn't resolve itself.

## The trap: `fix(deps):` is NOT a reliable bot/human signal

Humans in this repo also write `fix(deps):` / `chore(deps):` commits by hand
(e.g. `900a49e fix(deps): pin property-config to 0.9.22 in
dependencyManagement` by `totto`, or `ecb1bc9 fix dependency conflicting
issues` by `huy`). **Filter on author email, not on message prefix.** The
three authors to exclude for "what actually changed" purposes are:

- `Jenkins <jenkins@ip-...>` (release-plugin pairs)
- `renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>` (dep bumps)
- `github-actions[bot] <...>` (see below — knowledge.yaml signature write-backs)

A practical one-liner that strips both noise sources and surfaces what's left:

```bash
git log --pretty='%h %an | %s' | grep -vE '^\w+ Jenkins \|' \
  | grep -vE '^\w+ renovate\[bot\] \|' \
  | grep -vE '^\w+ github-actions\[bot\] \|'
```

Everything that survives that filter in the last 150 commits is: one
`feat(api):` commit (`f46b2a1`, read a user's login/creation timestamp),
a handful of hand-written `fix(deps)`/`chore(deps)` commits that Renovate
couldn't do itself, a Lombok/jboss-logging test fix (`bf671c4`), a
"reduce vulnerabilities" pom cleanup (`840885a`), a broken-CI-removal
commit (`c3d2f9f`, deleted a `sign-manifests.yml` that predated a secret
rotation and was missing a `base64 -d`), and the `CLAUDE.md` addition
(`78b2393`). That's the entire signal in 150 commits — treat anything
beyond that short list as the three automated sources above.

## `.github/workflows/sign-kcp.yml` and knowledge.yaml

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
jobs:
  sign:
    uses: Cantara/.github/.github/workflows/sign-kcp.yml@main
    secrets: inherit
```

This is a reusable workflow call, not a release hook — it fires on **any**
push to `main`/`master` that touches `knowledge.yaml` specifically, which in
practice means KCP manifest upgrades (`9a2192b`, `523fa35`, `c3b52aa`), not
the maven-release-plugin commits (those never touch `knowledge.yaml`). Its
write-back lands as a separate commit authored by `github-actions[bot]`,
message `chore(kcp): update knowledge.yaml.sig [skip-sign]` — the
`[skip-sign]` tag is what stops that write-back from re-triggering itself
in a loop. If you're asked to check whether KCP signing is wired up, look
for that bot-authored pair (manifest edit + `[skip-sign]` sig commit), not
for anything release-related. There was also an earlier, broken version of
this (`sign-manifests.yml`, removed in `c3d2f9f` for predating a secret
rotation and missing a `base64 -d`) — don't resurrect that name.

## Quick triage recipe

Asked to "check recent changes" on this repo:

1. Run the author-filtered `git log` one-liner above.
2. If the surviving list is empty or only release/Renovate noise, say so —
   don't narrate the bot pairs as if they were engineering activity.
3. If you need to confirm the dependency-cadence story for context (e.g.
   "has this been actively maintained"), the release-tag count
   (`git tag | wc -l`, 88+ as of this writing) and the fact that every merge
   gets an immediate point release are the evidence — the repo is
   low-churn on features but fully automated on maintenance.
