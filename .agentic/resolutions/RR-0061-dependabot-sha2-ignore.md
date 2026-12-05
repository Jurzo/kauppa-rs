# Resolution Record — Dependabot ignores sha2 minor updates (MB-0075)

```yaml
---
id: RR-0061
closes: CRP-0061
mission: MB-0075
decided_by: "<resolver's GitHub handle, e.g. @Jurzo>"
role: platform
risk_tier: low
decided_at: <RFC 3339 UTC time of signing, e.g. 2026-12-05T00:00:00Z>
status: <approved | rejected>
superseded_by: null
rolls_back_into:
  - .agentic/missions/MB-0075-dependabot-sha2-ignore.md
---
```

## Decision and outcome

Approve CRP-0061 Option A (owner, 2026-12-05: "Go with the recommended
approach for #162").

1. The cargo entry of `.github/dependabot.yml` gains, in a commit of its
   own:

   ```yaml
       ignore:
         # sha2 0.10 (cookie; kauppa-core's `sha2 = "0.10"`) and 0.11 (sqlx 0.9)
         # are both in the tree, and Dependabot then moves the direct 0.10 to
         # 0.11, which Cargo.toml doesn't allow (#162). For a 0.x crate a minor
         # is a breaking release: never a lockfile-only update. RR-0061.
         - dependency-name: sha2
           update-types: ["version-update:semver-minor"]
   ```

2. #162 stays closed; Dependabot's next cargo group PR (P2) is checked
   against RR-0032's conditions as usual.

Covers:
- the `ignore` entry above and the roll-back below.

Does not cover:
- any other `dependabot.yml` change (classes, cooldown, groups, schedules);
- sha2 patch updates (not ignored) or a `Cargo.toml` move to sha2 0.11.

## Rationale and trade-offs

- For a 0.x crate 0.10 → 0.11 is breaking, so it can never be a valid
  lockfile-only update of `sha2 = "0.10"`; ignoring it removes only the
  invalid proposal.
- In the file, beside the existing `kauppa-backup` ignore, rather than in
  Dependabot's hidden state.
- Rejected: a comment command (B), ignoring sha2 entirely (C), leaving it
  (D).

## Approvals and authority

<resolver> as platform.

## Linked artifacts and evidence

- Consult: `.agentic/consults/CRP-0061-dependabot-sha2-ignore.md` (its
  evidence bundle)
- Mission Brief: `.agentic/missions/MB-0075-dependabot-sha2-ignore.md`
- Continuity Pack: `.agentic/continuity/MB-0075.md`
- Related: RR-0032 (Dependabot and its classes), RR-0039 / MB-0041 (sqlx
  0.9, the second sha2 version).

## Constraints and follow-on rules (Hardened)

1. **One entry.** Only sha2, only `version-update:semver-minor`.
2. **Remove when single.** When the tree holds one sha2 again (cookie 0.18
   via MB-0073's follow-up, or kauppa-core moved to 0.11), the entry is
   removed in that PR.

## Roll-back into the system (Hardened)

To be applied after this record is signed, with the owner's OK:

- `MB-0075`: `resolutions: [RR-0061]`; plan step 1 marked done; the first
  escalate entry marked decided (RR-0061).

## Supersession and history

Status: active once signed. Amends nothing; supersedes nothing.
