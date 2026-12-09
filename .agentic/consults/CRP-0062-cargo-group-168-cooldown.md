# Consultation Request Pack — Cargo group PR #168 holds releases inside the cooldown

```yaml
---
id: CRP-0062
mission: MB-0075
owner: "@juuso-kalliomaki"
target_role: platform
risk_tier: low
urgency: low
state: answered
runbook_trigger: "MB-0075 autonomy.escalate (the next cargo group PR holds a release inside the cooldown → platform-owner)"
---
```

## Decision statement

Dependabot's cargo group PR #168, MB-0075's P2 PR, resolves actix-web
4.21.0 and actix-http 3.22.3, both released 2026-12-04, a day before the PR
was opened and inside RR-0032's 7-day cooldown. Its text says actix-web
4.20.0. How is #168 handled?

## Current state

- #168 (head `ea32f2b`, base `main` `ccda6cc`), opened 2026-12-05T13:37Z,
  two minutes after #165 merged; Dependabot's re-run after the
  `dependabot.yml` change. `Cargo.lock` only (class 1).
- Its lockfile: actix-web 4.18.2 → 4.21.0, actix-web-codegen 4.5.0 → 4.6.0,
  actix-http 3.21.3 → 3.22.3, anyhow 1.0.104 → 1.0.105, uuid 1.29.2 →
  1.29.3; adds cookie 0.18.3 as an actix-web dependency, not built
  (`cargo tree --locked -i cookie@0.18.3`: nothing to print). No sha2 minor
  update: the tree keeps sha2 0.10.9 and 0.11.3.
- Every required check passes on it, `image build, smoke tests, push
  (main)` (`cargo build --release --locked`) and `cargo deny` included;
  `browser (Playwright, Chromium)` skipped (no RR-0041 path).
- RR-0032 sub-answer 3b: class 1 merges need, among others, "releases are
  at least 7 days old (`cooldown`)"; the owner approves each merge.
- #162 (closed 2026-12-05) resolved the same actix-web 4.21.0 while its
  text said 4.20.0: twice now, the lockfile takes a newer release than the
  one the cooldown let Dependabot name.

## Options and trade-offs

### Option A — Leave #168 open; merge after the cooldown (recommended)

- Merge on or after 2026-12-11T14:13Z, when actix-web 4.21.0 (the newest
  of its releases) is 7 days old, with every required check green then.
- Pros: RR-0032's condition holds at the merge; no configuration change;
  the checks already run stay valid.
- Cons: two days' wait; if `main` moves, #168 must be brought up to date
  first (branch protection is `strict`), and a Dependabot rebase may
  resolve newer releases again.
- Risk: low. Cost: none.

### Option B — Close #168; wait for Monday's run

- Pros: a fresh PR.
- Cons: Monday's (2026-12-14) group PR may again take releases younger
  than the cooldown, as #162 and #168 did; MB-0075's P2 moves to that PR.

### Option C — Merge #168 now

- Cons: against RR-0032's cooldown condition; would need RR-0032
  amended. Not recommended.

## Recommendation and question

Recommended: **Option A.**

Because: it keeps RR-0032 as written, costs only the two days left on the
cooldown, and #168 is otherwise what P2 asks for.

Crisp question to answer: A, B or C?

## Blast radius and rollback

What can break: nothing until the merge; after it, the web app's actix
stack (covered by the required checks and the image smoke tests).
Who is affected: the deployed image built from `main`.
Rollback plan: revert #168's merge commit.

## Minimal context

- MB-0075 P2: "The next cargo group PR from Dependabot holds no sha2 minor
  update, and every required check passes on it, the image build
  (`--locked`) included."
- `.github/dependabot.yml` cargo entry: `versioning-strategy:
  lockfile-only`, `cooldown: default-days: 7`, one group `cargo`.

## Evidence bundle (Hardened)

- #168's checks: run 47525984324 (`fmt / clippy / test`, `cargo deny`),
  run 47525984334 (`image build, smoke tests, push (main)`, `no secrets
  committed`), run 47525984441 (`browser paths`; `browser (Playwright,
  Chromium)` skipped), run 47735659602 (`validate .agentic/ artifacts`,
  `Escalation trigger paths`, `agentic scripts`).
- crates.io: actix-web 4.21.0 (2026-12-04T14:13Z), actix-http 3.22.3
  (2026-12-04T11:17Z), anyhow 1.0.105 (2026-11-23), uuid 1.29.3
  (2026-11-17), cookie 0.18.3 (2026-11-23).
- `cargo tree --locked` on `ea32f2b`: cookie 0.16.2 (actix-web) built,
  cookie 0.18.3 not; sha2 0.10.9 and 0.11.3.

## Owner's answer (2026-12-09)

"Merge after 12-11": Option A.

Recorded in RR-0062 (scaffold; the owner signs).
