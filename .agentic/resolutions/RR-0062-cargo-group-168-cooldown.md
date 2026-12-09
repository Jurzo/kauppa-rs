# Resolution Record — Cargo group PR #168 merges after the cooldown (MB-0075)

```yaml
---
id: RR-0062
closes: CRP-0062
mission: MB-0075
decided_by: "<resolver's GitHub handle, e.g. @Jurzo>"
role: platform
risk_tier: low
decided_at: <RFC 3339 UTC time of signing, e.g. 2026-12-09T00:00:00Z>
status: <approved | rejected>
superseded_by: null
rolls_back_into:
  - .agentic/missions/MB-0075-dependabot-sha2-ignore.md
---
```

## Decision and outcome

Approve CRP-0062 Option A (owner, 2026-12-09: "Merge after 12-11").

1. #168 stays open and merges on or after 2026-12-11T14:13Z, when
   actix-web 4.21.0, the newest release in its lockfile, is 7 days old.
2. MB-0075's P2 is met by #168 as it stands (no sha2 minor update; every
   required check green, the `--locked` image build included); the
   mission closes before #168 merges, and the merge is a follow-up.

Covers:
- #168's merge timing and MB-0075's close-out.

Does not cover:
- later cargo group PRs whose lockfile takes releases younger than the
  cooldown (seen in #162 and #168): each is checked against RR-0032 as
  usual, and a standing rule, if one is wanted, takes its own consult;
- any change to RR-0032's classes, conditions, cooldown, groups or
  schedules, or to `.github/dependabot.yml`.

## Rationale and trade-offs

- RR-0032's condition ("releases are at least 7 days old") holds at the
  merge; no configuration changes, and the checks already run on #168 stay
  valid.
- Rejected: closing #168 for Monday's run (B), which may take fresh
  releases again; merging now (C), against RR-0032.

## Approvals and authority

<resolver> as platform.

## Linked artifacts and evidence

- Consult: `.agentic/consults/CRP-0062-cargo-group-168-cooldown.md` (its
  evidence bundle)
- Mission Brief: `.agentic/missions/MB-0075-dependabot-sha2-ignore.md`
- Continuity Pack: `.agentic/continuity/MB-0075.md`
- Related: RR-0032 (Dependabot, class 1, the cooldown), RR-0061 (the sha2
  ignore that P2 checks).

## Constraints and follow-on rules (Hardened)

1. **Not before the cooldown.** #168 merges no earlier than
   2026-12-11T14:13Z, with the owner's approval and every required check
   green at that time (RR-0027, RR-0032).
2. **Same lockfile.** If #168's lockfile changes before the merge (a
   Dependabot rebase or recreate), its releases are checked against the
   cooldown again. Bringing it up to date with `main` by a merge (GitHub's
   "Update branch") keeps the lockfile.

## Roll-back into the system (Hardened)

To be applied after this record is signed, with the owner's OK:

- `MB-0075`: `resolutions: [RR-0061, RR-0062]`; plan step 3 marked done;
  the second escalate entry marked decided (RR-0062).

## Supersession and history

Status: active once signed. Amends nothing; supersedes nothing.
