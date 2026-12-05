# Resolution Record — RUSTSEC-2026-0594 (`cookie`) ignored until 2027-02-28 (MB-0073)

```yaml
---
id: RR-0058
closes: CRP-0058
mission: MB-0073
decided_by: "<resolver's GitHub handle, e.g. @Jurzo>"
role: platform
risk_tier: low
decided_at: <RFC 3339 UTC time of signing, e.g. 2026-12-05T00:00:00Z>
status: <approved | rejected>
superseded_by: null
rolls_back_into:
  - .agentic/missions/MB-0073-cookie-advisory-interim-ignore.md
---
```

## Decision and outcome

Approve CRP-0058 Option A (owner, 2026-12-05: "create a temporary cargo
deny with a follow-up date"), with the review date 2027-02-28.

1. `deny.toml`'s `[advisories] ignore` gains one entry, in a commit of its
   own, with a comment naming RR-0058 and MB-0073:
   `{ id = "RUSTSEC-2026-0594", reason = "cookie private-cookie nonce reuse after fork; the app never forks; no actix-session release takes cookie >= 0.18.3 yet. RR-0058, review by 2027-02-28." }`
2. **Gates.** `cargo deny check` passes; the pull request changes
   `deny.toml` only.

Covers:
- the `deny.toml` entry above and the roll-back below.

Does not cover:
- any `Cargo.toml` or `Cargo.lock` change (actix-web's `cookies-0_18`,
  actix-session 0.12, actix-identity 0.10);
- ignoring any other advisory, or this one past 2027-02-28.

## Rationale and trade-offs

- The advisory needs a process that forks; the app is one process whose
  workers are threads, and the entrypoint `exec`s it.
- No update reaches `cookie` 0.18.3 for the session cookie: actix-session
  still uses actix-web's `cookie` 0.16.
- The ignore names one id, so a new `cookie` advisory still fails
  `cargo deny`. The date matches RR-0051's, so both interim ignores are
  reviewed together.
- Rejected: taking `cookie` 0.18 now (B, not possible); signed session
  cookies (C); waiting or merging red (D).

## Approvals and authority

<resolver> as platform.

## Linked artifacts and evidence

- Consult: `.agentic/consults/CRP-0058-cookie-advisory-interim-ignore.md`
  (its evidence bundle)
- Mission Brief: `.agentic/missions/MB-0073-cookie-advisory-interim-ignore.md`
- Continuity Pack: `.agentic/continuity/MB-0073.md`
- Related: RR-0016, RR-0032, RR-0051.

## Constraints and follow-on rules (Hardened)

1. **One ignore, dated.** The entry names RUSTSEC-2026-0594 only, with
   the review date 2027-02-28. Extending it needs a consult; a new `cookie`
   advisory is not covered.
2. **The fix.** When an actix-session (and actix-identity) release takes
   `cookie` 0.18.3 or later, a dependency-bump mission updates to it and
   removes the entry.
3. **No fork.** Running the app under anything that forks it after start
   (a pre-forking supervisor, a daemonizing wrapper) voids this record:
   that change goes to security first.
4. **Review.** By 2027-02-28 the entry is removed (constraint 2), or a
   consult extends it.

## Roll-back into the system (Hardened)

To be applied after this record is signed, with the owner's OK:

- `MB-0073`: `resolutions: [RR-0058]`; plan step 1 marked done; the
  fix-path escalation marked decided (RR-0058, review by 2027-02-28).

## Supersession and history

Status: active once signed. Amends nothing; supersedes nothing.
