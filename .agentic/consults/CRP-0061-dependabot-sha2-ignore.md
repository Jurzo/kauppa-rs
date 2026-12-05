# Consultation Request Pack — Ignore sha2 minor updates in Dependabot's cargo entry

```yaml
---
id: CRP-0061
mission: MB-0075
owner: "@juuso-kalliomaki"
target_role: platform
risk_tier: low
urgency: medium
state: answered
runbook_trigger: "MB-0075 autonomy.escalate (`dependabot.yml`, RR-0032's configuration → platform-owner)"
---
```

## Decision statement

How does Dependabot's cargo group stop proposing an invalid sha2 0.10 → 0.11
lockfile update?

## Current state

- `.github/dependabot.yml`, cargo entry: `versioning-strategy: lockfile-only`,
  weekly (Monday), `cooldown: default-days: 7`, one group `cargo`
  (`patterns: ["*"]`), no `ignore`.
- The tree since #158: sha2 0.10.9 (cookie 0.16.2; kauppa-core's
  `sha2 = "0.10"`, invitation token hashing) and sha2 0.11.3 (sqlx-core
  0.9.1, sqlx-macros-core 0.9.1).
- #162 (closed 2026-12-05): "Updates `sha2` from 0.10.9 to 0.11.1"; its
  lockfile fails `cargo build --locked`.

## Options and trade-offs

### Option A — Ignore sha2 minor updates in the cargo entry (recommended)

```yaml
    ignore:
      # sha2 0.10 (cookie; kauppa-core's `sha2 = "0.10"`) and 0.11 (sqlx 0.9)
      # are both in the tree, and Dependabot then moves the direct 0.10 to
      # 0.11, which Cargo.toml doesn't allow (#162). For a 0.x crate a minor
      # is a breaking release: never a lockfile-only update. RR-0061.
      - dependency-name: sha2
        update-types: ["version-update:semver-minor"]
```

- Pros:
  - Removes exactly the invalid proposal; sha2 patch updates (0.11.x for
    sqlx, 0.10.x for cookie) still come.
  - In the file, reviewed, like the existing `kauppa-backup` ignore.
- Cons:
  - Hides a real future sha2 minor (0.12) from the bot; that is a
    `Cargo.toml` change anyway (dependency-bump runbook).
- Risk: low.
- Cost / timeline: one commit.

### Option B — `@dependabot ignore sha2 minor version` on a PR

- Pros: no file change.
- Cons: the condition lives in Dependabot's own state, invisible in the
  repository and in RR-0032's configuration. Not recommended.

### Option C — Ignore sha2 entirely

- Cons: also stops sha2 patch updates (security fixes come through
  Dependabot's security updates, but routine patches wouldn't). Not
  recommended.

### Option D — Leave it

- Cons: every weekly cargo group PR fails the image build and has to be
  closed by hand.

## Recommendation and question

Recommended: **Option A.**

Because: it stops the one invalid update the duplicate sha2 versions cause,
keeps patch updates, and is visible in the reviewed configuration.

Crisp question to answer: A, B, C or D?

## Blast radius and rollback

What can break: Dependabot's cargo proposals (nothing at build or run
time).
Who is affected: the weekly cargo group PR.
Rollback plan: revert the `dependabot.yml` commit.

## Minimal context

- RR-0032 sub-answer 3: Dependabot, configured by `.github/dependabot.yml`;
  class 1 lockfile-only updates with every required check green.
- Dependabot's `update-types` follow semver literally: 0.10.x → 0.11.x is
  `version-update:semver-minor`, 0.11.1 → 0.11.3 is `semver-patch`.

## Evidence bundle (Hardened)

- #162's checks: `image build, smoke tests, push (main)` failed:
  "cannot update the lock file /build/Cargo.lock because --locked was passed".
- Locally on #162's head (`d0e6fdb`, based on `main` `b69d48e`):
  `cargo metadata --locked` fails; plain `cargo metadata` rewrites
  `Cargo.lock` (removes `const-oid` 0.10.3, points kauppa-core and
  kauppa-web back to `sha2 0.10.9`), after which `--locked` passes.
- `@dependabot recreate` (12:50 UTC) produced the same lockfile.
- crates.io (2026-12-05): sha2 0.11.3 (2026-11-30), 0.11.2 (yanked),
  0.11.1 (2026-10-12); actix-web 4.21.0 (2026-12-04), 4.20.0 (2026-11-17).

## Owner's answer (2026-12-05)

"Go with the recommended approach for #162": Option A (and #162 closed).

Recorded in RR-0061 (scaffold; the owner signs).
