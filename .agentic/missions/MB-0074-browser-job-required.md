# Mission Brief — The browser job becomes a required check

```yaml
---
id: MB-0074
owner: "@juuso-kalliomaki"
goal: "`browser (Playwright, Chromium)` is a required status check on `main`, and every pull request gets that check: it runs the flows when the PR touches what they exercise (RR-0041's paths) and reports skipped otherwise, so a PR outside those paths isn't left waiting for a check that never comes."
non_goals:
  - "Changing which paths run the flows (RR-0041 sub-answer 3's list), the flows, `scripts/browser/run.sh`, the pinned Node, Playwright or Chromium."
  - "Retries for flaky flows."
  - "Any other required check, or `strict`, `enforce_admins` or code-owner reviews."
acceptance:
  - id: P1
    property: "Every pull request reports `browser (Playwright, Chromium)`: the flows run when it touches `templates/`, `assets/`, `crates/kauppa-web/`, `tests/browser/`, `scripts/browser/` or `.github/workflows/browser.yml`, and the job is skipped (reported, not pending) otherwise. Every push to `main` runs it, as today."
    check: "manual: the implementation PR's own run (flows run), and a later PR outside those paths (job skipped), linked in MB-0074's Continuity Pack"
  - id: P2
    property: "Branch protection on `main` requires `browser (Playwright, Chromium)` in addition to today's eight checks; `strict`, `enforce_admins` and code-owner reviews are unchanged. Set only after the workflow change is on `main`."
    check: "manual: `gh api repos/Jurzo/kauppa-rs/branches/main/protection` before and after, recorded in MB-0074's Continuity Pack"
  - id: P3
    property: "The workflow still meets RR-0032's rules: every `uses:` pinned by SHA with its version, a top-level `permissions:` with no `write`."
    check: scripts/agentic/check_workflows.sh
context:
  - .github/workflows/browser.yml
  - scripts/agentic/check_workflows.sh
  - .agentic/missions/MB-0047-browser-level-test.md
  - .agentic/consults/CRP-0041-browser-level-test.md
  - .agentic/resolutions/RR-0041-browser-level-test.md
  - .agentic/resolutions/RR-0032-ci-pinning-and-maintenance.md
autonomy:
  may_decide:
    - "the name of the job that decides whether the flows run, and how it lists the PR's changed files (git, no new action)"
  escalate:
    - { when: "required or not, and how a PR outside the paths still gets the check (amends RR-0041 sub-answer 3) (decided: RR-0059, required; Option A, a paths job with the browser job skipped when no path matched)", to: platform-owner }
    - { when: "the flows fail or flake on `main` after the change", to: platform-owner }
  forbidden:
    - "change the flows, `run.sh`, or the path list"
    - "add an action that isn't pinned by SHA, or a `write` permission"
    - "set branch protection before the workflow change is on `main`"
    - "edit Runbooks, Mentorship Packs or RRs (other than this mission's RR-0059 roll-back, with the owner's OK)"
runbook: .agentic/runbooks/feature.md@v1
mentorship:
  - AGENTS.md@v1
resolutions: [RR-0059]
---
```

## Context

Requested by the owner (2026-12-05): "Make the browser job a required
check." This is the review RR-0041 sub-answer 3 left to the owner ("The
owner revisits after two weeks of runs"; MB-0047's pack, follow-up about
2026-11-29).

- **Its record (2026-11-15 to 2026-11-23, every run in the Actions
  history):** 83 runs: 58 passed, 25 cancelled (a newer push to the same
  branch; `cancel-in-progress`), none failed. A passing run takes 112 s
  (median), 233 s at most.
- **Why the trigger has to change:** `browser.yml` filters by path in
  `on: pull_request: paths:`. A PR outside those paths never starts the
  workflow, so a required check would stay "Expected — Waiting for status
  to be reported" and block the PR (Dependabot's action and image PRs,
  documentation, `.agentic/`). CRP-0041 Q3 named this and option (ii):
  "required, with the job always running and skipping … when no path
  matched, so it always reports."
- **How a skipped job reports:** a job skipped by its `if:` reports its
  check as skipped, which branch protection accepts, as `Merge-Readiness
  evidence` already shows on PRs without `agent-authored`.

## Conceptual plan

1. **Done (2026-12-05): Clarify (S1).** CRP-0059: required (owner), and
   the mechanism (platform). RR-0059 (approved 2026-12-05) chooses Option A
   and amends RR-0041 sub-answer 3.
2. `browser.yml`: run on every pull request; a first job lists the PR's
   changed files with git and says whether one is under the paths; the
   browser job `needs` it and runs only then. Pushes to `main` always run.
   The header comment names MB-0074 and RR-0059 (P1, P3).
3. After that is on `main`: branch protection adds the check (P2); a later
   PR outside the paths shows it skipped (P1).

## Validation plan

- `scripts/agentic/check_workflows.sh`; the implementation PR's own run
  (it changes `browser.yml`, so the flows run); a documentation PR after it
  merges shows the job skipped and is mergeable; the protection API before
  and after.
