# Resolution Record — The browser job becomes a required check; a paths job keeps it reporting on every PR (MB-0074)

```yaml
---
id: RR-0059
closes: CRP-0059
mission: MB-0074
decided_by: "<resolver's GitHub handle, e.g. @Jurzo>"
role: platform
risk_tier: low
decided_at: <RFC 3339 UTC time of signing, e.g. 2026-12-05T00:00:00Z>
status: <approved | rejected>
superseded_by: null
rolls_back_into:
  - .agentic/missions/MB-0074-browser-job-required.md
  - .agentic/resolutions/RR-0041-browser-level-test.md
---
```

## Decision and outcome

Approve CRP-0059 Option A (owner, 2026-12-05: "Make the browser job a
require check"). This amends RR-0041 sub-answer 3.

1. **Required.** `browser (Playwright, Chromium)` is added to `main`'s
   required status checks, after the workflow change below is on `main`.
   The other eight checks, `strict`, `enforce_admins` and code-owner
   reviews stay as they are.
2. **Every PR reports it.** `browser.yml` runs on every pull request and
   every push to `main`. A first job, written as `deploy.yml`'s `changes`
   job is, outputs whether `git diff --name-only <PR base SHA> <merge commit>`
   names a file under RR-0041 sub-answer 3's paths (`templates/`,
   `assets/`, `crates/kauppa-web/`, `tests/browser/`, `scripts/browser/`,
   `.github/workflows/browser.yml`); on a push to `main` it always does.
   The browser job `needs` it and runs then, or when the paths job failed;
   otherwise it is skipped.
3. **Unchanged:** the paths, the browser job's steps, the pins, the
   `permissions: contents: read`, the concurrency group.

Covers:
- the `browser.yml` change and the branch-protection change above;
- the roll-back below.

Does not cover:
- changing the path list, the flows or `run.sh`;
- retries, or any other required check.

## Rationale and trade-offs

- 83 runs in the review window, none failed; the flake risk RR-0041 held
  it back for didn't show.
- A path filter in `on:` never reports on a PR outside the paths, so a
  required check would block it; a job skipped by its `if:` reports and
  passes. The required `image build, smoke tests, push (main)` check
  already works this way (`deploy.yml`'s `changes` job).
- Rejected: steps skipped inside one job (B: every step conditioned, and
  "success" when nothing ran); flows on every PR (C: changes the paths,
  minutes on every documentation and Dependabot PR); not required (D).

## Approvals and authority

<resolver> as platform.

## Linked artifacts and evidence

- Consult: `.agentic/consults/CRP-0059-browser-job-required.md` (its
  evidence bundle)
- Mission Brief: `.agentic/missions/MB-0074-browser-job-required.md`
- Continuity Pack: `.agentic/continuity/MB-0074.md`
- Amends: `.agentic/resolutions/RR-0041-browser-level-test.md`
  sub-answer 3.
- Related: RR-0032 (pins, permissions).

## Constraints and follow-on rules (Hardened)

1. **Protection last.** The check is required only once the workflow
   change is on `main`, so no open PR waits for a check its workflow
   can't report.
2. **Fail safe.** The paths job has no fallback: if it can't list the
   changed files it fails, and the browser job then runs the flows. The
   browser job is skipped only when the paths job succeeded and found no
   path (a skipped job passes branch protection).
3. **Paths stay in step.** A change to the path list amends RR-0041
   sub-answer 3 through a consult, and updates the paths job's list.

## Roll-back into the system (Hardened)

To be applied after this record is signed, with the owner's OK:

- `RR-0041`: an amendment note under Supersession and history: "Sub-answer
  3 amended by RR-0059 (2026-12-05): the job is a required check; it runs
  on every PR and is skipped when no path matched." RR-0041's own text
  stays as signed.
- `MB-0074`: `resolutions: [RR-0059]`; plan step 1 marked done; the first
  escalate entry marked decided (RR-0059, Option A).

## Supersession and history

Status: active once signed. Supersedes nothing; amends RR-0041
sub-answer 3.
