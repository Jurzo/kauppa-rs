# Mission Brief — Dependabot leaves sha2's minor version alone

```yaml
---
id: MB-0075
owner: "@juuso-kalliomaki"
goal: "Dependabot's weekly cargo group PR is consistent again: `.github/dependabot.yml` ignores sha2 minor updates (0.10 → 0.11, a breaking release for a 0.x crate), so the group no longer rewrites the workspace's direct `sha2 = \"0.10\"` to 0.11 and the image build's `cargo build --locked` passes."
non_goals:
  - "Updating the workspace's own sha2 to 0.11 (a `Cargo.toml` change; the dependency-bump runbook)."
  - "Changing RR-0032's classes, its conditions, the cooldown, grouping or schedules."
  - "Hand-made lockfile updates (actix-web, anyhow, uuid wait for the bot's next PR)."
acceptance:
  - id: P1
    property: "The cargo entry of `.github/dependabot.yml` has an `ignore` for `sha2` with `update-types: [\"version-update:semver-minor\"]`, with a comment naming the reason (#162) and RR-0061; the file validates against SchemaStore's `dependabot-2.0.json`. sha2 patch updates (0.11.x for sqlx) are not ignored."
    check: "manual: the schema validation recorded in MB-0075's Continuity Pack"
  - id: P2
    property: "The next cargo group PR from Dependabot holds no sha2 minor update, and every required check passes on it, the image build (`--locked`) included."
    check: "manual: that PR's checks, linked in MB-0075's Continuity Pack"
context:
  - .github/dependabot.yml
  - .agentic/resolutions/RR-0032-ci-pinning-and-maintenance.md
  - .agentic/missions/MB-0045-ci-supply-chain-and-toolchain.md
  - crates/kauppa-core/Cargo.toml
  - deploy/Dockerfile
autonomy:
  may_decide:
    - "the wording of the comment above the ignore"
  escalate:
    - { when: "ignoring sha2 minor updates in `dependabot.yml`, RR-0032's configuration (decided: RR-0061, Option A: an ignore for sha2 `version-update:semver-minor` in the cargo entry)", to: platform-owner }
    - { when: "the next cargo group PR is still inconsistent or holds a release inside the cooldown (decided: RR-0062, Option A: #168, whose lockfile takes actix-web 4.21.0 inside the cooldown, merges on or after 2026-12-11T14:13Z)", to: platform-owner }
  forbidden:
    - "change a `Cargo.toml`, `Cargo.lock` or `deny.toml`"
    - "change RR-0032's classes, conditions, cooldown, groups or schedules"
    - "merge a bot PR (the owner approves each, RR-0032)"
runbook: .agentic/runbooks/feature.md@v1
mentorship:
  - AGENTS.md@v1
resolutions: [RR-0061, RR-0062]
---
```

## Context

Requested by the owner (2026-12-05): "Go with the recommended approach for
#162" (close #162; a `dependabot.yml` ignore for sha2 minor updates,
through a consult).

- **What happened.** Dependabot's cargo group PR #162 (opened 2026-12-05,
  replacing #161, which replaced #153) lists "Updates `sha2` from 0.10.9 to
  0.11.1". Its `Cargo.lock` points kauppa-core's and kauppa-web's `sha2`
  at 0.11.1, and sqlx's from 0.11.3 down to 0.11.1 (0.11.3 is inside the
  7-day cooldown; 0.11.2 is yanked). `crates/kauppa-core/Cargo.toml` asks
  for `sha2 = "0.10"`, so the lockfile doesn't match the manifests: the
  image job's `cargo build --release --locked` failed ("cannot update the
  lock file"). `@dependabot recreate` gave the same lockfile. The same
  lockfile also resolved actix-web 4.21.0 (released 2026-12-04, inside the
  cooldown) while the PR's text says 4.20.0. The owner closed it.
- **Why now.** Since MB-0041 (#158) the tree holds sha2 0.10.9 (cookie
  0.16, kauppa-core) and 0.11.3 (sqlx 0.9). With both, Dependabot's
  lockfile-only update treats the direct 0.10 requirement as updatable to
  0.11. That would recur on every weekly cargo group PR.
- **The fix.** For a 0.x crate, 0.10 → 0.11 is a breaking release: under
  `versioning-strategy: lockfile-only` it can never be a valid lockfile-only
  update of `sha2 = "0.10"`. Ignoring sha2's `semver-minor` updates stops
  that proposal and keeps 0.11.x patch updates for sqlx.

## Conceptual plan

1. **Done (2026-12-05): Clarify (S1).** CRP-0061: the exact `ignore` entry
   (platform); RR-0061 approved 2026-12-05 (Option A).
2. The `dependabot.yml` change, in a commit of its own (P1).
3. **Done (2026-12-09):** The next cargo group PR (Monday's run, or a
   re-run after the config change): its contents and checks recorded (P2).
   #168 held a release inside the cooldown: CRP-0062; RR-0062 approved
   2026-12-09 (Option A, #168 merges after the cooldown).

## Validation plan

- `dependabot.yml` against SchemaStore's `dependabot-2.0.json`.
- Dependabot's next cargo group PR: no sha2 minor update; the image job's
  `--locked` build passes.
