# Resolution Record — `AGENTS.md`'s tech stack and a `Cargo.toml` comment corrected for sqlx 0.9 (MB-0041)

```yaml
---
id: RR-0060
closes: CRP-0060
mission: MB-0041
decided_by: "<resolver's GitHub handle, e.g. @Jurzo>"
role: platform
risk_tier: low
decided_at: <RFC 3339 UTC time of signing, e.g. 2026-12-05T00:00:00Z>
status: <approved | rejected>
superseded_by: null
rolls_back_into:
  - AGENTS.md
  - crates/kauppa-core/Cargo.toml
  - .agentic/missions/MB-0041-sqlite-wal-advisory.md
---
```

## Decision and outcome

Approve CRP-0060 Q1 A and Q2 as proposed (owner, 2026-12-05: "Option A, Q2
ok").

1. **`AGENTS.md` line 41 (Q1 A).**
   "sqlx (SQLite, runtime-tokio-rustls)" → "sqlx 0.9 (bundled SQLite)".
   The line becomes:
   `sqlx 0.9 (bundled SQLite) · handlebars 6 · htmx 2 · tracing + tracing-actix-web ·`
   Line 3's review date stays.
2. **`crates/kauppa-core/Cargo.toml` lines 23-24 (Q2).** The comment
   becomes:

   ```toml
   # Invitation token hashing (MB-0023, RR-0012 sub-answer 6). Resolves to the
   # sha2 0.10.9 already locked through cookie (sqlx 0.9 uses 0.11): no new
   # package.
   ```

   `sha2 = "0.10"` unchanged.

Covers:
- the two corrections above, applied as the roll-back;
- the roll-back below.

Does not cover:
- any other `AGENTS.md`, Mentorship Pack or manifest change;
- any dependency or feature change.

## Rationale and trade-offs

- Both describe the tree before MB-0041's sqlx 0.9 upgrade (#158). They are
  corrections (CRP-0042's term): no rule changes.
- A names the version as the line does for actix-web, handlebars and htmx,
  and says SQLite is compiled in (the system library was rejected by
  RR-0039), without a feature list that the next rename breaks.
- Rejected: B (the smallest edit, still a feature list); C (adds a
  description `persistence.md` already carries).

## Approvals and authority

<resolver> as owner (Q1, a Mentorship Pack) and platform (Q2).

## Linked artifacts and evidence

- Consult: `.agentic/consults/CRP-0060-sqlx-0.9-descriptions.md` (its
  evidence bundle)
- Mission Brief: `.agentic/missions/MB-0041-sqlite-wal-advisory.md`
- Continuity Pack: `.agentic/continuity/MB-0041.md`
- Related: RR-0039 (the upgrade), RR-0042 (the precedent).

## Constraints and follow-on rules (Hardened)

1. **Text only.** The roll-back changes the two places above, word for
   word, and nothing else; `Cargo.lock` doesn't change.
2. **With the upgrade.** It lands together with or after #158 (sqlx 0.9);
   on sqlx 0.8 both descriptions would be wrong.

## Roll-back into the system (Hardened)

To be applied after this record is signed, with the owner's OK:

- `AGENTS.md` line 41 and `crates/kauppa-core/Cargo.toml` lines 23-24, as
  decided above.
- `MB-0041`: `resolutions: [RR-0016, RR-0021, RR-0039, RR-0060]`.

## Supersession and history

Status: active once signed. Amends nothing; supersedes nothing.
