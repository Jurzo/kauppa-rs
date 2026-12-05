# Consultation Request Pack — The browser job as a required check, and how every PR gets it

```yaml
---
id: CRP-0059
mission: MB-0074
owner: "@juuso-kalliomaki"
target_role: platform
risk_tier: low
urgency: medium
state: answered
runbook_trigger: "MB-0074 autonomy.escalate (required or not, and the mechanism → platform-owner); departs from RR-0041 sub-answer 3 (\"It is **not** a required check\"), so it amends that RR"
---
```

## Decision statement

Does `browser (Playwright, Chromium)` become a required check, and how
does a pull request outside its paths still report it?

## Current state

- `.github/workflows/browser.yml`: `on: pull_request: paths:` (RR-0041's
  six paths) and `push: branches: [main]`; one job,
  `browser (Playwright, Chromium)`; `permissions: contents: read`.
- Branch protection on `main`: eight required checks, `strict: true`,
  `enforce_admins: false`, code-owner reviews on. The browser job isn't
  one of them.
- Record: 83 runs since 2026-11-15; 58 passed, 25 cancelled, 0 failed;
  median 112 s, at most 233 s.

## Options and trade-offs

### Option A — Required; a paths job decides, the browser job is skipped when nothing matched (recommended)

`on: pull_request` without `paths:`. A first job (`browser paths`),
written as `deploy.yml`'s `changes` job is, lists
`git diff --name-only <PR base SHA> <merge commit>` and outputs `run=true`
when a file is under one of RR-0041's paths (always on a push to `main`). The browser
job `needs` it and runs when it says so or when it failed.

- Pros:
  - Every PR reports the check; outside the paths it's skipped in a few
    seconds, and a skipped job satisfies branch protection.
  - The same paths and steps as today; no new action (the pinned
    `actions/checkout` only), no new permission.
  - The repository's own idiom: the required `image build, smoke tests,
    push (main)` check is skipped the same way when a PR doesn't touch
    the image's inputs.
- Cons:
  - One small extra job on every PR (a checkout of two commits).
- Risk: low. A skipped job passes branch protection, so a broken paths
  job must not skip the flows: the browser job runs when the paths job
  didn't succeed (`!cancelled() && (needs.paths.result != 'success' ||
  run == 'true')`).
- Cost / timeline: one workflow commit, then the protection change.

### Option B — Required; the job always starts and skips its steps inside

CRP-0041's wording of (ii): one job, a first step decides, every later step
has `if: steps.paths.outputs.run == 'true'`.

- Pros: one job.
- Cons: every step needs the condition (seven of them), easy to miss on
  the next edit; the job reports "success" even when nothing ran, which
  reads as "flows passed".
- Risk: low.

### Option C — Required; no path filter, the flows run on every PR

- Pros: simplest; the flows also guard `crates/kauppa-core/`, migrations
  and locales, which today's paths don't cover.
- Cons: about 2–4 minutes on every PR, documentation and Dependabot
  included; changes RR-0041's paths, which the owner didn't ask for.
- Risk: low.

### Option D — Keep it not required

- Cons: not what the owner chose.

## Recommendation and question

Recommended: **Option A.**

Because: it makes the check required without changing when the flows
run, keeps each step unconditional, and a skipped job reads as skipped.

Crisp question to answer: required (yes/no), and A, B or C?

## Blast radius and rollback

What can break: a PR can't merge while the flows fail or (with a broken
paths job) while the check is missing.
Who is affected: contributors.
Rollback plan: remove the check from branch protection (one API call);
revert the workflow commit.

## Minimal context

- CRP-0041 Q3 and RR-0041 sub-answer 3 (the paths; "not required at
  first"; the owner's revisit).
- MB-0045 / RR-0032: actions pinned by SHA; `check_workflows.sh`.

## Evidence bundle (Hardened)

- **Runs:** `gh run list --workflow browser.yml --limit 200` on
  2026-12-05: 83 runs from 2026-11-15T07:30Z to 2026-11-23T02:27Z; 58
  `success`, 25 `cancelled`, 0 `failure`; successful runs' wall time:
  median 112 s, maximum 233 s.
- **Protection:** `gh api repos/Jurzo/kauppa-rs/branches/main/protection`
  on 2026-12-05: `cargo deny`, `fmt / clippy / test`,
  `validate .agentic/ artifacts`, `Merge-Readiness evidence`,
  `Escalation trigger paths`, `image build, smoke tests, push (main)`,
  `no secrets committed`, `agentic scripts`; `strict: true`;
  `enforce_admins: false`.
- **Skipped jobs pass:** `Merge-Readiness evidence` is required and is
  skipped on Dependabot PRs (no `agent-authored` label); #149 shows it
  skipped and the PR `CLEAN`. `image build, smoke tests, push (main)` is
  required and skipped by `deploy.yml`'s `changes` job on PRs that don't
  touch the image (#149 again).

## Owner's answer (2026-12-05)

"Make the browser job a require check": required. The mechanism is the
recommended Option A unless the owner names another when signing RR-0059.

Recorded in RR-0059 (scaffold; the owner signs).
